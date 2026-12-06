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

## Latest update (6 December 2026)

- **REPORT BUG** is now also in the FREE edition: one click sends the screenshots and the log of the session to the developers.
- **Ranger** (all editions): the Ranger steps back behind its party when enemies reach melee range, instead of shooting without moving.
- **FREE phases**: Honing Your Skills (the run through Plains of Jarin no longer gets stuck; the Sunspear Scout is searched only when the map is loaded), Secondary Training (the summoning stone no longer breaks Rafiki's dialogue), Isle of the Dead (incomplete party right after loading, the escort of Ensign Lumi, getting stuck in Cliffs of Dohjok), Bad Tide Rising (the area is cleared before going back to Kamadan) and Blacktide Den (the Corsair Garb is picked up and recognized).
- **Party**: the bot waits until Guild Wars has rebuilt the party after loading a map before checking it, and a slow PC no longer counts as a missing member.
- **Selling and storage**: the bot walks right up to the merchant and talks to it again if the merchant window does not open; it no longer crosses a portal on its way to the merchant; every common material goes to its own slot in the material storage.
- FULL edition, Nightfall: when the last Nightfall phase ends, the bot goes on with Factions by itself. Fixes in The Time Is Nigh, Consulate Docks, Kodonur Crossroads, Rilohn Refuge, Dzagonur Bastion, A Deal's A Deal, Rally the Princes, All Alone in the Darkness, Attack at the Kodash and Gate of Pain.
- FULL edition, Factions (tested with four Rangers at once, all 24 phases completed): Dunkoro now carries a resurrection skill (Guild Wars ends a mission when your character dies and nobody in the party can resurrect); heroes get the right build every time you change outpost; Vizunah Square keeps Master Togo and Mhenlo together; Tahnnakai Temple, Arborstone, Into the Whirlpool and Raisu Palace fixes; Sunjiang District uses a healer and skips cutscenes during the fight; The Eternal Grove defends the north tree with the whole party in the second wave; Imperial Sanctum kills the "Bound" spirits first, so the banished party members come back during the fight with Shiro.
- LIFETIME edition: several bots at once from the same folder (four Rangers played Nightfall and Factions at the same time on one PC).

## Troubleshooting

- **"This app can't run on your PC"** when opening the bot: the file is not the real program. Download the zip again from the [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) (not with the green **Code → Download ZIP** button) and extract it completely. The bot exe weighs about 4.6 MB; if yours weighs a few KB, it is the wrong file. If the message appears when the bot opens Guild Wars, your Windows is 32-bit: GW Launcher needs 64-bit Windows.
- **"License not validated"** with a valid key: the bot could not reach the license server. In Spain some internet providers block it during football matches; connect a VPN (or wait until the match ends) and open the bot again.
- **"There's no account named …"**: another GW Launcher is open (for example one from another tool). Close it, including its icon in the system tray, and start the bot again. Only one GW Launcher can run at a time.
- **The antivirus blocks or deletes the exe**: add an exception for the bot folder.

## Support

Press the red **REPORT BUG** button at the top of the bot window. It sends a screenshot of Guild Wars and of the bot, plus the log of the session, to the developers; you can also add a short description. Reports are reviewed and fixed as soon as possible.
