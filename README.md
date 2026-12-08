# Parametric Wave Wall + LED + Chamfer (3ds Max `.mzp` Plugin)
<img width="1856" height="2304" alt="Gemini_Generated_Image_fapfk5fapfk5fapf" src="https://github.com/user-attachments/assets/07676133-d4d8-4599-a419-b83defafc6e2" />

Stop modeling parametric wooden slat walls by hand — and stop wasting hours on client revisions.

**Parametric Wave Wall** is a lightweight, drag-and-drop 3ds Max plugin (`.mzp`) built for interior visualization and ArchViz workflows. Dial in wave profiles, dimensions, bevels, and hidden vertical LED backlighting in real time, then bake a clean, production-ready group with a single click.

> **[Download Latest Release (`ParametricWaveWall_v1.0.zip`)](https://github.com/brunovcglab/Parametric-Wave-Wall-3dsMax/releases/latest)**

---

## What It Does

* **Real-Time Parametric Control (mm):** Adjust Wall Width, Wall Height, Slat Thickness, Slat Gap, Min Depth, and Smoothness with Live Update.
* **3 Wave Profiles:** Switch between Diagonal, Radial, and Double Organic 3D sine waves with full control over Wave Depth, Frequency, Angle, and Phase Offset.
* **Render-Ready Topology:** Converts slats to clean Editable Poly and applies a single instanced **Quad Chamfer** modifier (`35°` min angle, Smooth Chamfers Only) — realistic edge highlights with zero shading artifacts on curved faces. Even after clicking **Bake & Group Wall**, you can select any slat and tweak the bevel across the entire wall at once.
* **Smart Hidden LED Backlight:** Adds a dark matte backing panel, offsets slats cleanly from the wall, and places exact Vertical Strips auto-centered behind the nearest slats. Automatically detects **Corona Renderer**, **V-Ray**, or **Physical Material**.
* **Safe & Undo-Friendly:** Wrapped in `undo on` and never deletes existing objects in your scene.
* **One-Click `.mzp` Installer:** Automatically installs the MacroScript and custom `24×24` / `16×16` toolbar icons.

## Installation

1. Download and unzip `ParametricWaveWall_v1.0.zip` from the [Releases](https://github.com/brunovcglab/Parametric-Wave-Wall-3dsMax/releases/latest) page.
2. Drag and drop `ParametricWaveWall.mzp` directly into your 3ds Max viewport.
3. Click **OK** on the confirmation popup — the tool window opens immediately.

### Pinning the Button to Your Main Toolbar
1. Go to `Customize -> Customize User Interface -> Toolbars`.
2. Set **Category** to `Interior Tools`.
3. Find **"Parametric Wave Wall + LED + Chamfer"** and drag it onto your Main Toolbar.
4. Restart 3ds Max **once** so the custom toolbar icon loads.

## Quick Troubleshooting

* **Can't see the script in Customize User Interface?** Close and reopen the CUI window, then look under Category: `Interior Tools`.
* **Button shows text instead of the custom icon?** Restart 3ds Max completely. If you pinned it before restarting: right-click the button -> `Edit Button Appearance` -> `Image Button` -> Group: `WaveWall`.
* **Scene Scale:** Designed to work in Millimeters (`mm`).

## Compatibility & License

* **Software:** Autodesk 3ds Max (Corona, V-Ray, and Standard/Physical materials).
* **License:** Free for personal and commercial ArchViz projects. You may use generated geometry in any client render or scene. Please do not redistribute or resell the script package itself.

---

**Questions, feedback, or more CG & TechArt workflow tools:**  
LinkedIn: https://www.linkedin.com/in/aleksei-brunov-852042271/
