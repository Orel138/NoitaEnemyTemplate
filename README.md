<a name="readme-top"></a>

<h1 align="center">
  <br> NoitaEnemyTemplate <br>
</h1>

<div align="center">
  <h4>
    <a href="#about">About</a> |
    <a href="#requirements">Requirements</a> |
    <a href="#installation">Installation</a> |
    <a href="#usage">Usage</a> |
    <a href="#references">References</a> |
    <a href="#contributing">Contributing</a> |
    <a href="#license">License</a>
  </h4>
</div>

<br>

### :ghost: A template for creating custom enemies in Noita.

## Table of Contents

- [About](#about)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [File structure](#file-structure)
- [References](#references)
- [Contributing](#contributing)
- [License](#license)

## About

_NoitaEnemyTemplate_ is a project aimed at helping Noita modders create their own
custom enemies. It provides a basic, heavily commented template you can use as a
starting point. As configured, the creature is a **hostile ground-walking melee
enemy** (like a zombie) that uses its **own custom sprite**: it detects the player,
chases and bites. The template also shows how to turn it into a ranged shooter or a
flying enemy instead.

> Looking for a friendly / pacific creature that reuses an existing game sprite?
> See the sibling **NoitaMobTemplate**.

When the mod is enabled, the enemy is spawned right next to the player on spawn so
you can see it immediately.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

### Features

- Basic hostile enemy entity ready for customization (HP, damage, speed, detection, drops).
- Configured as a melee hunter using its own custom sprite.
- Commented alternatives for ranged and flying enemies.
- Custom sprite files (custom_enemy_gfx.xml / custom_enemy.png) reusing the zombie animation layout.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## Requirements

1. A good text editor (e.g., VSCode, Notepad++, Sublime Text, Vim)
2. A reliable image editor (e.g., Aseprite, GIMP, Paint.net, Photoshop)

- First of all, if you want to create a mod for the game Noita, you'll need to start
  by extracting the game's data files by following the procedure outlined at this
  link: https://noita.fandom.com/wiki/Modding#Getting_Started

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## Installation

1. Copy or clone this folder into your `Noita/mods/` folder.
2. Launch Noita, open the Mods menu, and enable `NoitaEnemyTemplate`.
3. Start a new game: the template enemy spawns next to the player.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## Usage

A step-by-step tutorial is available in the project [Wiki](../NoitaEnemyTemplate.wiki)
(Project Structure, Enemy Behavior, Enemy Entity, Enemy Graphics, Visual Effects).

1. Edit `files/enemies/custom_enemy.xml` to tune stats and behaviour. Key components:
   - `AnimalAIComponent` - detection range, melee/ranged attacks, aggressiveness.
   - `DamageModelComponent` - health, blood, ragdoll, damage multipliers.
   - `GenomeDataComponent` - `herd_id` decides who it fights. It is set to `"-1"`
     here so the enemy is hostile to the player; use `"player"` to make it friendly.
   - `CharacterPlatformingComponent` - movement speed and jump.
   - `SpriteComponent` / `HitboxComponent` - visuals and hit area.
2. Sprite: this template points `SpriteComponent` at its own
   `mods/NoitaEnemyTemplate/files/enemies/custom_enemy_gfx.xml`, which maps
   `custom_enemy.png`. To restyle it, repaint `files/enemies/custom_enemy.png`
   keeping the animation layout described in `custom_enemy_gfx.xml`.
3. In a real mod, spawn enemies from biome/spawn scripts rather than on player spawn.
   The on-spawn `EntityLoad` in `init.lua` is only there so you can preview the enemy.

### Turning it into a ranged / flying enemy

- Ranged: set `attack_ranged_enabled="1"` in `AnimalAIComponent` and give it an
  `attack_ranged_entity_file` (a projectile entity). See the commented block in
  `custom_enemy.xml`.
- Flying: inherit from `data/entities/base_enemy_flying.xml` and set `can_fly="1"`.
  See `data/entities/animals/acidshooter.xml` for a full ranged + flying example.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## File structure

```
NoitaEnemyTemplate/
├── data/                       (empty; only for overriding base game files)
├── files/
│   └── enemies/
│       ├── custom_enemy.xml        the creature entity (edit this)
│       ├── custom_enemy_gfx.xml    sprite metadata mapping the spritesheet
│       ├── custom_enemy.png        the enemy spritesheet (zombie layout)
│       └── ragdoll/zombie/         local corpse PNGs (recoloured) + filenames.txt
├── init.lua                    spawns the enemy next to the player
├── mod.xml                     mod metadata
├── LICENSE
└── README.md
```

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## References

- The modding section of the Noita wiki: https://noita.fandom.com/wiki/Modding
- Component documentation: `tools_modding/component_documentation.txt`
- Lua API documentation: `tools_modding/lua_api_documentation.txt`
- Reference enemies: `data/entities/animals/zombie.xml`,
  `data/entities/animals/acidshooter.xml`
- Base enemies: `data/entities/base_enemy_basic.xml`,
  `data/entities/base_enemy_flying.xml`, `data/entities/base_enemy_robot.xml`

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## Contributing

To contribute:
1. Fork the repository.
2. Create a new branch: git checkout -b [branch-name].
3. Make your changes and commit them: git commit -m '[commit-message]'.
4. Push to the original branch: git push origin [project-name]/[location].
5. Create the pull request.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## License

The tutorial text in this project is released under the [MIT license](/LICENSE) © [NoitaModSDK](https://github.com/NoitaModSDK).

**Note:** The enemy code and sprite are taken directly from the game files and are not
covered under this license. All rights for the game code belong to the original
creators of Noita.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>

## Disclaimer

- This project is a fan-made tool and is not officially associated with or endorsed by © [Nolla Games](https://nollagames.com/), the creators of Noita.

<p align="right"><a href="#readme-top">~~~~~ back to top ~~~~~</a></p>
