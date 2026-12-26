---
layout: default
title: Privacy
permalink: /privacy/
---
<!--
DRAFT NOTES, delete before publishing
- Moved here from learn.porttack.com's privacy page (section "3D tools: OpenSCAD, 3D Files and Python in 3D") on 2026-12-25. The 3D section is your published text, unchanged except "Both pages" and the addition of Vectorize and the Worm Gear Generator, which I added from the old Vectorize sentence and from reading wormgen (it loads three.js and lz-string from cdn.jsdelivr.net: checked in the source, not in a browser).
- Added by Claude: the opening paragraph and the "Hosting" section. The hosting text says the same thing learn's policy says (GitHub Pages, standard server logs) in fewer words. Not checked: that GitHub's current log practice matches learn's wording.
- Not moved: the FERPA and children's sections. They are legal claims on learn's page; decide whether this site needs its own or should link to learn's.
-->

# Privacy

Effective date: December 25, 2026. This site has no accounts, no forms, no
analytics and no tracking scripts. It is a set of static files published
through [GitHub Pages](https://pages.github.com/). The general policy, the
hosting details and the sections on children and student records are on
[learn.porttack.com's privacy page](https://learn.porttack.com/privacy/).

## 3D tools: OpenSCAD, 3D Files, Python in 3D and the Worm Gear Generator

The [OpenSCAD](/openscad/) page, the [3D Files](/stl/) page, the Python in 3D
lessons and the [Worm Gear Generator](/3d/wormgen/) run in your browser. They
load their code libraries (three.js and similar) from
[cdn.jsdelivr.net](https://www.jsdelivr.com/), a public code host, so jsDelivr
can see your IP address, browser type and which page asked, as with any
request. Your designs, and the Python you type, are not sent to this site.

To let you keep your work between visits, they use your browser's local storage:
the code or drawing you are working on, the files you opened, and a note that
hands a project from one page to another. It stays on your device and is not a
cookie. You can clear it through your browser's site settings.

The OpenSCAD and 3D Files pages can also talk to GitHub, but only for things you
ask for. If you paste a link to a `.scad` file, a gist or a repository, the page
fetches it from GitHub (`api.github.com`, `raw.githubusercontent.com`), so GitHub
sees the request. If you want to save a file to a repository, or use "Share as
public gist", you paste a GitHub personal access token yourself. The page keeps
that token in your browser's local storage, under a name that includes the
repository, and sends it only to GitHub. Anyone who uses the same browser
profile on that device could use it, so on a shared computer remove it when you
are finished. **Anything you publish to GitHub this way is stored by GitHub under
your own account, may be public, and is governed by GitHub's policies, not this
one.** 3D Files also has a Google Drive option; it is switched off, and nothing
is sent to Google unless that is ever turned on, in which case this page will be
updated first.

The [Vectorize](/vec/) page keeps everything in your browser: its page policy
tells the browser to refuse any request to another site.

## Hosting

Like any web server, GitHub Pages keeps standard logs of requests (IP address,
time, page). This site does not see them.
