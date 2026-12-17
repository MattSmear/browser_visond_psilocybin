# browser_visond: saline, then psilocybin

A Neuropixels recording from a mouse on a linear treadmill (mouse 735051), with its breathing measured by a thermistor.
The mouse gets saline at 1,954 s and psilocybin at 2,771 s. Recorded by Irene Rembado. Every spike
plays a note, and so does every inhalation. It is the ViSoND midimatrix (https://github.com/Smear-Lab/ViSoND) played
note for note by a SoundFont player.

**Open it:** https://mattsmear.github.io/browser_visond_psilocybin/ in Chrome or Firefox, and press **Play**. The first visit fetches about 210 MB of spikes
and traces, and the first Play the instrument file (148 MB); please wait for each once. It needs a computer: it is too
big for a phone.

## What is on the page

From the top: the sniff signal (arbitrary units); the sniffs per second (one mark per inhalation, at its time, in the row
of its rate, fastest on top); running speed and pupil radius (arbitrary units); the two injections (marks, silent); and
the units, one row each, grouped by brain area (areas in Allen atlas order, top to bottom), with a line between areas. Within an area, units that fire alike sit
together. Each unit's colors run from its own 5th percentile firing rate (lightest) to its 95th (darkest).

## What you see and hear

- The page opens with every area shown and only **RT** sounding. **RT** plays the Harp, with 20 notes. **Areas** shows or hides any of the 49, turns each
  one's sound on or off, and sets its instrument, the octave its notes start from and how many notes its units share
  (up to 36). **Max mean firing rate** leaves out the units above it, from the picture and the sound.
- Each inhalation plays the 808 `808_Classic_C2` (the sniffs' Instrument menu has the kit's other 808s); the faster the sniffing, the higher the note.
- **Play**, or the space bar: the picture scrolls under a line. **Speed** begins at 1/5 of real time. **Sound
  settings** changes volume, scale, key, the sniffs' instrument and how long the notes ring.
- Mouse wheel: zoom in time. Drag: move. Point at the picture to read it. Shift + drag chooses a loop, and **Save menu**
  saves it as video, sound or MIDI (a MIDI file leaves out the 808s). **Help** tells the rest.
- The address holds your settings: copy it to send someone the same view.

## The data

2,002 units from 49 brain areas, 77,457,639 spikes, 138 minutes. The units were quality filtered
(refractory period violations and other measures) with no minimum firing rate. A unit whose 95th percentile firing rate
(1 s bins) is 0 is left out; 249 were. Each spike is drawn and played; nothing else is filtered.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, edits to
  `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session. The spikes are packed (`spikes_*.gz.NN`, `manifest.json`); `player.json` has the areas, the
  notes and the sniffs; the traces are `trace_*.f32`.
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `data/drum_samples.sf2`: the 116 samples of a real Roland TR-808 by Michael Fischer (Technopolis, 1994; https://github.com/tidalcycles/sounds-tr808-fischer; CC0 1.0),
  the first group of the Sniffs' Instrument menu (this page's areas use the MIDI channels the Drums menus' samples would need, so its Drums menus offer the standard kit only); after them the 94 one-shot 808s of the Free 808 Producer Kit by TizWildin Entertainment (https://github.com/GareBear99/Free-808-Producer-Kit), which its README says are free to use in commercial and non-commercial productions, no credit required, and not to be redistributed as a sample pack.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

No license has been chosen yet for the changes made in this repository.
