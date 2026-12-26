# Deck Minute

Set up a freshly reset Steam Deck again without a terminal. Pick the apps you are used to, install them with one button, and follow the queue.

![The Apps screen on a Steam Deck: the catalog on the left, the install queue and the profile on the right](images/deck.png)

## Install

In Desktop Mode, open Konsole and run:

```sh
flatpak install --user https://gabro89.github.io/deck-minute-flatpak/deck-minute.flatpakref
```

Then add it in Steam with **Games → Add a Non-Steam Game → Deck Minute** to use it in Gaming Mode.

New versions arrive in the app: **Settings → Deck Minute → Check for updates**. The [changelog](CHANGELOG.md) says what is new.

If you have a copy from before 1.0, remove it first with `flatpak uninstall --user io.github.gabro89.DeckMinute`. Your profiles stay.

## What it does

- **Apps.** Install apps from Flathub from a list, or pick several. They install one after another, and you can pause, retry, update and remove. Every app has a short text on what it is good for.
- **Profiles.** Save the apps you want on every device, and export the list as a file.
- **Games.** Steam, Epic, GOG and Lutris games in one list, also on a microSD card. Change the Proton version and launch options with a preview and a way back.
- **Storage.** See what takes up space. Only shader caches and unused Flatpak parts can be deleted. Cleaning never touches saves.
- **Game saves.** Copies the saves of your games to a card and puts them back, with [Ludusavi](https://github.com/mtkennerly/ludusavi). The current save is copied first.
- **Overview.** Battery, controller charge, temperatures, memory, disks and updates.
- **Remote control.** Use it from a phone or PC on your network, after pairing. Off by default.
- **Any input.** Touch, mouse, keyboard and gamepad, in Hungarian or English.

## How it looks

| Overview | Games | Storage |
| --- | --- | --- |
| ![Overview with the queue, suggestions, device facts and disks](images/overview.png) | ![Games from Steam, Epic, GOG and Lutris](images/games.png) | ![What takes up space, and which caches can be deleted](images/storage.png) |
| **App details** | **Settings** | **Phone** |
| ![What an app is good for, its size and its permissions](images/details.png) | ![Version, updates, language and look](images/settings.png) | <img src="images/mobile.png" width="200" alt="Phone layout with the running install above the catalog"> |

The pictures show sample data.

## Good to know

- **Permissions.** Deck Minute runs the Flatpak of your system and reads your home folder, so the Flatpak sandbox does not limit it. It installs only apps from its own list, never asks for your password, and shows every change to a Steam or game file before it is made.
- **Not tested in detail yet.** The package installs and starts on a Steam Deck. Gaming Mode with a gamepad, microSD cards, game saves, suspend and remote control from a real phone still need a detailed test.
- **This repository** holds only the signed packages. The source code is not public.

## Uninstall

```sh
flatpak uninstall --user io.github.gabro89.DeckMinute
```

Apps you installed with Deck Minute stay. Add `--delete-data` to also delete your profiles and the backups of changed files.

Deck Minute is not affiliated with Valve. App names, icons and screenshots belong to their projects.
