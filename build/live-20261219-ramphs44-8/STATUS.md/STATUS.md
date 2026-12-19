# Live build folder: not filled yet

The game that is live at https://ji-ti-hei.anyinkling.com is build `ramphs44-8`:

- `main.js` 9,510,453 bytes, sha256 `2bbbe2a6631dada97b2e50fd32f1b08fa5d68e1d21d78f5d77e73f39c403d24f`
- 173 files, 84,484,366 bytes, including six girl models under `girls/`

**The files are not in this folder.** The copy was attempted on 19 December 2026 and did not complete:

- GitHub's web uploader refused a 90-file batch with "the file is too large and cannot be uploaded", then returned HTTP 400 on a 14-file retry, and on a smaller retry again.
- No contents-write credential was available to push with git from the environment doing the work.
- The `README.md` beside this file is an empty placeholder created by that attempt. Leave it or replace it once the folder is filled; it says nothing.

To finish it, from a local clone:

```
git clone https://github.com/friedbeef1/ji-ti-hei
cd ji-ti-hei/build/live-20261219-ramphs44-8
# fetch each path from https://ji-ti-hei.anyinkling.com/ ; HANDOVER.md section 9.1 lists them by folder
git add . && git commit -m "build/: add the live build as served on 19 December 2026 (ramphs44-8)" && git push
```

Until then, the root `main.js` in this repository is the **2 December build** (19,314,815 bytes, blob `ddf959ca`) and is **not** the game that is online. `HANDOVER.md` at the root describes the live game, not that file.
