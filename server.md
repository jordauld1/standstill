# Running a Standstill server

**You may not need this.** To play with friends, choose Host in the game's menu: the server runs inside your game for as long as you play. A server of its own goes on without you, on a computer that's always on.

**Nobody gets in without an invite, or the password if you've turned one on.** An invite is one line of text. Whoever has it can join, so send it only to people you'd let in. Everything that's sent is encrypted, and anybody else gets no answer at all. Read "What's still at risk" at the end before you open your router.

| | From the game's menu | Linux, with Docker | Windows |
|---|---|---|---|
| Runs | while you play | always | until you close its window |
| Updates | with the game | by itself, once you've set that up | with the game, when you do it |

## On Linux, with Docker
You need a computer with Docker and its Compose plugin (`docker compose version` should answer), and a user who can use Docker without `sudo`. Being able to do that is as good as being root on that computer. It runs on ordinary PCs and on 64-bit ARM.

**1. Get it, and say where it is.**
```
curl -fsSL https://github.com/jordauld1/standstill/releases/latest/download/standstill-server.tar.gz | tar xz
cd standstill-server
cp .env.example .env
nano .env
```
In `.env`, fill in `HOME_ADDRESS`, this computer's address on its own network. For friends elsewhere, fill in `OUTSIDE_ADDRESS` too: your home's public address, or a name that points to it. If `id -u` says anything but 1000, set `RUN_AS` as well.

**2. Start it, and get the invite.**
```
docker compose up -d
docker compose exec game standstill invite
```
Paste that line into Join in the game. The invite is only shown to whoever asks for it, and never goes in the log.

**3. Keep it up to date.** This has your user's own `cron` look for a new version every quarter of an hour:
```
(crontab -l 2>/dev/null; echo '*/15 * * * * $HOME/standstill-server/update.sh >> $HOME/standstill-server/update.log 2>&1') | crontab -
```
Change both paths if you put the folder somewhere else. "Updating" below says what it does.

**4. For friends outside your home:**
- **The router:** forward UDP port 27960, and nothing else, to this computer, and give the computer a fixed address there. If the address the router says it has on the internet isn't the one a "what's my address" page shows, your provider shares it between homes and forwarding can't work. Ask them for one of your own.
- **The firewall:** Docker opens the port by itself, and **`ufw` doesn't see it**: `ufw status` won't show it, and `ufw deny` won't close it. What decides is the `ports` line in `compose.yaml`, and the router.
- **A fence:** the server has no reason to begin a connection to anything. This stops it from reaching your home network, the internet or the computer it's on, in case it's ever taken over. It stays in place after a restart. **Do this before you open the router:**
```
sudo install -m 644 -o root -g root standstill-fence.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now standstill-fence
```
To see that it works, put your router's address in place of this one. After five seconds it should say `shut`:
```
docker compose exec game bash -c 'timeout 5 bash -c "</dev/tcp/192.168.1.1/80" 2>/dev/null && echo open || echo shut'
```

**To stop it:** `docker compose down`, and take the forwarding off the router. `docker compose logs game` shows what it's been doing.

### Updating
A game can only join a server that talks the same way it does. So when a new version changes that, players who've updated can't join until the server has too, and they're told which of the two is older.

`update.sh` looks for a new version. If there is one:
1. It downloads it, and tries whether it runs at all, before touching the server.
2. It waits until nobody's playing. **It never stops a match.**
3. It swaps the server, which takes a few seconds, and calls the new one as a player would. If it doesn't get in, it puts the old one back, and doesn't try that one again.

If people who've updated can't join and somebody's still playing after six hours, the server says in the chat that it updates after this match. When the match is over, everybody's asked to come back in a minute. `UPDATE_HOURS` in `.env` changes the six, and `never` waits for as long as it takes.

What it did is in `update.log`. It says nothing when there's nothing new.

- **By hand:** `docker compose pull && docker compose up -d`. That doesn't wait for anybody.
- **To stay on one version:** put `SERVER_IMAGE=ghcr.io/jordauld1/standstill-server:0.7` in `.env`, with the number you want, and `docker compose up -d`.
- **To try a version again** that was put back: delete the file `.update/bad`.
- **The files from step 1** don't update themselves. If a release's notes say they've changed, run the first line of step 1 again beside the folder. Your `.env` and `data` stay as they are.
- The server is also made anew about once a month, with the latest fixes to Linux and .NET. It then has the same number.

## On Windows
The server comes with the game. In the game's folder, double-click `server.cmd`. It plays 5v5 on Cistern with 10 bots, and runs until you close its window. For the invite, open a terminal in that folder (right-click in it, Open in Terminal) and type `.\server invite`. `.\server --map yard --mode ffa --bots 6` starts it with something else.

**Windows' firewall** blocks other computers until somebody with administrator rights says yes when it asks, or runs this once in PowerShell:
`New-NetFirewallRule -DisplayName "Standstill server" -Direction Inbound -Protocol UDP -LocalPort 27960 -Action Allow -Profile Private`
That's only for networks Windows calls private. If it calls your home one public (Settings, Network & internet), change that there first. The router is the same as in step 4 above.

**To update,** close the server, open the game, press Update, and start the server again. The server says so in its window when there's a new version. The game can't update while a server is running from the same folder.

There's no fence round it here as there is in Docker. It can do what your Windows user can.

## Inviting people
In the commands below, put `docker compose exec game standstill` first on Linux, and `.\server` on Windows.

- **`invite`** shows the invite. Without an outside address it only works at home.
- **`owner-invite`** shows yours. Join with it, and you run the server from inside the game. **Whoever has it can do that**, so keep it to yourself.
- **`newkey`** makes every old invite worth nothing, the owner's too. Then start the server again (`docker compose restart` in Docker) and send out new ones.

### An address and a password instead
Some people would rather type than paste. In Join they put your address (with `:port` only if it isn't 27960) and the password. There's no password until you make one. On Linux:
- `docker compose exec game standstill tell password new` makes one, five words and four digits, and shows it with the address in one line. That line can also be pasted into Join whole.
- `tell password` shows it again, and `tell password off` turns it off.
- `tell password <your own>` sets one of yours, 12 characters or more. **One it makes is much safer.** Capitals don't count, and a space is the same as a dash.

On Windows, type `password new` in the server's window. That window is also the log, so it only says which file the password's in. In the game, it's on Esc, Server.

What it gets somebody is the ordinary invite, and their game keeps that. So they type it once, **and changing the password or turning it off doesn't keep out anybody who's used it. `newkey` does**, and makes a new password too if there was one.

## Running it
**From inside the game,** once you've joined with the owner's invite:
- **Esc, Server:** map, mode, bots, restart, kick, ban and password.
- **The console**, on the key left of 1: `map <name> [mode]`, `mode <name>`, `bots <number> [skill]`, `skill <1 to 5>`, `kick <name>`, `ban <name>`, `say <text>`, `again`, `status`, `password`. Tab finishes a word.

**From outside,** any of those words, and `bans`, `unban <name or address>`, `newkey` and `times`. On Linux, `docker compose exec game standstill tell status`. On Windows, type them in the server's window. `status` says which version it is and who's in.

Every order goes in the server's log with who gave it. If somebody you ban is at the same address as you, only their copy of the game is banned, or you'd be shut out too.

**What it starts with** is in `.env` on Linux (then `docker compose up -d`). On Windows it's in a file `server.cfg` beside `server.cmd`, with a word, a space and a value on each line:

| `.env` | `server.cfg` | What it is |
|---|---|---|
| `MAP`, `MODE` | `map`, `mode` | what's played. `status` in the game's console shows what's on, and Tab after `map` or `mode` shows what there is |
| `BOTS`, `SKILL` | `bots`, `skill` | how many bots, and how good, 1 to 5 |
| `HOUSE` | `house` | the most who can be in from one address, which is one house |
| `HOME_ADDRESS` | `home` | what goes in the invite for people at home |
| `OUTSIDE_ADDRESS` | `outside` | what goes in it for everybody else |
| | `players` | the most people and bots together, 32 unless told |
| | `port` | 27960 unless told |

Bots give up their places when people come. In 5v5 they only make the sides up to five. A minute after the last person leaves, the server puts a fresh match ready and sleeps until somebody comes.

## Who can get in
- **Strangers** get no answer to anything. The port looks the same as one with nothing behind it.
- **An invite** has a secret in it that can't be guessed, and the server's own public key, so nobody else can pass for your server, not even somebody you've invited. Every packet is sealed with keys that are new each time and never kept.
- **Limits.** Ten joins a second in all, eight people from one address, and so much from each of them. Somebody who sends far too much is cut off.
- **A ban** goes by address and by that copy of the game. **It's only as good as a new key:** somebody who still has the invite can come back from another address with a fresh copy.

## What's still at risk
- **A password is less safe than an invite.**
  - **Guessing.** Somebody on the same Wi-Fi as a player, or anywhere on the way, can listen in on one join and then try passwords on their own computers. One the server made has about ten million million million to try, and holds. One you made up is likely to be something somebody else has used, and lists of those are long.
  - **Passing for you.** Somebody who has the password, and is on the way between a player and you, can pretend to be your server the first time that player joins.
  - **Being passed on.** It's easier to say aloud than an invite, and to overhear.
  - **Being shut.** Somebody can send so many wrong passwords that nobody new gets in by it for as long as they keep on. Invites still work.

  If everybody you play with can paste, leave it off.
- **A flood.** Somebody who knows your home's address can fill its internet line, and nothing on the server can stop that. Everybody with an invite can find that address.
- **Anybody with an invite** reaches much more of the program than a stranger does. It's been tested with hundreds of thousands of made-up packets and held, but that's no proof.
- **If the server were taken over** in Docker, it can't write outside `data`, or become root, or, with the fence, reach anything else. But it shares Linux with everything on that computer, so a hole in Linux itself would reach the rest. **On Windows none of that holds it.**
- **Updates by themselves** mean that you trust whoever makes the game each time, and not only once. Whoever got into their GitHub account could have every server that updates run a program of theirs. It would still be shut in as above. If you'd rather decide each time, leave out step 3.
- **An invite or a password that gets about** is as good as a key to the door until you make a new one.
- **Doctored games.** Friends can still cheat with a program that aims for them.
- **What's kept:** names, talk and bans, with addresses, in `data` and Docker's log (15 MB at most).
