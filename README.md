# Hoshi Reader for Linux (unofficial)

> **This is an unofficial, community-made Linux port.** It is not made, endorsed or
> supported by the Hoshi Reader author. Please report problems with *this build*
> [here](../../issues), not to the upstream project.

[Hoshi Reader Desktop](https://github.com/Manhhao/Hoshi-Reader-Desktop) by
[Manhhao](https://github.com/Manhhao) is a Japanese EPUB reader with a pop-up
dictionary, Anki mining and audiobook support (Sasayaki), built with Tauri and Svelte.
Upstream ships macOS and Windows builds only. This repository holds a small set of
patches that make it build and run on Linux, plus the packaging to install it.

![Hoshi Reader on Linux: vertical text with the dictionary pop-up open](docs/screenshot.png)

| | |
|---|---|
| **Based on upstream** | v1.3.3 |
| **Linux build revision** | 1.3.3-2 |
| **Platform** | Linux x86_64 |
| **Tested on** | Arch Linux, KDE Plasma (Wayland): package and AppImage<br>Ubuntu 26.04.1, GNOME: AppImage |
| **License** | GPL-3.0-or-later, same as upstream |

## Install

| You use | Install |
|---|---|
| Arch Linux (or an Arch-based distribution) | the [Arch package](#arch-linux-build-the-package-yourself) |
| Anything else: Ubuntu, Fedora, Debian, … | the [AppImage](#other-distributions-appimage-experimental) |

### Arch Linux: build the package yourself

```sh
git clone https://github.com/YashaNoos/Hoshi-Reader-for-Linux-unofficial-.git
cd Hoshi-Reader-for-Linux-unofficial-/arch
makepkg -si
```

The first build takes about 10 minutes and a few GB of disk space and needs a network
connection (it downloads upstream's source at the matching release tag, applies the
patches in [`arch/`](arch), and fetches the Rust and Node dependencies).

### Arch Linux: pre-built package

Download the `.pkg.tar.zst` from the [Releases](../../releases) page, check it against
the `.sha256` file next to it, and install it:

```sh
sha256sum -c hoshi-reader-linux-*.pkg.tar.zst.sha256
sudo pacman -U hoshi-reader-linux-*.pkg.tar.zst
```

Pre-built packages are built by [GitHub Actions](.github/workflows/build-arch.yml) from
this repository in a clean Arch container. Arch is a rolling release: if a system
update breaks a pre-built package, rebuild it with `makepkg` or wait for a new release.

### AUR

An AUR package is planned.

### Other distributions: AppImage (experimental)

One file that runs without installing anything. Download the `.AppImage` from the
[Releases](../../releases) page, check it, make it executable and start it:

```sh
sha256sum -c Hoshi-Reader-for-Linux-*.AppImage.sha256
chmod +x Hoshi-Reader-for-Linux-*.AppImage
./Hoshi-Reader-for-Linux-*.AppImage
```

- **Requirements:** x86_64 and glibc 2.39 or newer (Ubuntu 24.04, Fedora 40, Debian 13
  or later). It is built on Ubuntu 24.04 and does not run on older systems.
- **A Japanese font** must be installed on the system, for example Noto Sans CJK JP
  (Ubuntu/Debian: `fonts-noto-cjk`, Fedora: `google-noto-sans-cjk-fonts`; most
  desktop installs already have one).
- **It is large** (~175 MB) because it carries its own WebKitGTK, GTK and GStreamer.
- **App menu entry:** the AppImage does not add one by itself.
  [Gear Lever](https://flathub.org/apps/it.mijorus.gearlever) (from Flathub) can add it
  to your app menu and keep track of updates.
- **Updating:** download the new AppImage from the Releases page and replace the old
  file. Your library is kept (see [Where things are stored](#where-things-are-stored)).
- **Anki** installed as a Flatpak or Snap works.

The AppImage is built by [GitHub Actions](.github/workflows/build-arch.yml) from the
same upstream tag and patches as the Arch package. It is new: please report problems,
with your distribution and desktop.

### Building on other distributions

The patches should apply anywhere upstream's
[build requirements](https://github.com/Manhhao/Hoshi-Reader-Desktop#development)
are met (Rust, Node with pnpm, CMake, a C++23 compiler, WebKitGTK 4.1). The
[AppImage job](.github/workflows/build-arch.yml) shows the steps on Ubuntu 24.04.

Upstream 1.3.3 needs Rust 1.99 or newer (`rustup update`). The dictionary engine needs
GCC 14 or newer: Ubuntu 24.04's default compiler is GCC 13, so install `g++-14` and
build with `CC=gcc-14 CXX=g++-14`.

CMake must be 3.31 or newer (glaze, in the dictionary engine, requires it). Ubuntu
24.04's `cmake` package is 3.28, so install a newer one, for example with
`pipx install cmake` (make sure `~/.local/bin` comes first in your `PATH`) or from
[Kitware's apt repository](https://apt.kitware.com/). Check with `cmake --version`.

## Limitations

Please read these before installing.

- **Google Drive sync does not work out of the box.** The official builds contain
  Google credentials that are not part of the public source, so a build from source
  cannot sign in. If you create your own Google Cloud OAuth client, you can build with
  `HOSHI_GOOGLE_CLIENT_ID` and `HOSHI_GOOGLE_CLIENT_SECRET` set (see the comment in the
  [PKGBUILD](arch/PKGBUILD)); sign-in tokens are kept in KWallet or GNOME Keyring. This path
  is implemented but **has not been tested**. If you rely on syncing with the iOS or
  Android apps, this build is not for you yet.
- **Sasayaki transcription** works, for Japanese audio only. Match → Transcription → Model
  chooses the speech model: NVIDIA parakeet-tdt_ctc-0.6b-ja (default, ~630 MB, from this
  repository's releases) or ReazonSpeech k2 v2 (~160 MB, from Hugging Face, the model of
  Hoshi Reader Android). On first use the chosen model is downloaded into
  `~/.cache/de.manhhao.hoshi/Models/` and checked with SHA-256. After that it runs
  fully offline. It was verified on short test audio (mp3, m4b, flac) but not on
  full-length audiobooks.
- **Tested on few setups:** Arch Linux with KDE Plasma on Wayland (package and
  AppImage) and Ubuntu 26.04.1 with GNOME (AppImage). Other desktops, X11 and other
  distributions are unverified.
- **x86_64 only.**
- **No in-app updates.** The updater is disabled on Linux; update through your package
  manager, or download the new AppImage from the Releases page.
- **Highlights in vertical text sit slightly high.** WebKitGTK draws vertical text about
  0.13em below where it lays it out, so highlights drawn by the browser look shifted up.
  The lookup highlight is corrected; your colored highlights, search results and the
  Sasayaki line highlight still show the offset.
- **Fullscreen could go black with fractional scaling and several monitors.** On KDE
  Plasma, with a fractional scale (e.g. 175%) on one monitor and a second monitor at a
  different refresh rate, a fullscreen Hoshi window could turn that screen black while
  the mouse cursor was over it (seen on an AMD GPU). The cause is in KWin and the
  graphics driver. Since 1.3.3-2 Hoshi avoids what most likely triggers it (patch
  `0030`), but this has not been confirmed on an affected computer yet. If it still
  happens, please report it; a whole-number scale (100% or 200%) on that monitor
  avoids it.
- **A Japanese font is required.** The Arch package depends on `noto-fonts-cjk`; for
  the AppImage, install one yourself (see above). Without it, fontconfig falls back to
  a Chinese font.

## What is different from upstream

Each patch in [`arch/`](arch) is one self-contained change:

| Patch | What it does |
|---|---|
| `0001-linux-support` | Makes the app compile on Linux: clipboard, audio decoding, keyring storage for sign-in tokens. |
| `0002-linux-audio-loopback-server` | Audiobook playback. WebKitGTK cannot play `<audio>` from custom URL schemes, so audio is served through a small local loopback server. |
| `0003-linux-japanese-vertical-text` | Correct vertical Japanese text: rotated punctuation and long-vowel marks, Japanese instead of Chinese fonts, furigana placed as close to the text as on Windows/macOS, in vertical and horizontal text. In vertical text the Sasayaki underline runs between the text and the furigana instead of through them. |
| `0004-linux-desktop-file-dialog` | Uses your desktop's own file dialog (for example Dolphin on KDE) through xdg-desktop-portal when available. |
| `0006-linux-sasayaki-transcription` | On-device Sasayaki transcription using sherpa-onnx and the ReazonSpeech model, plugged into upstream's transcription layer (the transcript is matched to the book by upstream's own aligner). |
| `0007-linux-wayland-context-menu` | Right-click menus open at the pointer on Wayland. |
| `0008-linux-attribution-and-updater` | Adds this build's components to the in-app attribution page and disables the updater on Linux. |
| `0009-linux-clipboard-monitor-reselect` | Clipboard monitor no longer resets the dictionary pane to the first word when you click another word in the search text. |
| `0010-linux-clipboard-read-off-main-thread` | Fixes a crash when copying text inside the app (for example from a definition) while the clipboard monitor is on. |
| `0011-linux-appimage-theme` | AppImage only: the app's Light/Dark setting applies to books, the dictionary and right-click menus even when the desktop uses the other color scheme. No effect in the Arch package. |
| `0012-linux-webkitgtk-2.54-popup-subresources` | WebKitGTK 2.54 blocks fonts, images and scripts from the app's other URL schemes inside the dictionary popup. Loads them another way so the kanji stroke-order font, dictionary images and lookups inside definitions keep working. |
| `0013-linux-system-theme` | The "System" theme follows the desktop's light or dark color scheme (read from the desktop portal, as set by KDE and GNOME). Before, it was always light. |
| `0014-linux-anki-cover-as-data` | Sends the book cover to Anki as data instead of a file path, so the Picture field also works when Anki is a Flatpak or Snap (which cannot read Hoshi's data folder). |
| `0015-linux-lookup-highlight-size` | The highlight on a looked-up word is as wide as the text on every line. WebKit stretched it toward the previous line on all but a paragraph's first line. |
| `0016-linux-lookup-highlight-offset` | In vertical text WebKitGTK draws characters about 0.13em below their layout boxes, so highlights looked shifted up. The lookup highlight is moved down onto the characters. |
| `0017-linux-dark-theme-selected-buttons` | In the dark theme, the selected choice in segmented buttons (Layout/Display/Popup, Paginated/Continuous, …) is shown lighter so it stands out. Upstream only darkens it slightly, which is barely visible on a dark background. |
| `0018-sasayaki-merge-short-cues` | Sasayaki: new "Merge short cues" setting in Match, for Transcription and Subtitles. The default, ≤ 1 character, cuts cues exactly like upstream. Raised to 2–6, a comma-separated piece that short is not made a cue on its own: a short opening (だが、) joins the text after it, a short ending (、きっと。) the text before it. With subtitles, a cue that short joins the cue next to it when both follow each other in the book within one sentence. Not in upstream. |
| `0019-sasayaki-parakeet-ja` | Transcription can use NVIDIA's parakeet-tdt_ctc-0.6b-ja model (the default) or ReazonSpeech k2 (Match → Transcription → Model). Parakeet hears names and clauses after pauses that ReazonSpeech dropped, and writes words in kanji like the book (明日, not あした), so far more of the text matches. The audio is given to it in pieces of 15–30 s, since it uses the context; ReazonSpeech keeps the cutting of the other platforms. A saved transcription remembers its model: switching model transcribes the audio again. Transcriptions saved by builds before 1.3.3 are converted to upstream's new file format instead of being started over. The model download gives up with an error when no data arrives for 45 s (a frozen connection used to hang matching until the app was restarted), and Pause works while it waits. |
| `0020-sasayaki-aligner-unlikely-matches` | Sasayaki matching: a lone kana that matches between differences is ignored when it cannot belong there. Example: the transcript writes あした for the book's 明日, and its あ was matched to the book's next あ (「あ、明日？」), giving that cue the wrong audio. Not in upstream. |
| `0021-linux-wheel-whole-pixels` | Text no longer turns blurry on every other mouse-wheel click ([#3](../../issues/3)). On KDE a click reaches WebKitGTK as 1.5 steps, which it multiplies by a step size taken from the window height; at about half of all window heights that gave half-pixel distances (e.g. 139.5 px), so every other click left the text between screen pixels. Each click is now rounded to whole pixels (140, 139, 140, … px), with the same total distance. `HOSHI_WHEEL_SNAP=0` turns it off. |
| `0022-linux-context-menu-failed-popup` | Fixes the app getting stuck after a right-click menu: the close button and Alt+F4 did nothing and no menu opened anymore, so it had to be killed. The app waits for GTK to report that a menu closed, and GTK sometimes hides a menu without reporting it: on KDE Wayland when KWin closes the menu itself (a click on the title bar while the menu is open, or right-clicking the title bar), and on X11 when another program holds the keyboard or mouse as the menu opens. A menu that is no longer shown now counts as closed. |
| `0023-linux-close-fallbacks` | Closing the window always ends the app. With a book open, the reader saves your reading session before the window closes; if that page has crashed or hangs, the window now closes after 3 s instead of never. As a last resort, the app exits if it is still running 20 s after you closed the window, after writing what was still waiting to be saved. |
| `0024-linux-clipboard-change-count` | With the clipboard monitor on, a word you type into the dictionary search box stays searched. Before, the copied text came back and was searched again a moment after you pressed Enter. The monitor recognizes a new copy by a number, and that number was rounded on its way through the page, so every check (about three per second) looked like a new copy. |
| `0025-linux-scan-needs-pointer-motion` | After a Shift lookup, releasing Shift and then scrolling the pop-up or turning the page no longer looks up the word that lands under the pointer. WebKitGTK sends a mousemove when content moves under a still pointer, and it still reported Shift as held after the key was released. Holding the scan key and moving the pointer works as before. |
| `0026-linux-font-weights` | The font weight setting (Appearance → Weight, new in upstream 1.3.3) on Linux, for installed and imported fonts. Upstream looks the weights up through macOS and Windows only and does not compile without this; here fontconfig lists them. |
| `0027-linux-input-settings` | Settings that do not fit Linux: hides "Automatically Switch to Japanese IME", which does nothing on Linux (use your input method, or the new "Convert Romaji to Kana"), and calls the Super key "Super" instead of "Windows" in shortcuts. |
| `0028-linux-invalid-language-tag` | Home and Statistics open with every system locale. With `C.UTF-8`, or a locale like `sr_RS@latin`, WebKitGTK reports the language as "C" or "sr-RS@latin", which are not valid language tags: Home showed "No Books" and Statistics did not open. |
| `0029-linux-bookshelf-scroll-jump` | Jumping far down the bookshelf (End key) lands in the right place after a right-click action such as Rename. Since upstream 1.3.3 only the books near the visible ones are drawn, and WebKit lost the scroll position when the book that had the focus was removed. |
| `0030-linux-fullscreen-black-screen` | Aims to stop the black screen in fullscreen on KDE Plasma with fractional scaling and a second monitor (see [Limitations](#limitations)). KWin hands an opaque fullscreen window straight to the graphics hardware, which most likely fails when it has to shrink the picture and show the cursor on top. Hoshi now leaves one pixel out of the area it declares opaque in fullscreen, so KWin draws the window itself; nothing looks different. Only on Wayland with a scale above 100%; `HOSHI_FULLSCREEN_SCANOUT=1` turns it off. |

The compiler flags in the PKGBUILD work around newer GCC versions (15/16) breaking
upstream's C++ dictionary engine because of missing standard `#include`s.

To build **without** transcription, append `-- --no-default-features` to the
`pnpm tauri build` line in the PKGBUILD. That also drops the sherpa-onnx download.

## Where things are stored

- Library (books, dictionaries, fonts, statistics): `~/.local/share/de.manhhao.hoshi/`
- Transcription model: `~/.cache/de.manhhao.hoshi/Models/` (safe to delete)
- Audiobook files are **not copied**; the app remembers their path.

## Credits and third-party components

Everything that matters is Manhhao's work: this repository only adds the Linux layer.
The Sasayaki transcription pipeline is ported from
[Hoshi Reader Android](https://github.com/HuangAntimony/Hoshi-Reader-Android) by
HuangAntimony (GPL-3.0), and uses NVIDIA's
[parakeet-tdt_ctc-0.6b-ja](https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja) model
(CC-BY-4.0, converted to sherpa-onnx and quantized to int8) or the
[ReazonSpeech](https://huggingface.co/reazon-research/reazonspeech-k2-v2) model by
Reazon Research (Apache-2.0) through
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

Components added by the Linux build:

| Component | Used for | License | Link |
|---|---|---|---|
| **Hoshi Reader Android** (HuangAntimony) | The Sasayaki transcription pipeline (voice-activity segmentation, parallel recognition, stitching) is a port of its approach and constants. | GPL-3.0 | https://github.com/HuangAntimony/Hoshi-Reader-Android |
| **parakeet-tdt_ctc-0.6b-ja** (NVIDIA) | Japanese speech recognition model (trained on ReazonSpeech v2.0). Converted to sherpa-onnx (transducer branch only) and quantized to int8 for this build; about 630 MB. The default model. Downloaded on first use from this repository's [model release](https://github.com/YashaNoos/Hoshi-Reader-for-Linux-unofficial-/releases/tag/model-parakeet-ja-1) and verified with SHA-256. Not included in the package. | CC-BY-4.0 | https://huggingface.co/nvidia/parakeet-tdt_ctc-0.6b-ja |
| **ReazonSpeech k2 v2** (Reazon Research) | Japanese speech recognition model, int8 build; about 160 MB. Used when chosen in Match (Transcription → Model). Downloaded on first use from a pinned Hugging Face revision (`291488c8151be24d7da4bf7af26e533fad96e407`) and verified with SHA-256. Not included in this repository or in the package. | Apache-2.0 | https://huggingface.co/reazon-research/reazonspeech-k2-v2 |
| **sherpa-onnx** (k2-fsa) | Speech recognition runtime (Rust crate `sherpa-onnx` 1.13.8 and the prebuilt static library for the same version, linked into the binary). | Apache-2.0 | https://github.com/k2-fsa/sherpa-onnx |
| **ONNX Runtime** (Microsoft) | Inference engine contained in the sherpa-onnx static library. | MIT | https://github.com/microsoft/onnxruntime |
| **Symphonia** | Audio decoding (mp3, AAC/m4b/m4a, ALAC, FLAC, Ogg Vorbis, WAV) for transcription and duration reading. | MPL-2.0 | https://github.com/pdeljanov/Symphonia |
| **arboard** | Clipboard access on Wayland and X11. | MIT OR Apache-2.0 | https://github.com/1Password/arboard |
| **zbus-secret-service-keyring-store** | Stores Google Drive sign-in tokens in the desktop Secret Service (KWallet, GNOME Keyring). | MIT OR Apache-2.0 | https://github.com/open-source-cooperative/zbus-secret-service-keyring-store |
| **gtk-rs (gtk3-rs)** | Positioning context menus relative to the app window on Wayland and noticing menus GTK closed without reporting it; rounding mouse-wheel scrolling to whole pixels; the opaque area of the fullscreen window; the last-resort exit after the window is closed. | MIT | https://github.com/gtk-rs/gtk3-rs |

[THIRD_PARTY.md](THIRD_PARTY.md) has the same list with more detail on the source code.
The list is also shown in the app under About, Dependencies and Attribution.

## Contributing

Bug reports are most useful with your distribution, desktop environment, whether you
use Wayland or X11, and the terminal output of `hoshi-reader`. If you can test another
distribution or desktop, please say so in an issue.

If Linux support is welcome upstream, these patches are meant to be easy to turn into
a pull request. If that happens, this repository will point there.

## License

GPL-3.0-or-later, the same as upstream. See [LICENSE](LICENSE).
