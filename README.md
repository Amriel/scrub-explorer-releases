# Scrub Explorer

A file manager for folders full of video and renders. It differs from
Explorer in one thing: **a tile shows the whole clip, not one frame** —
move the mouse across a tile and the frame follows the cursor. Two
hundred renders can be reviewed in half a minute without opening a
single file.

This repository holds the **installers**. The code lives in a separate
private repository; nothing here needs an account or a token.

**[⬇ Download for Windows](../../releases/latest)** — take the
`ScrubExplorer-<version>-setup.exe` file.

**[⬇ Download for Mac (Apple Silicon)](../../releases/tag/v2.9.74)** — take
the `ScrubExplorer-2.9.74-mac-arm64.dmg` file. How to open it the first time
is described on that page.

---

## Install

Windows 10 or 11, 64-bit. Run the installer and it is done:

- **no administrator rights** — it installs into your own profile
  (`%LOCALAPPDATA%\Programs\ScrubExplorer`), touches nothing system-wide;
- **ffmpeg is already inside** — nothing else to download or put on PATH;
- optional during setup: a desktop shortcut, and an
  **"Open in Scrub Explorer"** item in the Explorer context menu.

**SmartScreen will warn you.** The installer is not signed with a code
certificate (they cost money and are tied to a company). Windows shows
"Windows protected your PC" → **More info** → **Run anyway**. If you
would rather not take that on trust, check the hash first — see below.

**Close the app before updating.** A running copy holds its own DLLs and
Windows will not let anyone replace them. Since 2.9.5 the installer asks
you first instead of failing halfway through.

To remove it: Settings → Apps → Scrub Explorer, or the uninstaller in
the install folder. Your settings and thumbnail cache live in your
profile and are removed with it.

## Check what you downloaded

Every installer has a `.sha256` file next to it. In PowerShell:

```powershell
Get-FileHash ScrubExplorer-2.9.5-setup.exe -Algorithm SHA256
```

The number it prints must match the one inside the `.sha256` file. If it
does not, the file is damaged or is not ours — do not run it.

## Updates

The app checks this repository by itself, roughly once a day, and offers
the new version when there is one. Downloading and starting the
installer happens from inside the app; you only confirm.

The update source is fixed to this repository and cannot be pointed
elsewhere: an update is a downloaded installer being launched, and
choosing where that comes from is a risk with no upside. Automatic
checking can be switched off in Settings.

## First steps

1. **Open a folder** — the address bar, the tree on the left, or drag a
   folder onto the window.
2. **Move the mouse across a tile.** The frame follows the cursor: the
   left edge is the start of the clip, the right edge is the end. There
   is nothing to click.
3. **Sort the batch.** `K` marks "keep", `X` marks "reject", `U`
   clears the mark. The status bar counts them, and the filter shows
   only what is marked.
4. **Look closer.** `Space` opens the preview, `C` compares up to four
   files side by side with synchronised scrubbing, `Ctrl+I` shows
   metadata — for ComfyUI images that includes the graph, the prompt and
   the models.

Useful keys: `Ctrl+T` new tab · `Ctrl+D` pin the folder · `F5` refresh ·
`F2` rename · `Delete` to the recycle bin · `Ctrl+Z` undo · `Alt+←`
back · `Ctrl+L` edit the path · `Ctrl+R` resize videos.

Beyond that: two panes side by side, archives (ZIP, 7z, RAR) opening as
folders, search across the whole tree on Enter, duplicate detection by
content, folder sizes, pinned-folder groups — including one that MEGA,
Dropbox or OneDrive fills in by itself.

## Formats

Video: MP4, MOV, MKV, WebM, AVI, M4V, MPG, WMV, FLV, TS, M2TS, MXF.

Images: PNG, JPEG, WebP (including animated), GIF, BMP, TIFF, AVIF,
HEIC/HEIF/HIF from phones and cameras, and EXR, HDR, DPX from render and
edit pipelines.

Documents with page previews: PDF, AI, PSD, PSB.

## If something goes wrong

Open an [issue](../../issues) — write what you did, what you expected
and what happened instead. A screenshot and the version number (Settings
→ the bottom line) help more than anything else.
