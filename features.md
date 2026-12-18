# Features

---

<h2 id="browse-import">Browse & Import</h2>

<img src="assets/features-browse-import.svg" alt="Choose a file, check items, import" class="doc-illustration bare wide" />

The core workflow:

1. Click **→ Choose AEP, PSD or AI…** and pick a source file, or drag one straight onto the panel.
2. The panel reads the file and displays its full folder/asset structure, no need to open it in After Effects.
3. Check the items you want to import.
4. Click **Import Selected**.

<img src="assets/features-drop-target.svg" alt="The panel's empty state, inviting a file to be dropped on it" class="doc-illustration bare compact" />

Once a file is loaded that button becomes an **✕**, which clears it again along with whatever you had checked and any destinations you had set, ready for a different source.

<img src="assets/features-clear-button.svg" alt="The Choose button before a file is loaded, and the same button as a clear button after" class="doc-illustration bare compact" />

Only the checked items and their real dependencies are extracted. Everything else stays behind.

That includes whatever your selection reaches through an **expression**, which nothing else in the project points at. You are shown what has to come and asked first. See [What comes with a layer](features.md#what-comes-with-a-layer).

**Supported file types:**

| Type | What you browse | What gets imported |
| ---- | --------------- | ------------------ |
| `.aep` / `.aet` | Full project tree: comps, folders, all footage | Selected items + their real comp/footage dependencies |
| `.mogrt` | The project inside the template | Same as `.aep` |
| `.psd` / `.psb` | Layers of the document | Selected layers as individual footage items |
| `.ai` | Layers / artboards of the document | Selected layers as individual footage items |

A Photoshop file laid out on **artboards** shows each artboard's name above its layers, so you can tell at a glance which layer belongs where. Its **groups** fold like folders, and ticking a group ticks every layer inside it. Groups are just a way to find your way around the file: After Effects still brings the layers in one by one.

Templates (`.aet`) open exactly like projects. If a file won't open, the panel says why in plain words and offers a way out, like picking another file or dropping a missing one from Recent.

**Motion Graphics templates** (`.mogrt`) open like projects too, so a template someone on your team exported is a library you can take pieces from. A `.mogrt` carries a whole After Effects project and its footage inside it, which the panel unpacks once, quietly, the first time you open it. The tree, previews and imports all work from that copy, while Recent and the change dot stay on the `.mogrt` you know. Its footage is always copied into your project when you import, since the unpacked copy isn't somewhere your project should depend on. See [External Assets](features.md#external-assets).

> Only templates made in After Effects can be opened. A `.mogrt` exported from Premiere Pro holds no After Effects project, and the panel tells you so.

> The import itself is not undoable. To remove one, undo the merge (Cmd+Z/Ctrl+Z once), which parks everything into a labeled folder at the project root, then delete that folder. See [Undo Behavior](features.md#undo).

#### Proxies

<img src="assets/features-proxies.svg" alt="Tree rows showing the proxy box, filled when the proxy is in use" class="doc-illustration bare compact" />

An item with a proxy carries the same small box After Effects shows in its Project panel: an outline when a proxy is set, filled when it's the one being used. It also takes the proxy's icon, exactly as in your Project panel.

Proxies travel with their items. See [External Assets](features.md#external-assets) for the proxy files themselves.

#### Missing Source Files

<img src="assets/features-missing-source.svg" alt="A footage item with a missing source file, dimmed with a crossed-out icon" class="doc-illustration bare compact" />

If a footage item's source file can't be found, its row is dimmed and its icon crossed out. Its checkbox is disabled, since importing it alone would only bring in missing footage, but it still comes along as a dependency of a comp you do select.

---

<h2 id="folder-import">Folder Import</h2>

<img src="assets/features-folder-import.svg" alt="A targeted folder, its contents travelling with it" class="doc-illustration bare compact" />

Folders tick like anything else. Checking one takes everything inside it, all the way down, which saves hunting through a long list of comps a row at a time.

Selection only travels downwards: picking a few comps out of a folder by hand leaves the folder's own tick exactly where you left it.

#### Sending a whole folder somewhere

A folder carries a **crosshair** like any other row, and what it sets covers the whole branch: every row underneath travels to the same place and shows that destination instead of setting its own. **OPT/ALT + click** it to clear the target and hand those rows back their own.

Where the branch lands depends on the folder's **own name**:

| The folder you picked | What happens |
| --------------------- | ------------ |
| Means the same folder (`a.precomps` aimed at `02_PRECOMPS`) | The contents **merge into** it |
| Means something else (`SH030_Theme` aimed at `Library`) | The folder **nests inside** it, arriving as a folder of its own |

Names are matched as they are everywhere else, so ordering prefixes, suffixes and your own naming dialects all count. See [Folder Merge Settings](features.md#folder-merge-settings). The row spells out which you are getting before you import. A folder aimed at the top of your project always nests.

> Inside the branch, everything arrives exactly as it left. Subfolders are rebuilt as they were, folding together only where a folder of that name already sits in that same spot. You said where it goes, so the guessing stops there.

Duplicates are the exception: they are looked for everywhere, so a comp you already have in another folder is caught rather than arriving twice. The prompt names where the other copy sits, and whatever you pick, the incoming item stays where you aimed it:

| Your answer | What happens |
| ----------- | ------------ |
| **Replace** | The copy you already had is retired and everything that pointed at it now points here |
| **Use Current** | The incoming one is dropped and relinked to the copy you already have |
| **Keep Both** | The incoming name is numbered so the two stay easy to tell apart, and expressions follow |

None of them moves anything across your project.

---

<h2 id="layer-import">Layer Import</h2>

<img src="assets/features-layer-import.svg" alt="A comp's layer list, with layers checked and targeted" class="doc-illustration bare compact" />

Sometimes you want a couple of layers, not the whole comp. Every comp row has a **`>`** button that opens its layer list, with a breadcrumb back.

Layers check on and off like anything else, and the same search and filters apply. In the main tree the comp's checkbox shows a **dash** while only some layers are picked and a **tick** when all are, since ticking every layer is the same request as ticking the comp.

By default the layers arrive inside the comp they came from, which travels along as their container.

<h4 id="layer-targets">Sending layers into an existing comp</h4>

Check a layer and the same **crosshair icon** appears. Here it offers only the comps in your current project, and the layers are copied into the one you choose instead of arriving in their original comp. If nothing is left in that comp afterwards, it isn't imported at all.

> **The destination applies to the whole comp, not to one layer.** Setting it on any row sets it for every layer picked from that comp, because layers scattered across several destinations would lose the parenting and track mattes tying them together.

Click a comp in the picker and it opens with its top line already picked, so **Add to** puts the layers at the top, in their original stacking order, with their parenting and track mattes rebuilt after the move. Want them somewhere else in the stack, or in place of a layer that's already there? Pick that spot instead. See [Inside a comp](features.md#inside-a-comp).

<h4 id="layer-conflicts">When the comp already has a layer of that name</h4>

A layer arriving in a comp that already has one of the same name is put to you, rather than After Effects quietly numbering the copy and leaving you with both:

| Your answer | What happens |
| ----------- | ------------ |
| **Replace** | The incoming layer takes the existing one's place in the stack, its name and its lock. Children, track mattes and effect layer controls that pointed at the old layer now point at the new one, and expressions keep working since the name is the same. |
| **Use Current** | Nothing is copied, and your layer stands in for the incoming one, so incoming layers parented to it, or using it as a matte, link to yours. Handy when the comp already has the rig's controller. |
| **Keep Both** | The copy comes in numbered (`Logo 2`), so `thisComp.layer("Logo")` always means the one you already had. |

Tick **Apply to all** to settle the rest of the import the same way. It's the same answer the Item Already Exists dialog uses, since a copied layer's source, like a null's solid, arrives as an item and can clash too.

> Essential Graphics properties that belonged to a replaced layer can't be carried over, so the import summary warns you when the comp has any.

#### What comes with a layer

<img src="assets/features-layer-dependencies.svg" alt="The Layer Import Dependencies dialog" class="doc-illustration bare modal" />

A layer is rarely self-contained. Before importing, the panel shows what else has to come, grouped by the layer that needs it:

| Choice | What happens |
| ------ | ------------ |
| **Include Dependencies** | Everything in the list comes too. This is the safe default. |
| **Selected Layers Only** | Exactly what you ticked. Parented layers arrive unparented, track mattes and effect layer parameters come in empty, and expressions pointing at layers left behind will error. |
| **Cancel** | Stops the import. Nothing is read, copied or imported. Escape and clicking outside the dialog do the same. |

Importing whole comps can bring up the same dialog, titled **Import Dependencies**, when their expressions reach comps or footage you didn't pick. There the middle button is **Selected Items Only**: just what you picked, with those expressions left pointing at items that aren't there. If nothing extra is coming and the only news is layers whose expressions work out their targets as they play, the dialog is called **Layers to Check** instead. It flags each of those layers so you know which ones to look over once they're in, with just **Import** and **Cancel**.

Four kinds of link are followed, and each is followed all the way, so a parent's parent comes too:

| Link | Why it has to travel |
| ---- | -------------------- |
| **Parent chain** | After Effects recalculates a child's transform when its parent disappears, so leaving a parent behind silently moves the child. |
| **Track matte** | A matted layer with no matte renders as its unmasked self. |
| **Effect layer parameters** | Set Matte, Displacement Map, Compound Blur and anything else that points at another layer. |
| **Expressions** | Layers, comps and footage named in an expression. A layer named in one comes as a layer; a comp or a footage item named in one comes whole, with its own dependencies. |

Expressions are followed for **whole comps too**. A layer can reach another comp with `comp("Shot_01")` and nothing in the project file points from one to the other, so that comp would otherwise be left behind with the expression aimed at nothing. You get the same confirmation, and references are followed onwards, so a comp pulled in this way has its own expressions read in turn.

References resolve by name and by number, including numbers worked out from `index`, so `thisComp.layer(index - 1)` finds the layer above. Since dropping layers renumbers the rest, surviving references are corrected on the way in: absolute numbers are rewritten to the new position, relative ones stay relative with a recalculated offset.

A comp referring to **itself by name** is rewritten to `thisComp`. Inside `MyComp`, `comp("MyComp")` means the same thing right up until it lands somewhere that already has a comp of that name: the merge renames one, and the reference quietly points at the *other* one, still evaluating and simply wrong. Left alone where the source project itself has two comps sharing a name, since the reference is genuinely ambiguous there.

> Some references can't be known ahead of time. An expression that builds a name or number as it runs, as rigging scripts do, can't be read without running it, and the confirmation says so rather than pretending the list is complete.

#### Essential Graphics

Essential Graphics parameters belonging to layers you didn't import are dropped, having nothing left to control. Those belonging to layers that did come are kept.

---

<h2 id="search-filter">Search & Filter</h2>

<img src="assets/features-search-filter.svg" alt="OPT/ALT + click a filter to solo it" class="doc-illustration bare modal" />

**Search** filters the tree by name as you type. **Filter checkboxes** show or hide items by category:

| Filter | Covers |
| ------ | ------ |
| Comps | After Effects compositions |
| Media | Video and audio files |
| Graphics | Image files (PNG, JPG, EXR, TGA, SVG…) |
| Design | Layered design files (PSD, AI, PDF, EPS…) |
| 3D | 3D asset files (C4D, OBJ, FBX, GLTF…) |

**OPT/ALT + click** a filter to solo it; OPT/ALT + click again to restore. Filter preferences are saved between sessions.

---

<h2 id="previews">Previews</h2>

Not sure which comp is which? Hover a row and click the **eye** to see it, without opening the source project or leaving yours.

<img src="assets/features-previews.svg" alt="A comp's preview playing in a popover under its row" class="doc-illustration bare compact" />

Comps are rendered by After Effects in the background, so your own project stays open and nothing lands in your undo history. The first preview of a comp takes a few seconds, most of it getting ready to render, and the popover counts the frames as they arrive. After that it's saved. Hover the comp's name and it plays straight away.

<img src="assets/features-preview-button.svg" alt="The eye button before rendering, while rendering, and with a saved preview" class="doc-illustration bare modal" />

- **Click the eye again** (or **Cancel**): stops a render. One comp renders at a time, and any others you ask for wait their turn.
- **Render Work Area**: renders whatever part of the comp's work area isn't there yet. Once it all is, the button reads **Re-render Work Area** and renders it fresh.
- **Up to date**: the popover tells you when the comp, or anything inside it, has changed since the preview was made, and its button brings it up to date. OPT/ALT + click the eye does the same.
- **×, Escape, or a click anywhere else**: closes the popover. A render carries on in the background.
- **Gear**: opens [Preview Settings](#preview-settings).

Not sure what a click on the eye will do? Hover it for a moment and it tells you, with a line for each shortcut.

#### Other parts of a comp

The usual preview shows the start of a comp, but the part you care about is often somewhere in the middle. The timeline under the preview takes you there: the work area bar on top, just like the one in After Effects, and the whole comp below it, with the part you're watching in blue.

- **Work area**: click the bar, or CMD + click the eye (CTRL on Windows), to preview the comp's work area, up to its first 30 seconds.
- **Any moment**: click the timeline outside the blue part to preview from there.
- **Scrub**: click inside the blue part to jump to that frame, or drag to scrub through it.
- **OPT/ALT + click**: renders from that point again, even inside the blue part.

Every part you render is added to the same preview, so you only ever wait for what's new. It plays each part in turn, skipping the gaps between them, and clicking the eye brings you back to the start. A layer's timeline works the same way, lighter where the layer is.

To start fresh, render again with OPT/ALT + click, or **Re-render Work Area**. The preview then keeps only what that render makes, so cancelling it leaves your old one just as it was.

> Comp previews render small, about 640 pixels on the long side, over the comp's background color, just like the Composition viewer. Missing footage shows as color bars rather than stopping the preview.

#### Whole folders

Folders have an eye too. Click it and everything inside that needs rendering, in subfolders as well, is queued up, so you can go and make a coffee and come back to a library you can browse at a glance. Each item still renders on its own, and its row shows its progress. The folder opens so you can watch them arrive.

- **Up to date**: anything with a current preview is skipped. OPT/ALT + click renders them all again.
- **Filters**: items your filters are hiding are left out, the same as with the folder's checkbox.
- **Cancel**: click the folder's eye while it spins to stop all of them. Only the folder you clicked, and the folders inside it, spin.

The eye turns **blue** once every preview inside is ready. Images show straight from their files, so an image's own eye is blue from the start, and a folder holding nothing but images has no eye at all.

#### Layers

Inside a comp, layers have an eye too, so you can see exactly what a single text, shape, solid, precomp or footage layer looks like before you take it. The layer plays on its own, the way soloing it in After Effects shows it, from its own in point, and the preview is cropped to the part of the frame it covers, so a small title doesn't turn into a speck in a big empty frame.

- **Still moves like it should**: its parent and track matte come along behind the scenes, so it sits and cuts exactly as it does in the comp.
- **Hover to play**: once a layer has a preview, hovering its row plays it.
- **As the comp draws it**: footage layers render too, with their transforms, masks and effects, rather than showing the plain file.
- **No eye**: nulls, adjustment layers, cameras, lights and audio draw nothing on their own.

#### Footage

Footage previews too. Images show the moment you hover them. Everything else is made the first time you click the eye, usually in a second or two, and saved like a comp preview, so hovering plays it from then on.

- **Images**: PNG, JPEG, GIF, WebP, BMP, SVG and AVIF.
- **Videos**: MP4 and WebM play as they are. MOV files are usually ProRes, which the panel can't play, so on a Mac the part you're previewing is converted into a small copy first (transparency shows as black, and MOVs in Apple's Animation codec can't be converted). On Windows, After Effects' panels can't play MP4 or MOV at all, so After Effects renders them the same way it renders comps, transparency kept. This needs After Effects 2023 or later.
- **Photoshop, Illustrator and PDF**: a PSD or AI layer shows just that layer, and a whole file its full artwork. The eye on a PSD or AI file's own row does both in one click: it shows the whole file and makes a preview of every layer in it, so hovering any layer afterwards shows it on its own. PDFs show their first page, the one After Effects imports.
- **Image sequences**: play their frames, PNG, JPEG and other image sequences as well as Photoshop, Illustrator and PDF ones.
- **3D models**: GLB, glTF, OBJ and FBX files turn on a turntable, or show a three-quarter view as a still, with their materials and textures. Cinema 4D files show the snapshot Cinema 4D saves inside them, the same one its Content Browser shows.

TIFF, EXR and audio files have no eye. Previews also work for PSD and AI files opened directly in the panel.

<h4 id="preview-settings">Preview Settings</h4>

<img src="assets/features-preview-settings.svg" alt="Preview Settings window" class="doc-illustration bare compact" />

Choose what a preview shows. Open it from the gear in the popover, or from the panel's context menu (right-click the panel, or its **☰** menu).

| Control | Description |
| ------- | ----------- |
| **Animated** | Plays the first few seconds: 2 by default, up to 10. A comp shorter than that plays in full. |
| **A still frame** | Shows a single frame at the time you choose. A comp shorter than that shows its last frame. |
| **Clear Cache** | Deletes every saved preview. The cache keeps your 400 most recent ones on its own, or as many as fit in 300 MB. |
| **Enable previews** | Turns previews off altogether: no eye, and nothing plays on hover. Saved previews are kept for when you turn them back on. |

> Changing a setting keeps the previews you already have. Click a comp's eye and only what the new setting adds is rendered.

---

<h2 id="target-picker">Target Picker</h2>

When an item is checked, a **crosshair icon** appears next to it:

<img src="assets/features-targeticon.svg" alt="The Target Icon" class="doc-illustration bare icon" />

Click it to point that item at a specific item or folder in your current project, overriding the automatic name matching.

<img src="assets/features-target-picker.svg" alt="The Target Picker modal" class="doc-illustration bare modal" />

| Target type | What happens at import |
| ----------- | ---------------------- |
| **Comp or footage item** | Replaces the targeted item. Layers and expressions referencing it update automatically. |
| **Folder** | Places the imported item into that folder instead of wherever the merge logic would put it. |

The **OK** button always says what it's about to do, like **Replace “Robot_Rig_v2”** or **Put in “03_ASSETS”**, and the row keeps saying it once the picker closes, with a short blue note such as *replaces → Robot_Rig_v2*. You never have to guess what a target will do.

The picker has its own search and filters for finding a target in a large project, and OPT/ALT + click on any folder arrow collapses or expands all of them. Once a target is set the crosshair turns **blue**; OPT/ALT + click it to clear.

<img src="assets/features-targeticon_active.svg" alt="The Target Icon" class="doc-illustration bare icon" />

Most of the time the target is the comp you're already working in, so you don't have to hunt for it. **Select Active Comp**, along the bottom of the tree, names the comp open in your timeline in blue, and one click picks it, opening the folders above it so you can see where it lives. When you're placing layers it opens that comp instead, with the top line picked, ready for OK.

<img src="assets/features-picker-active-comp.svg" alt="The Select Active Comp button along the bottom of the Target Picker's tree, with the comp it picked highlighted above" class="doc-illustration bare compact" />

<h4 id="inside-a-comp">Inside a comp</h4>

Sometimes the right target isn't a comp, it's a layer you want to swap out, or a spot between two. Every comp in the picker has the same **`>`** arrow as the main tree, which opens it right there: its layers top to bottom, numbered, with a breadcrumb back. A precomp layer has an arrow of its own, so you can keep going down.

The **gap** between two layers is a pick of its own, and so are the gaps above the first layer and below the last. Hover one and a blue line shows where things will go; pick it and the line gets thicker.

One rule covers every pick: **a row you pick is replaced, a line you pick is where things go.** Layers can't replace a whole comp, so when you're placing layers, clicking a comp's row simply opens it with the top line picked.

<img src="assets/features-picker-inside-comp.svg" alt="The Target Picker opened inside a comp, with the gap between two layers picked as a thick blue line" class="doc-illustration bare compact" />

| What you're importing | Pick a gap | Pick a layer |
| --------------------- | ---------- | ------------ |
| **A comp or footage item** | It arrives as a new layer right there. | It becomes that layer's source, the way OPT/ALT dragging onto a layer works in After Effects. The layer keeps its transforms, effects, keyframes, timing and lock, and takes the item's name. |
| **Layers** | They go in right there, in their original order. | They replace it. The top one takes its place, its lock, its children and its mattes, keeping its own name, and the rest go in right under it. |

Only a layer with a source can take a new one, so text, shape, camera, light, null and adjustment layers are dimmed when you're placing an item.

This works for the layers of a PSD or AI file opened in the panel too, so a single Photoshop layer can drop straight into the comp that needs it.

<img src="assets/features-picker-replace-layer.svg" alt="A layer picked to be replaced in the Target Picker, with Keep target layer in point ticked" class="doc-illustration bare compact" />

**Keep target layer in point**, at the bottom of the picker, lines the incoming layers up in time with the layer they replace: the top one starts where it started, and the rest keep their timing relative to it. It's off by default.

> **Expressions follow the new name.** Anything that named the replaced layer, `thisComp.layer("Body")` in that comp or `comp("Character").layer("Body")` anywhere in your project, is rewritten before the old layer goes, so nothing is left pointing at a layer that isn't there. One Cmd+Z/Ctrl+Z takes all of it back.

The comp can change between picking and importing, so the pick remembers the layer by name as well as by position. If that layer is gone by the time you import, nothing is replaced and the summary says so.

#### Making the folder you actually want

If the right destination doesn't exist yet, build it here. **New Folder** adds one inside whatever is selected, at the top where you can see it, ready to be named. Once it has a name it moves to where After Effects will file it, and it's already picked as the target. Click **New Folder** again and the next one goes inside it, just like in the Project panel.

<img src="assets/features-new-folder.svg" alt="A new folder staged in the Target Picker, with its delete and target icons" class="doc-illustration bare compact" />

New folders show in blue:

| | |
| --- | --- |
| **Rename** | Double-click the name. Enter commits, Esc reverts. |
| **Delete** | The **✕** on the row, next to the crosshair. |
| **Move** | Drag it into any other folder, new or existing, or onto your project's top row. |

Drag one and it comes with the cursor, with the folder it would land in outlined.

<img src="assets/features-new-folder-drag.svg" alt="Dragging a new folder into another folder" class="doc-illustration bare compact" />

> **Nothing is created until you import.** New folders are a plan: they survive the picker closing, they're still there in the next target window, and cancelling the import means your project never hears about them. They arrive with the import, so one Cmd+Z/Ctrl+Z takes them back out along with everything else. A folder you made but aimed nothing at is still created, since you made it on purpose.

---

<h2 id="smart-merge">Smart Merge</h2>

<img src="assets/interface-merge-option.svg" alt="An imported Bitmaps folder merging into an existing Images folder" class="doc-illustration bare modal" />

Tick **Try to merge with current project** before importing and each incoming folder is matched against your existing structure and combined with it, rather than landing as a new top-level import folder. Matching happens in three passes:

1. **Exact name.** An imported folder is combined with a folder of the identical name in your project.
2. **Similar name.** Ordering prefixes and suffixes are ignored (`a.precomps` matches `02_PRECOMPS`), and naming dialects count as the same folder (`Images` / `Bitmaps` / `Graphics` / `PNGs`, `Footage` / `Videos` / `Movies`, `Audio` / `Music` / `SFX`, `Precomps` / `Pre Comps` / `Precompositions`, and more).
3. **Content.** With no name match at all, a folder whose contents already exist somewhere is combined into wherever those live.

How the first two rank against each other is set in [Folder Merge Settings](features.md#folder-merge-settings): by default an exact name wins wherever it sits, or you can favor folders higher in your structure.

A folder that finds no match doesn't strand what's inside it. Subfolders keep hunting independently, so a source project that nests everything under one project-named folder still merges cleanly, and whatever remains is carried into the closest matched folder. Only a branch where nothing matches at all is left behind, in a folder suffixed `(not merged)`. It sits at the project root, unless you sent the import to a folder with the [Target Picker](features.md#target-picker): then it waits inside that folder, next to the items that need it.

If a same-named item already exists in your project, you'll be prompted:

<img src="assets/features-conflict-dialog.svg" alt="The Item Already Exists dialog" class="doc-illustration bare modal" />

| Option | What it does |
| ------ | ------------ |
| **Replace** | Swaps the existing item with the incoming one. Layers and expressions that reference it automatically point to the new version. |
| **Use Current** | Keeps your existing item and discards the incoming duplicate. |
| **Keep Both** | Imports the incoming item alongside the existing one (name is suffixed). |

Tick **Apply to all** to settle every remaining conflict in this import the same way.

The merge collapses into a **single Undo**; the import that preceded it is separate and not undoable.

> Merge preference (on/off) is remembered between sessions.

#### Essential Graphics (Motion Graphics Template) Properties

> **After Effects matches Essential Graphics overrides by their position in the list, not by name.** <br>If a comp has Master Properties with keyframes, adding a new Master Property anywhere except the very bottom of the list can cause After Effects to silently reassign existing keyframes to the wrong property.

<div class="warning-box">⚠️ <strong>To keep keyframe intact, always add new Master Properties at the bottom of the Essential Graphics panel list. Never insert one in the middle.</strong></div>

This is an After Effects behavior, not something the panel causes. When a merge or replace changes a comp's Essential Graphics list, it's flagged in the import summary with the properties added, removed or reordered, so you know which comp to check.

It's a warning, not a fix. After Effects exposes the names of Master Properties but gives no way to read or repair which underlying property one is bound to, so overrides that are already scrambled can't be detected after the fact, only flagged going forward.

---

<h2 id="folder-merge-settings">Folder Merge Settings</h2>

<img src="assets/features-folder-merge-settings.svg" alt="Folder Merge Settings window" class="doc-illustration bare modal" />

Controls how folders are matched during a merge: the strategy, and the word lists behind the "similar name" pass. Open it from the panel's context menu (right-click the panel, or its **☰** menu).

| Control | Description |
| ------- | ----------- |
| **Folder merge** | Picks the matching strategy. **Favor exact folder names** (default): an exact name match always wins, wherever it sits; synonyms and similar names are used only when no exact match exists. **Favor project root**: a matching folder higher up in your project (exact name, synonym, or similar name) wins over an exact name buried deeper. |
| **Language preset** | Swaps every list for a language's own common folder names. English, Spanish, French, German, Italian, Portuguese, Japanese, Korean, Chinese, and Russian are built in. |
| **Synonym fields** | One comma-separated list per asset type (Images, Footage, Audio, Precomps, and more). Add or remove words freely. |
| **Restore Defaults** | Resets every list back to the selected language's built-in defaults (the Folder merge choice is left alone). |
| **Save** | Applies your changes immediately, no restart needed. |

> Changes apply to every merge afterward, in any project.

---

<h2 id="swap-source">Swap Source</h2>

<img src="assets/features-swap-source-main.svg" alt="Swap Source replacing every layer of a file across the project in one action" class="doc-illustration bare modal" />

A **SWAP SOURCE** row appears above the layer items of any PSD or AI file, whether loaded directly or nested inside an `.aep`.

It replaces every layer of that file across your whole project in one action instead of one at a time, which is what you want for re-skinning a rig or updating artwork project-wide.

1. Check the **SWAP SOURCE** row (and/or its individual layer rows).
2. Click the **crosshair icon** that appears next to the checked row to open the [Target Picker](features.md#target-picker).
3. In the picker, select the existing footage item in your current project that you want to replace.
4. Click **Import Selected**.

Layers are matched to the target's by name and replaced; any that find no match are parked in a "no match" folder.

> OPT/ALT + click the crosshair icon to clear a target assignment.

---

<h2 id="external-assets">External Assets</h2>

<img src="assets/features-external-assets.svg" alt="The External Assets Found dialog" class="doc-illustration bare modal" />

If what you're importing uses footage stored outside your project's folder, you're asked what to do before anything reaches your project:

| Option | What it does |
| ------ | ------------ |
| **Copy to Project** | Copies the external files into your project and relinks the imported items to the copies. |
| **Leave in Place** | Leaves the imported items linked to their current location. |
| **Cancel** | Stops the import. Nothing is copied and nothing is imported. |

#### Choosing where the copies go

The **Copy to** row shows where the files will land before anything is copied, so there are no surprises afterwards. Click **Choose…** to send them anywhere else.

With **Create a subfolder** ticked, the copies get a `<source file> - AEP Transplant` folder of their own inside that location, which keeps each library's files together and apart from yours. Untick it to copy them straight in.

The suggestion starts in the folder inside your project that holds the most media, and a library you've copied from before goes back to where its earlier copies are. Pick somewhere yourself and the panel remembers it for that project, checkbox included, so the next import starts there. Correct it once and it sticks.

A folder outside your project is allowed, with a warning: copies there still count as external, so you'd be asked again next time. Image sequences are copied whole.

**Proxies count as assets too.** An item with one needs two files rather than one, so both are checked and copied, and the list marks which is which. The proxy setting comes across as it was, Use Proxy included.

**You are only asked about files your project doesn't already have.** Import from the same source again and anything unchanged in that folder is reused, with no dialog to dismiss. Files are matched by size and modification date, and compared directly when those disagree, so a copy made by an older version is still recognised.

#### When a file of that name is already there

<img src="assets/features-file-conflict.svg" alt="The File Already Exists dialog, offering Overwrite, Use Current or Keep Both" class="doc-illustration bare modal" />

If a file there shares a name with something being copied in but isn't the same file, you're asked rather than it being chosen for you:

| Option | What it does |
| ------ | ------------ |
| **Overwrite** | Replaces the file that's there and links to it. |
| **Use Current** | Keeps the file that's there and links to that instead. |
| **Keep Both** | Copies the incoming file in beside it, numbered, leaving the original alone. |

Tick **Apply to all** to settle the rest of the import the same way. Your answer carries through to the items themselves, so the same question isn't put to you twice in different words.

**"Outside"** means anything not under the folder above your `.aep`, so a sibling `Footage` folder next to an `AEP` folder counts as part of the project. That step up stops at folders that hold everything rather than one project (your home folder and its standard children, a drive's root), where the `.aep`'s own folder is the boundary instead. Otherwise a project saved to the Desktop would treat your whole home folder as "the project" and never offer to copy anything.

PSD and AI files brought in as individual layers are covered too: copying one relinks every layer taken from it.

Footage from a [Motion Graphics template](features.md#browse-import) is always copied, so for a `.mogrt` the dialog offers **Copy to Project** and **Cancel** only.

> This only runs on a saved project, since the panel needs your project's location to know what counts as external.

---

<h2 id="update-watcher">Update Watcher</h2>

<img src="assets/features-update-watcher.svg" alt="Blue dots indicating updated files" class="doc-illustration bare modal" />

The panel watches the files you've worked with and tells you when they change:

- A **blue dot on the clock button** means one or more projects in your recent list have been saved since you last loaded them here.
- A **blue dot next to the loaded file name** means the currently open source file has changed on disk since you loaded it.
- Blue dots **inside the [Recent Projects](interface.md#recent-projects) list** appear on individual entries that have updated.
- Blue dots **on rows in the tree** mark the comps, footage items and layers that changed inside the file. These appear when you reload, and are `.aep` only.

<img src="assets/features-reload.svg" alt="Reload button" class="doc-illustration bare modal" />

Click **↺ Reload**, in the top bar next to **✕**, to re-read the file from disk. On a shared project this is what tells you a teammate has changed the `.aep` you're sourcing from, before you import something stale.

> Reload only refreshes the tree. Every import reads the file's current state from disk anyway, whether or not you clicked it first.

#### What changed inside the file

The file-name dot says a project was saved. Reload and the dots move inside: the comps and footage that actually changed are marked, and opening a comp marks the layers within it. New items are marked too. Deleted ones aren't, having no row left to carry a mark, and neither is something you only moved to another folder.

Each reload shows that reload's changes and nothing older, so a dot always answers "what changed since I last reloaded". A project opened here for the first time is recorded silently, having no earlier version to compare against.

> A change means the content itself, which catches edits the panel doesn't otherwise read: keyframes, effects, masks, expressions, text. Anything that is only a change of view is ignored, so scrubbing, selecting layers, twirling properties open and rearranging panels leave a project unmarked, as does After Effects' own bookkeeping.

---

<h2 id="undo">Undo Behavior</h2>

The import happens in two phases, which undo differently:

| Phase | Undoable? | Notes |
| ----- | :-------: | ----- |
| **Import** | No | Brings the reduced project into AE. Cannot be reversed via Cmd+Z. |
| **Merge** | Yes | Every move, replace, and rename collapses into a single Undo step. |
| **Layers copied into an existing comp** | Yes | Part of that same single step, along with everything done to place them: replacing a layer, renaming it, and the expressions that follow the new name. |

**To fully discard an import:**
1. Undo the merge: Cmd+Z/Ctrl+Z **once**. This parks everything back into a single labeled folder at the project root (named after the source file, suffixed `(not merged)` if anything was left unmatched).
2. Manually delete that folder from the Project panel.

Nothing is ever silently lost. It's one manual deletion instead of a full automatic undo.
