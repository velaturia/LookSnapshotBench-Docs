<p align="center">
  <img src="assets/icon.png" alt="Look Snapshot Bench" width="88" />
</p>

<h1 align="center">Look Snapshot Bench — User Guide</h1>

<p align="center">
  <strong>Compare lighting moods, film grades &amp; <code>.cube</code> LUTs on locked cameras inside the Unreal Engine Level Editor.</strong><br/>
  Unreal Engine 5.8 &amp; 5.9 (Win64 · Editor-Only) · Works in Blueprint &amp; C++ Projects<br/>
  <a href="MANUAL_ZH.md">中文使用手册</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/velaturia/LookSnapshotBench-Docs/issues">Support &amp; Bug Reports</a>
</p>

---

### What This Plugin Modifies (Clear Boundaries Up Front)

Before you start, here is exactly how Look Snapshot Bench interacts with your level:
- **Preview and apply** — Selecting a preset highlights it. Enable **Preview on Selection** or use **Hold** for a temporary preview. In **Color**, hover to preview and click to apply. Applying a preset, releasing the strength slider or accepting a fit changes the level.
- **Undo & Restore Scope**: Formal lighting, fog, and grading edits register Unreal Engine undo transactions (`Ctrl+Z` / `Ctrl+Y`). **Restore Original** previews the recorded lighting scope and asks for confirmation before restoring your opening lighting parameters while keeping your current camera position.
- **New lights** — **Restore Original** previews the level with newly added point, spot and rect lights switched off. The checkbox appears only for eligible lights that are on. Clear it to see the preview with those lights on. Switching them off keeps their positions, intensities and temperatures. Cancel or close the dialog to return to your edits. Tracking starts when the plugin records the level. Streaming in existing lights does not count as adding lights. Hold Base, a fresh Original split capture and the Original shot in a batch use the default checked preview.
- **Confirming changes** — Delete, clear and overwrite dialogs focus **Cancel** by default. Updating a saved snapshot or camera also asks for confirmation. Expand **Details** to see skipped items during a restore. When a preset conflicts with a locked LUT, choose **Keep Locked Color** or **Use Preset Color**.
- **Generated Assets**: Hover/preview uses temporary textures. Formally applying a portable or film LUT writes a standard `UTexture2D` to `/Game/LookSnapshotBench/GeneratedLUTs/` (reused by content hash). **Restore Original** does not automatically delete generated LUT assets or reconstruct physically deleted actors.

---

## 1. Install & Open (30 Seconds)

1. Install **Look Snapshot Bench** to your Unreal Engine version (`5.8` or `5.9`) via **Fab / Epic Games Launcher**.
2. Open your Blueprint or C++ project, go to **Edit → Plugins**, search for **Look Snapshot Bench**, enable it, and restart Unreal Engine.
3. Open the panel from either:
   - The **Look Snapshot Bench** icon on the top **Level Editor Toolbar**, or
   - Top menu: **Window → Look Snapshot Bench**.
4. *(Optional)* Click the top-right **`...`** menu to switch between **Auto** (follows editor locale), **English**, and **中文**.

![Step 1 — Open Panel & Switch Language](assets/step01_open_and_language.png)

---

## 2. Quick Start (First Look & Comparison in 2 Minutes)

1. **Run `Check` (top-right)**
   Checks whether your loaded level has a Directional Light, Sky Light, Sky Atmosphere, Exponential Height Fog, and Post Process Volume. Missing actors are only added if you confirm, in a single undoable step.

   ![Step 2 — Scene Check Diagnostics](assets/step02_scene_check.png)

2. **Apply a Mood & Blend Strength**  
   Pick a mood in **Look → Presets**. In the wide grid, the outline follows your selection and a check mark stays on the applied preset while you browse another one. **Selected** means the mood has yet to be applied. **Preview on Selection** temporarily shows it as you browse. Double-click a preset tile, click **Apply**, or drag **Preset strength** to blend it in. Releasing the slider applies the look. **Reapply** starts the same preset over at this strength and resets its fit and manual tweaks.

   ![Step 3 — Presets Grid & Strength Blending](assets/step03_presets_and_strength.png)

3. **Run `Auto-fit` When Needed**  
   Let the exposure settle, then click **Auto-fit** below the preset controls. Use **Hold before** to check the difference. **Undo fit** is available until the next edit. Expand **Measurements & fine-tuning** for **Measure**, **Nudge**, the histogram and per-view readings. At reduced strength, readings for a blended fit are estimates.

   ![Step 4 — Auto-fit & Measurements Diagnostics](assets/step04_autofit_diagnostics.png)
4. **Compare Before & After**  
   - Press and hold **`\`** (Backslash) or hold **Hold Base** at the bottom bar to temporarily peek at the opening lighting state; release to return.
   - Toggle **Split** at the bottom bar to drag a live split-screen divider against **Original** (default left side).

---

## 3. Button & Tab Reference

| Location | Button / Tab | What It Does |
|---|---|---|
| Top Switch | **Look** | Apply lighting moods, hover-preview film grades / `.cube` LUTs, fine-tune sliders, and save level snapshots. |
| Top Switch | **Compare** | Manage locked cameras, capture repeatable Scene Versions, inspect shots with **A/B Curtain**, and export Contact Sheets. |
| Inside Look | **Presets** | 13 built-in lighting moods (3 pages by light & color), **Auto-fit**, and **Multi-view**. |
| Inside Look | **Color** | 7 built-in film color styles (hover to preview), **Import .cube**, **Lock** grade toggle, and Post Process target diagnostics. |
| Inside Look | **Tune** | Direct manual sliders for exposure, color, fog, and sun/sky adjustments with per-row and full reset. |
| Inside Look | **Snapshots** | Save lighting states per level; click to apply, hold to peek, or **Set Ref. / Update / Delete** from each row. |
| Bottom Bar | **Hold Base** (`\`) | Temporarily preview your opening level lighting while held. |
| Bottom Bar | **Set Reference** / **Hold Reference** | Keep one temporary lighting reference. Hold to preview it. Save a snapshot to keep a look for later sessions. |
| Bottom Bar | **Split** | Enable a draggable live split-screen wipe in the active viewport. |
| Bottom Bar | **`...` (Comparison options)** | **Update Reference**, **Restore Reference** (with preview), **Restore Original** (with preview), and **Split Left** (**Original** or **Reference**). |

**What each restore action changes**

**Restore Original** returns to the lighting recorded when the level opened. **Restore Reference** uses the temporary reference. In **Tune**, **Restore Level Defaults** applies saved defaults, while **Clear Saved Level Defaults** only clears your saved defaults. **Restore Color** restores the original LUT settings on the selected volume. The gallery’s **Restore Set Dressing** also applies recorded actor transforms, editor visibility and material overrides.
---

## 4. Everyday Workflows

### Workflow A: Compare Two Lighting Moods Side by Side (Reference vs. Current)
1. Apply Mood A in **Look → Presets** (and optionally run **Auto-fit**).
2. Click **Set Reference** on the bottom bar. The button changes to **Hold Reference**.
3. Apply Mood B.
4. Click the **`...` (Comparison options)** button next to **Split**, and under **Split Left** switch from **Original** to **Reference**.
5. Turn on **Split** and drag the divider across the viewport to compare Mood A (left) against Mood B (right) live. *(Switch **Split Left** back to **Original** anytime to compare against your baseline lighting.)*

![Step 5 — Set Reference & Split Left Workflow](assets/step05_reference_and_split_left.png)

### Workflow B: Balance Lighting Across Multiple Camera Angles
1. Save 2–5 **Snapshots** from different camera angles in your level (e.g., open yard, shaded alley, hero subject).
2. In **Look → Presets**, apply the mood you want to fit, then click **Multi-view**.
3. The plugin evaluates **your current camera view plus up to 5 recent distinct snapshot camera poses (up to 6 viewpoints total)** and balances exposure, grading, and fog across all of them—reading snapshot camera poses only, without overwriting your saved snapshots.

![Step 7 — Look Snapshots & Direct Tune Sliders](assets/step07_snapshots_and_tune.png)

### Workflow C: Hover-Preview Film Colors & Import `.cube` LUTs
1. Open **Look → Color**.
2. Move your cursor over the 7 built-in film cards (**Airy**, **Film Print**, **Warm Vintage**, **Teal & Orange**, **Nordic Cool**, **Soft Pastel**, **Film B&W**) to preview live on hover; move away to restore immediately.
3. Click a card to apply it and adjust intensity independently.
4. Click **Import .cube** to import external standard SDR 3D `.cube` LUTs (`2–65` size, up to `32 MB`).
5. Toggle **Lock** in the Color tab to keep your chosen LUT and intensity intact while switching lighting presets, running Auto-fit, or blending lighting strength to `0%`.

![Step 6 — Hover-Preview Film Grades, Lock & Target Diagnostics](assets/step06_film_color_and_target.png)

### Workflow D: Locked-Camera Versions, A/B Curtain & Contact Sheet Export
1. Switch to **Compare** at the top of the panel.
2. Use **Viewport → + Capture** to save a scene version at the current camera. For batches across maps, use **Cross-Level → Record Current View** or **Import Level Cameras**.
3. Capture again after editing. Click a card to select it or hold to preview. Release to return. **View** recalls the saved camera and field of view.
4. Choose **… → View Original PNG** on a card to open the original capture in your default image viewer. Use **Compare 2 Shots (A/B Curtain)** in the gallery menu to compare two saved images, including terrain or foliage changes.
5. **Compare** renders the recorded set dressing from your current view. After resizing the viewport, use **Realign** to refresh this comparison without changing the original PNG.
6. **Restore Set Dressing** previews the scope before you confirm. Ctrl+Z undoes the applied changes. Choose **Export Contact Sheet** for a labeled overview.

![Step 8 — Compare Gallery, Original PNG, A/B Curtain & Contact Sheet](assets/step08_compare_curtain_export.png)

**What Restore Set Dressing covers**

Recorded actor location, rotation, scale, temporary editor visibility, supported material overrides and lighting. Actors added within the captured scope are hidden. Deleted actors cannot be recreated. Actors in hidden levels, unloaded actors and unmatched actors are skipped. Show or load the relevant level and try again.

Landscape sculpting, foliage instances, Blueprint child component transforms and arbitrary Blueprint variables are outside the recording scope. Current-view comparisons cannot reproduce these edits. Keep a separate level backup or use version control for full recovery.

**Keeping previous versions**

Choose **… → Re-capture and Overwrite… → Save as New Version** to keep the original. Confirming an overwrite replaces the saved image, camera and set dressing. Deleting a version removes all three. Ctrl+Z cannot undo either file operation.

After **Capture All & Wipe**, click **Open A/B Curtain** to bring the latest comparison back, including when its tab opened on another monitor.

### Optional Accent Lights
- **Place lights** in **Look → Presets** adds a tagged spotlight group. You can replace, append, lock or undo the group without taking control of untagged lights.

---

## 5. Built-In Library & Shortcuts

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

### 7 Built-In Film Color Grades
`Airy` · `Film Print` · `Warm Vintage` · `Teal & Orange` · `Nordic Cool` · `Soft Pastel` · `Film B&W`

### Keyboard Shortcuts
- Hold **`\`** (Backslash): Temporarily peek original lighting (`Hold Base`) while panel is open
- **`Esc`** while dragging a slider: Cancel active slider drag
- **`Ctrl+Z` / `Ctrl+Y`**: Undo / Redo

---

## 6. Troubleshooting & Safe Uninstallation

**Film color looks weaker than expected—or "Film B&W" still shows color**  
Check the **Post Process target bar** inside `Look → Color`:
1. Your Post Process Volume may have **Blend Weight** below `1.0`.
2. Your volume may be **Local (bounded)** instead of `Infinite Extent (Unbound)`.
3. Your level may have an upper-layer **Post Process Material** (e.g., a cel-shader) modifying final colors.

**Auto-fit looks slightly bright or dark immediately after moving the camera**  
Wait ~1 second after stopping camera motion so Lumen GI and Auto Exposure converge, then run **Auto-fit** again.

**Migrating presets, cameras, and snapshots to another project**  
Use top-right **`...`** → **Back up editable looks** to export a portable backup folder, then **`...`** → **Review and import backup** in the destination project. Imports preview conflicts and missing references before writing and keep existing data intact if canceled or failed.

![Step 9 — Restore Previews & Portable Backup / Import](assets/step09_restore_preview_and_backup.png)

**`.cube` file failed to import**  
Verify that the file is a valid 3D `.cube` LUT (`LUT_3D_SIZE` `2–65`, max `32 MB`). 1D-only LUTs or malformed files are rejected without altering your active look.

**Uninstalling cleanly**  
1. Open **Edit → Plugins**, disable **Look Snapshot Bench**, and restart Unreal Engine.
2. *(Optional)* Remove `<Project>/Saved/LookSnapshotBench/` if you no longer need local snapshots, backups, or exports.
3. *(Important)* If your level's Post Process Volume still references a LUT under `/Game/LookSnapshotBench/GeneratedLUTs/`, keep that texture asset (or clear/replace the volume's LUT reference first) before deleting `/Game/LookSnapshotBench/`.

---

## 7. Technical Notes & Scope Boundaries

- **Editor-Only Module**: The `LookSnapshotBench` editor module is not linked into your game. Unreal Engine may package its plugin descriptor and filter configuration, so you may still see the plugin name in startup logs. Standard `UTexture2D` LUT assets already assigned to your level's Post Process Volume continue working in packaged games without the plugin.
- **Data Locations**:
  - `<Project>/Saved/LookSnapshotBench/` — Custom presets (`Presets/`), film LUT cache (`Film/`), snapshots, camera library, gallery, and exports.
  - `/Game/LookSnapshotBench/GeneratedLUTs/` — Persistent `UTexture2D` LUT assets created only upon formal LUT application (deduplicated by content hash).
- **`.cube` Pipeline**: Built-in original ASC CDL grades and imported `.cube` files are evaluated via Unreal Engine's built-in `OpenColorIOWrapper` (tetrahedral sampling into a `256×16` UE LUT texture). Designed for display-referred SDR creative look LUTs; does not auto-detect camera Log or perform HDR display conversion.
- **Loaded Actors & Deletion Boundaries**: Scene Check, lighting edits, and **Restore Set Dressing** operate on **currently loaded** actors (including loaded cells in World Partition) and cannot reconstruct physically deleted actors.
- **Demo scenes** — The environments in the gallery and video are shown for demonstration only. The plugin does not include these scenes.
- **AI disclosure** — AI tools assisted with parts of the C++ editor code, the 13 Mood concept thumbnails and the plugin icon. The promotional video uses a Google Flow Music score. Its soundtrack is separate from the plugin.

---

## Support

Need help or found an issue? Open a ticket on [GitHub Issues](https://github.com/velaturia/LookSnapshotBench-Docs/issues) with your Unreal Engine version (`5.8` / `5.9`) and steps to reproduce.
