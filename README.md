# 3A_Retopology

3A_Retopology is an interactive retopology tool for LightWave Modeler on Windows. Keep the original model in the background as a reference and build a new polygon mesh over its surface. Place individual faces with **Mosaic**, lay out strips or rings with **Line**, sketch a network with **Pen**, then refine the result with **Edit**, **Grab**, and **Smooth**.

## Contents

- [Installation and setup](#installation-and-setup)
- [Build your first patch](#build-your-first-patch)
- [Draw](#draw)
- [Pen](#pen)
- [Edit](#edit)
- [Grab and Smooth](#grab-and-smooth)
- [Symmetry](#symmetry)
- [Layers](#layers)
- [Placement and display](#placement-and-display)
- [Keyboard and history](#keyboard-and-history)
- [Troubleshooting](#troubleshooting)

## Installation and setup

1. Extract the plugin archive to a permanent folder. In Modeler, use **Add Plug-ins** and select **3A_Retopology.p**.
2. Open **Edit Menu Layout**, search for **3A_Retopology**, and add the command to a menu of your choice.
3. Open a working copy of your object. For manual setup, put the reference mesh in a background layer and select an empty foreground layer for the new polygons. Make both layers active in their respective roles.
4. Activate **3A_Retopology** and open Modeler's **Numeric** panel. Use **Mode** to choose the active tool. The **Draw**, **Grab**, **Smooth**, and **Layer** tabs contain settings. Selecting a tab and selecting a mode are separate actions.

<img width="310" height="790" alt="Captura de ecrã 2026-12-11 145616" src="https://github.com/user-attachments/assets/de2425ae-8e23-431b-b266-c4b943ad5638" />

**Automatic setup in Pen.** If the original mesh is in Modeler layer 1, select that layer alone as foreground and clear the background selection. When you first click in Pen, the tool can prepare the layers. With an empty layer 2, it copies the reference there, checks point and polygon counts, clears the original from layer 1, and selects layer 2 as background. The first click can therefore prepare the object before you draw a stroke. If layer 2 already contains unrelated work, use manual setup.

## Build your first patch

1. Choose **Mode → Draw**, then **Draw → Mosaic**. In a shaded viewport, click four distinct positions around a small patch of the reference, following the perimeter in order. The fourth click creates a quad.
2. Start the next face on an existing corner. Follow the guide and snap back to the existing mesh to share a boundary. To finish a triangle, place three corners and press **Enter**.
3. Press **Left Arrow** for **Edit**. Drag a point with the left mouse button to adjust the outline. Right-drag an exposed edge to grow the patch by one face.
4. Press **Up Arrow** for **Smooth**. Enable **Fix Open Edges** and brush the interior to even out the spacing while preserving the outline.
5. Drop the tool, inspect the foreground mesh on its own, and save the object in Modeler.

<img width="1838" height="789" alt="Captura de ecrã 2026-12-11 145053" src="https://github.com/user-attachments/assets/52500693-0866-465b-8e68-5da157677c18" />

Throughout this guide, **LMB**, **RMB**, and **MMB** mean the left, right, and middle mouse buttons. A wheel gesture means scrolling. An MMB gesture means pressing the wheel or middle button.

## Draw

### Mosaic

Use Mosaic where the placement of each corner matters, such as the transition between a cheek and a nose. Click around the perimeter without crossing the sides. Four valid corners complete a quad automatically. For a triangle, press **Enter** after the third corner or click the first corner again. **Esc** clears an unfinished construction. Once topology exists, start from a snap target on that topology. The tool can complete corners from existing connected edges, so watch the preview before adding another point.

**Slice existing faces.** Finish the current face first. Hold **Shift** and click with **LMB** to place slice points across the patch. Inspect the preview and release **Shift** to apply the cut. Press **Esc** before releasing Shift to discard the pending slice. Use this for a cut you place by hand. For parallel cuts following a quad strip, use Edit's loop-cut gesture.

### Line

Click the reference to place the first guide point, then click farther along the intended flow. The second point establishes the first span. Continue clicking to extend the strip. Drag an existing guide point to reposition it while the line is active. Right-click away from the guide to finish it. Between point edits, **Enter** also finishes the active line. During a handle drag, **Esc** reverts that handle edit. Between drags, Esc finishes the line, so use **Undo** to reverse an earlier change.


<img width="1778" height="927" alt="Draw Line" src="https://github.com/user-attachments/assets/1a1d9053-fd74-4e5b-b93d-cd991bf0120a" />



| Control | What it changes |
| --- | --- |
| Alignment | **Center** distributes an open strip across both sides of the guide. **Right** and **Left** place it on the corresponding side relative to the drawing direction and surface normal. The length of the first span establishes the width of an open strip. |
| Segment | Number of faces across an open row or around a closed ring. Scroll to change it while drawing. The range is 1–128 for open strips and 3–128 for rings. |
| Divisions | Number of steps along each span between consecutive guide points. Increase it to add rows without adding guide points. Use **Shift + wheel** or enter a value from 1–128. |
| Auto Loop | Builds closed cross-sections through the reference and connects successive rings. Place the guide along a tubular form, such as a forearm. Segment controls the circumference and Divisions controls the spacing along its length. |

For example, choose **Auto Loop**, set **Segment** to **12** and **Divisions** to **2**, then place two guide points along a cylindrical reference. Where both cross-sections resolve, the span contains two bands of twelve quads. Drag a guide point before finishing to change where the rings pass through the reference.

## Pen

Hold **LMB** and draw directly on the reference. Release to end one stroke. Draw intersecting strokes in the same operation to define bounded regions for the new faces. For a first test, draw two roughly parallel strokes and cross both with two more strokes. Let the ends extend past the crossings so the central region is clearly enclosed.

- **Pen Stabilizer** smooths the sampled path. Increase it for long, steady curves. Reduce it for abrupt turns. The range is 0–100 and the initial setting is 50.
- **RMB near a stroke** removes the nearest eligible stroke in the current operation. Aim at the stroke itself.
- **RMB away from the strokes** finishes the group and starts a separate operation. Later strokes can then form another patch independently.
- **Shift + LMB** applies the smoothing brush to existing topology while you remain in Pen.

## Edit

Select **Edit** in Mode or press **Left Arrow**. Aim near a vertex to manipulate that point, or near the middle of an edge to manipulate the edge.

| Gesture | Action | How to use it |
| --- | --- | --- |
| LMB drag | Move point or edge | Pull a corner to reshape the faces sharing it. Drag the middle of an edge to move its endpoints together. |
| RMB drag | Extend point or edge | Start on the component and drag onto the reference. Use an exposed edge to extend the patch outward. |
| Shift + RMB drag | Extrude row | Start on an edge of a connected row and pull out a new row. Check the highlighted extent before releasing. |
| Ctrl + RMB click | Smart Bridge | Click a boundary edge of the opening. The tool traces the rim and attempts to fill it. A three-sided opening yields a triangle. An odd-sided opening can require a triangular transition. |
| Ctrl + RMB drag | Grow curved strip | Start at an eligible edge and drag along the reference. Movement changes the gesture from a bridge click into a strip that follows the drag path. |
| Ctrl + LMB click or drag | Erase faces | Click one face or sweep across several faces to remove them. Use this to reopen a patch before rebuilding its flow. |
| MMB drag | Slide existing loop | Start on an edge and move the loop along the adjacent topology. The surrounding faces determine the available slide path. |
| Shift + MMB | Insert loop cuts | Start on an edge in a quad strip. Release MMB, move to position the preview, and scroll to change the cut count. Hold **Ctrl** for centred placement. Click **LMB** to confirm. |
| Ctrl + MMB | Dissolve loop | Start on an existing loop to remove the loop and merge eligible neighbouring faces. Use it to reduce density while keeping the surrounding surface. |
| Shift + LMB drag | Smooth locally | Brush across uneven points without leaving Edit. The Smooth settings determine the result. |

## Grab and Smooth

Use **Grab** to redirect existing edge flow over the reference. Use **Smooth** to redistribute the points after drawing or editing. In either mode, drag with **LMB**, scroll to resize the brush, or use **Shift + RMB drag** to change strength. The yellow circle shows the footprint. **Shift + LMB** gives temporary access to Smooth in Pen, Edit, and Grab.

### Controls shared by both brushes

| Control | Effect |
| --- | --- |
| Brush Radius | Sets the footprint in model units. Grab and Smooth share the radius, initially **100 mm**. Use the wheel for relative changes or type a distance for a repeatable size. |
| Strength | Scales each brush's effect from 0–200. Smooth starts at 50 and Grab at 100. Lower it when a single pass moves the points too far. |
| Brush Resizing | The panel offers **Reset** and **Retain** for each brush. The tool stores the selection, but its radius calculation does not apply a different resizing rule for these choices. Use Brush Radius or the wheel for a predictable adjustment. |
| Falloff Mode | **Global** measures straight-line distance from the brush centre. **Surface** measures distance along connected mesh edges. Choose Surface when two nearby sheets should respond separately. |
| Preset | **Linear**, **Ease In**, **Ease Out**, **Smooth**, and **Custom** shape how influence changes from centre to rim. Check the curve preview when choosing a profile. |
| Center Slope / Edge Slope | Adjust the profile near the centre or the perimeter respectively, from 0–100. Use these to tune the transition between points that move strongly and points that barely move. |
| Curve preview | Displays the influence profile for the current brush. In Grab, the graph also reflects Stiffness. |

### Grab controls

- **Operation → Move** displaces the affected points in the drag direction. Start near the middle of a patch to shift several rows together.
- **Operation → Twist** rotates affected points around the brush centre and view axis. Drag horizontally to control the direction and amount of rotation.
- **Maintain Surf Detail** filters out the component of movement along the local reference normal before projecting the result onto the surface. Enable it when moving points along a curved feature.
- **Stiffness** changes how strongly the partially influenced points follow the centre. Raise it for a firmer patch or lower it for a softer transition. The initial value is 60.
- **Fix Points Out of Range** holds points beyond the footprint in place. Turn it off to let the immediately adjacent points inherit some movement from their neighbours.

### Smooth controls

- **Fix Open Edges** pins points on open boundaries during smoothing. Enable it to protect a silhouette or the rim of an unfinished patch.
- **Relax Polygons** gives connected neighbours equal weight when calculating a point's new position. With it disabled, closer neighbours carry more weight. The result is projected back onto the reference.

## Symmetry

| Command | How it works |
| --- | --- |
| X Symmetry | Enable it and click the side of the object you want to edit. The first off-centre pick establishes the working side. The tool reflects supported edits across the object's X = 0 plane and locks the opposite side against direct editing. |
| Weld Simmetry | The panel spells this **Weld Simmetry**. Enable it to snap eligible points to the centre plane and reuse nearby seam vertices as you build. Leave it off when the two sides need a split seam. |
| Back Simmetry | With X Symmetry enabled, restores the saved working side and weld state. To establish a recoverable state, choose the working side and save the object. |
| Mirror to Opposite X | Reflects existing eligible topology and strokes across the X plane. Use this after building one side. Use X Symmetry when you want subsequent edits to appear on both sides as you work. |

## Layers

**Add Layer** creates a retopology work layer, assigns the next ID and a distinct face colour, and activates it. **Layer ID** selects an existing work layer by number. These IDs organise retopology inside the tool. Modeler's foreground and background layers determine which mesh receives polygons and which supplies the reference.

Use a separate ID for a patch you want to edit independently. Switching IDs finishes an active Line, clears temporary picks and restores the selected layer's colour and editing state. Finish an unfinished Mosaic face before switching. Change **Face Color** to identify a layer by a colour of your choice.

## Placement and display

| Numeric panel control | Purpose |
| --- | --- |
| Snap Distance | Screen-space tolerance for acquiring nearby snap targets. Starts at 10 pixels. Increase it if an existing corner is hard to pick. Reduce it when closely spaced vertices compete for the same click. |
| Offset | Lifts the retopology along the reference normals. The range is 0–10 mm, initially 2 mm. Use a small value to inspect the fit and increase it when the two surfaces visually overlap. |
| No Depth | Changes depth testing for the topology overlay so occluded parts can be inspected. Front Face also affects what remains visible. |
| Face Color / Transparency | Set the active retopology layer's face colour and adjust face transparency. Higher transparency reveals more of the reference beneath the patch. |
| Point Color / Point Size | Set the colour and displayed size of vertex markers. Size ranges from 1–20. Larger markers help when locating a Line handle or Mosaic corner. |
| Edge Color / Edge Size | Set the colour and thickness of retopology edges. Thickness ranges from 1–10. |
| High Background | Despite its panel label, enabling this control hides the reference drawing in the viewport. Use it to inspect the new mesh in isolation. Disable it to see the reference again. |
| Front Face | Uses front-surface visibility when drawing the overlay. Enable it to focus on the near side. Disable it when inspecting through the reference with No Depth. |
| Wireframe | Shows reference mesh edges. This is independent of the retopology edge styling. |
| Wireframe Color / Transparency | Set the colour and transparency of the reference wire overlay. These controls become available when Wireframe is enabled. At 100 transparency the wire disappears. |
| Background Color / Transparency | Set the reference surface tint and transparency. Reduce transparency to see the silhouette more clearly. Increase it to inspect overlapping topology. |

The three controls labelled **Transparency** apply separately to retopology faces, reference wires, and the reference surface. Use the neighbouring colour control to identify the correct one.

## Keyboard and history

| Input | Result while the tool is active |
| --- | --- |
| Right Arrow | Switch to Draw. |
| Left Arrow | Switch to Edit. |
| Down Arrow | Switch to Grab. |
| Up Arrow | Switch to Smooth. Choose Pen from the Mode menu. |
| Enter / Esc | Context-sensitive confirmation or cancellation. See Mosaic and Line for their different behaviour. Esc can also cancel an active edge drag. |
| Modeler Undo / Redo | Step through edits on the active work layer. While editing a Line, its guide points and subdivision changes have their own construction history. |
| About | Open the plugin information panel. The command is also available in the Numeric panel's Actions menu where supported. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Clicking the object produces no face | Check foreground and background roles. In Mosaic, a face needs four ordered corners or three followed by Enter. When extending existing topology, begin on a snap target. In Pen, check that strokes intersect within the same group. |
| A strip wraps the wrong way or fails to form | For an open strip, check Alignment and drawing direction. For a closed strip, enable Auto Loop and place points along the length of a form with a clear cross-section. |
| A brush reaches a nearby part of the mesh | Choose Surface falloff and reduce Brush Radius. In Grab, enable Fix Points Out of Range. |
| Smart Bridge or a loop cut produces no preview | For Smart Bridge, pick an exposed rim with a continuous, unambiguous boundary. For a loop cut, start on a connected strip of quads. A branch, triangle, or open end can stop traversal. |
| One side refuses edits | Check X Symmetry. Work on the side established by the first click, or disable symmetry to edit independently. |
| The reference or its wires disappeared | Check High Background, Wireframe, and their respective transparency settings. If only back-side topology is missing, check Front Face and No Depth. |
