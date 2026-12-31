# RusCrafting Overworld · Codex

Codex is a world generation pack for the [RusCrafting fork of Iris](https://github.com/alexey-va/Iris).
It adds landscapes such as the White Ridges, the Valley of Stone Arches, karst basins,
flooded taiga and a whale skeleton in a wildflower meadow. The pack contains 25 regions
and 129 variants across 69 landmark rules.

[Download the pack](https://github.com/alexey-va/overworld/archive/refs/heads/master.zip)
· [Dimension settings](dimensions/codex.json)
· [Build Iris and Studio](https://github.com/alexey-va/Iris#building-from-source)

## Open in Iris Studio

1. Download the ZIP, extract it and rename the top-level folder to `codex`. To get a
   working copy instead, run `git clone --depth 1 https://github.com/alexey-va/overworld.git codex`.
2. Build [Iris Studio](https://github.com/alexey-va/iris-studio) with the RusCrafting
   engine. Its custom terrain and hydrology rules require the matching engine.
   Set `IRIS_HOME` to the [tested Iris checkout](https://github.com/alexey-va/Iris/commit/3123f80c6607c9873f2e260bfdc4c5a2cdfce649)
   when building Studio. Generate the engine and schema from that same checkout.
3. Open the `codex` folder containing `dimensions/codex.json` in Studio.
   Select the `codex` dimension. Seed `1337` is a useful starting point.

For a new server world, the pack file should be at
`plugins/Iris/packs/codex/dimensions/codex.json`. Use a fresh folder.
Overlaying a previous version can leave retired caves and objects in the pack.

## Places to preview

On seed `1337`, visit these X and Z coordinates in the Codex dimension.

| Landscape | X | Z | What to look for |
|---|---:|---:|---|
| Basalt delta | −6904 | 285 | Follow the channel west into the sea. The banks open at different points. |
| White terraces | 3888 | 8000 | Short limestone faces between grassy benches. |
| Grey terraces | 9152 | −7168 | Stone and andesite along the meadow edges. |

The generator chooses the rock palette for each terrace site. Other seeds move
the sites and reshape the coast.

## Base and compatibility

Based on [IrisDimensions Overworld 4024](https://github.com/IrisDimensions/overworld/commit/99bd68e0aa29a9d5e895a5d83f28891236791ed6),
including the building frequency and furnishing update after the version bump.
Codex has a floor at Y −192, sea level at Y 50 and a highest block at Y 511.
Deep lava and underground city placements follow the higher floor.
The five custom beach variants inherit their matching caches and shipwreck rules.

The archive contains the pack and its [license](IrisDimensions-license.md).
This repository tracks the pack itself. Iris and Studio are built separately.

## Upstream contributors

- [Astrash](https://github.com/Astrashh) (A lot of biomes, objects, generator configurations, caves, and v2 systems. His pack here: [Continents](https://github.com/Astrashh/Continents))
- [ArMiN231](https://github.com/Armin231) (Lots of updates for Loot, and Structure systems galore)
- [Brian](https://github.com/NextdoorPsycho) (Created the original (overworld) content in the pack. Most of the objects and biomes are of his making, and free to use for anyone who owns [Iris](https://www.spigotmc.org/resources/iris-world-gen-the-dimension-engine.84586/))
- [Coco](https://github.com/CocoTheOwner/) (Did much of the bugfixing, configuration tweaks, merges, early v2 development)
- [Cyberpwn](https://github.com/cyberpwnn) (Much of the early Bases and development of the iris plugin)
- [Espen](https://github.com/espen96) (Cave, Ore, and Other improvements)
- [K530](https://github.com/K530-hub) (Biome reworks, and mountain generation)
- [RaydenKonig](https://github.com/RaydenKonig) (Innovative ideas and configurations)
- [Repixelated](https://github.com/RePixelatedMC) (Major Overhaul to the Overworld and Significant Maintainer for Community packs and content)
- [Strangeone101](https://github.com/StrangeOne101) (Significant improvements to engine and Generator functions)
