<p align="center">
  <img src="assets/icon.png" alt="Look Snapshot Bench" width="88" />
</p>

<h1 align="center">Look Snapshot Bench — User Guide</h1>

<p align="center">
  <strong>Fast lighting looks, hover-preview film colors &amp; <code>.cube</code> LUTs, and side-by-side comparison for Unreal Engine.</strong><br/>
  Unreal Engine 5.8 &amp; 5.9 (Win64 · Editor-Only) · Works in Blueprint &amp; C++ Projects<br/>
  <a href="MANUAL_ZH.md">中文使用手册</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/velaturia/LookSnapshotBench-Docs/issues">Support &amp; Bug Reports</a>
</p>

---

### Relax — You Can't Break Your Level

Before you click anything, three promises so you can experiment freely:
- **Looking is free**: Clicking thumbnails or hovering over film colors never permanently changes your map.
- **Everything has Undo**: Every formal change supports standard `Ctrl+Z` / `Ctrl+Y`.
- **One-click escape hatch**: Click **Restore Original** anytime to jump straight back to how your level looked when you opened it.

---

## 1. Install & Open (30 Seconds)

1. Install **Look Snapshot Bench** to your Unreal Engine version (`5.8` or `5.9`) via **Fab / Epic Games Launcher**.
2. Open your Blueprint or C++ project, go to **Edit → Plugins**, search for **Look Snapshot Bench**, enable it, and restart Unreal Engine.
3. Open the workspace from either:
   - The **Look Snapshot Bench** icon on the top **Level Editor Toolbar**, or
   - Top menu: **Window → Look Snapshot Bench**.
4. *(Optional)* Click the top-right **`...`** menu to switch between **Auto** (follows editor locale), **English**, and **中文** anytime.

---

## 2. Your First Great Look in 2 Minutes

Follow these 4 steps once and you'll know 80% of the plugin:

1. **Click `Scene Check` (top-right)**  
   Not sure if your level has a Sky Light, Fog, or Post Process Volume? **Scene Check** checks for you in one click. If anything is missing, it offers to add it safely (and you can undo it with `Ctrl+Z`).
2. **Pick a mood & dial the strength**  
   Stay in **Look → Presets**, pick any of the 13 built-in moods, and click **Apply**. Drag the **Preset Strength** slider (`0%–100%`) to mix between your original level and the new mood—even `40%–65%` often looks amazing.
3. **Click `Auto-fit` if it feels too dark or bright**  
   Wait about 1 second after moving your camera so Unreal's lighting settles, then click **Auto-fit**. The plugin automatically adjusts exposure, shadows, and fog to match *your* scene.
4. **Peek at Before & After**  
   Press and hold the **`\`** (Backslash) key—or hold the **Hold Base** button at the bottom—to instantly see your original level. Let go to bounce right back.

---

## 3. Plain-English Button Map

| Where | Button / Tab | What It Does |
|---|---|---|
| Top Switch | **Look** | Change lighting moods, add film colors, tweak sliders, and save favorite looks. |
| Top Switch | **Compare** | Lock camera angles, take clean shots of different versions, wipe A/B, and export review sheets. |
| Inside Look | **Presets** | 13 built-in lighting atmospheres (grouped into 3 pages) + **Auto-fit** to match your map. |
| Inside Look | **Color** | 7 built-in film color styles (hover to preview!) + import your own `.cube` LUT files. |
| Inside Look | **Tune** | Simple manual sliders if you want to nudge brightness, color temperature, or fog yourself. |
| Inside Look | **Snapshots** | Your saved lighting favorites for this level—click to jump between them anytime. |
| Bottom Bar | **Hold Base** (`\`) | Hold down to peek at your original level; let go to come back. |
| Bottom Bar | **+ Pin Node** / **Hold Node** | Pin a look you like as "Option A", try something else as "Option B", then compare them. |
| Bottom Bar | **Split** | Turn on a draggable live split-screen line right inside the Unreal viewport. |
| Bottom Bar | **`...` → Restore Original** | Reset everything cleanly back to how the level looked when you opened it. |

---

## 4. Everyday Recipes (Follow-Along Workflows)

### Recipe A: Try 3 Different Moods and Compare Them
1. Apply Mood #1 in **Look → Presets** (and optionally click **Auto-fit**).
2. Click **+ Pin Node** at the bottom bar to bookmark Mood #1.
3. Apply Mood #2. Now click **Split** at the bottom bar and drag the divider across the viewport to compare Mood #1 vs. Mood #2 live.
4. Want to keep both? Go to **Look → Snapshots** and save each one—click any row later to switch instantly.

### Recipe B: A Preset Looks Great in One Corner, Too Dark Somewhere Else
1. Save 2–5 **Snapshots** from different spots in your level (e.g., outdoors, shaded alley, hero landmark).
2. In **Look → Presets**, click **Fit snapshots** instead of single-view **Auto-fit**.
3. The plugin evaluates all your saved camera spots at once and balances the lighting across the whole level—without overwriting your saved snapshots.

### Recipe C: Keep Your Lighting, Just Add Film Colors or Your Own `.cube` LUT
1. Open **Look → Color**.
2. Move your mouse over the 7 built-in film cards (**Airy**, **Film Print**, **Warm Vintage**, **Teal & Orange**, **Nordic Cool**, **Soft Pastel**, **Film B&W**). Your viewport updates **just on hover**—move away and nothing changed.
3. Click a card to apply it, and drag the intensity slider to taste.
4. Have `.cube` LUTs from DaVinci Resolve or Photoshop? Click **Import .cube**, pick your file, and click its card to apply.
5. **Pro tip**: Turn on **Lock** in the Color tab to keep your film grade locked while testing different lighting presets.

### Recipe D: Clean Before/After Shots or Review Sheets for Your Team / Client
1. Switch to the **Compare** tab at the top.
2. Save your favorite camera angle (or click **Import Level Cameras** to reuse cameras already in your map).
3. Capture two or more **Scene Versions** (each version remembers lighting—and even object positions, visibility, or material swaps if you changed them).
4. Pick any two shots and open **Compare 2 Shots (A/B Curtain)** for a clean draggable wipe window, or click **Export Contact Sheet** to generate a labeled comparison image ready to share.

### Optional Extras (Strictly Opt-In)
- **Need dramatic light shafts?** Expand **Place lights** inside `Look → Presets` to drop a movable accent spotlight pair ~5 m in front of your camera. Switching presets manages these tagged lights cleanly and **never touches your own hand-placed lights**.
- **Testing materials under new light?** Expand the collapsed **Surface Material** helper to create an editable prototype material—it never overwrites meshes in your scene.

---

## 5. Built-In Library Quick Reference

### 13 Lighting Moods (Grouped into 3 Pages by Light & Color)
| Page | Name | Vibe | Page | Name | Vibe |
|---|---|---|---|---|---|
| **P1** | **Clean Gallery** | Neutral bright gallery light | **P2** | **Dune Dusk** | Warm gold ridge & cool twilight |
| **P1** | **Sunny Day** | Clear bright daylight | **P2** | **Night Fog** | Dramatic warm beam in night mist |
| **P1** | **Alpine Sun** | Bright mountain snow sunbeams | **P2** | **Crimson Haze** | Sleek crimson architectural glow |
| **P1** | **Misty Overcast** | Soft moody overcast hills | **P3** | **Rainy Night** | Moody emerald rain-night cinema |
| **P1** | **Quiet Lake** | Calm cool lakeside fog | **P3** | **Moonlit Snow** | Dreamy moonlit winter courtyard |
| **P1** | **Sea Cave** | Cool coastal cave daylight | **P3** | **Blue Hour** | Deep twilight snow woods |
| **P2** | **Sunset Haze** | Golden backlit evening mist | | | |

> **Preview Switch**: At the top of `Look → Presets`, switch cards anytime between **Mood** (AI concept cards), **Applied** (direct in-engine sample), and **Fitted** (auto-fit in-engine sample). Preview mode only changes the thumbnails and never edits your level.

### 7 Film Color Grades
`Airy` · `Film Print` · `Warm Vintage` · `Teal & Orange` · `Nordic Cool` · `Soft Pastel` · `Film B&W`

### Handy Shortcuts
- Hold **`\`** (Backslash): Peek original level (`Hold Base`)
- **`Esc`** while dragging a slider: Cancel that drag
- **`Ctrl+Z` / `Ctrl+Y`**: Undo / Redo

---

## 6. Quick Fixes & Common Questions

**My film color looks weak—or "Film B&W" still shows color!**  
Look at the **Post Process target bar** inside `Look → Color`. Usually one of three things is happening, and the bar will tell you which one:
1. Your Post Process Volume has **Blend Weight** below `1.0`.
2. Your volume is **Local (bounded)** instead of covering the whole level (`Infinite Extent`).
3. Your level uses a stylized **Post Process Material** (like a cel-shader) running on top of standard color grading.

**Auto-fit looked slightly too bright/dark right after I flew the camera somewhere new.**  
Give Unreal ~1 second after stopping the camera so Lumen and Auto Exposure finish settling, then click **Auto-fit** again.

**How do I move my saved presets, cameras, and snapshots to another UE project?**  
Click the top-right **`...`** menu → **Back up editable looks** to save a portable backup folder. In your new project, click **`...`** → **Review and import backup** to preview what will be imported before anything is written.

**My `.cube` LUT wouldn't import.**  
Make sure it's a standard 3D `.cube` file (cube size `2–65`, under `32 MB`). 1D-only LUTs or damaged files are safely skipped without affecting your scene.

**How do I uninstall cleanly?**  
1. Go to **Edit → Plugins**, disable **Look Snapshot Bench**, and restart Unreal Engine.
2. *(Optional)* Delete `<YourProject>/Saved/LookSnapshotBench/` if you no longer need local snapshots or exported contact sheets.
3. *(Tip)* If your level still uses a film LUT you formally applied, keep `/Game/LookSnapshotBench/GeneratedLUTs/` (or clear the LUT in your Post Process Volume first) so your final game keeps its exact color grade.

---

## 7. Technical Notes & Boundaries

- **Zero Packaged Game Overhead**: `LookSnapshotBench` is an **Editor-only** module (`Type: Editor`) and is automatically excluded from packaged game builds.
- **Where Files Live**:
  - `<Project>/Saved/LookSnapshotBench/` — Local custom presets (`Presets/`), film cache (`Film/`), snapshots, cameras, compare basket, and exports.
  - `/Game/LookSnapshotBench/GeneratedLUTs/` — Standard `UTexture2D` LUT assets created *only* when you formally apply a portable/film LUT to a persistent level (deduplicated by content hash; hover previews use transient textures only).
  - `/Game/LookSnapshotBench/StyleSurfaces/` — Created *only* if you explicitly click the optional surface material helper.
- **`.cube` Color Pipeline**: Built-in film grades (original ASC CDL) and imported `.cube` files are sampled through Unreal Engine's built-in `OpenColorIOWrapper` (tetrahedral sampling into a standard `256×16` UE LUT strip). Intended for display-referred SDR creative look LUTs; does not auto-decode camera Log or perform HDR display transforms.
- **Restore & World Partition Limits**: Snapshots and Scene Versions restore properties on **currently loaded** actors and cannot recreate actors that have been physically deleted from the level. Restoring a Scene Version always previews affected actor counts first and commits as a single undoable transaction.
- **Showcase Notice**: 3D environments shown in Fab gallery images and showcase videos are used solely for visual demonstration and are not included in this plugin package.

---

## Support

Need help, spotted a bug, or have a feature suggestion?  
Open an issue on [GitHub Issues](https://github.com/velaturia/LookSnapshotBench-Docs/issues) with your Unreal Engine version (`5.8` / `5.9`) and a short description of what happened.
