# C++ Projects

Small console programs I wrote while learning C++.

| Project | What it is |
|---|---|
| [Turn-based Strategy](./Turn-based%20Strategy/) | A two-player duel on a 100×100 battlefield |
| [Ultra 128-bit Calculator](./Ultra%20128-bit%20Calculator/) | A calculator that works with 128-bit floating-point numbers |

## Turn-based Strategy

Two players start at random positions on a 100×100 field. Before the game, each player splits **20 points**
between movement range and attack power: the further you can move per turn, the weaker your hits.

Each turn a player either **moves** (|dx| + |dy| must not exceed their movement range) or **attacks**
(only if the opponent is within 2 cells). Both start with 100 HP; the last one standing wins.
The battlefield is drawn as an ASCII map at a 1:5 scale, with `A` and `B` marking the players.

**Concepts:** classes and encapsulation, references, input validation, game loop, console rendering.

**Run:** open `Turn-based Strategy.sln` in Visual Studio and press F5. It uses `<conio.h>`, so it is Windows-only.

## Ultra 128-bit Calculator

A console calculator for `+ - * /` that uses GCC's `__float128` type (quad precision, about 33 significant
digits) instead of `double`. Numbers are read as strings and parsed with `strtoflt128`, results are printed
with 30 digits via `quadmath_snprintf`. It handles division by zero and invalid operators, and loops until you quit.

**Build** (GCC / MinGW, needs libquadmath):

```bash
g++ "Ultra 128-bit Calculator/Assignment_1_4/Assignment_1_4.cpp" -o calculator -lquadmath
```
