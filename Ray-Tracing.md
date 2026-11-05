# Ray tracing

The **Scene** tab can switch the view from WebGL to a ray traced image, made by [MeerCADRaytracer](https://github.com/VJigouline/MeerCADRaytracer). It shows the same scene and lights, and adds shadows and reflections that the WebGL view leaves out.

![A ray traced view, with the red cube's shadow on the second cube](images/ray-traced-view.png)

## Turning it on

1. Open the **Scene** tab.
2. Switch on **Ray traced view**.

A blocky preview appears first, then the image sharpens with every pass. The panel shows the progress, such as **Tracing: 12 of 64 samples**, and **Done** when it has finished.

Everything else works as before. You can rotate, pan and zoom, change lights and assign materials, and each change starts the image again from the preview. Switch **Ray traced view** off to go back to WebGL.

## Settings

| Setting | Effect |
|---|---|
| **Samples per pixel** | How far the image is refined: 16, 64 (the default), 256 or 1024. More samples give smoother edges, blurred reflections and transparency, but take longer. |
| **Shadows** | On (the default), every light casts shadows from every object. Off, nothing casts shadows. |
| **Global illumination** | Light also bounces off ordinary surfaces, so colours bleed onto nearby objects and corners darken. It needs more samples to clear up: use 256 or more. |

## Saving the image

Click **Save image** to download the ray traced view, as it is at that moment, as `raytraced.png`. Wait for **Done** for the cleanest image.

## How it differs from the WebGL view

- **Shadows.** The WebGL view shows no shadows, because loaded objects don't cast them. The ray traced view does, unless **Shadows** is off.
- **Reflections.** Metallic and glossy materials reflect the other objects in the scene. Where a reflection sees nothing, it shows the material's environment map, or black without one. That's why metals can still look dark, as they do in the WebGL view.
- **Glass.** Mesh Physical materials with transmission let light through, tinted by their colour. With a thickness above 0, they also bend it.
- **No handles.** Light handles and the move control aren't drawn. Switch the ray traced view off to move lights by their handles.
- **Same colours.** Matte surfaces lit directly look the same in both views. The ray tracer uses three.js's own lighting formulas and the view's tone mapping.

## Speed

The image is traced in parallel on your computer's processor cores, leaving one free, and using at most eight. Large windows, more samples and global illumination all take longer. Rotating the view restarts the image at once, so it never holds up the editor.

Loading a very large model, or moving or changing one, makes the ray tracer prepare the geometry again, which can take a few seconds per million triangles. Changing the camera, lights or materials doesn't.

Next: [Saving your work](Saving-Your-Work)
