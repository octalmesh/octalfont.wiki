# OctalFont Documentation

Welcome to the **OctalFont** documentation.

OctalFont is the shared **build tool** and the home of the **Octal font families**.
The tool lives in this repository; every family is a separate repository, mounted
under `fonts/` as a Git submodule, as Google Fonts requires.

> [!NOTE]
> These pages are also published in the [Wiki](https://github.com/octalmesh/octalfont/wiki)
> with a sidebar. The Wiki is generated from this folder on every release: edit the
> files here, never in the Wiki.

## Start Here

| I want to...                      | Read                                                         |
|-----------------------------------|--------------------------------------------------------------|
| Build a font for the first time   | [Development Guide](Development), then [Build](Technical-Build) |
| Understand how a release happens  | [Releasing](Releasing)                                    |
| Know what I may do with the fonts | [Licensing](Licensing)                                    |
| Contribute                        | [Contributing](Contributing)                              |

## All Pages

| Section                                                     | Description                                                      |
|-------------------------------------------------------------|------------------------------------------------------------------|
| [**Licensing**](Licensing)                               | MIT (tool) and OFL (fonts) licensing explained                   |
| [**Releasing**](Releasing)                               | Changesets, release pull requests, tags and GitHub Releases      |
| [**Development Guide**](Development)                     | Set up, run, build and try unreleased changes                    |
| [**Design / Overview**](Design)                   | Design philosophy, geometric constraints, and visual goals       |
| [**Design / Sketches**](Design-Sketches)          | The sketchbook-to-font design workflow                           |
| [**Technical / Architecture**](Technical-Architecture)   | Layers of the tool's code and where new things go                |
| [**Technical / Metrics**](Technical-Metrics)             | UPM, vertical metrics, and the checks that guard them            |
| [**Technical / Axes**](Technical-Axes)                   | Weight axis definition and variable-font roadmap                 |
| [**Technical / Build**](Technical-Build)                 | How to install the tool and build a font                         |
| [**Technical / Configuration**](Technical-Configuration) | `font.yaml`, `composites.yaml` and `.changeset/config.json`      |

## Community

| Page                                         | Description                                          |
|----------------------------------------------|------------------------------------------------------|
| [Code of Conduct](Code-Of-Conduct)        | How we treat each other                              |
| [Contributing](Contributing)              | Branches, pull requests, changesets                  |
| [Security](Security)                      | How to report a vulnerability                        |
| [Support](Support)                        | Where to ask and what to expect                      |
| [Accessibility](Accessibility)            | What the tool supports and where it falls short      |

Ukrainian versions of the community files are in [`uk/`](https://github.com/octalmesh/octalfont/tree/release/docs/uk).

## What Lives Where

| Topic                                   | Here (OctalFont) | In each font repository |
|-----------------------------------------|:----------------:|:-----------------------:|
| Build tool, CI and release workflows    | yes              | no                      |
| Contribution, conduct, security rules   | yes              | linked                  |
| Design philosophy of the whole family   | yes              | no                      |
| Usage, glyph table, font accessibility  | no               | yes (`docs/`)           |
| `font.yaml`, sources, `OFL.txt`         | no               | yes                     |

> [!TIP]
> GitHub generates a table of contents from the headings of each page. Click the
> **Outline** icon in the top-right corner of any file to jump between sections.

---

_Generated from [`docs/README.md`](https://github.com/octalmesh/octalfont/blob/release/docs/README.md). Edit that file; changes made in the wiki are overwritten._
