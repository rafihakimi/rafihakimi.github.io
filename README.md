# Portfolio website, Rafi Hakimi

Open `index.html` with a double click to see it. No installation is needed.

## Put it on GitHub Pages

1. This repository is `testing-project-portfolio`.
2. Open Settings, then Pages. Choose "Deploy from a branch", `main`, `/ (root)`, then Save.
3. Wait a few minutes and open `https://rafihakimi.github.io/testing-project-portfolio/`.

## Add photos

1. Put the photos in the project folders in `KARTA`.
2. Install Python, then run `pip install pillow pillow-heif`.
3. Run `python tools/photos.py "D:\pribadi\foto\KARTA"`.

For the videos you also need [ffmpeg](https://ffmpeg.org). Order, captions, photos to skip and areas to blur are in `tools/captions.json`.

Photos in a folder named `dont use` are skipped. For school photos, add `"faces": []` in `tools/captions.json` to blur all faces (needs `pip install opencv-python`).

The tool does not crop or stretch a photo. It also removes the GPS location. Small or blurry photos are listed in `photo-report.csv`.

## Add documents

Big PDF files are not uploaded. Every page gets a see-through name mark (the text is in `mark()` in `tools/docs.py`). Each page becomes a small picture that loads first, and a large one that loads only when the visitor zooms in.

1. Install [poppler](https://poppler.freedesktop.org), then run `python tools/docs.py file.pdf short-name`.
2. Copy the line it prints into `docs: [ ]` of the project in `data/projects.js`, then fill in the title and the note.

## Test

`tests/scenes.py` checks that every 3D place is really drawn, also after the mouse moves. Run it after each change in `src/`.

## Change the text

| What | Where |
|---|---|
| Project names, places, roles, text | `data/projects.js` |
| Photo captions | `tools/captions.json`, then run the tool again |
| Main page text | `index.html` |
| Colours and sizes | `style.css`, and `LOOK` in `src/world.js` for the 3D places |
| Project map: pin name and position | `pin` and `map` in `data/projects.js` |
| 3D scenes | `src/map3d.js` and `src/world.js`, then run `npm install` and `npm run build` |

Open `index.html?check` to compare your folder names with the names on the website, and to see the size and ratio of each photo.

Made with [three.js](https://threejs.org) (MIT), the Archivo font (OFL) and map data from Natural Earth (public domain).
