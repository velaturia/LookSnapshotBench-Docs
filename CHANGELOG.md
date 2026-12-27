<a name="changelog"></a>

# LightShift · Changelog

<a name="v100--initial-fab-release"></a>

## v1.0.0

- **Backup import** — Fixed a false conflict when restoring a backup to the same level. Matching files are skipped, missing files are restored and a conflicting file stops the whole import before any write. Per-volume grading defaults are preserved.
- **备份导入**　修复同关卡回导误报。相同文件跳过，缺失文件补回，真实冲突会在写入前中止整次导入。保留各后期体积的调色默认值。

- **LightShift** — The internal module, project data folders and documentation URLs retain the identifier `LookSnapshotBench`.

- **Dual-Workbench Editor UI**: Unified **Look** and **Compare** tabs with instant **English / 中文 / Auto** UI switching.
- **13 Built-In Lighting Moods**: Organized into 3 uniform 3-column pages by light and color with `0%–100%` strength blending and double-click to apply. The wide grid marks the applied preset while you browse. The local light list updates as lights are added or removed and when levels change.
- **Calibration** — Use **Auto-fit** or **Multi-view** for up to six views. Expand **Measurements & fine-tuning** to inspect the histogram and clipping data. **Reapply** distinguishes resetting a preset from applying it for the first time.
- **Film Color Grading & `.cube` LUTs**: 7 built-in original OCIO ASC CDL film styles with hover-to-preview, external SDR 3D `.cube` import (`2–65` size, up to `32 MB`), **Lock** grade persistence, and Post Process Volume target diagnostics.
- **Restore Original** previews an optional switch-off for newly added local lights. Restore details expand when items are skipped. Saved camera and snapshot updates ask before overwriting, and grading conflicts name both color choices.
- **Compare & Review Tools**: Locked-camera library, **Restore Set Dressing** with scope previews, **View Original PNG**, overwrite and deletion safeguards, Hold Base (`\`), Set Reference, live viewport Split (**Split Left**: Original or Reference), dedicated **A/B Curtain Compare** window, and **Contact Sheet** export.
- **Safety & Portability**: Scene Check assistant, opt-in managed accent light groups, portable JSON backup/import, preview-before-restore dialogs, and an editor module that stays out of the game executable. Unreal Engine may retain the plugin descriptor and filter settings.
- **Engine Support**: Unreal Engine 5.8 and Unreal Engine 5.9 (Win64 Editor).
