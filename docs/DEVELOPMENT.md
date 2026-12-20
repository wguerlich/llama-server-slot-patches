# Development

## Layout

```
patches/upstream-18e1bd7/     the series, one file per patch
scripts/apply.sh               apply, with a dry run against a copy first
scripts/verify.sh              report which parts are present in a tree
scripts/hunks.py               split a diff, drop hunks, write it back
docs/MEASUREMENTS.md           what was measured, on what
RUNBOOK.md                     every runtime flag
```

The patches touch ten files:

```
common/arg.cpp                 the flag surface
common/chat.h                  message spans, first_user_message_end()
common/common.h                the parameters
src/llama-kv-cache.cpp         pool placement (patch 01)
tools/server/server-common.h   shared declarations
tools/server/server-common.cpp
tools/server/server-context.cpp   the bulk of it
tools/server/server-task.h     the RAM tier's entry (session, spec state, evicted list)
tools/server/server-task.cpp   the RAM tier's write-back hook
tools/server/server-queue.cpp
```

plus two additions: `tools/server/server-analyzer.h` (the hint channel) and
`tools/server/tests-snap/` (the test bed).

## Applying and checking

```bash
scripts/apply.sh upstream-18e1bd7 /path/to/llama.cpp        # all three
scripts/apply.sh upstream-18e1bd7 /path/to/llama.cpp 02     # only 01 and 02
scripts/verify.sh /path/to/llama.cpp
```

`apply.sh` replays the whole series against a copy of the tree first and only touches the
real tree if every requested patch applies there. **A half-patched tree cannot happen.**

`verify.sh` greps for a marker of each part and prints a count:

```
  pool filled from bottom            present (3)
  decode priority                    present (7)
  slot eviction and GC               present (33)
  prefix sharing                     present (9)
  prefix index                       present (13)
  disk snapshots                     present (21)
  divergence probe                   present (19)
  hint channel                       present (4)
  request telemetry                  present (8)
  RAM tier -> disk tier              present (7)
  RAM tier carries session           present (4)
  test bed                           present
```

## Building

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release   # plus your backend flags
cmake --build build --target llama-server -j
```

On gfx1151 (Strix Halo) two flags are not optional:

```bash
cmake -B build -DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1151 \
      -DGGML_HIP_ROCWMMA_FATTN=OFF \
      -DGGML_CUDA_FA_ALL_QUANTS=ON \
      -DCMAKE_BUILD_TYPE=Release
```

`ROCWMMA_FATTN=OFF` because the rocWMMA flash-attention path does not work there.
`FA_ALL_QUANTS=ON` because anything but a matched K/V type — `q8_0`/`q4_0`, f16-K/`q8_0`-V
— needs the full kernel set compiled in.

## Rebasing onto a newer llama.cpp

**There is one variant, and it targets current `master`.** The patch base is named in the
directory: `patches/upstream-<commit>/`. When master moves far enough that the series no
longer applies, it is rebased and the directory renamed; older bases are not kept alive in
parallel. Onto a nearby commit the series usually applies unchanged; further out, expect
fuzz in `arg.cpp` and `server-context.cpp`.

The working method is to carry the tree, not the diff:

```bash
git clone https://github.com/ggml-org/llama.cpp work && cd work
git checkout 18e1bd7
../scripts/apply.sh upstream-18e1bd7 .
git add -A && git commit -m "patched base"
git rebase <newer-commit>                    # resolve there, where you have context
```

A three-way merge per file does the same without a git history of the patched tree:
`git merge-file <file at new base> <file at old base> <file patched at old base>`. It
resolves most of it, and every conflict it leaves is one that needs a decision. **Then check
that nothing landed in the wrong place**: for every hunk of old-base→new-base, and every hunk
of old-base→patched, its added lines must still be in the result. diff3 can place an
upstream fix inside a patch's insertion when the two touch neighbouring lines; the 2026-10
rebase onto `a55c16e` lost upstream's "leave a busy pinned slot untouched" that way, and only
that check found it.

The 2026-11 rebase onto `32bdc3a` met upstream's reference-counted checkpoints (#30137):
`server_prompt::checkpoints` now holds `std::shared_ptr<const common_prompt_checkpoint>`, and
the RAM tier shares a slot's checkpoints instead of copying them. The series never changes a
checkpoint after it is written, so the port itself was mechanical — dereference, and build each
one through `make_shared`. What changed is ownership: a checkpoint handed to the RAM tier or to
the disk writer lives as long as any of them still holds it, and it is no longer a second copy.
The writer's bound of one state in flight still holds; it now holds references.

The 2026-12 rebase onto `18e1bd7` (1171 commits) met upstream's own answers to several things
the series does, and in each case the series now builds on upstream's piece instead of beside it:

- **Slot scheduler** (#32154): `server_prompt` and `server_prompt_cache` moved to
  `server-slot-sched.{h,cpp}`, `get_available_slot()` became `slot_sched.select()`. With
  `--slot-evict-policy lru` the series uses `select()` as is. The cost picker is
  `pick_slot_cost()`; it returns a `server_slot_plan` and does no cache work of its own, that
  stays in `update_prompt_cache()`. The RAM tier's `evict_oldest()` is upstream's `pop_oldest()`
  now; with `--snapshot-path` it keeps the evicted entry for the write-back instead of saving it.
- **Disk cache** (#32303): `--cache-disk` and `--snapshot-path` both put states on disk and do
  not know each other's files. With both set the server warns and drops `--cache-disk`. The
  snapshot seed now comes from upstream's `llama_state_seq_compat_id()` (target and draft) instead
  of the binary's address, mtime and build info.
- **Min-step thinning** (#34101): upstream thins old checkpoints by `--checkpoint-min-step`. A
  position a hint pinned, or a planned stop wants, is exempt; otherwise the thinning removes
  exactly the checkpoints the probe placed.
- **Stateless checkpoints**: an entry with an empty state (a model with partial removal) is not
  a restore source in `select_checkpoints()`, is not written to a slot save, and a restore of one
  truncates instead of loading.
- **KV preemption** (#33562): the cost picker returns no slot while any slot is
  `SLOT_STATE_PREEMPTED`, and patch 02's prompt order puts a preempted slot first - it was
  generating.
- **Shared prompt across slots** (#32358): a `--kv-share-min` merge marks both slots
  `shares_cells`, so upstream's donor logic sees the shared cells.
- **Per-request media marker** (#33555): the probe and the hint resolver get the request's marker,
  not the process-wide one.

New in the same round: Anthropic `cache_control` breakpoints on `/v1/messages` become hints (see
the RUNBOOK, hint channel), and the response carries `cache_creation_input_tokens`.

Then regenerate the series against the new base. The simplest way is to carry the stages as a
stack of commits on the old base — stage 1 = 01, stage 2 = 01+02, then the full tree — and
rebase the stack:

```bash
git diff <newer-commit> stage1 > 01-kv-pool-placement.patch
git diff stage1 stage2         > 02-scheduler-decode-priority.patch
git diff stage2 full           > 03-slot-management.patch
# strip the git headers (diff --git, index, mode lines, @@ context) to keep the plain format
```

`hunks.py` (below) does the same as a per-hunk selection of one combined diff.

Verify the regenerated series reproduces the tree bit for bit:

```bash
scripts/apply.sh upstream-<newer> /tmp/fresh-checkout
diff -r /tmp/fresh-checkout work        # must be empty
```

**Then compile the fresh checkout, and treat that as the check that matters.** Bit-identical
reproduction cannot catch the one mistake that actually breaks the series for everyone else:
a hunk that quietly depends on something the declared base does not have. If the tree you
developed in carries a fork's extra symbol, or an upstream commit newer than the base, the
diff carries it too — `apply.sh` succeeds, `verify.sh` reports every part present, and the
compiler is the first thing to object.

The failure looks like this, and it is silent up to the last step:

```
apply.sh   -> 3 patches ok
verify.sh  -> 10 parts present
cmake      -> error: use of undeclared identifier 'LLAMA_LAZY_MODE_DIRECT'
```

So: a pristine checkout of the **declared** base, the series, a build, and only then is the
variant real. Developing against a fork is fine — regenerating the series against it and
leaving the old base in the directory name is not.

## Splitting the series

Patches 02 and 03 both touch `server-context.cpp`, so they are hunk selections out of one
diff rather than separate file diffs. `hunks.py` does that mechanically:

```bash
python3 scripts/hunks.py list combined.patch
#   tools/server/server-context.cpp  hunk 7  @@ -1240,6 +1240,9 @@  bool prefill_defer...

python3 scripts/hunks.py cut combined.patch "tools/server/server-context.cpp:3,7-9" out.patch
```

`cut` writes everything **except** the listed hunks, so the two patches are complementary
selections of the same diff. After splitting, check that each stage still compiles on its
own — patch 01 alone, then 01+02, then all three. The published series is verified that
way.

## The test bed

```bash
cd tools/server/tests-snap
MODEL=/path/to/model.gguf ./run.sh                          # the model's own template
MODEL=/path/to/model.gguf ./run.sh templates/last.jinja tl  # a bundled one
```

`LLAMA_SERVER`, `PORT`, `CTX`, `CASES` and `PRE` (a file sourced for backend environment)
override the defaults.

**The LLM is simulated** — assistant replies are made up by the driver rather than
generated, so a run is deterministic and the history exactly controlled. What is under test
is the template and the tokenizer, not the model. A run needs a real GGUF only for its
tokenizer and its chat template.

**A fresh server per case is deliberate.** The probe's learned state (`probe_miss`,
`div_offset`, the committed `probe_kind`) is per slot and would otherwise carry from one
case into the next, which is exactly the kind of contamination that makes a suite pass for
the wrong reason.

The bed computes the real divergence **independently of the server**, via `/apply-template`
and `/tokenize`, and holds it against what the probe predicted. Two levels: the text level
checks that markers vanish without a trace and that a harness with the hint channel renders
byte-identically to one without; the token level checks where two consecutive prompts
actually part.

Adding a harness shape means one builder function in `suite.py` and a name in `HARNESSES`;
the criteria apply to it automatically. Adding a template means a `.jinja` file in
`templates/` and a line in whatever drives the matrix.

`index-test.py` covers the prefix index separately — it needs a running server and a
snapshot directory:

```bash
BASE=http://127.0.0.1:8099 python3 index-test.py <telemetry.jsonl> <snapshot-dir>
```

`vision-test.py` and `tier-test.py` own their server, because the decisive step in both is a
restart: state leaves through the dump or the RAM tier's write-back, survives on disk and comes
back. They generate real tokens (the model answers), so they need the real model, not only its
tokenizer.

```bash
MODEL=... MMPROJ=... LLAMA_SERVER=... python3 vision-test.py   # M-RoPE: token count != position
MODEL=... LLAMA_SERVER=... python3 tier-test.py                 # slots -> RAM -> disk and back
```

## Things to know before changing the core

**Never convert a character offset into a token position.** Both sides get tokenised and
the common token prefix is taken. A character offset falling inside a token forces a
rounding decision, and every such decision is wrong somewhere. It also misses the
re-tokenisation seam: two strings can share a character prefix and still tokenise
differently across it — the `seam` harness in the bed exists for exactly that case, and it
costs a whole prompt when it is not handled.

**The probe's futures are absolute, not relative.** `user_think` / `user_nothink` /
`user_drop` / `tool` name what the *next prompt will contain*. An earlier formulation
("same policy" / "other policy") is relative to what was observed, and on the first turn
there is no assistant message to observe, so the same name meant different things at
different points in a conversation.

**A RAM-tier entry and a snapshot file are the same thing.** `server_prompt_cache_state`
carries the full state, the checkpoints, the speculative state and the slot's session; file
format 5 is that struct written out. Anything added to one side has to be added to the
other, or a conversation loses it on the way down. The session blob is versioned and read
tolerantly — extend it at the end and bump `SESSION_VERSION`.

**The snapshot hash is seeded with the model's identity** — size, parameter count,
vocabulary size, `llama_model_desc`. Both `snapshot_hash()` and `snapshot_lookup()` must
use the seeded basis; seeding one and not the other makes every written file invisible to
the lookup, silently.

**Only proven markers are stripped**: the activation in the system prompt, and a marker in a
user message when the request is activated *and* the secret matches. Everything else stays in
the text as it arrived. Stripping every marker would hand an attacker a text transformation
that runs after any upstream inspection (see the RUNBOOK, hint channel). A `cache_control`
breakpoint is not a marker: it is an API field, nothing is stripped, and it needs no secret.

**The echo policy is read from the *last* assistant message**, not the first — a harness
may switch policy mid-conversation, and the `mixed` shape in the bed does.

**`--kv-unified` is the precondition for two parts.** Prefix sharing and the GC of dead
slots do nothing on separate streams, where each stream's scan depth is private. The code
detects this and disables both, sharing with a warning. Do not remove that check.

## Reporting a problem

The one thing that makes a report actionable is a telemetry line:

```
--telemetry-file /tmp/requests.jsonl
```

One JSON line per request with the phase timeline, the reuse path, what the probe predicted
and whether it held. For a specific prompt that behaves unexpectedly, `--telemetry-prompt-dir`
adds the full prompt as text and token ids — **that writes conversation content in clear on
disk**, so use it for one question and then remove the flag.
