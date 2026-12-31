# The Oath

A Minecraft Java 26.4.1 mod by pernix.

You spawn, and three random challenges roll on your screen, and you pick two. The End stays chained until you finish both.

**[Download The-Oath-Setup.exe](https://github.com/pernixxx/the-oath/releases/latest/download/The-Oath-Setup.exe)** (Windows 10 or 11)

## Install

1. You need your own copy of Minecraft Java Edition. Open the Minecraft Launcher once and sign in, then close it.
2. Run `The-Oath-Setup.exe`. Windows may warn you, because the file isn't signed with a paid certificate: choose **More info**, then **Run anyway**. Only do that if you got it from this page.
3. Open **The Oath** and press **Play**. The Minecraft Launcher opens; press Play there too, with "The Oath" chosen next to the button.

The Oath has its own folder, so your other worlds and mods are not touched.

**Start with The Oath, not with the Minecraft Launcher**: that is how you get updates of the mod and of the launcher itself.

## Play together

- **Same Wi-Fi:** the host opens a world, presses Esc and chooses Open to LAN. The others go to Multiplayer and wait for the world to appear.
- **Different homes:** use a Java server that runs Fabric, with the two `.jar` files from the [latest release](https://github.com/pernixxx/the-oath/releases/latest) in its mods folder. Realms can't run Fabric mods.

**The hub:** a new world opens in a dark castle in an empty void, with an island on each side. You all come back here after every match.

- **Long game:** right-click the candle with your name when you are ready. When all candles are lit, it starts in a saved world of its own. Who comes later lights their candle and joins. Need a break? Go to the hub and come back later: you keep everything.
- **1v1:** stand on the gold with two or more. One goal rolls, you each land at a random, safe place in a brand-new world, and the first to do it gets a point.
- **The Draft:** two players, sixteen goals. The host types `/oath draft start`. You each get a world with the same land, and whoever does a goal first keeps it.
- **PvP:** two players stand on the red, choose a class and fight in an arena. The first to the set points wins, and the others can watch.
- **Below the Gate:** one or two players stand on the green. Four rooms of monsters, a gift after each, and the Gate Lord at the end. It gets the power of the spirit you turned down most.

In the long game everyone gets their own two challenges. **The End is sealed in every world opened with the mod**, so back up an old world before you open it with The Oath.

## Shaders and resource packs

Pick one under **Graphics** in The Oath's launcher (Windows):

- **Vanilla**: the game as it is. Resource packs work.
- **Iris shaders**: adds [Iris](https://modrinth.com/mod/iris) and [Sodium](https://modrinth.com/mod/sodium), so shader packs work, also ones made for OptiFine.
- **OptiFine packs**: Iris, plus mods that read many OptiFine resource packs (connected textures, custom mobs). OptiFine itself doesn't exist for Minecraft 26.4.1.

Packs from your normal Minecraft folder come along by themselves. Then choose them in the game: Options > Resource Packs, or Options > Video Settings > Shader Packs.

## In the game

| | |
|---|---|
| the Host's Horn | in the hub: starts a 1v1 at once, or the long game without players who are away |
| the host's signs | in the hub: which 1v1 goals can come up, points to win, the PvP mode (Classes or Bow Duel), and whether Esc pauses for everyone |
| Watch the fight | the sign at the red: look on while two others fight |
| `H` | your challenges, past attempts, other players |
| `J` | the other players: click one to see their challenges and how far they are |
| `Esc` | the game menu; it pauses the game for everyone only if the host has switched that on |
| `/oath pause` | ask the others in a long game for a pause (also a button on the `H` screen); more than half have to say yes |
| `/oath resume` | end a pause that was voted for |
| `/oath hub` | leave the long game for a while (also a button on the `H` screen); `/oath back` or your candle brings you back to the same spot |
| `/oath rule pause on` | host: Esc pauses the game and the timer for everyone (`off` for only by vote) |
| `/oath` | the same, in chat |
| `/oath giveup` | give up both and roll three new ones to pick from, or give up a 1v1 round, a PvP match or a run below the gate |
| `/oath board` | the board of The Draft, during a match (also `H`) |
| `/oath draft stop` | host: end a Draft match |
| `/oath duel stop` | host: end a 1v1 round without a point (`/oath duel reset` clears the score) |
| `/oath gate stop` | host: end a run below the gate |
| `/oath arena stop` | host: end a PvP match without a winner (`/oath arena reset` clears the wins) |
| `/oath end` | host: end the long game (`/oath delete` removes its old world for good) |

## Mac, Linux or another launcher

Install Fabric Loader 0.20.1 for Minecraft 26.4.1 from [fabricmc.net](https://fabricmc.net), and put both `.jar` files from the [latest release](https://github.com/pernixxx/the-oath/releases/latest) in your mods folder.

## Uninstall

Windows Settings, Apps, The Oath, Uninstall. Your worlds stay in `.minecraft\the-oath`.

---

The Oath, by pernix. All rights reserved. Fabric API and the Fabric Loader settings file are by [FabricMC](https://github.com/FabricMC) (Apache License 2.0).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
