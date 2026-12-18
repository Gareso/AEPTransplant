## Changelog

---

### v1.5.2 - December 19, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Select Active Comp:** pick the comp open in your timeline as the target in one click. See [Target Picker](features.md#target-picker).
* **Preview the work area:** CMD + click a comp's eye, or click the work area bar under its preview, to see the part you care about. See [Previews](features.md#previews).
* **Preview any moment:** click the timeline under a preview to see that part of the comp, or drag through what's showing to scrub it.
* **Previews that grow:** every part of a comp you render joins its preview, so you only wait for what's new.
* **Preview a whole file:** the eye on a PSD, PSB or AI file row shows the whole file and previews every layer in it. See [Previews](features.md#previews).
* **Photoshop groups:** fold a PSD's groups like folders, and tick a group to take every layer inside.
* **Artboard dividers:** a Photoshop file's layers sit under the name of the artboard they're on.
* **PSD and AI layers into comps:** place a layer of a file you opened straight into a comp, or onto a layer it replaces. See [Inside a comp](features.md#inside-a-comp).
* **Layer sources into folders:** send the precomps and footage behind the layers you tick straight into a folder.

<h3 style="color:#EB6669">CHANGED</h3>

* **Full names on hover:** a name cut short in the panel shows in full in its tooltip.
* **Tidier Target Picker:** the Target Picker opens on the folder your item belongs in, with the rest collapsed.
* **Clearer layer targets:** each ticked layer says what it will do, and the layer you set the target from is the one that replaces.
* **Easier arrows:** the arrows that fold folders and files away are easier to click.
* **Shorter layer names:** layers under a PSD or AI file's row show just their own name, and keep the file name once imported.
* **Eye hints:** hovering an eye now tells you what clicking it does, and its shortcuts.

<h3 style="color:#EB6669">FIXED</h3>

* **PSD layers into new folders:** layers aimed at a folder you made in the Target Picker now land in it.
* **Nested PSD groups:** Photoshop files with deeply nested groups no longer list phantom `</Layer group>` layers.
* **Repeated layer names:** ticking one of several same-named PSD or AI layers now brings in the one you ticked, and its preview shows that layer.
* **Audio tooltips:** hovering a WAV or other audio file shows its length instead of 0 x 0.
* **Flattened PSDs:** the one layer of a flattened Photoshop file shows as Background instead of repeating the file name.

---

### v1.5.1 - December 17, 2026

<h3 style="color:#EB6669">CHANGED</h3>

* **Clearer dependency check:** the dependency dialog now shows where each layer sits and names its buttons for what you're importing. See [What comes with a layer](features.md#what-comes-with-a-layer).
* **Leftovers stay with your import:** anything the merge can't place now waits in the folder you sent the import to. See [Smart Merge](features.md#smart-merge).

<h3 style="color:#EB6669">FIXED</h3>

* **Fewer warnings:** importing a whole comp no longer warns about layers that only reach other layers in the same comp.
* **Leave in Place:** leaving assets in place no longer creates an empty folder next to your project.

---

### v1.5.0 - December 5, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Replace layers:** swap any layer in your comps for incoming layers or a new source, and expressions follow. See [Inside a comp](features.md#inside-a-comp).
* **Pick a place inside a comp:** drop items or layers between any two layers of a comp. See [Inside a comp](features.md#inside-a-comp).
* **Motion Graphics templates:** open .MOGRT files made in After Effects and import from them like any project. See [Browse & Import](features.md#browse-import).
* **Layer conflicts:** choose Replace, Use Current or Keep Both when a copied layer's name is already in the comp. See [Layer Import](features.md#layer-conflicts).
* **Folder previews:** preview everything in a folder from its own eye. See [Previews](features.md#previews).
* **Layer previews:** preview any layer inside a comp on its own, cropped to fit. See [Previews](features.md#previews).
* **Reload Panel:** bring a black panel back from its menu, right where you were. See [Support](support.md).

<h3 style="color:#EB6669">CHANGED</h3>

* **One undo for layers:** layers copied into an existing comp now undo with the rest of the import. See [Undo Behavior](features.md#undo).
* **New folders:** folders made in the Target Picker now sort by name and become the target straight away.
* **Easier tooltips:** hover anywhere along a row to see its tooltip.
* **Clearer targets:** the Target Picker's OK button and your rows now say what each target will do. See [Target Picker](features.md#target-picker).

<h3 style="color:#EB6669">FIXED</h3>

* **Parented layers:** layers copied into a comp now keep their exact size and position under their parent.
* **Moved footage:** footage that moved along with a shared project folder is now found.
* **Newer projects:** a project saved in a newer After Effects now says so when you open it, instead of importing nothing.

---

### v1.4.1 - October 12, 2026

<h3 style="color:#EB6669">CHANGED</h3>

* **Faster comp previews:** comp previews now appear a few seconds sooner.
* **Smaller previews:** saved previews now take about a tenth of the disk space.
* **Previews stop with their project:** closing a project or opening another now cancels its previews.

---

### v1.4.0 - October 8, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Comp previews:** see the first seconds of any comp, or a still frame, without leaving your project. See [Previews](features.md#previews).
* **Footage previews:** images, videos, Photoshop, Illustrator, PDF and 3D files preview too.
* **Preview Settings:** choose animated or still previews, clear saved ones, or turn previews off. See [Preview Settings](features.md#preview-settings).

<h3 style="color:#EB6669">FIXED</h3>

* **Image sequences:** sequences now show their real name, like `render_[0001-0100].png`, instead of their folder's.

---

### v1.3.1 - October 7, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Templates:** .AET files are now supported.
* **Choose where copies go:** pick the folder for external assets before they're copied, with or without a subfolder. See [External Assets](features.md#external-assets).
* **Cancel an import:** back out from the External Assets dialog before anything is copied or imported.

<h3 style="color:#EB6669">CHANGED</h3>

* **Better default folder:** default external assets folder is the folder of your project that holds the most media.
* **Windows file dialogs:** choosing a file or folder now opens the current Explorer dialog, with Quick Access and the address bar.
* **Clearer errors:** a file that won't open now says why, with a way out.
* **Empty folders:** the Target Picker now shows empty folders by default.

<h3 style="color:#EB6669">FIXED</h3>

* **Renamed item icons:** items renamed in After Effects now show the right file type icon.

---

### v1.3.0 - September 28, 2026

<h3 style="color:#EB6669">CHANGED</h3>

* **Faster imports:** AEP Transplant is much faster now.
* **Minor UI changes:** the project panel's change dots now sit next to the item name, plus other small changes. See [Update Watcher](features.md#update-watcher).

<h3 style="color:#EB6669">FIXED</h3>

* **PSD and AI file targets:** layer targets now work as intended, and single-layer PSDs open without issues. See [Target Picker](features.md#target-picker).

---

### v1.2.0 - September 16, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Folder import:** check a folder to take everything inside it. See [Folder Import](features.md#folder-import).
* **Folder targets:** send a whole folder to one place, merging into it or nesting inside it depending on the name.
* **New folders from the Target Picker:** build the destination you want without leaving the panel, then rename, move or delete it before importing. See [Target Picker](features.md#target-picker).
* **Intel Mac support:** imports now run on Intel Macs.

<h3 style="color:#EB6669">CHANGED</h3>

* **Duplicates are checked project-wide:** aiming at a folder now finds a copy you already have anywhere, not just at the destination.
* **Folder names show as they are:** the tree no longer forces them to capitals, so `PreRenders` stays `PreRenders`.

---

### v1.1.4 - September 10, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Proxy support:** proxies now come across with the items that use them, copied into your project and relinked along with everything else, and the Use Proxy setting arrives exactly as you left it. Items with a proxy are marked in the tree the way After Effects marks them in its Project panel. See [External Assets](features.md#external-assets).
* **Smarter external file copy:** you're only asked about assets your project doesn't already have, so importing from the same source again reuses what's there instead of asking every time. When an incoming file shares a name with a different file already in your asset folder, you choose **Overwrite**, **Use Current** or **Keep Both**, with **Apply to all** for the rest of the import.

<h3 style="color:#EB6669">CHANGED</h3>

* **Long names now show both ends:** an item name too long for the panel is shortened in the middle rather than cut off at the end, the way Finder does it, so the version or extension you were looking for stays readable.

---

### v1.1.3 - September 1, 2026

<h3 style="color:#EB6669">FIXED</h3>

* **Maintenance:** internal improvements and minor fixes.

---

### v1.1.2 - August 30, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Blue dots now track changes within the project:** reloading a source file now marks the comps, footage and layers that changed or were added, not just the file itself. See [Update Watcher](features.md#update-watcher).
* **Expressions are followed for whole comps:** importing a comp now brings the comps and footage its expressions point to, with the same confirmation you get for layers. See [What comes with a layer](features.md#what-comes-with-a-layer).

<h3 style="color:#EB6669">CHANGED</h3>

* **Expressions that name their own comp:** these are now converted to `thisComp`, so they keep working after import, and any layer they depend on comes along.

---

### v1.1.1 - August 27, 2026

<h3 style="color:#EB6669">FIXED</h3>

* **macOS security warning:** imports on macOS could stop with a system warning about an unverified file.
* **[Target Picker](features.md#target-picker) for layers:** hides the items a layer cannot go into, instead of listing them greyed out.
* **Target Picker labels:** the title names the layer you clicked, and the top row names your open project.

---

### v1.1.0 - August 22, 2026

<h3 style="color:#EB6669">ADDED</h3>

* **Layer import:** open any comp from the asset tree and pick individual layers out of it instead of taking the whole comp. See [Layer Import](features.md#layer-import).
* **Layer targets:** point a comp's imported layers at a comp that already exists in your project, and they are copied into it instead of arriving in the comp they came from.
* **Dependency confirmation:** before importing layers, the panel lists what else has to come with them (parent chains, track mattes, layers used by effects and expressions) and offers **Include Dependencies** or **Selected Layers Only**.
* **Drag and drop:** drop an `.aep`, `.psd`, `.psb` or `.ai` straight onto the panel to load it.

---

### v1.0.0 - August 19, 2026

<h3 style="color:#EB6669">ADDED</h3>

* Initial release.

---
