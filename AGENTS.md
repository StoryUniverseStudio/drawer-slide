# Drawer slide: notes for AI agents

One adjustable metal drawer slide for Blender, with rollers, as fitted to desks and cupboards. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Drawer slide.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Drawer slide.blend", link=False) as (src, dst):
    dst.objects = ["Drawer slide"]
slide = dst.objects[0]
bpy.context.scene.collection.objects.link(slide)

modifier = slide.modifiers["Drawer slide"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Open"]).value = 0.2
slide.update_tag()
```

## What to rely on

- **Origin:** the bottom front corner, on the inside wall of the cabinet. The drawer is towards -X on a right slide and +X on a left one.
- **Opening** moves the drawer half along -Y.
- **Parts:** `Both`, `Cabinet half`, `Drawer half`.
- **Material slots:** `Metal`, `Roller`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Open does nothing** when only one half is shown. Move that object instead.
- **Nothing stops it coming apart** if Open is longer than the slide.
- **Raise Gap with Steel thickness,** or thick metal can touch.

## Change it

The script is `drawer-slide/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both halves together, closed and open, from the front, at all three detail levels.
