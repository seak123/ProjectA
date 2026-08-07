# TacticalDeck — Turn-Based Card Tactics

> A **turn-based card tactics** game in Lua: play cards each round to command units on a grid, driven by an explicit round state machine and a replayable battle performer.

<p align="left">
  <img alt="Created" src="https://img.shields.io/badge/created-Apr_2021-6f42c1">
  <img alt="Lua" src="https://img.shields.io/badge/Language-Lua-2C2D72?logo=lua">
  <img alt="Engine" src="https://img.shields.io/badge/Engine-Unity%20%2B%20xLua-000000?logo=unity">
  <img alt="Status" src="https://img.shields.io/badge/status-prototype-orange">
</p>

## 🎮 What it is

`TacticalDeck` combines deck-building with grid tactics. Each round the player draws and plays cards to move and attack; the battle resolves through a clean state machine and an action pipeline that separates rules from animation.

## ✨ Highlights

| System | Details |
|---|---|
| **Round state machine** | Explicit phases: `PreGame → RoundBegin → PlayCard → DropCard → RoundEnd → GameEnd`. |
| **Card system** | `CardEntity` drives what units can do each turn. |
| **Layered action model** | `Action` (rules) → `RawAction` → `PerformNode` (playback): `Damage`, `Hurt`, `Melee`, `Move` each split logic from presentation. |
| **Battle performer & recorder** | `BattlePerformer` plays back results; `BattleRecorder` + `InputOrder` tracing enable deterministic replays. |
| **Grid map & units** | `BattleMap` / `MapGrid`, with unit components for `Buff`, `Property`, and `Transform`. |
| **Framework** | Event manager, handle/list utilities, math utils, and a `LuaBehaviour` loop. |

## 🗂️ Structure

```
LuaScripts/
├── GameBase/     Event · Utils (List/Handle/Math)
├── GameCore/     LuaBehaviour framework · Event constants
└── GameLogic/Battle/
    ├── Actions/       Action · RawAction · PerformNode · ActionParam
    ├── StateMachine/  Round-phase states
    ├── Card/  Map/  Unit/  Trace/
    └── BattleField · BattlePerformer · BattleRecorder · BattleSession
```

## 📜 Notes

Runs on Unity with **xLua**. Original game code authored by me.
