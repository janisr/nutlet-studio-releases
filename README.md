# Nutlet Studio — releases

Installers for **Nutlet Studio**, a small Windows app for managing a workshop's
products, materials and paperwork.

This repository holds **only release files**. There is no source code here; the
source is private. It exists because the app checks for updates by reading a public
feed, and a public feed needs a public place to live — nothing more.

## Installing

Download the latest `nutlet-studio-setup-<version>.exe` from
[Releases](../../releases/latest) and run it.

The builds are **not code-signed**, so Windows SmartScreen will warn you the first
time. Choose **More info → Run anyway**. A signing certificate costs money and buys
one thing: the absence of that warning.

## Updating

You should not need this page again. The app checks for new versions on its own and
offers them in a bar at the top of the window — you press **Lejupielādēt**, then
**Aizvērt un atjaunināt**. Nothing downloads or installs on its own.

**Studio opens without a window?** Download 0.2.23 or newer here and run it; your data stays.
If the installer says that Nutlet Studio is running, press **OK**.

**Studio atveras bez loga?** Lejupielādē šeit 0.2.23 vai jaunāku versiju un palaid to; tavi
dati paliek. Ja instalētājs angliski pasaka, ka Nutlet Studio darbojas, nospied **OK**.

## What each release contains

| File | What it is |
|---|---|
| `nutlet-studio-setup-<version>.exe` | the installer |
| `nutlet-studio-setup-<version>.exe.blockmap` | lets the app download only what changed |
| `latest.yml` | the version feed the app reads |

All three must be present for updates to work.
