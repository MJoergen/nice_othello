# History

How nice_othello came to be, after the fact. What is true now is in the
README and `src/README.md`; open items are
[GitHub issues](https://github.com/MJoergen/nice_othello/issues).
Investigations made along the way are in [LOG.md](../LOG.md).

## The plan

The README of commit `9c424bc` gives the design: an N-tuple evaluation
whose weights are learned by TD self-play on the host, an alpha-beta
search, and an exact solver at the end of the game. The work is done in
stages, each of which ends with something that runs and is tested:

0. The project: the layout, the Makefile, and the tests of nice_chess.
1. The board, the move generator, and perft.
2. A baseline engine: a hand-written evaluation, the search, and the
   endgame solver.
3. The N-tuple evaluation, kept up to date as discs are placed and
   flipped.
4. The trainer: TD(λ) self-play on the host.
5. The patterns and stages, chosen by measurement within the budget.
6. NICE and the MEGA65: the weights in the image, the levels.
7. The front ends: text over the UART, and the MEGA65's screen.
8. NBoard, and a rating against Edax.

## Stages 0 and 1: the project, the board, and perft (2026-11-14)

The layout, the Makefile, the platform layer, and `tools/runtest.sh`
are nice_chess's, cut down to what the text front end needs. The
engine is new.

The board is two `uint64_t` bitboards, from the side to move. The
translator keeps a `uint64_t` in two words, and writes a shift by a
constant inline, so the move generator shifts by constants only: each
of the 8 directions is written out by a macro. Perft is that of
OEIS A124004: a pass counts as a move, and the end of the game as a
leaf.

## Stage 2: a baseline engine (2026-11-14)

An evaluation written by hand (mobility, potential mobility, corners,
X- and C-squares), the search of the middle game, and the exact solver
of the end of the game. Scores are in hundredths of a disc, so that
the solver's results, in whole discs, and the evaluation's meet on one
scale, as the learned evaluation's will.

The search is PVS by iterative deepening, with a transposition table
and the moves ordered by the opponent's mobility after them. A node
whose depth reaches the end of the game is solved, so a search never
evaluates a position whose end it can see. Below a number of empty
squares (`solve N`: 20 on the host, 14 on NICE), the search solves the
root after 4 iterations, which order its moves.

The tests are the solver against a plain minimax, on random positions;
the FFO positions 1 to 38, against Edax's scores; and searches
of the text front end, the same on the host and in niceemu, node for
node. `tools/match.py` plays the engine against random moves, and
against itself at other limits.

## Stage 3: the N-tuple evaluation (2026-11-14)

`ntuple.c` has the 12 candidate patterns of the plan's README, of which a
build uses those of `NT_MASK`, in `NT_STAGES` stages. The weights are
in RAM, where `engine_ntuple_weights` gives them to the caller; they
are 0 until the trainer of Stage 4 learns them. The text front end
chooses the evaluation with `evaluation hand|ntuple`. The hand-written
one stays the default.

The indexes are kept from black's view, so that a move changes only the
indexes of the squares it fills and flips: a list for each square of
its places and its power of 3 in each. The game's indexes are kept by
`board.c`, from scratch after an undo; the search updates them around
each move, only when the N-tuple evaluation is in use.

## Stage 4: the trainer (2026-11-14)

`tools/train.c` learns the weights of the N-tuple evaluation by self-play
on the host, with TD(λ) on afterstates: the program plays the move
whose afterstate it values best, or one at random with probability ε,
and after the game moves the value of each afterstate towards its
λ-return, the final disc difference at the end. It shares the engine's
move generator and the indexes of `ntuple.c`, in threads, each with
indexes of its own (`NT_TLS`). Each change of a weight goes, negated,
to the state with the colours swapped too, so that one game teaches
both colours.

It writes the weights in hundredths of a disc as 16-bit integers, in
the format of `src/ui/weights_file.h`, which the text front end on the
host loads with `weights FILE`; the platform reads the file, and NICE,
with no files, does not. All builds share the patterns and stages
(`NT_FLAGS`), so that the weights load in each. Putting them in the
NICE image is for Stage 6.

## Stage 5: the patterns and the stages (2026-11-14)

`tools/variant.sh` measured 13 choices of patterns and stages: each
trained, and played against the hand-written evaluation at depth 4;
the leaders were trained three times, as one training differs from the
next by several points. The choice is the 2×5 corner, the edge (row1),
and the diagonals, in 1 stage (`NT_MASK` 0xF8A): 75412 weights, which
the NICE builds hold in a fourth page of linear memory. LOG.md has the
measurements.

## Stage 6: the weights in the image, and the levels (2026-11-15)

The weights of `make train` at Stage 5, which scored 83% against the
hand-written evaluation at depth 4, are `src/engine/ntuple_weights.bin`.
`tools/mkweights.py` writes them as C, which `ntuple.c` includes, and
the N-tuple evaluation is then the default, on the host and on NICE.
On NICE it costs about as much as the hand-written one, 2360 steps a
node of the search against 2500, so the cheaper patterns of Stage 5
win no time back.

`level N` in the text front end sets the depth of the search and the
number of empty squares at which it solves: 5 levels, each measured in
niceemu for the time of its moves on the MEGA65, and each of which
beats the one below it (LOG.md). Without a level, go takes the time of
platform_move_time, as before.

## Stage 7: the windowed front end (2026-11-15)

`src/ui/screen.c` plays on NICE's screen, as nice_chess's does, but
smaller: no clocks, book, or pondering. A disc is a circle over the 15
characters of its square, in glyphs that the program computes into the
font RAM at its start; a dot marks each legal move. The level table
went into `src/ui/levels.h`, for both front ends. The text front end
over the UART was there from Stage 0. Its tests, in niceemu, play by
keys; in one, the engine plays a whole game through the screen by the
key M, and its moves are those of the text front end on the host.

## Stage 8: NBoard, and the rating against Edax (2026-11-15)

The text front end speaks the NBoard protocol after its command
`nboard`, as GUIs start an engine: games in GGF, go, hint, ping. A
test runs it on the host and in niceemu, and match.py plays it, by
set game and go at each move.

`make edax` builds Edax 4.7 at the commit already pinned for the FFO
positions, with the weights of its release v4.4. match.py plays it by
GTP. `make rate` plays each level against Edax's level of the same
number: 1 to 5 score 41, 34, 47, 44, and 42% (LOG.md has the pairs
around them). Edax's level N searches N moves deep, less than
nice_othello's (1, 2, 4, 6, and 7), and still wins a little more: its
evaluation, and its selective search, are the better ones.

## V1.0: the release (2026-11-22)

The work of the release was on the branch `dev-V1.0` (#1). nice_cpu
went from V2.0 to V2.4, the latest, with no change of output (LOG.md).
The release procedure came from nice_chess's: doc/RELEASE.md,
`tools/release.py`, `make dist`, and `release.yml`, which makes the
GitHub release from the push of a tag. The check on the board is new
here: `tools/board.py`, also nice_chess's, runs a program under the
monitor as its console, so `make board-test` runs the tests of the
MEGA65 builds on the board, and `make board-match` plays the board
against the host build. Both passed at the first run, and the board
was measured at 61 million steps a second of this program (LOG.md).

The README, which was the plan, became the user's: how to get, run,
and play the release, and how the engine works. The plan is in the
README of commit `9c424bc`, and its stages above.

## V1.1: nice_cpu V3.3 and NiceMonMEGA65 V3.3 (2026-12-13)

The work was on the branch `dev-V1.1`, after nice_chess V1.3, which
made the same move. nice_cpu went from V2.4 to V3.3, the release that
the core of NiceMonMEGA65 V3.3 runs: its one-word jumps and calls made
the code 9 to 11% smaller, and changed no output. The board tools
took the new names of NiceMonMEGA65's tools, and `make size` the
smaller budget of its monitor, 88K words (LOG.md). The screen had 32
rows now, and the windowed front end, written for 25, left BASIC's
text in the others; it blanks them. The board was measured again, at
58 million steps a second in the middle game and 61 million in a solve
(#2), and passed the check under the coming V3.3.1 of NiceMonMEGA65.

nice_cpu V3.1 and V3.2 also brought sound, a bitmap mode, sprites, and
the keys held down. The front ends use none of them.

## V1.2: nice_cpu V4.0 and NiceMonMEGA65 V4.0 (2026-12-20)

The work was on the branch `dev-V1.2`, after nice_chess V1.5, which
made the same move. NiceMonMEGA65 V4.0 moved a program's start from
0x8000 to 0x40000, and gave it 120K words, where 88K. nice_cpu went
from V3.3 to V4.0, whose `nicebuild.py --monitor` builds at the new
address. Its one-word instructions with small constants made the code
16 to 17% smaller, and changed no output. The board tools type the new
`SYS 0x40000`, and `make size` takes the new budget (LOG.md). The board
ran at the same speed as before, and passed the check on an R6 under
V4.0.1. The builds do not run under an older monitor.

## Decisions

1. nice_cpu was pinned to V2.0, the release nice_chess used, to V2.4
   for the release V1.0, to V3.3, the release of the core of
   NiceMonMEGA65 V3.3, for V1.1, and is pinned to V4.0, the release of
   the core of NiceMonMEGA65 V4.0, for V1.2.
2. Black is X and white is O, and a position is 64 characters and the
   side to move, as in Edax and NBoard, so that positions can be passed
   between them.
3. The tests of the move generator are a plain generator (`check.c`),
   which the host build checks every node of perft against, and games
   of random moves to their end, which reach the positions perft from
   the start does not. The counts the NICE builds must match are the
   published ones and the host's.
4. The transposition table's key is a hash of the two bitboards,
   computed at every node, not a Zobrist key kept up to date: a move
   flips a varying number of discs, and the hash is two multiplications
   by constants of 64 bits, which the translator writes inline.
5. The NICE builds and the host builds of the tests have tables of the
   same size, `TT_BITS` 13 (64 KB), so that a search visits the same
   nodes on both and the tests compare their whole output.
6. A pattern's places are the images of one place under all 8
   symmetries of the board, but for those that repeat another in the
   same order. A place that a symmetry maps onto itself, such as an
   edge or the 3×3 square of a corner, is so read twice, in two orders,
   with the same table: 92 places with all the patterns, where the
   plan's README counts 50. The value of a position is then that of its
   images, with no tables to fold the indexes of symmetric states
   together, at the cost of the extra places. Folding instead is for
   Stage 5 to weigh.
7. The value of a position is that of black, negated for white, plus
   the weight of having the move: one table for both colours, from
   black's view.
8. The trainer's threads share the weights without locks, but each
   change of a weight is an atomic addition: with plain additions, the
   weights of a run of 8 threads grew without bound (LOG.md).
9. The trained weights are not in git yet: they are made by `make
   train`, in minutes. Stage 6, which puts them in the NICE image, will
   commit the table it makes.
10. One stage: at the sizes that fit, more stages did not make the
    evaluation stronger in the matches, and each costs a full set of
    tables.
11. No folding of symmetric states (decision 6). The 2×5 corner, most
    of the weights, maps onto itself under no symmetry, so it has
    nothing to fold; and in one stage, a table to fold the edge or a
    diagonal would cost as many words as it saves.
12. The weights are in git as the trainer's binary file, and made into
    C at build time, not as a C table: the file is a quarter of the
    size, loads in the host builds with `weights`, and `make weights`
    replaces it from a training.
13. The levels are depths and solving thresholds, not times: on the
    board and in niceemu a level plays the same moves, so its tests
    are exact, and its strength does not change with the machine's
    speed. They are in the text front end; the screen of Stage 7 will
    share them.
14. The screen's command keys are none of a to h, the letters that
    start a typed move: M, not G, makes the player's move.
15. Edax is played by GTP, not NBoard: under NBoard, Edax 4.7 writes
    its move only once it reads the next line of its input, and a
    ping sent for that did not always bring it.
16. NBoard's depth N is a search of depth N that solves at N + 8 empty
    squares or fewer (up to platform_solve_empties): at the depths of
    the levels, about what they do.
