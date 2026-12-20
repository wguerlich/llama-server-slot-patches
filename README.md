# llama-server slot patches

**Persistent prefix caching, checkpoints placed where the next prompt will actually need
them, and a scheduler that stays responsive under load — for `llama-server`.** ⚡

Three patches. **Every part is individually switchable at runtime** — turn one thing on,
measure it, keep what holds. A server built with all three and started without the new
flags behaves exactly like upstream.

**Nothing changes on the client side.** No API additions, no configuration in your harness.
Existing clients keep sending the same requests; the server works out on its own which
prefixes are worth keeping and where a conversation will resume. A harness that *wants* to
say more can — see the hint channel below — and an Anthropic client already does: its
`cache_control` breakpoints are honoured. Nothing requires either.

## 🧩 Features

**♻️ Persistent prefix caching.** The full sequence state — attention KV, recurrent state,
speculative state — is written to disk for a prefix that two different conversations both
start with, and loaded again by any later prompt that starts the same way. No configuration
per prompt, no manual save/restore calls, and it survives a restart. **A 1787-token
preamble loads in 300 ms where prefilling it costs 6.1 s.**

**🗄️ Slots, RAM, disk — one hierarchy.** A conversation that leaves its slot moves one tier
down instead of being lost: into upstream's RAM prompt cache, and from there — when the RAM
tier makes room, or the process ends — onto disk. Both lower tiers hold the same thing in the
same serialization (full state, every checkpoint, the slot's session), so moving an entry
down is a copy, written on a background thread. A conversation parked in RAM resumes in a
fraction of a second; one written back resumes from disk after a restart.

**🎯 Checkpoints where the next prompt diverges — computed, not guessed.** Where a
follow-up turn parts from the current one depends entirely on how the client renders the
history, and nothing in a request says which way it does it. So the server works it out
structurally: what the template does at the seam is measured **once per template**, and
which reasoning block a harness drops next is read off the prompt itself — the oldest one
the template rendered. No model runs and nothing is rendered per request; the whole
computation is a string search and a token window, measured **≤ 50 ms** on a 15 875-token
request including the extra batch edge the checkpoint costs. **0 tokens recomputed on every follow-up turn** on nine of the eleven
harness shapes in the test bed — the two exceptions rewrite their own history and are
unpredictable from a template by construction; that is what the next section is for.

**📣 An in-band channel for harnesses that know better.** A recursive harness that wraps
its whole history in one message, or rewrites it between turns, produces a next prompt no
template render can predict. Such a harness can say where it will resume, in-band, with no
API change:

```
<<llama-snap enable secret=S>>            in the system prompt: unlocks the channel
<<llama-snap ckpt secret=S>>              pin a checkpoint here
<<llama-snap snap secret=S at=user-1>>    persist this position to disk
```

Markers are stripped before the template ever sees them, so **the model never receives one
and a harness with the channel renders byte-identically to one without**. Measured on the
harness this exists for — the whole history wrapped into one message: **168 tokens
recomputed over three follow-up turns without it, 0 with a single `ckpt` marker.**

**🔖 Anthropic `cache_control`, honoured.** On `/v1/messages` a `cache_control` breakpoint is
a hint the client already sends — no activation, no secret, nothing stripped. Without a `ttl`
or with `5m` it pins a checkpoint in the slot; with `1h` it writes a snapshot file, or a
checkpoint when the position is below `--snapshot-min-tokens` or there is no `--snapshot-path`.
A breakpoint on the system prompt or the tools lands where two conversations behind the same
preamble part. `usage` reports `cache_read_input_tokens` and `cache_creation_input_tokens`,
in `message_start` too when streaming. On a CPU-only box with Qwen4 35B-A3B, a 1h breakpoint
behind a 900-token system prompt lets a new conversation, in either slot, **load that state in
32–42 ms** where prefilling it at the box's 50 tokens/s takes about 18 s. The mapping is in
the [RUNBOOK](RUNBOOK.md#anthropic-cache_control).

**⚡ Decode priority under load.** A long prefill does not starve everything else. While
any slot is generating — or a smaller prefill is waiting — prefills above a threshold
contribute nothing to the batch. They are paused, not slowed, and the batch size is left
alone.

**💰 Cost-aware slot management.** Slots are picked by what it costs to rebuild them, not
by who waited longest. Two classes: a one-shot and a chat, the latter from its second turn
on. A fresh one-shot gets a protection window in which it outranks every other one-shot but
never a chat — and the collector honours that window too, because right after a first turn
there is no way to tell a one-shot from a conversation that has not had its second turn yet.
Collecting there would send the follow-up through a full prefill, which leaves it looking
like a one-shot again. Dead slots are collected, so their KV depth stops slowing everyone
else down.

**🔗 Prefix sharing between slots.** Two live sessions with a common prefix keep one
physical copy of it. Under a unified KV cache this copies no data at all — it only updates
the cell bitmap.

**📈 Per-request telemetry.** One JSON line per request with the phase timeline, which
reuse path was hit, what the probe predicted and whether it held — so you can check whether
any of this fires on *your* traffic instead of trusting these numbers.

## 🏗️ Built on what was already there

Almost none of the machinery here is new. The llama.cpp community built all of it:

- **context checkpoints** (`--ctx-checkpoints`) — snapshots of a sequence at a position,
  already handling recurrent and hybrid memory
- **sequence state serialisation** (`llama_state_seq_get_data` / `_set_data`) — a complete,
  versioned on-disk format for a single sequence, including draft and speculative state
- **`PARTIAL_ONLY`** — a flag that isolates the recurrent part of a hybrid cache, and the
  SWA part of an iSWA cache, which is exactly what you need to save one without disturbing
  the other
- **`seq_cp` on a unified cache** — copies no data at all, only updates the cell bitmap
- **slot reuse with longest-common-prefix matching**, continuous batching, the whole slot
  abstraction

What was missing was a **policy**: where to put a checkpoint, which prefix deserves a file,
which slot to recycle, and who goes first when a long prefill meets a short request. The
defaults answer those conservatively — sprinkle checkpoints at batch boundaries, evict the
least-recently-used slot, fill the batch in slot order — and those answers cost real time
and memory once prompts get long.

So these patches add almost no capability. They mostly decide *when* to use the
capabilities that were already there.

## ♻️ About the prefix index

The idea is borrowed: [SGLang](https://docs.sglang.ai/)'s RadixAttention keeps a radix tree
over the prompts it has seen and finds the longest matching prefix by itself. What is
different here follows from running on **one box** instead of a cluster: a cached prefix is
gigabytes and seconds, not kilobytes, so the question is not *how* to cache but *what
deserves it*.

The unit is the **preamble**: everything a client sends before anyone has said anything —
system prompt and tool definitions, up to the *start* of the first user message. That
boundary is the whole design.

Before it lies what several conversations have in common, byte for byte. After it lies one
conversation: its own question, its own answers, its own follow-ups. Where *that* diverges is
computed per request by the probe or declared by a hint; it is not something an index across
sessions can know.

Two conversations can share a prefix in two ways, and **both earn a file**:

- the **same** preamble, used by a second conversation — the shared depth is its full length;
- **different** preambles that agree for a while and then part — the shared depth is where
  they part. This is the common case, not an exotic one: a system prompt that carries a
  memory or context block at its end diverges in the *middle*, measured at tokens 5981, 6131
  and 6257 across three generations of the same assistant.

One rule covers both: ask every other conversation how deep it reaches, and take the depth
that `--prefix-min-forks` of them reach. At the default of one that is the deepest another
conversation gets, so **the file appears on the second conversation**.

What counts as another conversation is decided by the **slot**, not by content: a prompt
counts when it arrived fresh, with no slot taking it as a continuation of its own tail. A
session extending itself matches a slot and does not count. Identifying conversations by
their first user message instead would miss a **forked** chat whose branches both live on —
they share that message, and the second branch would never earn the file it needs.

Two more rules keep the SSD writes rare: `--snapshot-min-tokens` refuses prefixes too short
to be worth a file, and `--snapshot-min-gap` forbids a second file right behind an existing
one, so `"Who…?"` and `"What…?"` do not each get their own multi-GB copy. Plus an LRU disk
budget you set.

**Several servers can share one snapshot directory.** The file name carries a hash seeded
with the model's identity — size, parameter count, vocabulary size, description — so two
models cannot collide, and one LRU budget covers them both.

## 🗄️ Three tiers: slots, RAM, disk

A conversation that leaves its slot moves **one tier down** instead of being lost:

| Tier | What | Size | Survives a restart | Way back |
|---|---|---|---|---|
| L1 | the slots — live KV cache | `-c` | no | continuation picking |
| L2 | upstream's RAM prompt cache, `--cache-ram N` | N MiB | no | restored into a slot |
| L3 | the snapshot directory, `--snapshot-path` | `--snapshot-max-disk-mb` | **yes** | lookup by prefix |

**Both lower tiers hold the same thing in the same serialization**: the full state of the
sequence, every checkpoint the slot held, the draft's speculative state, and the slot's
*session* — conversation class, what the probe learned about this harness, positions a hint
pinned, the length of the last prompt (which is how the next turn is recognised). A RAM-cache
entry and a snapshot file are field for field the same `server_prompt_cache_state`, so moving
one down is a copy, not a re-computation. The checkpoints are not even copied: upstream's are
immutable and reference-counted, so the RAM tier and the disk writer hold the very objects the
slot held.

- **L1 → L2.** Every path that takes a slot's content — eviction, garbage collection,
  `--cache-idle-slots`, a child task overwriting the slot — hands it to the RAM tier. Only if
  there is none, or it refuses the entry (larger than its whole limit), does it go to disk
  directly.
- **L2 → L3, write-back.** When the RAM tier makes room, its oldest entry is written to disk
  as it is. A one-shot (no assistant turn in its prompt) is not
  worth a file, the same rule the slot dump applies.
- **Shutdown and sleep.** The slots go to disk directly, and so does everything the RAM tier
  holds — it dies with the process, and with `--cache-idle-slots` it holds nearly every
  conversation.

**The way back.** A slot taking a new conversation loads the deepest file that is a prefix of
the prompt when it reaches further than what the slot already holds. A slot continuing its own
conversation loads one only when it reaches at least `--snapshot-min-gap` tokens further — when
the slot has no checkpoint near where the prompt changed — and keeps its own session.

Writing is pure I/O, so it runs on a **background thread**: the server loop copies the
state out and goes on. At most one state is in the writer's hands at a time — the next copy
waits until the previous file is written — so the host never holds more than one extra
state. A file is in the index from the moment it is handed over; a lookup that wants it
before it is complete waits for it.

**Upstream's default is `--cache-ram 8192`**, so every installation that does not set it to 0
runs both lower tiers. With `--cache-ram 0` the disk sits directly behind the slots. Upstream's
own disk cache, `--cache-disk`, does not know these files: with both set, the server warns and
drops `--cache-disk`.

### File format 5

```
"LSNP" u32 5  u64 seed  u64 model_size  u64 n_params  u32 n_ubatch  u32 n_ctx_seq
u32 n_tokens                          tokens the full state covers - the file is named by it
u32 n_entry { u32 n  u64 hash }       where the file can be ENTERED: every checkpoint, and the end
llama_token key[n_tokens]
blob tgt  blob dft  blob spec         the full state
u32 n_ckpt { i64 n  i32 pos_min  i32 pos_max  blob tgt  blob dft  blob spec }
blob session
```

Every entry point is a name in the index — the hash of that prefix plus its length — so the
lookup is unchanged: it finds the deepest name that is a prefix of the prompt, whichever
file it leads into. **Entering a file below its end is the roll-back the live slot does
anyway**: load the checkpoint's partial state, truncate behind it. Rolling back at load time
rather than before writing costs nothing extra (the full state is read either way, give or take
the tokens of one answer), keeps the slot intact, and needs no GPU to write. Files in format 4
are read as well.

Which position the next turn comes back to — the end for a pure append, the newest
checkpoint when the template strips the reasoning, an older one when it keeps only the last,
a position a hint pinned — is not guessed when the file is written. The prompt decides,
at lookup.

## 🎯 How the probe decides

Nothing is rendered per request. Where the next prompt parts from this one has two sources,
and both are answered structurally:

**The seam** — how this turn's answer will be rendered against the generation prompt it was
produced from: with its reasoning, without, or followed by a tool result. That distance from
the prompt end is a property of the template alone (generation prompt, assistant header,
reasoning wrapper), so it is measured **once per template** on a two-message dummy
conversation and cached: at most one probe per template and `enable_thinking` value per
server start. The same measurement tells whether the template **rewrites history** — the
Mistral family attaches the system prompt to the *last* user message, so every turn
re-renders the previous user turn.

**The drop** — a reasoning block that is in this prompt and will not be in the next one.
Which one is structural: the **oldest block the template actually rendered**. A harness that
keeps only the most recent reasoning has exactly one; one that keeps the last k drops the
oldest of them next; a tool loop under a template that strips reasoning once a user turn
follows loses the first block of the loop. The block is looked up in the render and the
position one token before its opening tag is the candidate — as a **range** up to the first
reasoning token, because any checkpoint in there serves the roll-back.

**The rewrite**, on templates that have it — the range from the end of the message before
the last user turn to the start of its text (from position 1 on the first turn). A template
rewrite is not a harness policy: it is placed every turn and never commits the session to a
future, and behind an established drop it is skipped, because the drop comes first.

| candidate | kind | where |
|---|---|---|
| `user_think` / `user_nothink` | 0 / 1 | seam offset from the template traits |
| `user_drop` | 2 | one token before the oldest rendered reasoning block … its first token |
| `tool` | 3 | seam offset, with or without reasoning as the harness echoes it; only when tools are in play |
| `rewrite` | 4 | end of the previous message … start of the last user text |

Candidates within four tokens of each other are one checkpoint — the end anchor's own slack
already accepts that. On the production template a turn offers exactly one seam candidate at
L−1, on a Qwen3-style one L−3, and the tool loop's far-back position once.

**A prediction is verified against the truth.** The common prefix of the next prompt is
computed anyway, so checking costs nothing. A divergence inside a candidate's range is a hit
and establishes the harness's future (kinds 0–3); a divergence an existing checkpoint reaches
**within one ubatch** is a hit too. A divergence only reachable from far below — a checkpoint
at position 42 reaches everything — is a miss, since it costs a real re-prefill and the
learning has to see it. On a miss the server learns the distance from the prompt end and
anchors there; the anchor has to keep proving itself — two follow-ups that do not land on
it and it is dropped again. After two misses the probe stops placing for that slot: a
harness that rewrites its own history cannot be predicted, and a wrong checkpoint displaces
a right one. **A candidate behind the prefill is kept, not dropped:** if an earlier turn left
a checkpoint inside its range, that checkpoint is pinned against the cap, ranked first by the
budget and found by the eviction dump — measured on a nine-iteration tool loop with
`--ctx-checkpoints 3`: full prefill without, 0 tokens recomputed with.

**Appending is an outcome too.** A tool loop that carries its reasoning forward appends every
turn; after two consecutive pure appends that used no candidate the probe stops *placing* for
that slot — it never stops *keeping* the far-back position, because that loop is exactly the
session that needs it. "Pure append" is measured against the previous **prompt**, not the
slot's token buffer, which also holds the generated answer.

Reasoning inline in `content` counts as reasoning; the tags come from the chat format the
server already parsed, and a harness that never echoes reasoning has a *complete* candidate
set — its drop future is moot, not missing.

Positions come from **tokens, never from arithmetic on characters**: both sides are
tokenised in a window around the character position and the common token prefix is taken —
exact by construction, and the only formulation that catches the re-tokenisation seam. The
window means the cost does not grow with the conversation, and a distance from the end is
what lets **prompts with media** work: the server adds its own token count, which knows
about image chunks. A **hint** is treated as an upper bound and backs off one token, for the
same reason the drop candidate stands one token before its tag: the token spanning a seam
depends on what follows it.

**Where a marker stands decides what it is worth.** A marker in a message after the last
assistant turn is the harness's current statement about where it resumes: it gets its
checkpoint or file, rolling back within `--snap-hint-max-reprefill` if the prefill has passed
the position, and it wins over the mid-prompt rule that otherwise places checkpoints only at
user-message starts and near the prompt end. A marker **carried along in history** is exactly
that — history. It keeps a checkpoint that still exists alive, softly, so a fork back to that
turn stays cheap, and it is the first thing the cap takes after ordinary anchors; it never
buys a position back. Treating it as live would be expensive: measured with four turns of
history-carried markers under a cap of 3, every old position is re-pinned, the cap evicts them
as PINNED, and the next turn rolls back 82 tokens to re-create a checkpoint nobody is going to
resume at. `ckpt at=agent` with nothing generated yet is a statement about the end
of this answer: the live state already sits there, so nothing is written — but the eviction
dump keeps that state, whatever the probe computed. (`snap at=agent` writes the file when
generation ends.)

**A hint behind the prefill is fetched back, from RAM or from disk.** When the position a hint
names lies before where the prefill would start — the slot matched further than the hint, or a
disk snapshot carried it past — the server goes back for it: to the newest context checkpoint at
or below the position, or to the deepest **snapshot file** at or below it, whichever reaches
further. Then it prefills forward, and the hint falls into the ordinary "the prefill will pass
it" case. On a model whose memory supports partial removal there is no state to fetch at all —
`seq_rm` truncates to the position exactly, which beats both.

The disk half matters more than it sounds: a restore drops the checkpoints above the restored
position, and a fresh slot has none below it either, so without it **every slot that came from
a snapshot** would have no way back, and its hint would be dropped. Measured on an iSWA model:
a hint 134 tokens behind a snapshot-restored prefill, no checkpoint anywhere —
`rolled back 374 -> 240 for a hint at 240, off the SSD`, landing exactly on the position. The
deeper source wins with no margin modelled, the same rule the slot picker already uses: at the
measured rates (218 MB in 76 ms, 331 MB in 67 ms) a read pays for itself from about thirty
tokens of extra depth. Ties go to the checkpoint, which needs no read.
`--snap-hint-max-reprefill` bounds the forward work either way.

**System messages mid-conversation.** Modern harnesses steer with system or developer
messages that arrive between turns, not only at the top. Whether that works at all is the
*template's* decision: the Flash-Next template refuses one with a Jinja exception (HTTP 500),
the original Qwen3 template and plain ChatML render it inline. Where it renders, the probe is
unaffected — the message follows the seam, and the seam is what the probe measures — and the
hint channel accepts a marker in such a message as a live position. Only the leading system
block is off limits for hints, because a position in it is not a conversation position.
System content carried *inside* user messages (`<system-reminder>` blocks) is user text to
everything here, and a change to one in an earlier message is a history rewrite the probe
cannot predict: it is measured as a miss, and after two the probe stops placing for that slot.

## 📊 What you get

Measured on one machine, both models running at 262 144 context with a unified KV cache.
Full setups in [docs/MEASUREMENTS.md](docs/MEASUREMENTS.md).

| | |
|---|---|
| Prefilling a 1787-token preamble | 6.1 s |
| Loading the same state from disk | **0.3 s** |
| Same, after a service restart | **0.1 s** |
| Follow-up turn of a conversation | **0 tokens recomputed** |
| Follow-up turn, harness the template cannot predict | 168 tokens → **0** with one hint |
| Probe cost | renders **once per template**; per request a string search and a token window, ≤ 50 ms at 15 875 tokens |
| Test bed, 12 harness shapes × 4 templates, two slots | **48 combinations, 0 findings** (global-attention model) |

Snapshot size is linear and worth knowing before you set a budget:

| | fixed | per token | at 16k | what the fixed part is |
|---|---|---|---|---|
| hybrid recurrent, f16-K / q8_0-V | 157 MB | 54.3 KB | 1.0 GB | 48 Gated-DeltaNet states in f32 |
| iSWA, f16 KV | 839 MB | 81.9 KB | 1.5 GB | the sliding-window caches |

The fixed part is the reason this class of model needs snapshots at all: a recurrent state
cannot be sliced by prefix, and an SWA window rotates. There is no seeking back into either
— a checkpoint or a file is the only way to return. The same asymmetry shows up in
checkpoints, which are `PARTIAL_ONLY` and therefore carry only that fixed part. How much that
is depends on the architecture, and whether it depends on the position depends on it too:
**155 MiB on the 27B and 800 MiB on the iSWA model, flat**, but on Flash-Next the recurrent
state scales with the conversation — **112.6 MiB + 2.023 KiB per token**, measured linear over
seven points from 42 to 66 629 tokens, so 174 MiB at 30k and **630 MiB at full context**.

**How many you need**, which is what `--ctx-checkpoints` should be set from — it is per slot:

| | |
|---|---|
| once a session has settled | **2**, measured: one automatic, one computed or hinted |
| while it is still deciding | up to **5** — the probe offers four futures until one is seen to hit |

So do not set it to 2. The cap evicts the oldest **unpinned** checkpoint first and says so
when every one of them is a declared or computed position, which is the signal that it is
too small for the harness in front of it. A computed position behind the prefill counts as
pinned too, so a long tool loop does not evict the one checkpoint its user turn will need.

`--ctx-checkpoint-budget-mb` puts a second ceiling across **all** slots, in MiB, measured
from the serialised sizes rather than inferred from system memory. It is off by default.
Room is made **before** a checkpoint is written, never after, so the new one is never the
one thrown away, and candidates go in rank order:

| rank | what it is | goes |
|---|---|---|
| 3 | an ordinary position on a slot that answered once and is past its grace window | first |
| 2 | a live conversation not yet readable: a chat, or a one-shot still inside the grace window | second |
| 1 | a position the probe computed or a hint declared — where the next turn resumes | last |

Within a rank the longest-idle slot goes first, and within a slot the oldest checkpoint.
Taking a rank-1 position is the loss of the session's continuation, so it is treated as
what it is — a slot eviction: the snapshots go to disk first and the conversation returns
from the SSD instead of RAM. A slot that is mid-decode cannot be dumped, so its declared
positions are off limits entirely; if nothing else can be freed, no checkpoint is written.

**Size the budget for the traffic, or leave it off.** It has to cover roughly the number of
concurrent conversations times the checkpoint size. Measured on the iSWA model with three
simultaneous chats at 320 MiB each: 4000 MiB holds all of them and every follow-up resumes
on its prefix (50 %, 67 %, 75 % of the prompt reused over three turns); 700 MiB evicts the
very checkpoints those follow-ups need and every turn re-prefills from zero. The budget is
a safety net against the worst case, not a way to run tight.

## 🔌 What needs `--kv-unified`

| Part | Unified KV | Separate streams |
|---|---|---|
| Decode priority | yes | yes |
| Checkpoint placement, probe, hints | yes | yes |
| Prefix index and disk snapshots | yes | yes |
| Slot classes, continuation picking, eviction dump | yes | yes |
| Garbage collection of dead slots | yes | **off** — pointless, each stream is private |
| Prefix sharing | yes | **off** — enforced, with a warning |
| Pool filled from the bottom | the point of it | harmless but pointless |

With separate streams the `n_kv` scan depth is per stream, so a slot's own occupancy only
ever costs itself — reclaiming it frees nothing for anyone else. The patches detect this
and switch those two parts off by themselves. The price of separate streams is that
`n_ctx_slot` is divided statically.

## 🚀 Quick start

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout 18e1bd7              # the base the series is verified against; newer usually works
../llama-server-slot-patches/scripts/apply.sh upstream-18e1bd7 .
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build --target llama-server -j
```

Nothing changes until you set a flag. A starting configuration and the switch for every
individual part are in the [RUNBOOK](RUNBOOK.md).

Verified against `ggml-org/llama.cpp` master at `18e1bd7` (2026-12-20): the cascade applies
to a clean tree with zero failed hunks, every step compiles on its own, and the end state is
bit-identical to the reference tree. **The series follows current master only** — when
master moves too far for it to apply, it is rebased; older bases are not maintained in
parallel.

## 📦 What the three patches do

| Patch | Lines | Applies on its own |
|---|---|---|
| `01-kv-pool-placement` | 67 | yes |
| `02-scheduler-decode-priority` | 146 | yes |
| `03-slot-management` | 8981 | needs 02 |

**01 — fill the pool from the bottom.** `find_slot` resets the head to 0 as soon as the
pool has holes, and the restore path fills from the front instead of insisting on a
contiguous block high up. The reason is the global `n_kv`: appending on top raises the scan
depth for everyone, and `used_max_p1()` only drops when the topmost cells are freed.
Measured performance-neutral.

**02 — absolute priority for decode.** Two rules. The slot loop runs in order of
*remaining* prompt tokens, ascending. And while any slot is generating or a smaller prefill
is waiting, prefills with more than `--prefill-defer-above` tokens left contribute nothing
to the batch. A slot that upstream's KV preemption paused goes first: it was generating.

**03 — slot management.** Checkpoint placement and the probe, the prefix index and disk
snapshots, the RAM tier as the level between slots and disk (with write-back), the in-band hint
channel and Anthropic `cache_control` as hints, cost-aware slot eviction with a class ordering
and garbage collection, prefix sharing between slots, and full per-request telemetry. These are
intertwined in the code — the probe decides where checkpoints go, the eviction dump writes the
position the probe computed, the hint channel overrides both, and telemetry reads all of it —
and therefore ship as one patch. **Each part still has its own runtime switch**, no rebuild
needed. Also carries the test bed under `tools/server/tests-snap/`, including the end-to-end
vision and tier tests.

## 🧪 Tested with

| Model | Architecture | Snapshots |
|---|---|---|
| Qwen 3.8 Flash-Next 125B-A6B | `qwen4exp` — hybrid: 36 of 48 layers recurrent, sparse selected attention, 51B n-gram table off-GPU, MTP draft head, vision | **bit-exact** |
| Qwen 3.8 27B | hybrid: 48 Gated DeltaNet (recurrent) + 16 attention layers | **bit-exact** |
| Gemma 4 31B / 12B | iSWA (sliding-window attention, no recurrent state) | works, output equivalent but not token-identical |
| Qwen4 35B-A3B | `qwen4exp` — hybrid: 30 Gated DeltaNet + 10 attention layers, MoE, vision; CPU only (AVX2) | works |
| Qwen 2.5 0.5B | plain global attention | works |

Flash-Next is the one this runs on in production, at a 261 888-token context with six slots
and a unified KV cache. It is also the most demanding of the five: 36 recurrent layers mean a
change at the tail of the prompt costs the whole prompt without a checkpoint, and a checkpoint
there costs **112.6 MiB + 2.023 KiB per token** — 630 MiB at full context, per slot. That is
the case the budget, the rank ordering and the probe's restraint were all measured against.
Vision works throughout: probe and hints position around image chunks rather than through them.

**All model classes go through the same gate**, which matters more than it sounds.

A checkpoint is two things: a position, and the state needed to return to it. Only the state
depends on the model — a plain global-attention memory supports partial removal, so `seq_rm`
reaches any position exactly and no state has to be kept. The position is needed *everywhere*,
because it is what decides whether a slot may be taken as a continuation at all.

Leave it out on such a model and the damage is not a missing optimisation: with no checkpoint
positions, a slot matches on the raw common prefix, which is non-zero for **any** prompt
sharing three tokens. The smallest common prefix then captures a chat slot — and because a
takeover counts as a continuation rather than an eviction, the session is overwritten without
its snapshot ever being written. So the positions are created on every model and carry state
only where state is needed; the roll-back truncates instead of loading.

**This still helps most on hybrid and recurrent models**, where there is no KV cache to seek
back into and a change at the tail of the prompt otherwise costs the *whole* prompt. On
attention-only models the gain is smaller but real, and the scheduler, slot eviction and
prefix sharing are independent of the architecture either way.

**Prompts with media**: probe and hints both work. Neither has to reproduce a token stream that
interleaves image chunks — both measure a distance from the end and the server supplies the
count. The one condition is that no media sits *between* a hinted position and the end of the
prompt, because those tokens would be counted as their marker text rather than their real
length; a hint that fails it is refused with a reason rather than misplaced. Images before the
position, which is where they are, change nothing.

The test bed walks the space the design actually depends on: eleven harness shapes — history
preserved, stripped, only the most recent kept, wrapped in one message, tool loops with and
without reasoning, a harness whose prompt end gets re-tokenized as it grows, one that
summarises its own history, one that switches policy mid-conversation, one declaring its
resume point through the hint channel, and a **real** tool loop of nine tool-result requests
followed by a user turn — across chat templates that treat reasoning in history differently,
including a Qwen3-style one that strips it once a user turn follows.
`tools/server/tests-snap/` — the LLM is simulated there, so a run is deterministic and
tests the template and the tokenizer rather than the model. The server runs with two slots,
because with one a continuation the picker rejects lands in the same slot anyway and looks
like a hit.

All combinations are clean, and none of them recomputes a token except where the divergence
lies below every checkpoint (the rewriting harness, 14 tokens in). The hardest of them is the
real tool loop under the last-query template: nine appending iterations, a far-back position
computed on each and placeable on none, longer than the checkpoint cap — a request that
continues after a tool result, not only a history that contains one.

That is on a global-attention model. On a hybrid model the bed also checks that a hinted
checkpoint sits exactly at the divergence, and it reports findings of one or two tokens each:
the hint backs off one token on purpose, and Qwen4's template renders a turn whose reasoning
was dropped as an empty `<think></think>`, so the opening tag stays shared one token past the
probe's range. Details in [docs/MEASUREMENTS.md](docs/MEASUREMENTS.md#test-bed).

## ⚠️ Before you turn any of this on

**Snapshot files contain the raw KV state of user prompts.** That is conversation content
in reconstructible form on disk, unencrypted. `--telemetry-prompt-dir` writes prompts as
plain text. Both are off by default.

**On SWA models everything works, but not bit-identically.** All of it runs on iSWA models
such as Gemma 4 — probe, checkpoints, eviction with rollback, restore, GC, classes,
sharing. Restored output is equivalent in substance but not token-identical, because the
SWA cache rotates during prefill and is restored linearly. In practice that is fine for
chat and agent work. If you need byte-identical replay of a session, either keep snapshots
off for that model or use a non-SWA one.

**Checkpoints are the memory cost to watch**, and it differs by an order of magnitude
between architectures: about 70 MB each on Qwen4 35B-A3B, 155 MiB on the 27B, 800 MiB on an
iSWA model, and on Flash-Next 112.6 MiB plus 2.023 KiB per token — 630 MiB at full context.
Times `--ctx-checkpoints`, times the number of slots. That is host RAM, on top of the KV cache.
`--ctx-checkpoint-budget-mb` bounds the total; `ckpt_mb` in the telemetry reports it.

**A known risk in 02.** A long prefill yields to *every* decode. Under continuous traffic
it can wait a long time; a safety valve is not implemented. Watch `ms_prepare` in the
telemetry.

**The numbers come from two machines.** The tables above from an APU with unified memory and
the two Qwen 3.8 models, the Qwen4 numbers from a CPU-only desktop (i5-12500T). The mechanisms
are general, the magnitudes are not transferable.

## 📄 License and thanks

MIT, like llama.cpp. These patches are derived work on MIT-licensed code.

Thanks to everyone who built `llama-server` and the KV cache machinery underneath it. The
interesting parts of this repository are decisions about code somebody else wrote well.
