<div align="center">

<img src="docs/media/banner.svg" alt="OpenStory: an open-source v83 client for Cosmic servers" width="100%">

<img src="https://img.shields.io/badge/C++-2b3137?style=for-the-badge" alt="C++"> <img src="https://img.shields.io/badge/Open%20Source-2b3137?style=for-the-badge" alt="Open Source"> <img src="https://img.shields.io/badge/Maintained-2026-2b3137?style=for-the-badge" alt="Maintained">
<br>
<a href="https://github.com/rdiol12/OpenStory/actions/workflows/build.yml"><img src="https://github.com/rdiol12/OpenStory/actions/workflows/build.yml/badge.svg" alt="Build"></a>
<a href="https://github.com/rdiol12/OpenStory/releases/tag/latest"><img src="https://img.shields.io/badge/download-latest%20build-f59e2b" alt="Latest build"></a>

**[Download](#download)** · **[Screenshots](#screenshots)** · **[Features](#features)** · **[Building](#building)** · **[Configuration](#configuration)**

<a href="https://www.buymeacoffee.com/rdiol12" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="45"></a>

*If my work helped you, a coffee keeps the next project coming.*

</div>

---

OpenStory is a resurrected, actively maintained v83 MapleStory-compatible client built on
[HeavenClient](https://github.com/HeavenClient/HeavenClient). It connects to
[Cosmic](https://github.com/P0nk/Cosmic) servers, renders with OpenGL and loads its
assets from NX files.

## Screenshots

<!--
  Add captures to docs/media/ and uncomment the rows below.
  Keep GIFs under ~8 MB (about 800px wide, 15 fps) so the page stays fast.

<div align="center">

| | |
|:---:|:---:|
| <img src="docs/media/login.png" width="400"><br>Login and world select | <img src="docs/media/char-select.png" width="400"><br>Character select |
| <img src="docs/media/combat.gif" width="400"><br>Combat and skills | <img src="docs/media/ui.png" width="400"><br>Inventory, quests and Quest Helper |
| <img src="docs/media/hebrew-chat.png" width="400"><br>Hebrew / RTL chat | <img src="docs/media/ps5.gif" width="400"><br>PS5 controller navigation |

</div>
-->

## Download

Every push to `master` publishes a Windows build of the client and launcher to the rolling
[**latest** release](https://github.com/rdiol12/OpenStory/releases/tag/latest).
You still need your own v83 NX files and a Cosmic server; see [Configuration](#configuration).

| Platform | Status | Guide |
|----------|--------|-------|
| Windows | Supported | [Building](#building) |
| macOS (Apple Silicon) | Supported | [macOS build and app bundle guide](resource/macos/README.md) |
| PS5 | Experimental, on the `ps5` branch | [PS5 build and play guide](https://github.com/rdiol12/OpenStory/blob/ps5/platform/ps5/README.md) |

The PS5 port adds controller navigation, native keyboard entry, server selection and
streamed NX loading.

## Features

### Gameplay
- Full v83 client connecting to Cosmic servers
- Login flow, character select, world/channel select, PIC entry
- Combat, skills, buffs, inventory, quests, NPCs, chat
- Storage, buddy list, party, guild, shops, cash shop, skill macros
- Pets, mounts and gamepad support
- Distance-based (spatial) sound for world events

### Graphics and windowing
- NX file-based assets, OpenGL rendering, GLFW windowing
- Fullscreen, UI scaling up to 4K, drag-and-drop windows

### Text and input
- Fonts are **compiled into the binary** (Roboto + Noto Sans Hebrew), so the client needs no
  font files at runtime and never depends on `C:/Windows/Fonts`.
- **Right-to-left text** (Hebrew): Unicode bidi reordering, right-aligned wrapping, and a
  caret that tracks the visual position rather than the byte offset.
- **Unicode input** via the OS keyboard layout, with character-safe editing: backspace,
  delete and the arrow keys move whole characters, not bytes.
- Inline icons in chat (`#v/#i/#q/#s/#f/#e`) and an emoticon picker on the chat bar.

> [!NOTE]
> Non-ASCII text requires the server to use UTF-8. On Cosmic that is `CHARSET: UTF-8` in
> `config.yaml`. Its `CharsetConstants` whitelist must contain UTF-8, or it silently falls
> back to US-ASCII and turns everything into `?`.

### Quest Helper

Track up to 5 quests at once with live progress updates.

- **Add a quest**: open the Quest Log (Q), go to In-Progress, then drag a quest into the Quest Helper (or double-click an opened quest)
- **Remove a quest**: click the X button next to the quest name
- **Reorder**: drag a quest name up or down within the Quest Helper
- **Collapse/Expand**: click a quest name to toggle its requirements
- **Auto-track**: click the AUTO button to fill the helper with your active quests

### Custom and experimental

These are client-side additions that a stock Cosmic server does not support:

| Feature | Status | Notes |
|---------|--------|-------|
| Event System | WIP | Custom `EVENT_INFO` / `REQUEST_EVENT_INFO` packets; needs a server-side handler |
| Monster Life / Monster Battle | WIP | Custom protocol, see [docs/PROTOCOL_MONSTER.md](docs/PROTOCOL_MONSTER.md) |
| HP/MP Warning | Working | Client-only |
| Graphics/Effects Quality | Working | Client-only |

## Building

### Requirements
- Visual Studio 2022+, Windows SDK, CMake 3.15+
- Dependencies: GLFW, GLEW, FreeType, Bass audio, NoLifeNx, Asio

For Apple Silicon macOS, follow the [macOS build and app bundle guide](resource/macos/README.md).

### Build
```bash
cmake -S . -B build
cmake --build build --config Debug --target OpenStory
# Output: wz/OpenStory.exe
```

Fonts are compiled in via the generated `src/Graphics/EmbeddedFonts.{h,cpp}`, which are
committed, so there is no extra build step.

## Configuration

1. Put compatible v83 NX files in `wz/`, using the v83 UI file as `UI.nx`.
2. Create a `Settings` file beside the client executable and point it at your Cosmic
   server's reachable address and login port:

   ```ini
   ServerIP = 127.0.0.1
   ServerPort = 8484
   SaveLogin = false
   ```

3. Start the server, open the client, and log in with an account created on that server.

The default address is loopback and does not select a public server. Use `127.0.0.1` only
when the server runs on the same computer. On PS5, enter the address on the server
selection screen. Display preferences such as `VSync` and `Fullscreen` can also be changed
in `Settings`.

## Project layout

| Path | Contents |
|------|----------|
| `src/` | Client source: rendering, UI, networking, gameplay |
| `launcher/` | Windows launcher (C#/WPF) with updater and news feed |
| `platform/` | Platform-specific code (iOS port, shared helpers) |
| `resource/` | Icons, embedded fonts, macOS bundle files |
| `docs/` | Protocol notes and README media |
| `tests/` | Python checks for session framing, crash logs and launcher config |

## Credits

- **Daniel Allendorf & Ryan Payton**: original [HeavenClient](https://github.com/HeavenClient/HeavenClient)
- **rdiol12**: v83 Cosmic compatibility, UI systems, packet handlers, PS5 port
- **asafshitrit**: macOS (Apple Silicon) support

## License

GNU Affero General Public License v3. See [LICENSE](LICENSE).
