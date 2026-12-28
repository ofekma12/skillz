# Skillz 2023 bot

Our team's bot for **Skillz 2023**, an Israeli coding competition for high school students. Each team writes a C# bot that plays a real-time strategy game against the bots of other teams. Written by a team of three.

## The game

Two players fight over icebergs. Each iceberg produces penguins, and you send groups of penguins to capture neutral or enemy icebergs. You can also upgrade icebergs, accelerate groups that are already moving, clone penguins and put an iceberg under siege. You win by capturing the opponent's main iceberg (the "Icepital"). On each turn the bot gets the game state and has a limited time to respond.

## How the bot thinks

Everything is in [`TutorialBot.cs`](TutorialBot.cs), and `DoTurn` runs on every turn.

1. **Predict.** `DataOnIceberg` simulates every iceberg forward, turn by turn: who will own it and with how many penguins, considering all groups on the way, their speed and any siege.
2. **Defend.** `Protection` and `ProtectionIcepital2` use the forecast to find icebergs that are about to fall and send only what is needed.
3. **Attack.** `Attack2` looks for targets that can be captured and held. `FindBestSpeeds` searches recursively for a combination of sources and speeds that wins the target.
4. **Finish.** `DOOMSDAYattack2` checks whether a combined attack on the enemy Icepital would end the game.
5. **Invest.** Penguins that are not needed go to upgrades, cloning or sieges.

The key idea is the forecast. Instead of reacting to the current state of the board, every decision asks what the board will look like when the penguins arrive.

## About this code

This is the original competition code, unchanged. It is one file of about 2,700 lines. A natural refactor would split it into separate classes for prediction, defense and attack, and add tests for the simulation.

It runs only inside the competition's platform. The `PenguinGame` library is not included, so the project does not build on its own.
