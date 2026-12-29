# Skillz 2023 bot

**First place in Israel, Skillz 2023.** Written by a team of five high school students.

## The competition

Skillz is an Israeli coding competition for high school students. You don't play the game yourself: each team writes a program (a bot) that plays for it, and the bots of different teams play against each other. Once a match starts nobody can step in, so the team whose code makes better decisions wins.

## The game

The 2023 game was a strategy game about penguins and icebergs, for two players.

**The goal:** capture the opponent's main iceberg, the "Icepital", before they capture yours.

- **Icebergs produce penguins.** The higher an iceberg's level, the more penguins it adds every turn.
- **Penguins are both your army and your money.** You send them to capture icebergs or to defend your own, and you also pay with them for upgrades.
- **Moving takes time.** A group needs several turns to arrive. You can speed it up, but every speed-up loses some of the penguins.
- **Special moves.** You can send penguins to the "Cloneberg" to multiply them, or put an enemy iceberg under siege so that sending penguins out of it costs more.

Every turn the bot gets the state of the board and has a limited time to decide what each iceberg does. The hard part is balance: penguins you send to attack are not there to defend, and penguins you spend on upgrades only pay off later.

## How the bot thinks

Everything is in [`TutorialBot.cs`](TutorialBot.cs), and `DoTurn` runs on every turn.

1. **Predict.** `DataOnIceberg` simulates every iceberg forward, turn by turn: who will own it and with how many penguins, considering all groups on the way, their speed and any siege.
2. **Defend.** `Protection` and `ProtectionIcepital2` use the forecast to find icebergs that are about to fall and send only what is needed.
3. **Attack.** `Attack2` looks for targets that can be captured and held. `CreateIcebergAttack` collects penguins from the icebergs closest to the target, one after another, until there are enough to capture it. `TheBestSpeed` decides how much to speed up each group.
4. **Finish.** `DOOMSDAYattack2` checks whether a combined attack on the enemy Icepital would end the game.
5. **Invest.** Penguins that are not needed go to upgrades, cloning or sieges.

The key idea is the forecast. Instead of reacting to the current state of the board, every decision asks what the board will look like when the penguins arrive.

## About this code

This is the original competition code, unchanged. It is one file of about 2,700 lines. A natural refactor would split it into separate classes for prediction, defense and attack, and add tests for the simulation.

It runs only inside the competition's platform. The `PenguinGame` library is not included, so the project does not build on its own.
