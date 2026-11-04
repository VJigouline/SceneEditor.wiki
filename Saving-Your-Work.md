# Saving your work

SceneEditor keeps nothing between visits. **Reloading the page returns it to the default lights and materials with an empty scene**, so save anything you want to keep. Files go to your browser's downloads folder.

## What to save

| To keep | Save | From | Can SceneEditor load it again? |
|---|---|---|---|
| The finished scene, with assigned materials | `scene.gltf` | **Scene** tab | Yes, by dropping it on the view, but its lighting changes (see below) |
| The scene, for use in your own three.js code | `scene.json` | **Scene** tab | **No** |
| Your lights | `<library name>.ltslib` | **Lights** tab | Yes, with **Load light set** |
| Your materials | `<library name>.matlib` | **Materials** tab | Yes, with **Load material set** |

Library files don't record which object uses which material. Only saving the scene keeps that.

## Saving a scene

1. Open the **Scene** tab.
2. Choose a format in **Select output format**: **GL Transmission (gltf)** or **Three scene (json)**.
3. Click **Save Scene**.

### What to expect from glTF

- Textures are embedded in the file, so it's the only file you need to keep.
- The current directional, spot and point lights are saved too. If you reload the file, they become part of the model. They don't appear on the **Lights** tab, so you can't edit them, and they add to the lights already in the editor.
- **A reloaded scene looks brighter than when you saved it**, and switching to an empty light set doesn't restore the original look. To keep working on a scene with control of its lighting, keep your original model and your `.ltslib` and `.matlib` files, and treat the glTF as the finished output.
- Ambient and hemisphere lights aren't saved, because glTF has no equivalent.

### The Three scene format

`scene.json` is the output of three.js's `Scene.toJSON()`, for loading with three.js's `ObjectLoader`. **SceneEditor can't open it**, and dropping it locks the page. Keep a glTF copy of anything you want to edit again.

## Saving and loading libraries

Use the down arrow on the library toolbar to save, and the up arrow to load. Each file holds the whole library, however its tooltip is worded. Material libraries include their textures, so they can be large: the default library is about 14 MB.

Loading **adds** the file's sets to your library. It doesn't replace them, so loading into the default library leaves you with two copies of each default set. The exception is an empty library, which the file replaces. For a clean result, click **X** (**Remove all**) on the toolbar first.

> **Load libraries with the toolbar button, not by dropping them.** Dropping a library file imports it, but then locks the page. See [Known issues](Known-Issues).

Next: [Known issues](Known-Issues)
