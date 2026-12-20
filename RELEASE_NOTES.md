# Release notes

The releases of nice_othello, newest first. Each section lists the
changes since the one before that a player or a user of the builds can
see.
[doc/HISTORY.md](https://github.com/MJoergen/nice_othello/blob/main/doc/HISTORY.md)
has the full story, and
[doc/RELEASE.md](https://github.com/MJoergen/nice_othello/blob/main/doc/RELEASE.md)
how a release is made.

A release is named `Vmajor.minor`, and its files are
`nice_othello-Vmajor.minor.tar.gz` and `SHA256SUMS`
([README.md](README.md#download)). Each section names the nice_cpu tag
the release is built with, and the NiceMonMEGA65 release it was
checked on.

## V1.2 (2026-12-20)

The builds for NiceMonMEGA65 V4.0, with nice_cpu V4.0. The engine
plays as in V1.1.

**What it needs**

- The MEGA65 builds need the monitor of NiceMonMEGA65 V4.0 or later.
  Its programs start at 0x40000, where 0x8000, so they do not run under
  an older monitor, and V1.1's do not run under V4.0. From the SD card,
  as before: `RUN "nice_othello-V1.2.bin"`.
- The builds for niceemu need niceemu of nice_cpu V4.0, the window
  build for the windowed front end.
- The host build is for x86_64 Linux, linked statically.
- Built with nice_cpu V4.0.
- The Nexys4DDR gives a program 56K words, and the MEGA65 builds need
  about 79K, so they do not run there.

**The builds**

- The text front end for the MEGA65 has 16% less code, and the
  windowed one 17%: an instruction with a small constant is one word
  from nice_cpu V3.5 on. A search takes about as many steps as in
  V1.1, with the same moves, scores, and nodes, and the board runs as
  fast: 58 million steps a second in the middle game, and 61 million
  when it solves.

**From a checkout**

- The board targets, `make board-test` and the others, need a checkout
  of NiceMonMEGA65 V4.0 or later, with its submodule nice_cpu.
- `make size` checks the builds against the 120K words that the
  monitor gives a program, where 88K, and that each image ends below
  0x5C800, where `LOAD` stops.

Checked on a MEGA65 R6 under NiceMonMEGA65 V4.0.1, whose core runs
nice_cpu V4.0: `make board-test` passed, and in `make board-match`
the board won both games, with no illegal move.

## V1.1 (2026-12-13)

The builds for NiceMonMEGA65 V3.3, with nice_cpu V3.3. The engine
plays as in V1.0.

**What it needs**

- The MEGA65 builds need the monitor of NiceMonMEGA65 V3.3 or later.
  They are built with nice_cpu V3.3, whose jumps and calls of one word
  halt the core of a monitor before V3.0. From the SD card, as before:
  `RUN "nice_othello-V1.1.bin"`.
- The builds for niceemu need niceemu of nice_cpu V3.3, the window
  build for the windowed front end.
- The host build is for x86_64 Linux, linked statically.
- Built with nice_cpu V3.3.

**The builds**

- The windowed front end blanks the rows below the board. The screen
  has 32 rows from NiceMonMEGA65 V3.2 on, and V1.0 leaves BASIC's text
  in the last 7.
- The text front end for the MEGA65 has 11% less code, and the windowed
  one 9%. A search takes about 1% fewer steps, with the same moves,
  scores, and nodes.
- README.md's slowest move of level 5 in the middle game is 6.0
  seconds, where 5.7: the MEGA65 was measured at 58 million steps a
  second there, and 61 million when it solves. The engine is no slower.

**From a checkout**

- The board targets, `make board-test` and the others, need a checkout
  of NiceMonMEGA65 V3.3 or later, with its submodule nice_cpu.
- `make size` checks the builds against the 88K words that the monitor
  gives a program, where 92K, and that each image ends below the words
  that `LOAD` writes.

Checked on a MEGA65 under NiceMonMEGA65 V3.3.1, before its release,
whose core runs nice_cpu V3.3: `make board-test` passed, and in
`make board-match` the board won both games, with no illegal move.

## V1.0 (2026-11-22)

The first release: an Othello engine whose evaluation learned by
self-play, on the MEGA65's screen and keyboard, over its UART, in
niceemu, and on the host.

**What it needs**

- The MEGA65 builds need the monitor of NiceMonMEGA65. BASIC loads and
  runs them from the folder `NICE` of the SD card:
  `RUN "nice_othello-V1.0.bin"`. V1.0 was checked on a MEGA65 under
  NiceMonMEGA65 V2.4.1.
- The builds for niceemu need niceemu of nice_cpu V2.4, the window
  build for the windowed front end.
- The host build is for x86_64 Linux, linked statically.
- Built with nice_cpu V2.4.

**What it has**

- The engine: bitboards, iterative deepening and PVS with a
  transposition table, and an exact solver of the end of the game.
- An N-tuple evaluation, the 2×5 corner, the edge, and the diagonals,
  whose 75412 weights were learned by TD(λ) self-play in 3 million
  games. It scores 83% against the evaluation written by hand at
  depth 4.
- 5 levels, each a depth and a number of empty squares to solve at, so
  a level plays the same moves on the MEGA65, in niceemu, and on the
  host. Against Edax 4.7 at its level of the same number they score
  34 to 47%. The slowest moves on the MEGA65 take up to 13 seconds,
  at level 5.
- The windowed front end on the MEGA65's screen and keyboard, and the
  text front end over the UART, in niceemu, and on the host, which
  speaks NBoard after its command `nboard`.
