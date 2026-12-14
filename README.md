# RSP CX Preflight: releases

Installers for **RSP CX Preflight**, a Revit add-in (Revit 2024 to 2027) for checking models before IFC export to CORENET X. The source code is not public; this repo only holds releases.

## Install

1. Download `RSP-CX-Preflight-vX.Y.Z.zip` from the [latest release](../../releases/latest).
2. Extract it, right-click `install.ps1` and choose **Run with PowerShell**
   (or run `powershell -ExecutionPolicy Bypass -File install.ps1`).
   It installs for every Revit version on the PC, for your Windows user only.
3. Start Revit. Preflight has its own ribbon tab.

## Updates

Preflight checks for a new release when Revit starts (at most once a day), and when you click **Check for Updates** on its ribbon tab. An update installs beside the running version and takes effect the next time Revit starts.

## Checking a download

Each release has a `.sha256` checksum for the zip, and the add-in files are digitally signed. The add-in refuses an update whose checksum or signatures don't match.