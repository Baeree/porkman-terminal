# porkman 🐷🖥️

A multiplayer terminal pig-out game. Pure Python, no dependencies, nothing to build.

Eat food (·) for points. Grab a token ($) to enter **PIGOUT MODE** — while it lasts you can EAT other players. Only one pig may be in Pigout at a time; tokens grabbed while someone else is pigouting are worth a measly 25 consolation points.

## Quick start — 30 seconds

**One machine hosts, everyone plays.**

On the host machine (basement server, laptop, anything):

```bash
wget https://raw.githubusercontent.com/Baeree/porkman-terminal/main/porkman-server
chmod +x porkman-server
./porkman-server
```

It prints the addresses others can connect to, e.g.:

```
porkman server oink-ing on port 17777
  connect from another machine: porkman 192.168.1.72
  connect locally:              porkman 127.0.0.1
```

On each player's machine (including the host):

```bash
wget https://raw.githubusercontent.com/Baeree/porkman-terminal/main/porkman
chmod +x porkman
./porkman 192.168.1.72     # the address the server printed
```

That's it. Up to 6 pigs per game.

## Playing

| Key | Action |
|-----|--------|
| `h` `j` `k` `l` or arrow keys | steer |
| `q` | quit |

On-screen: `#` walls, `·` food (10 pts), `$` Pigout token, your pig is marked **← you** in the scoreboard. A pigout pig shows as `X` with a countdown; freshly-eaten pigs are grey and invulnerable for 3s.

Scoring: food 10 · consolation token 25 · eating an opponent +200 (they lose 100).

## Hosting details

```bash
./porkman-server              # all interfaces, port 17777
./porkman-server 19999        # custom port
./porkman-server 127.0.0.1:17777   # bind specific address:port
```

- **LAN play**: use the address the server prints (e.g. 192.168.1.72).
- **Remote play**: run the server anywhere reachable — a Tailscale IP works great; players connect with `./porkman <tailscale-ip>`.
- **Keep it running**: `./porkman-server &`, or a systemd unit if you want it up permanently.

Requires only Python 3.8+ (stdlib only) on Linux/macOS/WSL. The client needs a real terminal (TERM with ANSI colors).

## Rules & tuning

- One Pigout at a time, globally — the token-exclusivity rule is enforced server-side.
- Pigout lasts 8s, eaten pigs respawn at spawn and are invulnerable 3s, tokens respawn 15s after being taken.
- All constants (`TICK`, `PIGOUT_SECS`, `TOKEN_RESPAWN`, `INVULN_SECS`, `MAX_PLAYERS`, point values, the maze itself) sit at the top of `porkman-server` — edit and restart.

## Why

No enemies, no bots, no ghosts — just pigs pigging out on each other when the token says so. Inspired by Pac-Man; not built from it.
