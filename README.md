# Standstill

A free competitive first-person shooter for Windows, built around skill: tight Counter-Strike style movement and shooting, spray patterns you can learn, and as little delay as possible.

![Cistern, a drained underground waterworks](pictures/cistern.jpg)

## Play

1. Download `Standstill-windows.zip` from the [latest release](../../releases/latest).
2. Unzip the whole folder and start `Standstill.exe`. There is nothing to install.
3. The first time, Windows warns that the publisher is unknown, because the game isn't signed. Choose **More info**, then **Run anyway**. Some Windows 11 computers have Smart App Control turned on, which can block an unsigned game with no way past it. Please don't turn it off for this: it protects the rest of your computer.

You need 64-bit Windows 10 or 11 and a gaming graphics card with 4 GB of memory.

When there's a new version, the game's menu offers it, and downloads only what changed.

You can play offline against bots, host a game from the menu, or join a server with an invite: copy the line of text you were sent, choose **Join**, and paste it. If you were given an address and a password instead, type those there.

## What's in it

- **5v5:** plant or defuse the bomb, earn money, and buy your weapons each round. First to 8.
- **Deathmatch:** everyone against everyone, first to 30.
- **Standstill:** one bullet each. It comes back when you stand still.
- **Ladder:** 1v1 duels on small maps, with guns to pick up. Win to move up, lose to move down.
- **Surf race:** ramps, speed, and the ghost of the best run.
- **Practise:** aim training and custom movement settings.

It runs at 128 ticks a second. What you see is what you can hit: players are drawn from the same shapes that bullets are tested against. Spray patterns never change, and a rifle's first shot goes where you aim when you're standing still.

![The two sides at 5 metres](pictures/people-5m.jpg)

## Host a game

Choose **Host** in the menu. Press **Esc** for the invite, and send it only to people you want in. You can turn on a password there too, for friends who'd rather type your address and that. Everything sent is encrypted, and nobody else gets any answer at all.

Friends on your home network can join straight away. For anyone else, forward UDP port 27960 on your router to your computer, and put your public address on the page with the invite before you copy it.

A server that goes on without you runs on Linux with Docker and keeps itself up to date, or on Windows from the game's folder: see [how to run one](server.md).

## Copyright

© 2026 jordauld1. All rights reserved. The game is free to download from this page and play. Please don't copy, change, share or sell it without asking first. The parts made by others keep their own licences, which come with the game in its `licences` folder.

## Credits

Made with [Godot](https://godotengine.org), [.NET](https://dotnet.microsoft.com), [LiteNetLib](https://github.com/RevenantX/LiteNetLib) and [Blender](https://www.blender.org). Hands and bodies start from [MakeHuman](http://www.makehumancommunity.org)'s public domain models.

Standstill isn't connected with Valve. Counter-Strike is Valve's trademark. Nothing from it is used here.
