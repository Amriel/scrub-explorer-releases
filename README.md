# Scrub Explorer — downloads

This repository holds **installers only**. The code lives in a separate
private repository.

## Download

The current installer is on the [Releases](../../releases/latest) page.

A `.sha256` file sits next to each installer. To check what you
downloaded (PowerShell):

```powershell
Get-FileHash ScrubExplorer-2.9.1-setup.exe -Algorithm SHA256
```

The number it prints must match the one in the `.sha256` file.

## Updating from inside the app

Scrub Explorer can check for updates by itself. In Settings, in the
**Update address** field, enter:

```
github:Amriel/scrub-explorer-releases
```

Leave "Access token (GitHub)" empty — this repository is public and
needs no token.
