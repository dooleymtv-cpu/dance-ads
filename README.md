# Warehouse Dance Club ad files

These files are read by the VRChat world "Warehouse Dance Club". Upload everything in this folder to the
top level of a public GitHub repository with GitHub Pages switched on. Full steps: `Docs/Ads.md` in the
world project (a copy of the short version is in `Tools/Ads/README.md`).

| File | What it is |
|---|---|
| `ads.json` | The manifest: which of the 10 poster slots show a hosted image, from when to when |
| `slot01.png` ... `slot10.png` | The first image ("a") of each slot. As shipped: copies of the built-in placeholder posters |
| `slot01b.png`, `slot01c.png`, ... | Optional second and third image of a slot ("b", "c"), for rotation. Not shipped; add them when needed |
| `index.html` | A one-line page so the site address shows something |

Rules for images: a **PNG** saved under the slot's fixed file name (`slotNN.png`; convert a JPG to PNG
first), portrait 2:3, **1024 x 1536 pixels or smaller**, under 1 MB.

To change an ad: replace the slot's image file and edit that slot's entry in `ads.json`. Nothing in Unity
changes and the world is not uploaded again.
