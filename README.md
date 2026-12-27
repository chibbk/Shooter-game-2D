<p align="center">
  <img src="images/banner.svg" alt="Shooter Game 2D: my first Unity game. A triangle turns to face square enemies and fires shooting stars at them until they burst." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-000000?style=for-the-badge&amp;logo=unity&amp;logoColor=9fd8ff" alt="Unity">
  <img src="https://img.shields.io/badge/C%23-000000?style=for-the-badge" alt="C#">
  <img src="https://img.shields.io/badge/Windows-000000?style=for-the-badge" alt="Windows">
</p>

My first Unity game. It is a 2D shooter made with Unity 2023, where you move a triangle around and fire projectiles at the squares that chase it.

https://github.com/chibbk/Shooter-game-2D/assets/158145884/73c8e602-263a-4653-95ec-e9569b3151ea

<p align="center">
  <img src="images/streak.svg" alt="" width="100%">
</p>

## Controls

- **WASD or arrow keys:** move
- **Mouse:** aim
- **Left click:** shoot

A new enemy appears every 5 seconds at one of several positions, and each one takes 3 hits.

## Outline

The scripts, sprites and prefabs are in the [Assets](Assets) folder.

- [PlayerControl.cs](Assets/PlayerControl.cs): moves the player and turns it towards the cursor
- [shoot.cs](Assets/shoot.cs): fires a bullet on every click
- [bulletBehaviour.cs](Assets/bulletBehaviour.cs): damages the enemy that a bullet hits
- [EnemyScript.cs](Assets/EnemyScript.cs): makes an enemy chase the player, and removes it when its health runs out
- [Spawner.cs](Assets/Spawner.cs): creates enemies at random spawn points

## Playing the game

The game runs on Windows only.

1. Download [Shooter game.zip](Shooter%20game.zip).
2. Unzip it and run `2D shooter game.exe`.

<p align="center">
  <img src="images/meteor-shower.svg" alt="Shooting stars fall towards the horizon and burn up in a thin blue atmosphere" width="100%">
</p>
