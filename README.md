# Zone Relay

Zone Relay is a portable Windows x64 launcher for **S.T.A.L.K.E.R. Anomaly GAMMA**. Install the game, update the modpack, and manage Mod Organizer 2 profiles from the screen of a rendered 3D PDA. The charcoal handheld has a transparent background, stays above ordinary desktop windows, and powers down when you close it.

## Install GAMMA

You’ll need Windows x64, an internet connection, and about **150 GB of free space** on the destination drive for a fresh installation and its download cache.

1. Extract the entire `Zone Relay - Windows x64.zip` archive. Open `Zone Relay.exe` inside the extracted folder.
2. On **Overview**, select **Install GAMMA** and choose a parent folder, such as `D:\Games\Zone`. Zone Relay creates `Anomaly`, `GAMMA`, and `Cache` inside it.
3. Tick any optional add-ons you want, then select **Start transfer**. On first use, Zone Relay fetches the community installer and verifies its SHA-256 digest. The installer downloads and extracts the game and mods automatically.
4. Follow the transfer in **Downloads**. The PDA shows the operation, archive filename, and percentage when available. It retries temporary connection failures up to twice. If a transfer stops and the installer saved its progress, choose **Resume**.
5. Select **Play GAMMA** to open Anomaly Launcher through Mod Organizer 2 (MO2) with your selected profile.

## Link or update an existing installation

Select **Link existing** and choose the portable GAMMA folder containing `ModOrganizer.exe`. If prompted, select the matching Anomaly folder containing `AnomalyLauncher.exe`.

Close the game and MO2, then open **Downloads → Check for updates**. Review the changes and select **Apply update**. If the launcher offers **Synchronize install**, the linked installation needs a one-time installer pass to establish its update baseline. Synchronizing can download files and reset mod states in the base GAMMA profile.

Zone Relay backs up each profile’s mod list before synchronization or update. Find those copies under **Settings → Open update backups**. These backups contain mod lists only. Keep a separate copy of saves or custom mod files you want to preserve.

## Manage mods and optional packs

In **Mod library**, select an MO2 profile, search for a mod, and use its switch to enable or disable it. Changes are saved immediately. Close the game and MO2 before editing. Each toggle also saves the previous mod list beside `modlist.txt` as `modlist.txt.zone-relay.bak`.

The installer offers **12 optional GAMMA add-ons**, including Black Market, Headgear Animations, RETUNE Ambient Sounds, and Better Stats Bar. You can also select them later in **Downloads → Enable selected add-ons**.

**Escape From Pripyat (EFP)**, **S.T.A.L.K.E.R. Anthology**, and **HayZee’s Anomaly Community Remaster (HACR)** have separate, guided installations. Under **Downloads → Standalone Modpacks**, choose **Set up** to create a dedicated folder and open the pack’s guide. Complete that installation, then choose **Link launcher** and select its executable. You can then use **Play** from the PDA.

## Clean reinstall

> **Reinstall game permanently deletes the contents of the game folders listed on its confirmation screen. This includes saves, settings, custom profiles, and both enabled and disabled mods. Copy anything you want to keep before confirming.**

Select **Reinstall game** beside the installation controls. Review the deletion paths and fresh installation destinations. **Cancel** is selected by default. **Delete and reinstall** erases the listed contents first, then downloads a fresh installation using minimal-cache mode. This avoids keeping a second full game copy on disk. The download and extraction still need working space.

## Project credits

Zone Relay is an independent community launcher. It uses Electron and Three.js for the desktop PDA and downloads game content from upstream projects during installation.

- [Grok’s GAMMA modpack](https://github.com/Grokitach/Stalker_GAMMA)
- [FaithBeam’s GAMMA installer CLI, pinned release 1.48.0](https://github.com/FaithBeam/stalker-gamma-cli/releases/tag/1.48.0)
- [Mod Organizer 2](https://github.com/ModOrganizer2/modorganizer)
