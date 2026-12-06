# FrameTrail Sample Data

A [FrameTrail](https://github.com/OpenHypervideo/FrameTrail) data folder with 37 hypervideos that show the content views in every size and layout area, every resource and overlay type, the quiz, viewer variables, the player's features, error states and a volume test. Eight users have annotated it.

**See it online:** [openhypervideo.github.io/FrameTrail-Sample-Data](https://openhypervideo.github.io/FrameTrail-Sample-Data/) (read-only: changes stay in the browser and leave through Export).

## Use it

The data is the `_data` folder; everything else in this repository is around it (`index.html` shows it, `companion.html` is the page paired phones open).

- **In your FrameTrail installation:** replace FrameTrail's `src/_data` (or the `_data` beside your `index.html`) with this `_data` folder.
- **Without a server:** open FrameTrail's `index.html` in Chrome or Edge and choose this `_data` folder (Select Folder).
- **From another page:** point `dataPath` at the folder, as FrameTrail's [`examples/sample-data.html`](https://github.com/OpenHypervideo/FrameTrail/blob/main/examples/sample-data.html) does: `https://openhypervideo.github.io/FrameTrail-Sample-Data/_data/`.
- **Import it:** in FrameTrail's Import dialog, enter the address above.

## Accounts

All accounts have the password `demodemo`. They are sample accounts, published on purpose: don't use this `users.json` for an instance others can reach.

| Account | Role |
|---|---|
| `demo@frametrail.org` | admin |
| `cleo@example.org` | admin |
| `ada@example.org`, `ben@example.org`, `dan@example.org`, `finn@example.org`, `gus@example.org` | user |
| `eve@example.org` | waits for an admin to confirm her |

## The hypervideos

The overview map groups them in regions.

**Content Views:**
- 1\. TimedContent
- 38\. Every Type: Annotations and Overlays
- 3\. Transcript
- 4\. Timelines
- 5\. Chapters (Cards)
- 6\. Chapters (Steps)
- 7\. Quiz Results (Rows by Chapters)
- 8\. Quiz Results (Rows by Questions)

**Layout Areas:**
- 9\. Ring (Small, Gap 0)
- 10\. Ring (Medium)
- 11\. Ring (Round Items, Gap 30)
- 12\. Paired Phone: Every View Type
- 30\. Named Tabs, Icons and a Single View
- 31\. Areas That Open With Their Annotations
- 32\. Filtered Collections

**Overlays:**
- 13\. Media Files
- 14\. Embeds
- 15\. Pages, Cards and Maps
- 16\. Text and Shapes
- 17\. Hotspots and Actions
- 18\. Cursor, Counter and Charts
- 19\. Animation Presets
- 20\. Motion, Rotation and Hover

**Quiz:**
- 21\. Example Quiz
- 37\. Viewer Variables and Conditions

**Player:**
- 22\. Clipped Video
- 23\. Without Video
- 24\. YouTube Video
- 25\. Vimeo Video
- 26\. Events and Code
- 27–28\. Autoplay and Jumps
- 29\. Autohide Controls and Preview Window

**Errors & Volume:**
- 33\. Missing Video File
- 34\. Broken References
- 35\. Volume Test
- 36\. YouTube Video That Does Not Exist

Only hypervideos 14, 15 and 38 load content from other sites (embedded players and pages, maps, posts), besides those whose subject it is: the YouTube and Vimeo players of 24, 25 and 36 and the YouTube overlay of 34. All others use content of their own: the library's files, texts and quizzes, and Wikipedia articles and link previews, which are stored with the data. So they load fast, and hypervideo 38 shows how much the web types weigh.

Hypervideos 33, 34 and 36 are broken on purpose, to show how FrameTrail reports errors. FrameTrail's checks (`node tests/run-js.mjs --data=<this _data>`) list their findings, and those of hypervideo 20 (overlays that overlap on purpose).

**Phones:** the player's phone button (Pair phones) opens a room on the pairing broker `https://pair.linked.video` (`pairingBrokerURL` in `_data/config.json`), the same broker the FrameTrail examples use. Phones open `companion.html` beside the player page: this repository's own page online, or FrameTrail's `companion.html` when the folder is your installation's `_data`. Hypervideo 12 shows every view type on a phone.

The viewer variables of hypervideo 37 (`level`, `stars`) belong to the whole library: they are declared in `_data/hypervideos/_index.json`.

## Media

The files in `_data/resources` and their licences, as each resource's entry in `_data/resources/_index.json` names them:

| Files | Licence | By |
|---|---|---|
| Big Buck Bunny: the film, its trailer, a 10-second cut, two stills | CC BY | Blender Foundation, [www.bigbuckbunny.org](https://www.bigbuckbunny.org) |
| Sintel: the trailer, two stills | CC BY | Blender Foundation, [durian.blender.org](https://durian.blender.org) |
| 24 GIF animations | CC BY-SA | Filippo Letizi, Animator, [macaia.com](https://macaia.com) |
| Two sound recordings of Tempelhofer Feld | CC BY-SA | Frieder Nagel, Audio Postproduktion, friedernagel.com, resonant-workshop.com |
| Sample videos, the overview map | CC0 | FrameTrail sample media |
| An emblem (SVG), two PDF documents | CC BY-ND, CC BY-NC, CC BY-NC-SA | FrameTrail sample media, made for this data: each shows a licence type |

Resources from the web (YouTube, Vimeo, Wikipedia, maps and others) are links, with their licences in their entries.

## For maintainers

This folder is edited like any FrameTrail data: open it in FrameTrail, change it, and copy the changed files back. Nothing generates it.

The [page in this repository](index.html) loads the latest FrameTrail release from jsDelivr. A change that needs a FrameTrail feature goes online once that feature has been released.
