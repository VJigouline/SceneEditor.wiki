# SceneEditor user guide

SceneEditor is a browser-based editor for [three.js](https://threejs.org/) scenes. You drop 3D models into it, then light them, change their materials and save the result.

![SceneEditor with a model loaded](images/loaded-model.png)

## What you can do

- View glTF, GLB, Collada (`.dae`), STL, IFC (`.ifc`, IFC2X3 to IFC4X3) and STEP (`.stp`, `.step`, AP203, AP214 and AP242) models.
- Add, position and adjust lights, and switch between sets of lights.
- Pick objects in the view, then edit their materials or assign new ones.
- Apply textures, bump maps, normal maps and environment maps.
- Save lights and materials as library files to reuse in other projects.
- Ray trace the view, with shadows and reflections, and save the image.
- Save the finished scene as glTF.

SceneEditor can't model geometry, or move or delete the objects you load.

## Guide

1. [Getting started](Getting-Started): open the editor and try it in five minutes
2. [Loading and viewing models](Loading-and-Viewing-Models): file types, the view and navigation
3. [Lights](Lights): light sets, light types and moving lights
4. [Materials](Materials): selecting objects, assigning materials and using textures
5. [Ray tracing](Ray-Tracing): the Photorealistic tab, in the view or a separate window
6. [Saving your work](Saving-Your-Work): what is saved where, and how to get it back
7. [Known issues](Known-Issues): problems to avoid, with workarounds

> **Save often.** SceneEditor has no undo and no autosave, and reloading the page discards everything you haven't saved. See [Saving your work](Saving-Your-Work).

This guide describes the `Version-2.0` branch.
