<img src="https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/icon.png" alt="LightShift" width="80" />

<a name="look-snapshot-bench--user-guide"></a>

# LightShift · User Guide

Lighting Presets, A/B Compare & LUTs · velaturia · v1.0.0 · UE 5.8 / 5.9

[中文](MANUAL_ZH.md) · [Changelog](CHANGELOG.md) · [Support](https://github.com/velaturia/LookSnapshotBench-Docs/issues)

[Enable](#enable) · [Open](#open) · [Back up and import](#backup) · [FAQ](#faq) · [Restore limits](#scope)

[Download the illustrated guide (ZIP)](https://github.com/velaturia/LookSnapshotBench-Docs/archive/refs/heads/main.zip) · Extract the archive and open [Guide.html](Guide.html) to view every step and screenshot offline. Keep the assets folder alongside it.

This guide starts with LightShift installed in Unreal Editor on Win64. For a Fab installation, the engine version must match your project (5.8 or 5.9). Blueprint-only projects need a matching precompiled build. I1–I5 show how to enable LightShift. If it’s already enabled, start at 01.

Screenshots show UE 5.9. Gray bars hide local paths and file IDs. The example LUT WarmCinema.cube is not included.

Back up the project and save the current level (Ctrl+S). Saving a look, capturing a scene, saving level defaults, cross-level capture, backup and import require a saved level. A reference is temporary. A snapshot records lighting and camera pose. Scene captures also keep the original PNG and set dressing. Restore cannot recover deleted actors or overwritten files.

<a name="enable"></a>
<a name="1-install--open-30-seconds"></a>

## 0. Enable the plugin

**I1**　In the Level Editor, click **Edit** on the top menu bar. Look near the bottom of the menu for Plugins.

![I1 · Edit](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI1.png)

**I2**　Choose **Plugins**. The Plugins browser opens with a search field at the top.

![I2 · Plugins](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI2.png)

**I3**　Type **LightShift** in the search field. Look for the sun and moon icon and the publisher velaturia.

![I3 · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI3.png)

**I4**　Tick the box to the left of **LightShift**. A restart prompt appears at the bottom. If already checked, skip to 01.

![I4 · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI4.png)

**I5**　With your work saved, click **Restart Now**. When Unreal Editor reopens, look for LightShift on the toolbar.

![I5 · Restart Now](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI5.png)

<a name="open"></a>
<a name="2-quick-start-first-look--comparison-in-2-minutes"></a>

## 1. Open the panel and check the level

**01**　Click **LightShift** on the Level Editor toolbar. The dockable LightShift panel contains Look and Compare. If the panel is open, skip to 02.

![01 · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01.png)

**01a**　If the toolbar button is hidden, click **Window** on the menu bar. The menu lists the available panels.

![01a · Window](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01a.png)

**01b**　Choose **LightShift**. This opens the same panel as the toolbar button.

![01b · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01b.png)

**02**　Click the **…** beside **Check** at the top right. The workspace menu opens.

![02 · Click the … beside Check at the top right](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step02.png)

**03**　To change the interface language, click **Language**. Each click cycles between Auto, English and Chinese. Auto follows the editor.

![03 · Language](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step03.png)

**04**　Click **Check** to see the light, sky, atmosphere, fog and post-process actors in the loaded area. Actors in unloaded areas may appear missing.

![04 · Check](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step04.png)

**04a**　Select only the missing actors you need. Four are missing in this example. The button below becomes available. If the scene is complete, skip to 06.

![04a · Select only the missing actors you need](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step04a.png)

**05**　Click **Add selected actors**. The checked actors are added to the current level as a single undoable edit.

![05 · Add selected actors](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step05.png)

<a name="4-everyday-workflows"></a>

## 2. Light the scene

**06**　Click **Look** at the top. Its four tabs appear underneath.

![06 · Look](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step06.png)

**07**　Click **Presets**. The lighting cards and page controls appear.

![07 · Presets](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step07.png)

**07a**　If you see just one preset, drag the left edge of the right dock to the left until you see the grid. Already in grid view? Go to 08.

![07a · If you see just one preset, drag the left edge of the right do](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step07a.png)

**08**　From page 1 of the wide grid, click **▶** to reach page 2. Look for **Sunset Haze**. In a narrow single-card layout the arrows step through individual presets.

![08 · ▶](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step08.png)

**09**　Double-click **Sunset Haze**. The viewport changes and a check appears on the applied card. A single click only selects by default.

![09 · Sunset Haze](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step09.png)

**10**　Drag **Preset strength**. The view blends from 0% to 100%. Release to apply, or press Esc during the drag to cancel. Golden Haze is the source label for Sunset Haze. Keep the same preset.

![10 · Preset strength](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step10.png)

**11**　Once exposure settles, click **Auto-fit**. It adjusts this view. Reapply resets the fit and manual tweaks at the current strength.

![11 · Auto-fit](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step11.png)

**12**　Hold **Hold before** to see the pre-fit lighting. Release to return. Undo fit remains available until the next edit.

![12 · Hold before](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step12.png)

**13**　Expand **Measurements & fine-tuning**. The 16-bin histogram and clipping readings appear. At reduced strength, blended readings are estimates.

![13 · Measurements & fine-tuning](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step13.png)

<a name="workflow-a-compare-two-lighting-moods-side-by-side-reference-vs-current"></a>

## 3. Compare sunset and rain

**14**　With the sunset applied, click **Set Reference** on the bottom bar. It changes to Hold Reference. To replace a previous reference, use Update Reference in the comparison menu.

![14 · Set Reference](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step14.png)

**15**　Click **▶** once more in the wide preset grid. Page 3 contains **Rainy Night**.

![15 · ▶](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step15.png)

**16**　Double-click **Rainy Night**. The current look changes while the sunset stays in the reference slot.

![16 · Rainy Night](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step16.png)

**17**　Click the bottom **…** next to Split. The comparison menu includes **Split Left**.

![17 · Click the bottom … next to Split](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step17.png)

**18**　Under **Split Left**, choose **Reference**. The left image will use the saved sunset. The screenshot shows the menu before switching.

![18 · Split Left](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step18.png)

**19**　Click **Split**. A vertical divider appears in the viewport.

![19 · Split](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step19.png)

**20**　Drag the white handle. The left side shows your reference and the right side shows the current look.

![20 · Drag the white handle](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step20.png)

**21**　Click **Exit Split** above the viewport. The current view fills the viewport again.

![21 · Exit Split](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step21.png)

<a name="workflow-b-balance-lighting-across-multiple-camera-angles"></a>

## 4. Save a look and fit several angles

**22**　In **Look**, click **Snapshots**. A name field and saved looks appear.

![22 · Look](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step22.png)

**23**　Type a name such as **Rainy Night 01** into the name field. The next snapshot uses this name.

![23 · Rainy Night 01](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step23.png)

**24**　Click **Save Look** in a saved level. This stores the lighting and camera pose. The button stays disabled for a new level until its first save (Ctrl+S).

![24 · Save Look](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step24.png)

**24a**　Check the name of the new snapshot in the list. Repeat 23–24 at other angles to include more viewpoints in the fit.

![24a · Check the name of the new snapshot in the list](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step24a.png)

**25**　Return to **Presets**. The calibration controls are below the current preset.

![25 · Presets](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step25.png)

**26**　Click **Multi-view**. It evaluates the current camera and up to five recent distinct snapshot poses, six views in total at most. It leaves the saved snapshots intact. Film Rain Night is the source label for Rainy Night.

![26 · Multi-view](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step26.png)

**27**　For manual adjustments, click **Tune**. The panel shows direct controls for lighting, fog and exposure.

![27 · Tune](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step27.png)

**28**　Drag **Fog Density** to adjust the haze. Release to commit the change.

![28 · Fog Density](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step28.png)

<a name="workflow-c-hover-preview-film-colors--import-cube-luts"></a>

## 5. Preview grades and import a LUT

**29**　In **Look**, click **Color**. The film cards and target Post Process Volume appear.

![29 · Look](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step29.png)

**30**　Hover over **Airy**. The viewport previews the grade. Moving off the card ends the preview.

![30 · Airy](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step30.png)

**31**　Click **Airy** to apply it. A film LUT applied to the level creates or reuses a texture asset.

![31 · Airy](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step31.png)

**32**　Drag **LUT strength**. The grade changes independently of the lighting preset strength.

![32 · LUT strength](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step32.png)

**33**　Check that **Lock** is highlighted. Leave it on to keep the grade and intensity when switching lighting. If prompted, Keep Locked Color retains your current grade.

![33 · Lock](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step33.png)

**34**　Click **Import .cube** to open the file picker. If you have no LUT of your own, skip to 35.

![34 · Import .cube](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34.png)

**34a**　Select an SDR 3D **.cube** file. This example uses WarmCinema.cube. The selected name appears in the file name field.

![34a · .cube](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34a.png)

**34b**　Click **Open**. After import, a new card named after the file appears in Color. Importing alone leaves the viewport unchanged.

![34b · Open](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34b.png)

**34c**　Click the new **WarmCinema** card to apply it in place of the previous grade. Applying it creates or reuses a LUT texture in your project.

![34c · WarmCinema](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34c.png)

**34d**　Check for the teal selection border. **WarmCinema** has replaced Airy and the viewport on the left shows the result.

![34d · WarmCinema](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34d.png)

<a name="workflow-d-locked-camera-versions-ab-curtain--contact-sheet-export"></a>

## 6. Capture, compare and export

**35**　Click **Compare** at the top. The camera and gallery controls replace the lighting tools.

![35 · Compare](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step35.png)

**36**　Choose **Viewport**. The current level’s gallery appears.

![36 · Viewport](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step36.png)

**37**　Click **+ Capture** in a saved level. A card stores the original image, camera and recorded scene state. The button stays disabled until the first level save (Ctrl+S).

![37 · + Capture](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step37.png)

**38**　After a lighting or set change, click **+ Capture** again from the same angle. The block on the left was raised in this example. You now have V1 and V2.

![38 · + Capture](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step38.png)

**39**　Click the gallery **…** alongside Ghost. This menu acts on the gallery, unlike the **…** on an individual card.

![39 · Click the gallery … alongside Ghost](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step39.png)

**40**　Choose **Compare 2 Shots (A/B Curtain)**. The A/B Curtain tab opens with the two original images.

![40 · Compare 2 Shots (A/B Curtain)](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step40.png)

**41**　Drag the center handle to inspect the same part of both shots. Left A and Right B identify the versions.

![41 · Drag the center handle to inspect the same part of both shots](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step41.png)

**41a**　Close the **A/B Curtain** tab using its ×. Your Compare panel and gallery stay available.

![41a · A/B Curtain](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step41a.png)

**42**　Back in the Compare panel, open the gallery **…** again. Export is under the curtain command.

![42 · Back in the Compare panel, open the gallery … again](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step42.png)

**43**　Choose **Export Contact Sheet**. The plugin writes a labeled PNG of the gallery.

![43 · Export Contact Sheet](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step43.png)

## 7. Preview a restore

**44**　On a version card, click **Restore Set Dressing**. The preview lists the affected scope before you confirm.

![44 · Restore Set Dressing](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step44.png)

**45**　If items were skipped, expand **Details**. Two actors are unmatched in this example. Restoring set dressing cannot recreate deleted actors.

![45 · Details](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step45.png)

**46**　For this walkthrough, click **Cancel**. The preview closes and you keep your edits. The blue confirmation button would apply the recorded scope.

![46 · Cancel](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step46.png)

**47**　Click **Look** to return to lighting controls. The comparison bar appears at the bottom.

![47 · Look](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step47.png)

**48**　Click **…** beside Split. The menu contains the two lighting restore commands.

![48 · Click … beside Split](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step48.png)

**49**　Choose **Restore Original**. The preview shows the recorded opening lighting from your current camera.

![49 · Restore Original](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step49.png)

**50**　To keep new lights on, clear the **Also turn off…** option. The preview updates. In the example it is still checked, so the three new lights will turn off and remain in the level.

![50 · Also turn off…](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step50.png)

**51**　Click **Restore Original** only if the preview looks right. The camera stays put and the opening lighting returns. The example has switch-off enabled. Cancel keeps your edits.

![51 · Restore Original](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step51.png)

<a name="backup"></a>

## 8. Back up and import

**52**　In a saved source level, open the upper-right **…** menu to see the backup tools. New levels must be saved first (Ctrl+S).

![52 · In a saved source level, open the upper-right … menu to see th](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step52.png)

**53**　Choose **Back up editable looks**. A folder picker opens for the destination.

![53 · Back up editable looks](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53.png)

**53a**　Choose a writable folder outside `<Project>/Saved/LookSnapshotBench/`. The example uses **Backups**.

![53a · Backups](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53a.png)

**53b**　Click **Select Folder**. The plugin creates a new `LookBackup_<Map>_<ID>` subfolder here.

![53b · Select Folder](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53b.png)

**53c**　Note the **LookBackup_…** path in the completion message. This subfolder contains `LookBackup.json`. Keep the whole directory together when transferring it.

![53c · LookBackup_…](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53c.png)

**53d**　Click **Close** to return to the panel. The backup is already on disk.

![53d · Close](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53d.png)

**53e**　Check that the backup folder contains **LookBackup.json**. Windows may hide the extension and show LookBackup. This example also contains Compare and Snapshots.

![53e · LookBackup.json](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53e.png)

**54**　In the saved destination level, open the upper-right **…**. A new level needs its first save (Ctrl+S) before import.

![54 · In the saved destination level, open the upper-right …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step54.png)

**55**　Choose **Review and import backup**. The folder picker asks which backup to read.

![55 · Review and import backup](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55.png)

**55a**　Select the **LookBackup_…** subfolder that directly contains `LookBackup.json`. The parent Backups folder is one level too high.

![55a · LookBackup_…](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55a.png)

**55b**　Click **Select Folder**. The plugin verifies hashes, external assets and conflicts. Files that match after validation are skipped. Missing assets or conflicts stop the import. Follow just one of 55c, 55d or 55e below.

![55b · Select Folder](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55b.png)

**55c**　**Same level path** — Check the preview, then click **Import**. On the same level, LightShift skips identical files after validation and restores only missing files. Here it checks 3 external references, skips 5 identical files and restores 1 missing snapshot. The blue button cancels the import.

![55c · Same level path](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55c.png)

**55d**　**Different level path** — Review the level mapping and unmatched actors. Click **Rebind and Import** only if it looks right. The two unmatched actors here cannot be recreated. A World Partition actor GUID mismatch stops the import.

![55d · Different level path](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55d.png)

**55e**　**If a conflict appears**, click **Close**. Here a local exposure edit changed the scene record. The entire import stops before writing anything. Existing files remain untouched and the missing snapshot stays missing. Keep the local files. Back up the destination before checking the reported path.

![55e · If a conflict appears](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55e.png)

The backup includes level snapshots, defaults, the level gallery, shared cameras and custom presets. Exported images, temporary references and external UE assets are excluded. Import only adds new files under `<Project>/Saved/LookSnapshotBench/`. Existing files and the open level remain unchanged.

<a name="scope"></a>
<a name="what-this-plugin-modifies-clear-boundaries-up-front"></a>
<a name="restore-original-returns-to-the-lighting-recorded-when-the-level-opened-restore-reference-uses-the-temporary-reference-in-tune-restore-level-defaults-applies-saved-defaults-while-clear-saved-level-defaults-only-clears-your-saved-defaults-restore-color-restores-the-original-lut-settings-on-the-selected-volume-the-gallerys-restore-set-dressing-also-applies-recorded-actor-transforms-editor-visibility-and-material-overrides"></a>

## What gets saved and restored

**A lighting reference lasts for the current session.** Hold Base or the backslash key temporarily shows the opening lighting. Restore Reference previews the temporary reference. Restore Color returns the selected volume to its original LUT settings. In Tune, Restore Level Defaults applies saved values. Clear Saved Level Defaults removes the saved defaults only.

**Restore Original** keeps the camera in place. The optional switch-off covers point, spot and rect lights added after recording began that are still on. It preserves their transforms and settings. Streaming in an existing light does not count as adding one. Hold Base, a fresh Original split and the Original batch shot use the default checked preview.

**Restore Set Dressing** covers recorded actor location, rotation, scale, temporary editor visibility, supported material overrides and lighting. It hides later additions within the captured scope. Hidden levels, unloaded cells and unmatched actors are skipped. Deleted actors cannot be recreated.

**Original PNG or current view?** A/B Curtain compares the saved PNGs. Compare renders supported recorded changes from the current camera. Realign refreshes that comparison after a viewport resize. Landscape edits, foliage instances, Blueprint child component transforms and arbitrary Blueprint variables cannot be restored or reproduced in the current view. Use the original images to review those differences.

**Undo and files** — Ctrl+Z covers supported lighting edits and confirmed set dressing changes. Save as New Version preserves the old shot. Overwrite replaces the image, camera and scene record. Delete removes them. Neither file operation can be undone with Ctrl+Z. A look backup does not replace a project backup.

<a name="optional-accent-lights"></a>

**More controls** — Snapshot rows support apply, hold to preview, Set Ref., update and delete. Capture All & Wipe compares a batch. Open A/B Curtain reopens the latest comparison. View recalls a version’s camera and field of view. Cross-Level supports Record Current View and Import Level Cameras. Place lights lets you replace, append, lock or undo a tagged spotlight group. Untagged lights stay under your control. Note that **Set Current as Level Defaults**, **Re-capture and Overwrite…**, and **Cross-Level** batch captures also require the current level to be saved (`Ctrl+S`).

<a name="3-button--tab-reference"></a>

## Panel reference

| Location | Button / Tab | What It Does |
|---|---|---|
| Top Switch | **Look** | Apply lighting moods, hover-preview film grades / `.cube` LUTs, fine-tune sliders, and save level snapshots. |
| Top Switch | **Compare** | Manage locked cameras, capture repeatable Scene Versions, inspect shots with **A/B Curtain**, and export Contact Sheets. |
| Inside Look | **Presets** | 13 built-in lighting moods (3 pages by light & color), **Auto-fit**, and **Multi-view**. |
| Inside Look | **Color** | 7 built-in film color styles (hover to preview), **Import .cube**, **Lock** grade toggle, and Post Process target diagnostics. |
| Inside Look | **Tune** | Direct manual sliders for exposure, color, fog, and sun/sky adjustments with per-row and full reset. |
| Inside Look | **Snapshots** | Save lighting states per level. Click to apply, hold to peek, or **Set Ref. / Update / Delete** from each row. |
| Bottom Bar | **Hold Base** (`\`) | Temporarily preview your opening level lighting while held. |
| Bottom Bar | **Set Reference** / **Hold Reference** | Keep one temporary lighting reference. Hold to preview it. Save a snapshot to keep a look for later sessions. |
| Bottom Bar | **Split** | Enable a draggable live split-screen wipe in the active viewport. |
| Bottom Bar | **`...` (Comparison options)** | **Update Reference**, **Restore Reference** (with preview), **Restore Original** (with preview), and **Split Left** (**Original** or **Reference**). |

<a name="5-built-in-library--shortcuts"></a>

## Library and shortcuts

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
- Hold the backslash key (`\`) with the panel open to preview the opening lighting.
- **`Esc`** while dragging a slider: Cancel active slider drag
- **`Ctrl+Z` / `Ctrl+Y`**: Undo / Redo

<a name="faq"></a>
<a name="6-troubleshooting--safe-uninstallation"></a>

## Troubleshooting and removal

- **LightShift is missing** — Check the installation for the editor version you launched. I1–I5 show the Plugins browser. The toolbar and Window menu are shown in 01–01b. The module still uses the name `LookSnapshotBench`.
- **A save or capture button is disabled** — A new level needs its first save (Ctrl+S). See 24 and 37.
- **Can I move my looks to another project?** See [52–55e](#backup). A matching file is skipped. A conflict stops the entire import. Keep a separate project backup.
- **Can I undo a replacement?** Overwritten and deleted shot files cannot be recovered with Ctrl+Z. Use Save as New Version to keep both takes. See [restore limits](#scope).
- **A grade looks weak** — Check the target Post Process Volume, its blend weight, its bounds and any later post-process material. Even Film B&W can show color if another effect overrides it.
- **A fit looks too bright or dark** — Let the camera rest for about a second so exposure and indirect light settle before another fit.
- **.cube import fails** — Use a display-referred SDR 3D `.cube` file with `LUT_3D_SIZE` from 2 to 65, up to 32 MB. Check write access. A 1D LUT is unsupported. Camera Log and HDR conversion are outside this workflow.
- **Disabling or removing LightShift** — The switch is in Edit → Plugins. Disabling takes effect after restart. Keep the local data you need and any generated textures still referenced by a volume. Restore Original leaves generated textures in place. Before removing a referenced LUT, replace or clear its reference in the volume.

<a name="7-technical-notes--scope-boundaries"></a>

## Technical notes

- **Editor-Only Module**: The `LookSnapshotBench` editor module is not linked into your game. Unreal Engine may package its plugin descriptor and filter configuration, so you may still see the plugin name in startup logs. Standard `UTexture2D` LUT assets already assigned to your level's Post Process Volume continue working in packaged games without the plugin.
- **Data Locations**:
  - `<Project>/Saved/LookSnapshotBench/` — Custom presets (`Presets/`), film LUT cache (`Film/`), snapshots, camera library, gallery, and exports.
  - `/Game/LookSnapshotBench/GeneratedLUTs/` — Persistent `UTexture2D` LUT assets created only upon formal LUT application (deduplicated by content hash).
- **`.cube` Pipeline**: Built-in original ASC CDL grades and imported `.cube` files are evaluated via Unreal Engine's built-in `OpenColorIOWrapper` (tetrahedral sampling into a `256×16` UE LUT texture). Designed for display-referred SDR creative look LUTs. It does not auto-detect camera Log or perform HDR display conversion.
- **Loaded Actors & Deletion Boundaries**: Scene Check, lighting edits, and **Restore Set Dressing** operate on **currently loaded** actors (including loaded cells in World Partition) and cannot reconstruct physically deleted actors.
- **Demo scenes** — The environments and weather effects in the gallery and video are for demonstration only. They are separate from the 13 lighting presets and are not included.
- **AI disclosure** — AI tools assisted with parts of the C++ editor code, the 13 lighting mood concept thumbnails and the plugin icon. The promotional video uses a Google Flow Music score. Its soundtrack is separate from the plugin.

---

## Support

[GitHub Issues](https://github.com/velaturia/LookSnapshotBench-Docs/issues) is public. Include your UE and LightShift versions, the step number, what you expected and what happened. Remove personal details, local paths and confidential project content before sharing screenshots or logs.
