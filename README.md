# Nightfall Storyline FREE

Nightfall Storyline is an automation bot for Guild Wars: Nightfall. It plays the campaign quests and missions in order: travel, movement, party and hero setup, builds, combat, loot, inventory and mission transitions.

| Edition | Phases | Where to get it |
|---|---|---|
| FREE | 16 (from Chahbek Village to Blacktide Den) | This repository's [latest release](https://github.com/sneal4you/Nightfall-Storyline-Free/releases/latest) |
| FULL | 58 (the whole campaign, up to Abaddon's Gate) | Download page linked in your FULL license message |

## Features

- **Dervish, Ranger and Mesmer**: choose the profession of your character in the bot window.
- **First or second character**: works on a new account and on a character of an account that already has the heroes and skills unlocked. The bot checks by itself which hero skills the account has.
- **One bot, one Guild Wars**: each bot is tied to its own Guild Wars client. Closing the bot (or a crash) closes only that client, never the clients of other accounts.
- **Automatic recovery**: after a disconnect, a stuck loading screen or a phase that keeps failing, the bot restarts itself and its Guild Wars and continues the campaign instead of standing still.
- **Summoning stone**: the bot asks for the Igneous Summoning Stone with `/bonus`. If your account does not get it, the bot simply continues without it.
- **Progress is saved**: if you stop the bot, it continues from the current phase next time.

## Requirements

- Windows 10 or 11.
- A Guild Wars account with the Nightfall campaign.
- The bot and the launcher run as administrator (Windows will ask for permission).

## Download

Download `NightfallStoryline-FREE.zip` from the [latest release](https://github.com/sneal4you/Nightfall-Storyline-Free/releases/latest) and extract it keeping its folders. You get the bot (`NightfallStoryline-FREE.exe`) and the `launcher` folder.

The bot is only in the release zip. The green **Code → Download ZIP** button of this page does not contain it.

The first time the bot starts it downloads its navigation maps (`maps.rar`, 1.8 GB) by itself; the phases wait until the download ends. This happens only once.

### Updating

From this version on the bot **updates itself**: when a new version is published, the bot downloads it when it starts, replaces its own file and opens again. You do not need to download or extract anything.

To update from an older version (only this time): close the bot and **GW Launcher** (also from its icon in the system tray, next to the clock), then extract the new zip over your current folder and choose **Replace all**. Your progress, accounts, settings and license are kept. If you extract it into a new folder instead, the bot brings them back automatically the first time it starts there; then check the phases and press **START**. If your antivirus blocks or removes the exe, add an exception for the bot folder.

## Licenses

Both licenses are delivered on the [Nightfall Storyline Discord server](https://discord.gg/378MDSMdrF). Each license is valid for one device. Enter the key when the bot asks for it.

- **FREE**: react with ✅ to the pinned post in the role-requests channel to get the **Tester** role, then use `/license` in the licenses channel. The key arrives by direct message and does not expire.
- **FULL**: ask an administrator on the Discord server. The **Customer** role is given automatically about a minute after your license is registered; then use `/license` in the customers channel. You receive the key and the download link by direct message.

## How to use

1. Open `launcher\GW_Launcher.exe` and add your Guild Wars account.
2. Launch Guild Wars from the launcher, sign in and create a Dervish, Ranger or Mesmer character. Then close Guild Wars completely.
3. Run the bot and select the account.
4. At the top of the bot window, tick the profession: **Dervish**, **Ranger** or **Mesmer**.
5. Press **START**. The bot opens Guild Wars and plays the campaign.

Run one bot per PC.

## Latest update (2 December 2026)

- **Mesmer**: the Mesmer class can now be selected. It interrupts enemy spells, hexes attackers and casters, manages its energy and buys its skills (in the FULL edition also its armor). FULL edition, Factions: it captures Energy Surge in Arborstone (its boss does not always appear, so the bot repeats the mission up to 6 times only to capture it) and Ray of Judgment in Unwaking Waters. It steps back from enemies in melee range when its health drops below 75%, and in Factions also from enemies about to die (the Afflicted explode when they die); it does not stop next to a fallen ally's body with enemies nearby.
- The **First character / Second character** option is gone: the bot checks by itself which hero skills are unlocked on the account. A hero uses its final build only when it has all its skills, and buying hero skills no longer stops the phase.
- Selling: if other characters stand in front of the merchant, the bot steps aside and talks to the merchant again.
- Ranger armor: the pieces are also recognized by their item model when the merchant list does not show the expected name.
- Storage: material stacks that did not fit in the storage on the first try are stored again at the end.
- Disconnects: the bot also detects a frozen game (60 s without the game clock moving) and restarts itself and Guild Wars.
- FULL edition, Factions: STOP stops the bot right away; Amulet of the Mists counts as done only after talking to Suun; consumables are taken from the storage before the cooperative missions; Sunjiang District counts as done when Maatu Keep is unlocked; Boreas Seabed kills Zhu Hanuku first; the Signet of Capture is bought with gold from the storage; captures are only of elite skills of the character's professions.

## Support

Report problems in the Discord server, with the phase and the time when it happened.
