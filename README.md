# 3A Retopology v1.0 (LightWave 3D Modeler Plugin)

**3A Retopology v1.0** is an interactive retopology and sculpting plugin for **LightWave 3D Modeler (Windows 64-bit)**. Built to give artists tactile, predictable control over mesh deformation and topology relaxation, v1.0 introduces independent **Grab** and **Smooth** brushes powered by real-time customizable falloff curves.

<!-- [MEDIA PLACEHOLDER: Main v1.0 Banner / Overview GIF] -->
<!-- Replace the link below with a showcase GIF or hero image of 3A Retopology v1.0 in action inside LightWave Modeler: -->
![3A Retopology v1.0 Overview](images/overview_v1.0.gif)

---

## 📋 Table of Contents
- [Installation](#-installation)
- [Key Features in v1.0](#-key-features-in-v10)
- [Tools & Controls Guide](#-tools--controls-guide)
  - [Falloff Profiles & Curve Display](#1-falloff-profiles--curve-display)
  - [Grab Tab (Deformation)](#2-grab-tab-deformation)
  - [Smooth Tab (Relaxation)](#3-smooth-tab-relaxation)
- [Keyboard & Mouse Shortcuts](#-keyboard--mouse-shortcuts)
- [Pro Tips & Workflow Tricks](#-pro-tips--workflow-tricks)
- [Version 1.0 Release Notes](#-version-10-release-notes)

---

## 💻 Installation

1. Download **`3A_Retopology_v1.0.zip`** from the [Releases](../../releases) page.
2. Extract the `.p` plugin file (compiled for **Windows 64-bit**) into your LightWave 3D plugins directory.
3. Open **LightWave Modeler**.
4. Go to **Utilities > Plugins > Add Plugins** (or press `Alt + F11`) and select the extracted `.p` file.
5. Activate the tool and press **`n`** to open the **Numeric** panel and access all brush controls.

<!-- [MEDIA PLACEHOLDER: Installation & Numeric Panel Overview] -->
![Numeric Panel Overview](images/numeric_panel_v1.0.png)

---

## ✨ Key Features in v1.0

- **Independent Brush Memory:** The **Grab** and **Smooth** tabs store their own falloff curves and settings separately, allowing instant switching without losing your custom brush setup.
- **Crisp Real-Time Curve Preview:** Built with LightWave SDK's native XPanels `dThumbnail` control, the preview box renders clean, artifact-free falloff curves in real time as you adjust sliders or switch presets.
- **Dual-Slope Curve Shaping:** Sculpt both the outer edge (**Edge Slope**) and the core (**Center Slope**) of your brush influence independently.

---

## 🛠️ Tools & Controls Guide

### 1. Falloff Profiles & Curve Display

Both **Grab** and **Smooth** tabs include four preset falloff profiles and two slope sliders. Both brushes initialize in **Smooth** mode by default.

- **Edge Slope:** Adjusts the steepness of the curve near the outer perimeter of the brush.
- **Center Slope:** Adjusts the steepness of the curve near the center peak of the brush.

| Preset Profile | Edge Slope | Center Slope | Visual Shape & Mesh Behavior |
| :--- | :---: | :---: | :--- |
| **Smooth** *(Default)* | `0` | `0` | **Bell-shaped curve:** Smooth top and soft edges for organic, natural blending. |
| **Linear** | `50` | `50` | **Straight-sided triangle:** Constant, uniform attenuation from center to edge. |
| **Ease In** | `100` | `0` | **Rounded top, steep edges:** Strong, broad core influence with a sharp drop-off at the border. |
| **Ease Out** | `0` | `100` | **Sharp central peak, soft edges:** Pinpoint center pull with wide, gentle peripheral feathering. |

> **Note:** Moving either slider immediately updates the curve preview box and dynamically recalculates brush falloff on the mesh. In the **Grab** tab, the curve graph also visually reflects changes made to **Stiffness**.

<!-- [MEDIA PLACEHOLDER: 4 Falloff Profiles Comparison] -->
<!-- Insert a 4-panel comparison image or GIF showing Smooth, Linear, Ease In, and Ease Out curves: -->
| Smooth (`0 / 0`) | Linear (`50 / 50`) | Ease In (`100 / 0`) | Ease Out (`0 / 100`) |
| :---: | :---: | :---: | :---: |
| ![Smooth](images/curve_smooth.png) | ![Linear](images/curve_linear.png) | ![Ease In](images/curve_ease_in.png) | ![Ease Out](images/curve_ease_out.png) |

---

### 2. Grab Tab (Deformation)

The **Grab** tab is designed for directional pushing, pulling, and twisting of mesh vertices along the surface or screen plane. Its controls are organized into three clean horizontal rows separated by dividers:

| Control Group | Left Option | Right Option | Function |
| :--- | :---: | :---: | :--- |
| **Brush Resizing** | **Reset** | **Retain** | Resets the brush radius to default or retains your custom radius across sessions. |
| **Operation** | **Move** | **Twist** | **Move** translates geometry smoothly; **Twist** rotates vertices around the brush center. |
| **Falloff Mode** | **Global** | **Surface** | **Global** affects all vertices inside the 3D sphere; **Surface** respects mesh connectivity (geodesic distance). |

- **Stiffness:** Controls the rigidity of the grab deformation and updates the curve preview in real time.

<!-- [MEDIA PLACEHOLDER: Grab Tab - Move vs Twist & Global vs Surface GIF] -->
![Grab Deformation Demo](images/grab_demo.gif)

---

### 3. Smooth Tab (Relaxation)

The **Smooth** tab relaxes uneven polygon spacing while preserving underlying surface volume—ideal for cleaning up retopologized loops and organic meshes.

- **Independent Curve Settings:** Uses its own dedicated **Edge Slope**, **Center Slope**, and preset selection independently from the **Grab** tab.

<!-- [MEDIA PLACEHOLDER: Smooth Tab Topology Relaxation GIF] -->
![Smooth Relaxation Demo](images/smooth_demo.gif)

---

## ⌨️ Keyboard & Mouse Shortcuts

Speed up your sculpting and retopology workflow inside LightWave Modeler using standard interactive viewport shortcuts alongside the Numeric panel:

| Action | Shortcut / Input | Description |
| :--- | :--- | :--- |
| **Resize Brush Radius** | `Right-Click + Drag` *(RMB)* | Drag horizontally in any viewport to interactively scale the brush radius on the fly. |
| **Apply Brush Stroke** | `Left-Click + Drag` *(LMB)* | Deform (**Grab**) or relax (**Smooth**) vertices under the brush cursor. |
| **Open / Toggle Numeric Panel** | `n` | Opens or closes the Numeric panel where all v1.0 tabs, sliders, and curve previews live. |
| **Undo Last Stroke** | `Ctrl + Z` *(or `u`)* | Reverts the previous brush stroke cleanly. |
| **Drop / Deactivate Tool** | `Spacebar` *(or `Enter`)* | Commits your changes and exits the active tool. |
| **Toggle Wireframe / Shade** | `Ctrl + 1` to `Ctrl + 7` | Quickly switch viewport shading modes to inspect edge flow while smoothing. |

<!-- [MEDIA PLACEHOLDER: Viewport Shortcuts & Brush Resizing GIF] -->
![Interactive Brush Resizing](images/shortcuts_resize.gif)

---

## 💡 Pro Tips & Workflow Tricks

1. **Prevent Thin-Mesh Bleed with `Surface` Falloff:**
   When sculpting around eyelids, lips, fingers, or cloth folds, switch **Falloff Mode** from **Global** to **Surface**. *Global* uses a 3D spherical radius and can accidentally pull the opposite side of thin geometry, whereas *Surface* travels strictly along connected edges.
2. **Fix Pinched Poles Using `Twist` + `Smooth`:**
   If you encounter a star/pole vertex where edges spiral awkwardly, switch **Operation** to **Twist** in the **Grab** tab to gently counter-rotate the vertices into alignment, then switch to the **Smooth** tab with a **Smooth (`0 / 0`)** curve to equalize quad spacing.
3. **Create Custom Hybrid Curves:**
   You don't have to stick strictly to the four presets. Start from **Ease In (`100 / 0`)** and dial **Center Slope** up to `35`–`45` to build a plateau-style curve—great for moving broad facial planes or armor plates without distorting border loops.
4. **Lock Your Preferred Brush Size:**
   Set **Brush Resizing** to **Retain** when working on consistent detail passes so switching between tools or dropping the plugin doesn't reset your carefully tuned brush radius.
5. **Use `Ease Out` for Micro-Creases:**
   Set the profile to **Ease Out (`0 / 100`)** when tweaking sharp vertex peaks or corner junctions; the concentrated center pull moves the target vertex while barely disturbing neighboring edge loops.

<!-- [MEDIA PLACEHOLDER: Pro Workflow Trick Demonstration GIF] -->
![Pro Workflow Trick](images/pro_tips_workflow.gif)

---

## 📦 Version 1.0 Release Notes

- **Official v1.0 Milestone:** Promoted from v0.72 after full numerical verification and visual testing in LightWave 3D Modeler (Windows 64-bit).
- **Native XPanels Curve Rendering:** Replaced legacy drawing routines with LightWave SDK's `dThumbnail` pixel-drawing control for crisp, solid light-gray curves over a clean uniform background (eliminating stippling/dithering artifacts).
- **Refined Grab UI Layout:** Grouped **Brush Resizing**, **Operation**, and **Falloff Mode** into three side-by-side button rows separated by clean horizontal dividers.
