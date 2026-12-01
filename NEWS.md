# 🎄 A Crusader's Christmas: a new door every day
[meta]: <> (
timestamp: 2026-12-01
category: store
)

The Christmas Calendar is back, now on UCP3! Every day until Christmas a new door opens: a hand-made winter map, on Story, Normal or Hard, with every AI lord tuned for each difficulty. Door 1 is open now.

In the **Store** tab, install **A Crusader's Christmas: Normal** (expand it with ▸ for Story and Hard).

The 3.0.8 Store also brings many new modules. Huge thanks to Monsterfish for the snow textures and many of them: Smooth Zoom, Smarter Walls, Smarter Buildings, Smarter Pathing, Smarter Recruits, Improved Siegeengines, Improved Tunnelers, Outpost Control, Gatehouse Fixes, Attack Move, Themed Buildings, Autosave, Build Over Workers, Map Editor Improvements.

---

# Modding Framework version 3.0.8 released
[meta]: <> (
timestamp: 2026-12-01
category: framework
)

UCP 3.0.8 is out! The launcher offers the update; it needs GUI 1.0.17 or later.

- Faster game start: AOB scans search only the game and are cached.
- A broken extension no longer stops all the others: the error names it, and only the extensions that depend on it are skipped.
- Run more than one game at once with **Allow Multiple Games** in the launcher. Each game writes its own log.
- The active setup digest shows on the main menu.
- The Russian game language is detected.
- New functions and fixes for extension authors are listed in the [release notes](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch3/releases/tag/v3.0.8).

---

# GUI version 1.0.17 released
[meta]: <> (
timestamp: 2026-12-01
category: frontend
)

Launcher 1.0.17 is out. [Download it here](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/releases/latest).

- **Store:** search extensions by name, description and tags, filter by tags, choose one configuration from an extension family, and uninstall extensions even while they are active. Details show dependency trees.
- Descriptions can show pages, pictures and coloured text.
- When an extension requires a different value for one of your settings, the launcher applies it and shows each change as old → new.
- Before you remove a module your saved games depend on, the launcher asks first.
- The **Content** tab opens the ucp folder or any installed extension.
- New installations start with UCP3 Basics + Fixes from the Store.

[Full changelog](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/wiki/Changelog#v1017)

---

# UCP-Recorder is now in the Shop!
[meta]: <> (
timestamp: 2026-09-11
category: store
)

UCP-Recorder 0.50.3 is available in the Shop for UCP 3.0.7! Install and enable it to record singleplayer and multiplayer matches, then watch your recordings from the game's match history. Multiplayer recordings are also watched in singleplayer.

Help us test it: try different settings and extensions, save and replay your matches, and report any problems on Discord. Please include your Recorder version, active extensions and steps to reproduce the issue.

Want to help us understand and improve the game? Contributions to [OpenSHC](https://github.com/sourcehold/OpenSHC) support the team and future UCP work.

---

# Auto Market extension available now!
[meta]: <> (
timestamp: 2025-10-12
category: store
)
After almost a year of development, it is finally here, the UCP3 automarket! Get it in the Store tab!

- Works in Multiplayer and Singleplayer
- Includes optional market fee charges
- Set a gold threshold so the automarket never buys too much
- Integrated into the original UI of the game

The automarket is now in beta! Some uses have issues with the game crashing at game start when the automarket is active. Please get in touch if you experience this too, or consult this [help](https://github.com/gynt/ucp-extension-automarket/blob/main/locale/description-en.md).

---

# ⚔️ Announcing the Ascension AI Tournament 2025! 🏆
[meta]: <> (
timestamp: 2025-08-06
category: community
)

Modders, the ultimate challenge in AI creativity and strategy is here! We are thrilled to announce the **Ascension AI Tournament 2025**, and initial submissions are now open!

The goal is not just to create the most powerful AI, but to bring unique characters to life that result in fun, strategic, and memorable matches.

Here’s how to get started:

1.  **Install the Official Plugin:** Head to the UCP Store and install the new **Ascension AI Tournament Plugin**. This is **required** for testing your AI against the tournament’s unique balance and starting conditions. You can read the full ruleset in the plugin's description or directly on the **[Official Tournament GitHub](https://github.com/Krarilotus/Ascension-AI-Tournament/blob/main/locale/description-en.md)**.

2.  **Meet the First Deadline:** To enter the competition, you must submit a **fully-functioning AI** by the initial deadline of **August 20th, 2025**. This will secure your spot to participate.

**Important:** The first submission is not the final one! After securing your spot, you can continue to refine, tweak, and perfect your AI. Final adjustments will be allowed right up until the tournament's opening round begins (final lock-in date to be announced).

Furthermore, we are also looking for community members to help with organization, casting, and statistics. If you'd like to get involved, please contact us on Discord!

We can't wait to see the unique characters you bring to the battlefield! Happy modding!

---

# 🌐 Official Website & Community Wiki Launch 🎉
[meta]: <> (
timestamp: 2025-08-03
category: community
)

We’re excited to announce the launch of our **official Unofficial Crusader Patch website**!  
👉 [unofficialcrusaderpatch.com](https://unofficialcrusaderpatch.com)

As part of this launch, we’ve created a **brand-new UCP Wiki** – rebuilt from scratch to serve as the **central hub for documentation, tutorials, and modding knowledge**.  

This wiki will only become as great as we make it **together**. We’re inviting the entire community to:
- 🧾 Read and explore the Wiki pages on the website  
- 🛠️ Contribute by making **Pull Requests** to the GitHub repo  
- ✅ Look for `TODO` markers as starting points or add your own on-topic content  

📚 **Wiki GitHub Repo:** [UCP-Wiki](https://github.com/UnofficialCrusaderPatch/UCP-Wiki/)  

Help us grow this resource and shape the future of the UCP modding community!

---

# UCP Team is not working on a patch for the DE
[meta]: <> (
timestamp: 2025-02-27
category: community
)

Based on the Demo, we conclude that creating a UCP for the DE would mean we have to start over, almost from scratch. We can't develop and test our mods effectively due to technical reasons and the game files we want to mod are much more inaccessible in the DE. We are therefore not developing a UCP for the DE as it stands.

We have reached out to Firefly but as you may know, there will be no collaboration between Firefly and the UCP Team regarding the DE. Firefly states they are committed to make making mods as easy as possible, and while that may be true for the full release, currently the opposite is true for us in the Demo.

We will have to wait and see to what extent making mods for the full release of the DE is feasible. Thus, we are currently not working on a UCP patch for the DE, and if the current situation stays the same in the full release, there will no be UCP for the Definitive Edition. 

[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# UPDATE: Fiery Ladies AI has been updated!
[meta]: <> (
timestamp: 2024-01-24
category: store
)

A new AI "Sarah Kerrigan" has been added to the Fiery Ladies collection!

---

# NEW: 🏰 Nevikovs Community Packet & Hacksülzes Neue Herrscher Modpack 🎉
[meta]: <> (
timestamp: 2024-12-26
category: store
)

Two incredible releases just hit the store for Stronghold Crusader fans:

- **Nevikovs Community Packet**: Dive into a collection of **16 high-quality AIs**, masterfully crafted by the best in the community. Each character offers unique strategies and personality, perfect for AI battles or challenging player duels. Explore a balanced and immersive medieval experience!

- **Neue Herrscher Modpack by Hacksülze**: Replace 12 vanilla AIs with a fresh roster of **historical and comedic characters**, complete with video messages, speechlines (German only), and unique castles. Enjoy a difficulty range from casual fun to maximum challenge!

Level up your Crusader experience today with these exciting additions! 🎮

---

# NEW: ⚔️ Ascension Multiplayer Release 🛡️
[meta]: <> (
timestamp: 2024-12-10
category: store
)

The **Ascension Extensions Family** has hit the store! Check out the **Ascension Multiplayer** extension, designed to bring a fresh multiplayer era with:

- **Ascension AI:** Efficiently designed AI opponents to dominate the battlefield.

- **Ascension Maps:** Choose from **95 diverse maps**, perfect for multiplayer or AI matches.

- **Ascension Balance:** A complete overhaul to give each building and unit meaningful purpose, inspired by Firefly Design.

- **Ascension AI Balance:** Ideal for single-player enthusiasts, offering finely tuned AI for more fun and challenging games.

**To play Multiplayer**, either download [GameRanger](https://www.gameranger.com) or, if you just want to play with friends, try the [Radmin VPN](https://www.radmin-vpn.com) local LAN emulator and connect seamlessly!

**NOTE:** The **Ascension Multiplayer** extension can only be used alone or with texture upgrades and tweaked QoL options, while the **Ascension AI Balance** is combinable with all other extensions of your choice!

---

# The UCP Discord is back!
[meta]: <> (
timestamp: 2024-10-10
category: community
)

Discord couldn't fix the damage a malicious invader had done to our beloved UCP community server.

We are now building it from scratch again! Join us!
[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# GUI version 1.0.6 released
[meta]: <> (
timestamp: 2024-10-05
category: frontend
)

A new version of the GUI has been released!

It features a "News" section where we can update you on new content, and new versions.

It also fixes a major bug that was present which reordered extensions in the active extensions list whenever an extension was activated.
This should now not happen anymore. Note that extensions higher in the list can override the configuration of extensions lower in the list.

---

# NEW: Fiery Ladies
[meta]: <> (
timestamp: 2024-09-29
category: store
)

A new extension has been introduced: Fiery Ladies. It features AI created by Azula! Use the "Fiery Ladies" extension to get started quickly.
Or configure the AI's yourself with just the "Fiery Ladies AI" extension. Enjoy!

---

# UCP Discord maliciously attacked
[meta]: <> (
timestamp: 2024-09-25
category: community
)

Our UCP Discord was invaded and attacked by a malicious Discord user. 

We are in contact with Discord support services to get our server back.

We will place a new news message here when we have a new server set up for you.

In the meantime, you can join the old server on which we will also notify you of a new server. 

[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# NEW: Running Units
[meta]: <> (
timestamp: 2024-09-08
category: store
)

A new extension has been introduced: Running Units. With this extension, it is now possible to
enable macemen to run when in groups with other units. Previously they were forced to walk.
It also features the ability to set this feature per AI via the AIC (AI Character) files and the aiSwapper.

---

# Modding Framework version 3.0.4 released
[meta]: <> (
timestamp: 2024-09-05
category: framework
)

A new version of the Modding Framework has been released!

## Fixes
- Fix the files list returned by `luaListFiles` to not be limited to 255 or 127 elements
- ship module files@1.1.0 by default
- do not ship all modules anymore, as the Store has been introduced in the GUI

