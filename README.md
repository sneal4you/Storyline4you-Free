# Nightfall Storyline FREE

Nightfall Storyline is an automation bot for Guild Wars: Nightfall. It plays the campaign quests and missions in order: travel, movement, party and hero setup, builds, combat, loot, inventory and mission transitions.

| Edition | Phases | Where to get it |
|---|---|---|
| FREE | 16 (from Chahbek Village to Blacktide Den) | This repository's [latest release](https://github.com/sneal4you/Nightfall-Storyline-Free/releases/latest) |
| FULL | 58 (the whole campaign, up to Abaddon's Gate) | Download page linked in your FULL license message |

## Features

- **Dervish and Ranger**: choose the profession of your character in the bot window.
- **First or second character**: works on a new account and on a character of an account that already has the heroes and skills unlocked.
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
2. Launch Guild Wars from the launcher, sign in and create a Dervish or Ranger character. Then close Guild Wars completely.
3. Run the bot and select the account.
4. At the top of the bot window, tick:
   - the profession: **Dervish** or **Ranger**;
   - **First character** for the first character of the account, or **Second character** if the account already finished the campaign with another character.
5. Press **START**. The bot opens Guild Wars and plays the campaign.

Run one bot per PC.

## Latest update (1 December 2026)

- The bot updates itself when a new version is published (see **Updating** above).
- FULL edition: when a hero has an empty slot because a skill is not unlocked on the account (for example Melonni or Koss with a Ranger as first character), the bot buys it at the skill trainer in Kamadan, then in Yohlon Haven or the Grand Court of Sebelkeh.
- Updating the bot no longer loses your progress or your launcher accounts (see **Updating** above).
- The bot is much smaller: the navigation maps are no longer inside the exe and download automatically the first time (1.8 GB, only once). Installations that already have the maps keep them.
- Phase 1: a character that left the tutorial island with the quest *Take the Shortcut* still in its log no longer tries to walk the island route in another town; it travels to Chahbek Village and claims the reward from Jahdugar.
- FULL edition, To Vabbi!: the mission party is formed in the Sunspear Sanctuary, the bot crosses from the Command Post to Jahai Bluffs without stopping to talk to nearby characters, and a Ranger gets Dervish as secondary profession (unlocked at the Great Temple of Balthazar if needed) and the Signet of Capture on its bar to capture Avatar of Balthazar for Melonni.
- FULL edition, Factions: in Vizunah Square the party protects Master Togo and Brother Mhenlo and kills the Afflicted Elementalists and Monks first.
- The bot is now called **STORYLINE4YOU** (window title and header).
- New campaign selector at the top of the window: **Nightfall | Factions**. Factions (24 phases, Kurzick side) is part of the FULL edition; in the FREE edition it is shown but cannot be selected.
- The **Mesmer** class is shown at the top as "coming soon"; it cannot be selected yet.
- If Guild Wars shows a connection error at the character selection screen during an automatic start, the bot restarts itself and Guild Wars (up to 3 times a day).
- Quick item pickups in the middle of a fight no longer send the character across the fight to items that dropped far away.
- Special Delivery: the bot walks up to Jerek before talking to him.
- FULL edition, To Vabbi!: if the character has no Signet of Capture, the bot buys it from Medando in Yohlon Haven before the escort instead of waiting next to the Acolyte's body.
- FULL edition: the Factions campaign (the maps for Cantha download automatically the first time, 1.8 GB), Uncharted Territory with a new faster route, Gate of Madness kills the Lich before Shiro, and fixes in To Kill a Demon, Kodonur Crossroads and Rilohn Refuge.

## Support

Report problems in the Discord server, with the phase and the time when it happened.
