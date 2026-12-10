# STORYLINE4YOU FREE

STORYLINE4YOU (formerly Nightfall Storyline) is an automation bot for Guild Wars. It started as a bot for the Nightfall campaign and now also plays Factions (FULL edition). It plays the campaign quests and missions in order: travel, movement, party and hero setup, builds, combat, loot, inventory and mission transitions. All with one click: choose the character, press START.

| Edition | Phases | Where to get it |
|---|---|---|
| FREE | 16 (from Chahbek Village to Blacktide Den) | This repository's [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) |
| FULL | Nightfall 58 (the whole campaign, up to Abaddon's Gate) + Factions 24 (Kurzick side) | Download page linked in your FULL license message |
| LIFETIME | Everything in FULL, plus multibot (several bots at once from the same folder); it never expires | Download page linked in your LIFETIME license message |

## Features

- **Dervish**: the FREE edition plays with a Dervish (its icon is selected at the top of the bot window; the other classes are greyed out). The FULL and LIFETIME editions play seven classes: Dervish, Ranger, Mesmer, Warrior, Necromancer, Elementalist and Paragon, and create new characters with Char4you.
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

All licenses are delivered on the [STORYLINE4YOU Discord server](https://discord.gg/378MDSMdrF). Each license is valid for one device. Enter the key when the bot asks for it. Each edition only works with its own license: the FREE edition with a FREE license, the FULL edition with a FULL license and the LIFETIME edition with a LIFETIME license. If you enter a license of another edition, the bot tells you which edition it is and where to download it.

- **FREE**: react with ✅ to the pinned post in the role-requests channel to get the **Tester** role, then use `/license` in the licenses channel. The key arrives by direct message and does not expire.
- **FULL**: ask an administrator on the Discord server. Payment in euros, US dollars, Bitcoin, Ethereum or Armbraces of Truth (arms); the price list is pinned on the Discord server. The **Customer** role is given automatically about a minute after your license is registered; then use `/license` in the customers channel. You receive the key and the download link by direct message.
- **LIFETIME**: like FULL, but it never expires and its download is the LIFETIME edition (multibot). Ask an administrator on the Discord server; it is delivered the same way as FULL.

## How to use

1. Open `launcher\GW_Launcher.exe` and add your Guild Wars account: email, password and, in **Character**, the exact name of your character as it appears in Guild Wars. The bot lists your characters by that name.
2. Launch Guild Wars from the launcher, sign in and create a **Dervish** character. Then close Guild Wars completely.
3. Run the bot and select the account.
4. At the top of the bot window the Dervish icon is selected: the FREE edition plays with a Dervish.
5. Press **START**. The bot opens Guild Wars and plays the campaign.

Run one bot per PC.

## Latest update (10 December 2026, version 261210C)


### New classes

_FULL and LIFETIME editions. The FREE edition plays with a Dervish._

The bot now also plays with **Warrior, Necromancer, Elementalist and Paragon**, as well as Dervish, Ranger and Mesmer.

- **Choosing them**: at the top of the bot window, click your character's class icon (Dervish, Ranger, Mesmer, Warrior, Necromancer, Elementalist or Paragon); the selected class gets a green border. The bot also checks the class of the character when it enters the game.
- **Play style**: each one plays like the closest existing class: the Warrior like the Dervish (melee), the Elementalist and the Necromancer like the Mesmer (spell range), the Paragon like the Ranger (ranged). The first training quests on Istan work with all of them.
- **Attributes, weapon and armor**: attributes are raised in the right order (weapon and main attributes up to 12 first), and loot and inventory keep the right weapon for each class. At Consulate Docks the bot gets their armor from Vatundo, like the Mesmer, buying only the materials it is missing and equipping each piece as soon as it is made.
- **Builds**: from Tihark Orchard on, the bot buys each class's build at Wehhan Terraces and loads it with its attributes. In Factions they keep their own build and skip the elite captures meant for other classes (Boreas Seabed, Unwaking Waters), so they keep their Resurrection Signet.
- **Distance**: in Factions the Elementalist, Necromancer and Paragon walk up to about 700 from their target and stop there to attack, instead of running into the enemy group.
- **Warrior**: sword and shield, with a Swordsmanship and Strength build. Uses Wild Blow in Gate of Madness and against Shiro in Imperial Sanctum.
- **Necromancer**: in Nightfall, a minion master (Death Magic and Soul Reaping): it raises minions from corpses, heals them, casts Death Nova only on its own minions, resurrects fallen allies, steps back to the heroes when enemies close in and uses its Blood skills only above 65 % health. In Factions it switches to a hex build with a Mesmer secondary, bought at Zin Ku Corridor: curses, Cry of Frustration and Power Spike to interrupt bosses the moment they cast (Power Spike first selects the enemy it interrupts), and Corrupt Enchantment on enchanted foes once the bot has captured it from Tain the Corrupter (Yatendi Canyons).
- **Elementalist**: Air Magic and Energy Storage build; fights from spell range.
- **Paragon**: spear and shield, with a Spear Mastery and Leadership build; fights from range.

### Nightfall

- **Chahbek Village**: if Koss's final build cannot be loaded, the bot gives him the build of the phase instead of failing (reported with REPORT BUG). The phase also no longer fails after the fight because a skill was wrongly seen as still in use.
- **Big News, Small Package**: the Cryptic Scroll Piece and the Bag of Kournan Coins are always picked up as mission items, even with white items turned off in the loot settings; before, the phase could fail in a loop (reported with REPORT BUG).
- **The Honorable General**: if Runduk's rank quests were already claimed on this character (for example with another copy of the bot), the bot carries on with the mission instead of failing the phase in a loop (reported with REPORT BUG).
- **Whirlwind Attack** (Dervish and Warrior): if the character does not have it (for example because The Honorable General was skipped), the bot learns it from Shiloh in the Sunspear Great Hall at the start of the next phase, so its slot in the build is no longer empty (reported with REPORT BUG).
- **Consulate Docks**: a new way around the spot where characters got stuck against a wall. If the character still does not move for 4 minutes, the bot resigns and tries again instead of waiting until the mission time runs out.
- **And A Hero Shall Lead Them**: an enemy on the route that loses no health for 60 seconds is ignored, so the bot moves on instead of standing there for minutes.
- **The Council Is Called**: after two failed tries in a row to claim the reward, the bot restarts itself and Guild Wars.
- **Kodonur Crossroads**: a new attempt no longer inherits the progress of the previous one (the final area could be skipped), and on the way back from the final pull the character no longer stalls when no path is found.
- **To Kill A Demon**: the second try to talk to Whispers goes to where he is now (he walks away after Secrets in the Shadow).
- **Rilohn Refuge**: a brief false "party dead" reading no longer loses the mission: a defeat (whole party or Dehjah dead) must last 15 seconds.
- **Rally The Princes**: when the character gets stuck on the route, the recovery now follows a proper path instead of walking straight into the obstacle.
- **Nundu Bay**: the character runs back to Jonah when he is in danger while a group is being activated, and never attacks the Harbingers directly (they are only handled with the Vial).
- **Crossing the Desolation**: if the character stops moving on the way to the portal with no enemies around, the bot uses `/stuck` and, if that does not help, starts a new attempt instead of standing still.
- **Gate of Desolation**: the character stops what it is doing before using the second Spoor.
- **A Deal's A Deal**: at the end of the route the bot attacks the last enemy group instead of waiting in front of it.
- **Horde of Darkness**: with a dead hero, the wait for the resurrection now ends on time, so the character no longer stands still for minutes and then goes back and forth (reported with REPORT BUG).
- **Ruins of Morah**: the Elementalist, Necromancer and Paragon fight Commander Varesh from the flag spot and go back to it if they move (the Necromancer also in the first part of the mission); the Warrior holds its position.
- **Uncharted Territory**: time spent fighting with the party no longer counts against the time limit of each stretch, so the bot does not give up a stretch in the middle of a fight.
- **Gate of Pain**: if souls are still missing at the end of the route, the bot sweeps the route again, fighting, until the mission is won (before, it could stand still for minutes). The Elementalist, Necromancer and Paragon move to about 650 from the enemy, the Tortureweb included, before attacking.
- **Kormir's Crusade**: when the next point of the escort is far away, a new attempt goes back along the escort route from the nearest point, instead of dying again and again on the direct way.
- **Dzagonur Bastion**: the mission is counted as won only when Guild Wars confirms it, and a general is no longer taken as dead just because it was not seen.
- **Bad Tide Rising**: the route is only saved as finished when the quest is really completed.
- **Horde of Darkness**: fixed a check that could move on while the Colossus was still alive.
- **Gate of Madness**: the bot no longer skips some points of the route. The Warrior keeps its target while using Wild Blow and attacks the Lich as soon as it turns hostile; with an Elementalist, Koss joins the party with Wild Blow instead of Zhed.

### Factions (FULL and LIFETIME)

- **Vizunah Square**: Togo and Mhenlo are better protected during the escort: threats to them are spotted from farther away and checked more often, and a wrong position reading no longer makes the bot leave them behind.
- **Tahnnakai Temple**: when your character dies and the bot briefly reads no allies alive (a known false reading), it now waits 45 seconds instead of 15 before giving up. With a Necromancer, a new fighting plan: the heroes spread out to share the damage, and the Necromancer attacks from a safer distance, does not run after other groups and enters room 6 without a pull.
- **The Count's Daughter**: two more dialogue options are tried at the elevator step, where a character could stay stuck for an hour.
- **Boreas Seabed** (Necromancer): it fights Zhu Hanuku from range while the party holds him, instead of tanking him alone, and if the account does not have Gwen but has Norgu, Norgu takes her place with her interrupt build for Argo and Zhu Hanuku.
- **Sunjiang District**: the party brought from Boreas Seabed is no longer reused; the bot builds it with Headmaster Vhang and Cynn, which wins far more often.
- **The Eternal Grove**: stronger defence of the north Tree Singers: enemies on top of them are attacked first, even before bosses. The juggernauts follow the party in the tree area so they join the fights, and before the character leaves for a far enemy or a turtle they are placed next to the north tree, where they heal it, and the bot checks that they stay there (in phase 2 too). In phase 1 a Siege Turtle in aggro range is always attacked first, the Necromancer goes for enemies up to 5000 away when nothing comes to the base, and the bot no longer waits up to 40 minutes for a north turtle that never comes. The character stays next to a fallen hero or henchman until they are resurrected, notices phase 2 even in the middle of a far fight, and gets back to the tree without getting stuck or switching back and forth between targets. The Mesmer also steps back from ranged attacks when it drops below half health.
- **Raisu Palace**: when asking for help to open the gate, the bot picks two different allies and never a hero of its own party (the gate stayed closed).
- **City Under Attack**: the phase is no longer saved as done when the Imperial Herald could not be found.
- **Imperial Sanctum**: the new classes fight Shiro with the same party and plan as the Ranger, but with their own build and weapon. The Warrior uses Wild Blow on Shiro as soon as it is ready, never on other enemies, and the Necromancer steps away from Shiro when he gets too close.

### General

- **Combat**: a skill that stays stuck "in use" no longer freezes the character for minutes: the bot cancels it, picks a new target or attacks the nearest enemy.
- **Licenses**: each edition now only accepts its own license (FREE, FULL or LIFETIME). The license windows are in English and show the edition of the bot.
- **Accounts**: the bot finds your account by your character's name, so the account title in GW Launcher no longer matters. The account list shows only character names; an account without a character name is not listed and the bot tells you how to fix it. Before opening Guild Wars the bot checks that the account has an email, a password and a character name, and if Guild Wars stays on the login screen it tells you what to check.
- **Casting**: the Necromancer waits for each spell to finish before moving or giving another order, so its spells are not cut short. If the Mesmer's target is immune to spells (for example under Shadow Form), it casts on the nearest other enemy in range, casters first, and then goes back to its target instead of standing idle.
- **Recovery**: in Factions, a disconnection is now detected right away; before, a bot could stay disconnected for more than 15 minutes.
- **Selling**: the character walks right up to the merchant before selling, so the sales go through.
- **Armor**: the armor check now sees the armor you are wearing, so it is no longer reported missing (with the risk of buying it again). A Mesmer armor recipe that could not be tried for lack of materials or gold is tried again later, instead of leaving the character without armor.
- **Log**: the log now only reports what the game confirms: actions that could not be checked are written as such, failures are written as warnings (before, some showed as successes), and times, maps and classes are the real ones. Your health in the last seconds is recorded for every class, so a death can be explained. The equipment you wear is written once per session, with a warning for upgrades that carry a penalty (Vampiric, Zealous). REPORT BUG reports can be solved faster.
- **Interface**: the class buttons at the top of the window are now the **class icons** of the ten professions. Click yours and it gets a green border. The classes the bot does not play yet (Monk, Assassin and Ritualist) are dimmed, and in the FREE edition only the Dervish is active. The version of the bot is shown in the title bar of its window.
- **Char4you (FULL and LIFETIME)**: the character creator now runs inside the bot, in a small, cleaner window: the **NEW CHARACTER** button, left of REPORT BUG, opens it. Choose the account, the profession and sex, the name and the campaign, add the characters to the queue and press CREATE CHARACTERS; your new characters appear in the bot's character list as soon as you close it. There is no separate program any more. For now it creates Nightfall characters; Factions and Prophecies are shown greyed out. Not in the FREE edition.
- **Multibot (LIFETIME)**: after The Great Escape, a bot that restarts itself keeps its own slot and account (it could take another bot's account).

Found a problem? Press **REPORT BUG** in the bot.

## Troubleshooting

- **"This app can't run on your PC"** when opening the bot: the file is not the real program. Download the zip again from the [latest release](https://github.com/sneal4you/Storyline4you-Free/releases/latest) (not with the green **Code → Download ZIP** button) and extract it completely. The bot exe weighs about 4.7 MB; if yours weighs a few KB, it is the wrong file. If the message appears when the bot opens Guild Wars, your Windows is 32-bit: GW Launcher needs 64-bit Windows.
- **"License not validated"** with a valid key: the bot could not reach the license server. In Spain some internet providers block it during football matches; connect a VPN (or wait until the match ends) and open the bot again.
- **"There's no account named …"**: another GW Launcher is open (for example one from another tool). Close it, including its icon in the system tray, and start the bot again. Only one GW Launcher can run at a time.
- **Guild Wars stays on the login screen, or your account is not in the list**: open `launcher\GW_Launcher.exe`, edit the account and check the email, the password and the **Character** name (exactly as in Guild Wars). If Guild Wars asks for a code (email authorization or 2FA, usual from a new IP), log in once by hand and start the bot again.
- **The antivirus blocks or deletes the exe**: add an exception for the bot folder.

## Support

Press the red **REPORT BUG** button at the top of the bot window. It sends a screenshot of Guild Wars and of the bot, plus the log of the session, to the developers; you can also add a short description. Reports are reviewed and fixed as soon as possible.
