# Blender Tools Collection

This repository serves as a central hub for two Blender add-ons designed to streamline animation and export workflows. Each add-on can be downloaded and installed individually.

## Included Add-ons

### 1. [Animation Manager](https://github.com/evilmushroom/blender-AnimationManager)
A tool for managing animations in Blender, featuring action selection, batch renaming, NLA operations, and more.

- **Features**:
  - Creating new Actions
  - Action selection and renaming
  - Batch action renaming
  - Push actions to NLA
  - Action deletion


### 2. [Batch FBX Exporter](https://github.com/evilmushroom/batch-fbx-exporter)
A tool for batch exporting multiple animations and objects to separate FBX files, with export settings optimized for Unreal Engine.

- **Features**:
  - Batch export FBX files for characters, objects, and animations.
  - Custom export settings for Unreal Engine.
  - User-friendly interface for quick selection and export.


 ### 3. [Quick Playblast](https://github.com/evilmushroom/Quick_Playblast)
The Quick Playblast Addon enables you to create high-quality viewport animation previews (playblasts) with optional audio. Perfect for animators who need fast results without complex rendering setups.

- **Features**:
  - **Fast Playblast Creation**: Generate quick animation previews from the viewport.
  - **Multiple Output Formats**:
  - **Audio Support**: Include scene audio in your playblast with adjustable volume.
  - **Automatic File Naming**: Organizes outputs with timestamped filenames.


 ### 4. [Weight Sync Manager](https://github.com/evilmushroom/Weight_Sync_Manager)
The Weight Sync Manager Addon simplifies vertex weight management by enabling you to save, load, and resync weights in JSON format. Perfect for animators and riggers to streamline complex character setups.

- **Features**:
  - **Save Weights**: Export vertex weights for any mesh to a JSON file.
  - **Load Weights**: Import weights from a JSON file with validation checks.
  - **Resync Weights**: Automatically reload weights upon file open or as needed.
  - **Validation**: Ensures vertex counts and weights match between the mesh and the file.
  - **Clear Weight File**: Remove the active weight file and disable syncing.

 ### 5. [World Transform Display and Edit](https://github.com/evilmushroom/World_Transform_Display)

This addon provides an intuitive way to **display, copy, paste, and edit world transforms** for objects and bones in Blender. It allows precise control over transformations with features like **axis locking** and **undo functionality**, making it ideal for animators and riggers.

---

## Features

- **Display World Transforms**
- **Edit World Transforms**:
- **Copy and Paste World Transforms**
- **Apply and Undo Transforms**
- **Axis Locking**

### 6. [FCurve Smooth Brush](https://github.com/evilmushroom/FCurve_Smooth_Brush)
The FCurve Smooth Brush Add-on revolutionizes keyframe editing in Blender's Graph Editor, providing an intuitive brush tool to interactively smooth, sharpen, and manipulate animation curves.

Features:
Interactive Curve Editing: Smooth, sharpen, or add noise to FCurves directly in the Graph Editor.
Customizable Brush Settings: Adjust size, strength, and falloff types (constant, linear, smooth).
Multiple Brush Modes: Includes smooth, noise, flatten, sharpen, and relax modes.
Tablet Pressure Support: Utilize pen pressure for dynamic adjustments.
Undo/Redo System: Tailored for dense animation workflows.

### 7. [Animation retimer](https://github.com/evilmushroom/AnimationRetimer)
A powerful tool for adjusting animation timing dynamically using timeline markers. Animation Retimer allows animators to stretch or compress animation segments in real time while preserving keyframe structure and interpolation.

Features:
- Add and manage retiming markers.
- Drag markers to adjust animation timing dynamically.
- Maintain keyframe integrity and interpolation.
- Undo support for safe experimentation.
- Apply or discard changes with a single click.
- Integrated UI in the Dope Sheet Editor.

### 8. [Animation Layers](https://github.com/evilmushroom/Animation-Layers-for-Blender/tree/main)
A Blender addon that introduces **true animation layers** inside Blender’s NLA system.  
It lets you add, edit, merge, and manage multiple animation layers with blending and influence control — similar to what animators are used to in Maya or MotionBuilder.

## ✨ Features
- Add and manage **multiple animation layers** on an object.
- Control **visibility**, **soloing**, and **influence** per layer.
- Assign animations to specific layers.
- Edit and tweak layers non-destructively.
- Merge selected layers into a new baked one.
- Reorder layers (move up/down).
- Simple UI in the **3D View > Sidebar > Animation tab**.

### 9. [Graph Editor Scale Cage]([https://github.com/evilmushroom/Blender_CageSelection_Addon](https://github.com/evilmushroom/Blender_CageSelection_Addon))
An experimental cage-style transformation tool for the Blender Graph Editor, providing on-screen handles to scale, move, and frame-snap selected keyframes.

- **Features**:
  - **Cage Handles**: Scale selected keyframes from corners, edges, or free-form with an on-screen transform cage.
  - **MMB Move**: Middle-mouse drag inside the Graph Editor to translate selected keyframes freely.
  - **Mirror Mode (Center Pivot)**: Scale relative to the center of the selection instead of the opposite edge/corner (configurable in Add-on Preferences).
  - **Frame Snapping**: Snap keyframe time (and handles) to whole frame numbers during transformations.
  - **Release-Update Reference**: Updates the reference bounds on mouse release for cumulative, chained adjustments.
  - **Sidebar UI**: Accessible via the Graph Editor sidebar (N-Key) → Tool tab → Scale Cage Tool panel.

> ⚠️ **Warning**: This add-on is highly experimental. Coordinate mapping errors under heavy zoom/pan or with normalized curves may cause residual movement or jumps. Save your file before use.

## How to Install

1. Click the links above to visit the GitHub page of the add-on you'd like to install.
2. Download the **ZIP file** from the "Releases" section of the respective repository.
3. Open Blender and go to `Edit` > `Preferences`.
4. In the Preferences window, select the `Add-ons` tab.
5. Click `Install...` and select the ZIP file you downloaded.
6. Enable the add-on by checking the box next to its name.

## Contributions and Support

Feel free to contribute to either add-on by visiting their respective repositories.

