# Break The Bricks – Java Design Patterns Game

A 2D Breakout game built with Java Swing for the Software Design Patterns course at the University of Jeddah. The game applies six Gang of Four design patterns (plus a Simple Factory as an extra) so each part of the game (levels, bricks, sound, game states, scoring) is separate, easy to change and easy to extend.

## Features

- **3 levels** that get harder: more bricks, more strong bricks and a faster ball
- **Two brick types:** normal bricks break in one hit; strong bricks take 3 hits and change color (red → orange → yellow)
- **Sound effects** for menu clicks and brick hits
- **Score and high score:** 5 points per hit
- **Game states:** ready, playing, level won and game over
- **Controls:** arrow keys or mouse to move the paddle, Enter for the next level, Space to restart, Esc to go back to the menu

## Design patterns

| Pattern | Type | Classes | How it is used |
|---|---|---|---|
| **Builder** | Creational | `LevelBuilder`, `ConcreteLevelBuilder`, `LevelDirector`, `Level` | `LevelDirector` builds each level step by step (brick map, ball speed, brick count) through the `LevelBuilder` interface. |
| **Singleton** | Creational | `Menu` | Only one menu window exists, accessed with `Menu.getInstance()`. |
| **Adapter** | Structural | `SoundPlayer`, `ClipSoundAdapter` | Wraps Java's `javax.sound.sampled.Clip` API behind a simple `SoundPlayer.play()` interface. |
| **Facade** | Structural | `GameFacade` | One entry point that hides the menu, game window, sounds and switching between screens. `Main` only calls `showMenu()`. |
| **State** | Behavioral | `GameState`, `ReadyState`, `PlayingState`, `LevelWonState`, `GameOverState` | Each state decides how the game updates, draws and reacts to keys, with no long `if/else` chains in `Gameplay`. |
| **Observer** | Behavioral | `GameSubject`, `GameObserver`, `ScoreObserver`, `SoundObserver` | When a brick is hit, `Gameplay` notifies its observers: one updates the score and one plays the hit sound. |
| **Simple Factory** (extra, not counted) | Creational | `BrickFactory`, `Brick`, `NormalBrick`, `StrongBrick` | `BrickFactory` creates the right brick type, so the level builder never calls `new NormalBrick()` or `new StrongBrick()` directly. |

## Levels

| Level | Bricks | Strong bricks |
|---|---|---|
| 1 | 3 × 7 | 0% |
| 2 | 4 × 9 | 30% |
| 3 | 4 × 12 | 50% |

The ball also gets faster with each level.

## Tech stack

- Java (Swing, AWT, Java Sound API)
- Apache Ant / NetBeans project

## How to run

1. Clone the repo:
   ```bash
   git clone https://github.com/Asmaalghanmi/DesignPatternGameProject.git
   ```
2. Open the folder in NetBeans and click **Run** (main class: `Main`), or from the project folder run:
   ```bash
   ant run
   ```

Run it from the project folder so the game can find the `sounds/` folder.

## Project structure

```
src/        Java source code (all game and pattern classes)
sounds/     click.wav and hit.wav
build.xml   Ant build file
nbproject/  NetBeans project settings
```

## Team

Team project for the Software Design Patterns course.
**My contribution:** implemented the design patterns in the game.
