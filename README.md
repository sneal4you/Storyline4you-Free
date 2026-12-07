# STORYLINE4YOU FREE

STORYLINE4YOU (formerly Nightfall Storyline) is an automation bot for Guild Wars. It started as a bot for the Nightfall campaign and now also plays Factions (FULL edition). It plays the campaign quests and missions in order: travel, movement, party and hero setup, builds, combat, loot, inventory and mission transitions. All with one click: choose the character, press START.

| Edition | Phases | Where to get it |
|---|---|---|
| FREE | 16 (from Chahbek Village to Blacktide Den) | This repository's [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) |
| FULL | Nightfall 58 (the whole campaign, up to Abaddon's Gate) + Factions 24 (Kurzick side) | Download page linked in your FULL license message |
| LIFETIME | Everything in FULL, plus multibot (several bots at once from the same folder) and Char4you (character creator) | Download page linked in your LIFETIME license message |

## Features

- **Dervish, Ranger and Mesmer**: choose the profession of your character in the bot window.
- **New or old account**: works on a brand-new account and on an account that already has the heroes and skills unlocked. The bot checks by itself which hero skills the account has; there is nothing to choose.
- **Automatic updates**: when a new version is published, the bot downloads it when it starts and opens again. Your progress, accounts, settings and license are kept.
- **One bot, one Guild Wars**: each bot is tied to its own Guild Wars client. Closing the bot (or a crash) closes only that client, never the clients of other accounts.
- **Automatic recovery**: after a disconnect, a stuck loading screen or a phase that keeps failing, the bot restarts itself and its Guild Wars and continues the campaign instead of standing still.
- **Summoning stone**: the bot asks for the Igneous Summoning Stone with `/bonus`. If your account does not get it, the bot simply continues without it.
- **Progress is saved**: if you stop the bot, it continues from the current phase next time.

## Requirements

- Windows 10 or 11, **64-bit** (the GW Launcher included with the bot only runs on 64-bit Windows).
- A Guild Wars account with the Nightfall campaign.
- The bot and the launcher run as administrator (Windows will ask for permission).

## Download

Download `Storyline4you-FREE.zip` from the [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) and extract it keeping its folders. You get the bot (`Storyline4you-FREE.exe`) and the `launcher` folder.

The bot is only in the release zip. The green **Code → Download ZIP** button of this page does not contain it.

The first time the bot starts it downloads its navigation maps (`maps.rar`, 1.8 GB) by itself; the phases wait until the download ends. This happens only once.

### Updating

From this version on the bot **updates itself**: when a new version is published, the bot downloads it when it starts, replaces its own file and opens again. You do not need to download or extract anything.

To update from an older version (only this time): close the bot and **GW Launcher** (also from its icon in the system tray, next to the clock), then extract the new zip over your current folder and choose **Replace all**. Your progress, accounts, settings and license are kept. If you extract it into a new folder instead, the bot brings them back automatically the first time it starts there; then check the phases and press **START**. If your antivirus blocks or removes the exe, add an exception for the bot folder.

## Licenses

All licenses are delivered on the [STORYLINE4YOU Discord server](https://discord.gg/378MDSMdrF). Each license is valid for one device. Enter the key when the bot asks for it.

- **FREE**: react with ✅ to the pinned post in the role-requests channel to get the **Tester** role, then use `/license` in the licenses channel. The key arrives by direct message and does not expire.
- **FULL**: ask an administrator on the Discord server. Payment in euros, US dollars, Bitcoin, Ethereum or Armbraces of Truth (arms); the price list is pinned on the Discord server. The **Customer** role is given automatically about a minute after your license is registered; then use `/license` in the customers channel. You receive the key and the download link by direct message.
- **LIFETIME**: like FULL, but it never expires and its download is the LIFETIME edition (multibot and Char4you). Ask an administrator on the Discord server; it is delivered the same way as FULL.

## How to use

1. Open `launcher\GW_Launcher.exe` and add your Guild Wars account.
2. Launch Guild Wars from the launcher, sign in and create a Dervish, Ranger or Mesmer character. Then close Guild Wars completely.
3. Run the bot and select the account.
4. At the top of the bot window, tick the profession: **Dervish**, **Ranger** or **Mesmer**.
5. Press **START**. The bot opens Guild Wars and plays the campaign.

Run one bot per PC.

## Latest update (7 December 2026)

- **The Eternal Grove** (FULL, Factions): stronger defence of the north tree. The three juggernauts now stay next to the north tree, the party leaves a far fight when enemies reach the north Tree Singers, and after the two north turtles it guards the north tree before clearing the rest of the map. The pathfinder maps are loaded when the mission starts, so the bot no longer freezes in the middle of a fight. A Mesmer only steps back when an enemy is in melee range.
- **Imperial Sanctum** (FULL): Shiro is always attacked, also during Meditation of the Reaper.
- **Tihark Orchard** (Ranger, also without a summoning stone): Troll Unguent instead of Savage Shot, used whenever health drops below 75 %; the Ranger heals up before Jejumba and the harpy invasion, pulls each harpy group to the guards and only shoots once the harpies are fighting them, and keeps its bow range instead of fighting in melee.
- **Skipped phases**: if Honing Your Skills was skipped by hand, Secondary Training claims its reward first, and The Honorable General farms the missing Sunspear points before First Spear.
- **Kamadan**: the bot waits a moment after talking to an NPC before opening the storage (a game crash was reported there).
- **All editions**: the bot restarts Guild Wars after 90 s without a stable map; items with no merchant value are kept instead of failing to sell; REPORT BUG screenshots never include other windows.
- Found a problem? Press **REPORT BUG** in the bot.

## Troubleshooting

- **"This app can't run on your PC"** when opening the bot: the file is not the real program. Download the zip again from the [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) (not with the green **Code → Download ZIP** button) and extract it completely. The bot exe weighs about 4.6 MB; if yours weighs a few KB, it is the wrong file. If the message appears when the bot opens Guild Wars, your Windows is 32-bit: GW Launcher needs 64-bit Windows.
- **"License not validated"** with a valid key: the bot could not reach the license server. In Spain some internet providers block it during football matches; connect a VPN (or wait until the match ends) and open the bot again.
- **"There's no account named …"**: another GW Launcher is open (for example one from another tool). Close it, including its icon in the system tray, and start the bot again. Only one GW Launcher can run at a time.
- **The antivirus blocks or deletes the exe**: add an exception for the bot folder.

## Support

Press the red **REPORT BUG** button at the top of the bot window. It sends a screenshot of Guild Wars and of the bot, plus the log of the session, to the developers; you can also add a short description. Reports are reviewed and fixed as soon as possible.
