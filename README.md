# Drawer slide

One adjustable metal drawer slide for Blender, with rollers, as fitted to desks and cupboards.

![A drawer slide pulled part-way out, with both halves shown separately](images/preview.jpg)

- **Really opens:** one setting pulls the drawer half out along its rollers
- **Two halves:** use them together, or fix each to its own part
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Drawer slide.blend`, or append the **Drawer slide** object to your scene. Select it and change the settings in its **Drawer slide** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Metal** and **Roller** go with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), or your own.

The origin is the bottom front corner, on the cabinet wall. It runs back along +Y. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Part | Both, Cabinet half or Drawer half |
| Length | Front to back |
| Open | Pulls the drawer half out, when both are shown |
| Height | Top to bottom |
| Gap | The space between the cabinet and the drawer |
| Steel thickness | Of the folded metal |
| Left | Makes the one for the left side |
| Seed | Slightly different wear for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Metal, Roller | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "right-cabinet-slide:Hero"
```

| Object | Length |
|---|---|
| Right cabinet slide, Right drawer half | 45 cm |
| Left cabinet slide, Left drawer half | 45 cm |

They need a 12.5 mm gap on each side of the drawer.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's a common type of roller slide. The shape and sizes are estimates, not taken from a catalogue.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The coating in the pictures is [Powder coat](https://github.com/StoryUniverseStudio/powder-coat).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
