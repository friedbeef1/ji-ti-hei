# Live build, 19 December 2026

The game that is live at https://ji-ti-hei.anyinkling.com is build tag `ramphs44-8`:

- `main.js` 9,510,453 bytes, sha256 `2bbbe2a6631dada97b2e50fd32f1b08fa5d68e1d21d78f5d77e73f39c403d24f`
- 173 files, 84,484,366 bytes
- Serving tree includes `index.html`, `main.css`, `sw.js`, `manifest.json`, the nine auxiliary scripts, `art/` (74 files), `girls/` (6 models) and the root media and card art

**This directory is where the live tree belongs. It is not here yet.** The copy was attempted on 19 December 2026 and could not be committed: GitHub's web uploader refuses programmatic file uploads (HTTP 400, and "the file is too large" on a 90-file batch), and no contents-write credential was available to push with git.

The `main.js` at the **root of this repository is the 2 December build**, 19,314,815 bytes, blob `ddf959ca`, and it is **not** the game that is online. Do not treat it as the source of the live game.

To fill this directory, from a local clone:

```
git clone https://github.com/friedbeef1/ji-ti-hei
cd ji-ti-hei/build/live-20261219-ramphs44-8
# fetch every path listed in STATUS.md from https://ji-ti-hei.anyinkling.com/
git add . && git commit -m "build/: add the live build as served on 19 December 2026 (ramphs44-8)" && git push
```

`HANDOVER.md` at the root describes the live build, not the root `main.js`.
