# Loading and viewing models

## Loading files

Drag files from your file manager onto the view. There's no **Open** button for models.

| Extension | Format | Notes |
|---|---|---|
| `.glb` | Binary glTF | A single file, so the simplest choice. |
| `.gltf` | glTF | If it uses separate `.bin` or texture files, drop its whole folder. |
| `.dae` | Collada | If it uses separate textures, drop its whole folder. |
| `.stl` | STL | Loads with a default metallic material, which can look black. See [below](#stl-models-look-black). |
| `.polygons` | SceneEditor polygon list | A JSON list of polygons. |

If you drop only other file types, including a `scene.json` saved by SceneEditor, a **Nothing to load** message lists them. Other files dropped alongside a model are ignored, or used by it if they're its textures or buffers.

If a model can't be read, a **Failure** message explains why. Close it and carry on, as the scene is unaffected.

You can also drop `.ltslib` and `.matlib` [library files](Saving-Your-Work#saving-and-loading-libraries) here.

### Dropping more files

Each drop **adds** to the scene, and doesn't replace it. The view then refits to everything in the scene. To start again, open **Scene** and click **New empty scene** (the **NEW** icon) first.

Models aren't rescaled to match each other. A model in millimetres next to one in metres keeps that size difference, and one may look tiny.

### STL models look black

STL files have no materials, so SceneEditor gives them a metallic one, and with no reflections to show, it can look black. To fix this, open **Materials**, choose a material, and **Ctrl**+click the model.

## Moving around the view

| To | Do this |
|---|---|
| Rotate | Drag with the left button |
| Pan | Drag with the right button |
| Zoom | Mouse wheel |
| See the whole scene | **Scene** tab, **Fit to view** icon (the second one) |

The view has no perspective: objects look the same size however far away they are. So zooming, and not moving closer, is what makes something larger.

On the **Materials** tab, a left click on an object selects it, so hold **Alt** when you start dragging from an object. See [Materials](Materials#selecting-objects).

## The Scene tab tools

![The Scene tab](images/scene-tab.png)

| Icon | Action |
|---|---|
| **NEW** | **New empty scene.** Removes all models straight away, with no confirmation. Your lights and libraries stay. |
| Frame | **Fit to view.** Fits the whole scene into the view. |

Next: [Lights](Lights)
