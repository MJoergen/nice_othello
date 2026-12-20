# CLAUDE.md

nice_othello is an Othello engine in C for the NICE CPU (nice_cpu),
built like nice_chess. It runs in niceemu, on the MEGA65 under
NiceMonMEGA65's monitor, and on the host. See README.md for the design.

## Layout

- `src/`: the code; `src/README.md` says what each file does.
  `src/engine/` is the core: no I/O, no clock, no malloc, so the same
  files build for NICE and for the host. `src/platform/` (clock, key
  poll) and `src/ui/` (`text.c`) are around it.
- `tests/`: the inputs of the tests, `*.grep` (the lines of the output
  that are compared) and `*.expected`, and the test programs
  (`randgames.c`, `solvecheck.c`, `ffosuite.c`, `ntcheck.c`), and the
  keys of the screen's tests (`*.keys`). `tools/runtest.sh` runs one
  test.
- `tools/`: `runtest.sh`; `size.py`, which checks the size of the
  MEGA65 build against the budget (from nice_chess); `match.py`, which
  plays two programs (text front end, NBoard, or GTP), or one and
  random moves, or the board (`board:FILE.bin`); `board.py`, a
  program under the monitor on the board, as its console, for
  `board-test` and `board-match`; `release.py`, the scripted parts of
  a release (`test_release.py` tests it, in `make test`);
  `train.c` (C, on the host), which learns the N-tuple weights by
  TD(λ) self-play, in threads; `variant.sh`, which trains and measures
  a choice of patterns and stages; `mkweights.py`, which writes the
  weights of the builds as C, into `build/gen/`; `rate.sh`, which plays
  the levels against Edax.
- `doc/HISTORY.md`: how the engine was built, by stages, and the
  decisions, after the fact. Plans and open items are GitHub issues,
  not files or TODO comments.
- `doc/RELEASE.md`: how to make a release; `RELEASE_NOTES.md`: what
  changed in each release, newest first. Add a section for every new
  tag.
- `LOG.md`: investigations (measurements, options weighed), newest
  first, dated.
- `CONTRIBUTING.md`: building and the tests, for human contributors.
  Keep it, README.md, and `make help` in sync with the Makefile.
- `deps/` (fetched by `make deps`) and `build/` are not in git.
  `deps/nice_cpu-TAG` is nice_cpu at the pinned tag: the translator
  (`translator/nicebuild.py`), the runtime and libc, and the docs of the
  CPU and toolchain (`doc/ISA.md`, `doc/TOOLCHAIN.md`,
  `translator/WASM.md`).

## Commands

    make                # help: the targets
    make deps           # nice_cpu, niceemu, and the FFO positions into deps/
    make all            # build everything
    make test           # host and niceemu tests; run after every change
    make perft-deep     # perft 11 on the host
    make ffo-deep       # FFO 20-38 on the host (a minute)
    make match-random   # depth 4 against random moves
    make train          # learn N-tuple weights into build/train/weights.bin (minutes)
    make match-hand     # those weights against the hand-written evaluation
    make weights        # make those weights the builds' (src/engine/ntuple_weights.bin)
    make edax           # Edax, built, into deps/edax (for make rate)
    make rate           # the levels against Edax's (a few minutes)
    make size           # the MEGA65 builds against the 120K-word budget
    make dist           # the archive of a release in build/dist/ (VERSION=V1.0)
    make release-check ETH=IP   # board-test and board-match, the stamp for release.py tag

The board targets (`board-*`, `release-check`) need `ETH=IP` or
`PORT=DEVICE` and a NiceMonMEGA65 checkout, V4.0 or later, with its
submodule nice_cpu (`NICEMON=DIR`). They are not in CI; run them only
when the user asks.

## Conventions

- The engine must keep working on NICE and on the host. The host build
  has asserts and `-DCHECK_STATE`, which checks the moves and flips of
  every perft node against the plain generator of `check.c`, so it
  catches engine bugs that the NICE builds, without asserts, do not.
- NICE builds are `-O 2 -D NDEBUG --no-bounds-checks`: an access out of
  bounds is not caught there; the host build's asserts are the check.
  `make size` must pass.
- Speed is measured in niceemu steps, which are deterministic. Report
  figures as steps, and as seconds on the board at about 58 million
  steps a second in the middle game, and 61 million for a solve
  (LOG.md, 2026-12-13).
- Change a `*.expected` file only when the output changed on purpose,
  and say how in the commit message. The expected counts of perft are
  the published ones (OEIS A124004), the scores of the FFO positions
  are Edax's, and the outputs in niceemu are the host's: never make an
  expected file from a NICE run alone. A change of the search changes
  the node counts of `search.expected`; check that the moves and scores
  still make sense before taking the new ones.
- The NICE builds and the host builds of the tests share `TT_BITS` and
  the N-tuple patterns and stages (`NT_FLAGS`), so that their searches
  agree node for node. All builds, and the trainer, share `NT_FLAGS`,
  so that trained weights load in each.
- Training runs use many cores for minutes. The machine may be busy
  with other work: keep the threads modest, and say how loaded it was
  when reporting speeds.
- The host build's `CHECK_STATE` checks the N-tuple indexes against
  those from scratch at every node of perft, and of the search when the
  N-tuple evaluation is in use.
- The weights of the builds are `src/engine/ntuple_weights.bin`, in
  git. Replace them (`make weights`) only with weights that beat them,
  and say in the commit how they were trained and by how much they
  won. New weights change the outputs of the search tests.
- Pins (`NICE_CPU_TAG`, the SHA-256 sum) are raised by hand,
  deliberately, not as a side effect.
- The docs are written in short, plain, factual sentences, and say what
  is true now. History goes in doc/HISTORY.md or LOG.md.
- Releases are `Vmajor.minor`, nice_othello's own (doc/RELEASE.md),
  prepared on a branch `dev-Vmajor.minor`. The front ends show
  `VERSION`, from `git describe`; the tests see it as `VERSION`, so a
  release changes no `*.expected` file.
- Commit messages: a short subject (`Stage N: ...`, `doc: ...`,
  `CI: ...`), then the why.
