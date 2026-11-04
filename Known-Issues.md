# Known issues

These were checked against the `Version-2.0` branch.

## Problems that can lose work

### Some dropped files lock the page

**What happens:** the page dims, and nothing responds to the mouse. The loading overlay never clears, and even the **close** button on a message is blocked.

**When:** you drop any of these on the view:

- A library file (`.matlib` or `.ltslib`). The import itself succeeds, and a **Success** message appears behind the overlay.
- A `scene.json` file.
- Any file type SceneEditor doesn't support.

**What to do:** reload the page, which loses unsaved work. To avoid it, load libraries with the toolbar's up arrow, and drop only [supported model files](Loading-and-Viewing-Models#loading-files).

### Saved `scene.json` files can't be reopened

SceneEditor can write this format but not read it. Save as glTF if you plan to edit the scene again.

### No undo or autosave

There's no undo, and **New empty scene** acts without asking. [Save](Saving-Your-Work) before major changes.

## Things that don't work yet

| Item | Details |
|---|---|
| **Model** tab | Empty, reserved for future work. |
| **Cast shadow** | Shows no shadows, because loaded objects don't cast or receive them. |
| **Distance** on point lights and spotlights | Typing a value has no effect. |
| Moving or deleting objects | Not available. Only lights can be moved. |
| Rectangular area lights | Not offered as a light type. |
| Line, points, shadow and sprite materials | Not offered as material types. |
| Animations | Not played. Models load in their resting pose. |

## Small quirks

| Quirk | Workaround |
|---|---|
| A light's number fields don't update when you drag its handle. | Choose another light, then choose this one again. |
| Light handles disappear when you return to the **Lights** tab, yet they can appear on the **Model** tab. | Choose the light again in **Select light to edit**. |
| The move control can stay on screen after it has let go. | It clears the next time the view redraws, such as when you rotate. |
| STL models can look black. | [Assign a material](Materials#assigning-a-material). |
| **Save light set** and **Save material set** save the whole library. | Delete the sets you don't want first, or expect the extra sets in the file. |
| The **Material editor** toolbar's tooltips say "Copy light", "Paste light" and "Delete light". | They act on materials. |
| Reloading a saved glTF makes the scene brighter, and its saved lights can't be edited. | [Keep your original model and library files](Saving-Your-Work#what-to-expect-from-gltf). |
| glTF files that use Draco compression look for their decoder at `/assets/lib/draco/`. | Host SceneEditor at the root of the web server, not in a subfolder. |

Found something else? [Open an issue](https://github.com/VJigouline/SceneEditor/issues).
