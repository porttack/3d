# 3d

Browser tools for designing and printing 3D parts, and the lessons that teach
them. Published at [3d.porttack.com](https://3d.porttack.com).

| Address | What it is |
|---|---|
| `/` | 3D Files, the home page: browse a GitHub repo, preview STL, 3MF, SCAD, SVG; convert STL to OpenSCAD (`/stl/` forwards here) |
| `/more-tools/` | Every tool in one list |
| `/python3d/` | Python in 3D: Studio (`studio.html`), seven lessons, cheatsheet |
| `/openscad/` | The real OpenSCAD (WebAssembly) in the browser, with GitHub and gist saving |
| `/vec/` | Vectorize: raster image to SVG |
| `/3d/wormgen/` | Worm gear generator |

Moved here from [learn.porttack.com](https://learn.porttack.com) on 2026-12-25.
The old addresses there are redirect pages. Related repos: `myparts` (the
author's own part designs, which the home page can browse).

Local: `bundle install && bundle exec jekyll serve --port 4010`.
Tests: `node tools/test_stl_to_scad.mjs`, `node tools/test_wormgen.mjs`,
`node tools/check_scad2py.mjs`, `node tools/check_stl_to_scad_corner.mjs`.

## Licence

Code is MIT, original pages are CC BY-NC-SA 4.0, and the OpenSCAD engine,
imagetracer.js and CodeMirror keep their own. See [LICENSE](LICENSE).
