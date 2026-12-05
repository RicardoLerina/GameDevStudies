[README.md](https://github.com/user-attachments/files/35900871/README.md)
# GameDevStudies

> 🇺🇸 **English version:** the English part of this README starts [here](#english).

Repositório pessoal de estudos de desenvolvimento de jogos. Aqui estão os 8 jogos que fiz no curso **[CS50's Introduction to Game Development](https://cs50.harvard.edu/games/) (CS50 2D)**, de Harvard, escritos em [Lua](https://www.lua.org/) com o framework [LÖVE](https://love2d.org/), e o início do meu primeiro projeto em [Godot](https://godotengine.org/).

<!-- GIFs dos jogos: em breve -->

## Jogos

| Jogo | Gênero | O que pratiquei | Pasta |
| --- | --- | --- | --- |
| Pong | Arcade | Game loop, colisão AABB, estados de jogo, placar e áudio | [`Pong`](EstudosCS50Lua/Pong) |
| Flappy Bird | Arcade infinito | Parallax, gravidade e pulo, geração procedural de canos, máquina de estados | [`FlappyBirb`](EstudosCS50Lua/FlappyBirb) |
| Breakout | Arcade | Sprite sheets, níveis procedurais, partículas, recordes salvos em disco | [`Breakout`](EstudosCS50Lua/Breakout) |
| Match 3 | Puzzle | Timers e tweening, combinações em grade, reposição de peças em cascata | [`Match3/match-3`](EstudosCS50Lua/Match3/match-3) |
| Super Mario Bros. | Plataforma | Tile maps, câmera com rolagem, animação 2D, fases procedurais, IA de inimigos | [`Mario/mario`](EstudosCS50Lua/Mario/mario) |
| Legend of Zelda | Ação top-down | Design orientado a dados, hitbox e hurtbox, eventos, dungeons procedurais | [`Zelda/zelda`](EstudosCS50Lua/Zelda/zelda) |
| Angry Birds | Física | Box2D (corpos, fixtures e joints), lançamento com mouse, trajetória prevista | [`AngryBirds/angry50`](EstudosCS50Lua/AngryBirds/angry50) |
| Pokémon | RPG por turnos | Pilha de estados, GUI (diálogos, menus, barras de HP e XP), movimento em grade, XP e níveis | [`Pokemon/pokemon`](EstudosCS50Lua/Pokemon/pokemon) |

Nas pastas que têm subpastas (Match 3, Mario, Zelda, Angry Birds e Pokémon), o jogo completo fica na subpasta indicada na tabela. As outras subpastas são os exemplos passo a passo de cada aula.

## Como rodar

1. Instale o [LÖVE 11.x](https://love2d.org/).
2. Entre na pasta dos jogos e rode a pasta do jogo que quiser:

   ```sh
   cd EstudosCS50Lua
   love Pong
   love Mario/mario
   ```

   No Windows, você também pode arrastar a pasta do jogo para cima do `love.exe`.

Pong, Flappy Bird, Breakout, Match 3 e Super Mario Bros. têm um script `build.ps1` que gera uma versão para Windows que roda sem o LÖVE instalado. O resultado vai para a pasta `dist/`.

Alguns jogos têm um README próprio, com controles e detalhes de funcionamento.

## Estrutura

```
GameDevStudies/
├── EstudosCS50Lua/    # Os 8 jogos do CS50 2D, em Lua + LÖVE
│   ├── Pong/
│   ├── FlappyBirb/
│   ├── Breakout/
│   ├── Match3/
│   ├── Mario/
│   ├── Zelda/
│   ├── AngryBirds/
│   └── Pokemon/
└── Jogo1/             # Meu primeiro projeto próprio em Godot 4 (em andamento)
```

## Tecnologias

- **Lua** e **LÖVE 11**
- **Box2D**, pelo módulo `love.physics` (Angry Birds)
- Bibliotecas: [push](https://github.com/Ulydev/push) (resolução virtual), [hump.class](https://github.com/vrld/hump) (orientação a objetos) e [knife](https://github.com/airstruck/knife) (timers, tweens e eventos)
- **Godot 4** (Jogo1)

## Créditos

- Design dos jogos e código-base das aulas: **CS50's Introduction to Game Development**, de Colton Ogden (Harvard University).
- Arte, fontes e sons pertencem aos seus autores. Os pacotes com licença própria trazem o arquivo de licença na pasta `graphics` de cada jogo.
- [push](https://github.com/Ulydev/push), de Ulysse Ramage (licença MIT); [hump.class](https://github.com/vrld/hump), de Matthias Richter; [knife](https://github.com/airstruck/knife), de airstruck.

Repositório com fins educacionais.

---

<a id="english"></a>

# GameDevStudies (English)

A personal repository for learning game development. It holds the 8 games I made in Harvard's **[CS50's Introduction to Game Development](https://cs50.harvard.edu/games/) (CS50 2D)**, written in [Lua](https://www.lua.org/) with the [LÖVE](https://love2d.org/) framework, plus the start of my first project in [Godot](https://godotengine.org/).

<!-- Game GIFs: coming soon -->

## Games

| Game | Genre | What I practiced | Folder |
| --- | --- | --- | --- |
| Pong | Arcade | Game loop, AABB collision, game states, scoring and audio | [`Pong`](EstudosCS50Lua/Pong) |
| Flappy Bird | Endless arcade | Parallax, gravity and jumping, procedural pipes, state machine | [`FlappyBirb`](EstudosCS50Lua/FlappyBirb) |
| Breakout | Arcade | Sprite sheets, procedural levels, particles, high scores saved to disk | [`Breakout`](EstudosCS50Lua/Breakout) |
| Match 3 | Puzzle | Timers and tweening, grid matching, cascading tile refills | [`Match3/match-3`](EstudosCS50Lua/Match3/match-3) |
| Super Mario Bros. | Platformer | Tile maps, scrolling camera, 2D animation, procedural levels, enemy AI | [`Mario/mario`](EstudosCS50Lua/Mario/mario) |
| Legend of Zelda | Top-down action | Data-driven design, hitboxes and hurtboxes, events, procedural dungeons | [`Zelda/zelda`](EstudosCS50Lua/Zelda/zelda) |
| Angry Birds | Physics | Box2D (bodies, fixtures and joints), mouse launching, predicted trajectory | [`AngryBirds/angry50`](EstudosCS50Lua/AngryBirds/angry50) |
| Pokémon | Turn-based RPG | State stack, GUI (dialogue, menus, HP and XP bars), grid movement, XP and levels | [`Pokemon/pokemon`](EstudosCS50Lua/Pokemon/pokemon) |

In folders with subfolders (Match 3, Mario, Zelda, Angry Birds and Pokémon), the full game is in the subfolder listed in the table. The other subfolders are the step-by-step examples from each lecture.

## Running the games

1. Install [LÖVE 11.x](https://love2d.org/).
2. Go to the games folder and run the folder of the game you want:

   ```sh
   cd EstudosCS50Lua
   love Pong
   love Mario/mario
   ```

   On Windows you can also drag the game folder onto `love.exe`.

Pong, Flappy Bird, Breakout, Match 3 and Super Mario Bros. include a `build.ps1` script that builds a Windows version that runs without LÖVE installed. The output goes to the `dist/` folder.

Some games have their own README with controls and details on how they work.

## Structure

```
GameDevStudies/
├── EstudosCS50Lua/    # The 8 CS50 2D games, in Lua + LÖVE
│   ├── Pong/
│   ├── FlappyBirb/
│   ├── Breakout/
│   ├── Match3/
│   ├── Mario/
│   ├── Zelda/
│   ├── AngryBirds/
│   └── Pokemon/
└── Jogo1/             # My first original project in Godot 4 (in progress)
```

## Tech

- **Lua** and **LÖVE 11**
- **Box2D**, through the `love.physics` module (Angry Birds)
- Libraries: [push](https://github.com/Ulydev/push) (virtual resolution), [hump.class](https://github.com/vrld/hump) (object-oriented programming) and [knife](https://github.com/airstruck/knife) (timers, tweens and events)
- **Godot 4** (Jogo1)

## Credits

- Game design and lecture base code: **CS50's Introduction to Game Development**, by Colton Ogden (Harvard University).
- Art, fonts and sounds belong to their authors. Packs with their own license include the license file in each game's `graphics` folder.
- [push](https://github.com/Ulydev/push) by Ulysse Ramage (MIT License); [hump.class](https://github.com/vrld/hump) by Matthias Richter; [knife](https://github.com/airstruck/knife) by airstruck.

This repository is for educational purposes.
