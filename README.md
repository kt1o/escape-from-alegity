# Escape from Alegity · Побег от Алегити

**Play: https://kt1o.github.io/escape-from-alegity/**

A first-person browser horror game in the style of the Backrooms. You run through procedurally generated mazes while Alegity — a chaser modeled on me — hunts you down. One HTML file, no engine, no install.

**[Русская версия ниже ↓](#побег-от-алегити)**

## Features

- **4 levels + final boss**: Yellow Rooms, Pools, Blood Rooms, Hell, then a boss fight on a space arena with two phases, rockets, robot minions and cutscenes, ending with credits.
- **A chaser with moods**: Alegity's rage grows when you shoot him or he sees you, and cools down when he loses track of you. He talks (browser speech synthesis), screams, and lunges at you when angry.
- **Items**: shotgun to stun him, an energy drink for speed and stamina, a chicken leg for invulnerability, and more.
- **4 difficulty levels**, from "I'm a teacher" (almost impossible to lose) to "Nightmare".
- **Desktop and mobile**: mouse look with pointer lock, or on-screen touch controls.
- **Settings** for voice, screams, effects and music volume, saved between sessions.

## How it's built

- A **raycasting** 3D renderer written from scratch on Canvas 2D (DDA, z-buffer for sprites), no WebGL, no game engine.
- Procedural maze generation for every level.
- All sounds are synthesized with the Web Audio API (oscillators and filters), the voice uses the Web Speech API. No audio files.
- Everything, including textures and sprites, lives in one self-contained `index.html` that works offline.

## Play

Play by the link above, or download `index.html` and open it in Chrome or Edge (Edge has the most natural voice).

Controls: **WASD** to move, **mouse** or **← →** to look, **Shift** to run, **click / F / Space** to shoot, **M** for the minimap, **N** to toggle music, **Esc** for settings.

---

# Побег от Алегити

Хоррор от первого лица в браузере в стиле Закулисья. Бегаешь по лабиринтам, а за тобой охотится Алегити (он срисован с меня). Один HTML-файл, без движка и без установки.

- **4 уровня и финальный босс:** Жёлтые комнаты, Бассейны, Кровавые комнаты, Ад, а потом босс-файт на космической арене в две фазы, с катсценами и титрами.
- **Алегити со своим настроением:** злится, когда в него стреляешь или он тебя видит, остывает, когда теряет из виду. Разговаривает, кричит, делает рывки.
- **Предметы:** дробовик, энергетик, куриная ножка и другие.
- **4 уровня сложности**, от «Я преподаватель» до «Кошмара».
- **Компьютер и телефон:** мышь или сенсорное управление.

Внутри: 3D-движок на рейкастинге, написанный с нуля на Canvas 2D, процедурные лабиринты, все звуки синтезируются через Web Audio API.

Играть: https://kt1o.github.io/escape-from-alegity/ — или скачай `index.html` и открой в Chrome или Edge.
