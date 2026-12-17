<div align="center">

<img src="assets/img/lp-logo.svg" alt="Lore Playing logo" width="180">

# L🫆RE PLAY

### Role-play on the canonic stories.

[Website](https://loreplaying.com/) ·
[Roadmap](https://loreplaying.com/roadmap/) ·
[Literary Atlas](https://loreplaying.com/map/) ·
[Library](https://loreplaying.com/library/) ·
[How to Play](https://loreplaying.com/workflow/)

<br>

</div>

**Lore Playing (LP)** is an evolving creative ecosystem for turning literature, mythology, history, games, and fictional worlds into interactive role-playing experiences.

The canon is the starting point—not a cage. Lore Playing gives Players, Lore Masters, researchers, writers, designers, and developers ways to explore familiar stories and imagine what happens beyond their original endings.

> **Read the past. Enter the story. Make choices. Create new lore.**

---

## Latest updates

| Update | What changed |
| --- | --- |
| 🗺️ **Literary Atlas** | Search works, authors, periods, and mapped locations, then follow narrative journeys across interactive maps. |
| 🏛️ **Library** | Browse a growing pass-it-on library of books and research resources. |
| 🎲 **Interactive D20** | Use the website's animated D20 tool at the session table. |
| 🖨️ **Printable materials** | Download a Player Character Sheet and Lore Master Guide. |
| 🎭 **Session workflow** | Follow clear preparation and play steps for Players and Lore Masters. |
| 📣 **Open roadmap** | See active meetings, planned products and features, launched work, and future projects. |
| 🌐 **New visual identity** | Explore a redesigned, responsive homepage and a bolder presentation of the Lore Playing universe. |

The newest developments are always tracked on the **[Lore Playing Roadmap](https://loreplaying.com/roadmap/)**.

---

## Explore Lore Playing

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🗺️ Literary Atlas</h3>
      <p>Explore searchable works, mapped places, literary periods, and narrative journeys.</p>
      <a href="https://loreplaying.com/map/">Open the atlas</a>
    </td>
    <td width="33%" valign="top">
      <h3>📚 Library</h3>
      <p>Discover books and resources collected for Lore Playing projects and research.</p>
      <a href="https://loreplaying.com/library/">Browse the library</a>
    </td>
    <td width="33%" valign="top">
      <h3>🎲 D20</h3>
      <p>Bring a little uncertainty into the table with an interactive D20 roller.</p>
      <a href="https://loreplaying.com/d20/">Roll the D20</a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🖨️ Print Out</h3>
      <p>Use printable character sheets and guides for Players and Lore Masters.</p>
      <a href="https://loreplaying.com/print-out/">Get the print-outs</a>
    </td>
    <td valign="top">
      <h3>🎭 How to Play</h3>
      <p>Learn the complete flow of a Lore Playing session, preparation, and pre-session work.</p>
      <a href="https://loreplaying.com/workflow/">Read the workflow</a>
    </td>
    <td valign="top">
      <h3>🧭 Roadmap</h3>
      <p>Follow upcoming meetings, tools, collections, publications, and larger projects.</p>
      <a href="https://loreplaying.com/roadmap/">View upcoming ideas</a>
    </td>
  </tr>
</table>

---

## How a project begins

Lore Playing is built around participation rather than one fixed activity:

```text
Choose a story
      ↓
Research the canon and its world
      ↓
Shape characters and roles
      ↓
Prepare the meeting and session
      ↓
Play, decide, and create new lore
```

A project may become a tabletop session, a literary atlas, a game, a publication, a collection of cards or zines, or a completely new experiment.

---

## Planned and possible directions

The [Roadmap](https://loreplaying.com/roadmap/) covers the project's active and future work. Current directions include:

- **Meetings and campaigns** inspired by literature, mythology, games, anime, and folklore
- **Character-building tools** and Lore Master support
- **Achievement and progress systems**
- **Collectible cards**, zines, chapbooks, and gamebooks
- **Research and publication projects**
- **Literary and interactive storytelling experiments**

The roadmap is intentionally open-ended: launched features may grow, planned projects may change, and new ideas may appear.

---

## Origins

Lore Playing began as **L&L (Lore and Literature)** and was later rebranded as **LP (Lore Playing)**.

The project's initial idea is preserved in this historically significant [commit](https://github.com/kamilfatsa/lpw/commit/3a0bc3dc325c418acae663e6d9a4e9d39b5825a4).

The earliest **Lore Play Workflow (LPW)** remains a useful preparation and play reference, but the project has grown beyond it. Lore Playing is now the wider name for the sessions, research, tools, publications, maps, digital experiences, and community projects being created around canonical stories.

---

## Technology

This repository contains the Lore Playing website and open-source site tooling:

- [Hugo](https://gohugo.io/) static site generator
- [Blowfish](https://blowfish.page/) theme with custom layouts and styles
- Hugo Modules
- Custom JavaScript and CSS
- [Leaflet](https://leafletjs.com/) for the Literary Atlas
- [Typst](https://typst.app/) for printable document sources
- GitHub Pages and GitHub Actions

---

## Local development

### Requirements

- [Hugo Extended](https://gohugo.io/installation/)
- [Go](https://go.dev/) for Hugo Modules

### Run locally

```bash
hugo server
```

Open `http://localhost:1313/`.

### Build

```bash
hugo --minify
```

The production output is written to `public/`.

### Important folders

| Path | Purpose |
| --- | --- |
| `content/` | Pages, works, roadmap, library, workflow, and print-out content |
| `layouts/` | Hugo templates and section layouts |
| `assets/css/` | Custom website styles |
| `assets/js/` | Homepage and interactive features |
| `data/` | Library, map, roadmap-support, contributor, and contribution data |
| `typst/print-outs/` | Sources for printable documents |
| `static/print-outs/` | Published printable PDFs |

---

## Contributing

Lore Playing welcomes many kinds of contribution:

- Literary, historical, or cultural research
- Writing, editing, and proofreading
- Story and character design
- Game and session design
- Web development and accessibility
- Typography and visual design
- Maps and data
- Printable resources and publications

You do not need to be a programmer to contribute. Open an issue or start a discussion with ideas, corrections, or project proposals.

---

## License

The website source code is available under the [MIT License](LICENSE).

This license applies to the Hugo templates, custom stylesheets, JavaScript, build configuration, and website tooling. It does **not** cover the Lore Playing logo or brand assets, editorial and research content, data files, printable materials, project-specific subprojects, or TÜBİTAK 2209-A research details. Those materials remain subject to their own copyright or permissions.

Lore Playing is an umbrella for distinct projects, tools, and products. Each may be released as open source or remain proprietary; its own license or terms determine how it may be used. The MIT License for this website does not extend to them.

Third-party dependencies retain their own licenses. See [Third-party notices](THIRD_PARTY_NOTICES.md).

---

<div align="center">

**L🫆RE PLAY**

*Role-play on the canonic stories.*

[Lore Playing website](https://loreplaying.com/) ·
[Roadmap](https://loreplaying.com/roadmap/)

</div>
