# Materials

Materials work like lights: a **library** holds **material sets**, and each set holds **materials**. The default library has six sets: **Metallic**, **Roofing**, **Walls**, **Floor**, **Glass** and **Mirror**.

Choosing a material doesn't change the scene by itself. You have to assign it to an object, as described below.

## Selecting objects

These work while the **Materials** tab is open:

| Action | Result |
|---|---|
| Hover over an object | It's highlighted in purple. |
| Click an object | It flashes yellow, and its material opens in the editor. |
| **Ctrl**+click an object | The current material is assigned to it. |
| Hold **Alt** | Turns off highlighting and selection, so you can rotate the view from on top of an object. |

![An object highlighted on hover](images/material-hover.png)

If you click an object whose material isn't in the library, SceneEditor asks whether to add it to the current set. This is how you edit a model's own materials: click **Ok**, then change it in the editor, and the model updates.

![The prompt to add a material](images/material-add-dialog.png)

To bring in all of a model's materials at once, click **Import materials from scene** (the last toolbar icon). This creates a set called **From scene**.

## Assigning a material

1. Choose a set in **Select materials to edit**.
2. Choose a material in **Select material to edit**.
3. **Ctrl**+click the object.

To assign the same material to many objects, tick **Assign current material**. Each plain click then assigns it, until you untick the box.

Assigned objects share the material, so editing it changes all of them. To vary one object, copy the material first (below), then assign the copy.

## The library toolbar

| Icon | Tooltip | Action |
|---|---|---|
| **NEW** | New material set | Adds an empty set and makes it current. |
| Copies | Clone material set | Copies the current set. |
| Bin | Delete material set | Deletes the current set, after asking. |
| Down arrow | Save material set | Downloads the **whole library** as a `.matlib` file, despite the tooltip. |
| Up arrow | Load material set | Adds the sets from a `.matlib` file to the library. |
| X | Remove all material sets in the library | Deletes every set and creates one empty set, after asking. |
| Pictures | Import materials from scene | Creates a **From scene** set from the scene's materials. |

## Creating and editing materials

To create one, choose a type in **Select material type**, near the bottom of the panel, and click **New**. The **Material editor** toolbar copies, pastes and deletes materials, although its tooltips wrongly say "light". A pasted material goes in the current set.

To see a material on its own, open **Open to preview material**. The preview uses your current lights.

![The material preview](images/material-preview.png)

### Settings for all types

| Setting | Effect |
|---|---|
| **Transparent** | Turns on transparency and shows the **Opacity** slider. |
| **Visible** | Hides objects with this material when unticked. |
| **Select material side** | Which side of each surface is drawn: **Front**, **Back** or **Both**. |

### Material types

| Type | Good for | Settings | Maps |
|---|---|---|---|
| **Mesh Standard** | Realistic surfaces, and the default choice | Colour, emissive colour and intensity, metalness, roughness, wireframe | Texture, alpha, bump, emissive, environment, normal, metalness/roughness |
| **Mesh Physical** | Standard plus a glossy top layer, such as car paint | As Standard, plus clear coat thickness, roughness and reflectivity | As Standard |
| **Mesh Phong** | Shiny surfaces with distinct highlights | Colour, specular colour, emissive colour and intensity, shininess, wireframe | Texture, alpha, bump, displacement, emissive, environment, normal, specular |
| **Mesh Lambert** | Matte surfaces | Colour, emissive colour and intensity, wireframe | Texture, alpha, emissive, environment, specular |
| **Mesh Toon** | A cartoon look | Colour, emissive colour and intensity, wireframe | Texture, alpha, bump, displacement, emissive, gradient, normal |
| **Mesh Basic** | Flat colour that ignores lights | Colour, wireframe | Texture, alpha, environment, specular |
| **Mesh Matcap** | Baked-in lighting from an image | Colour | Texture, alpha, bump, displacement, material capture, normal |
| **Mesh Normal** | Showing the direction surfaces face | Wireframe | Bump, displacement, normal |
| **Mesh Depth** | Showing distance from the camera | Wireframe | None |

## Textures and maps

Each map has its own expandable section in the editor.

1. Open the section, such as **Texture**.
2. Click **Get image** and choose an image file.
3. Adjust the settings that appear.

![A texture on an object](images/material-texture.png)

| Setting | Effect |
|---|---|
| **U** and **V wrapping type** | What happens past the image's edge: **Repeat**, **Clamp to edges** or **Mirrored repeat**. |
| **Texture offset** | Shifts the image. |
| **Texture repeat** | How many times the image repeats across the surface. |
| **Texture rotation** | Rotates the image, in radians. |

**Delete** removes the map from the material. Some maps add settings of their own, such as bump scale, or normal map scale and type.

If a model has no texture coordinates, SceneEditor generates them when you click an object, for that object and the rest of the scene.

### Environment maps

An environment map supplies the surroundings that a surface reflects or refracts. You can use one panoramic image with **Get image**, or six images with **Get cube**.

![The cube map dialog](images/cube-map-dialog.png)

In the **Get cube** dialog, click each direction and choose its image. The first image you pick also fills every empty slot, so replace the ones you want to differ, then click **Ok**. Images of different sizes are resized to match.

Next: [Saving your work](Saving-Your-Work)
