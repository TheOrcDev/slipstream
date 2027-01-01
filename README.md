# Slipstream

<a href="https://slipstream-e625f9daf0.vercel.app"><img src="docs/slipstream.webp" width="838" alt="Slipstream: a red spaceship flies through a glowing gate between rocks, with a ringed planet behind them"></a>

You steer a spaceship through 24 gates and round the rocks. Every gate you miss and every rock you hit costs one of five shields; reach the last gate with a shield left and you win.

**[Play it in your browser](https://slipstream-e625f9daf0.vercel.app)**

Slipstream is a 3D game made with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood), an open-source game engine for coding agents ([orcblood.dev](https://www.orcblood.dev)). This is its whole source: take it apart, change it, or make another game out of it.

## Keys
| Key | What it does |
|---|---|
| W A S D or the arrow keys | steer |
| Space, held | boost |
| Space, Enter or left Shift | start, and fly again after the end |
| R | begin the flight anew |
| M | sound on and off |

You need a computer with a keyboard and a current Chrome, Edge or Brave. There is no version for phones yet.

## Run it from the source
You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, with Node 22 or newer and Git. First the engine's command, `orc`, in the version the game stands on now:

```sh
git clone https://github.com/TheOrcDev/orc-blood
cd orc-blood
git checkout -q v0.12.0          # the released version 0.12.0
npm install -g ./cli             # makes the command `orc`; keep this folder
orc doctor --install             # fetches the tools, about 480 MB (Windows: 950 MB)
cd ..
```

Then the game:

```sh
git clone https://github.com/TheOrcDev/slipstream
cd slipstream
orc open                         # play it in your browser, Ctrl+C ends it
orc check                        # checks everything a program can judge, and plays the kept games in plays/
```

If npm may not write there (EACCES), leave its line out and write `node ../orc-blood/cli/orc.mjs` wherever it says `orc` (inside `orc-blood` itself: `node cli/orc.mjs`). The [ORC BLOOD README](https://github.com/TheOrcDev/orc-blood#from-nothing-to-a-game) says more about setting it up.

## Change it with your agent
Start your coding agent in the `slipstream` folder, tell it to read `AGENTS.md` first, and say what should be different, for example:

> Add a second course through a field of ice, with narrower gates and a rival ship to race against.

The game's code is in `game/`, its models and music are in `assets/`.

## How it was made
Written by Claude, an AI agent, as one of the two starter games of ORC BLOOD; the ship, gates and rocks were made with [Bloodshot](https://github.com/anomalyco/bloodshot), their surfaces and the music by scripts, and another AI model reviewed the code. The engine makes the other sounds from numbers while the game runs. It was not made from a single prompt.

The scripts for the models and the music are in the engine's repository: [starters/art](https://github.com/TheOrcDev/orc-blood/tree/v0.1.1/starters/art). The same game is there as the starter `space`.

The game was made with ORC BLOOD 0.1.1. The copy of the engine in `engine/` is 0.12.0, with nothing changed in it, so `orc upgrade` brings a newer one.

## Licence
Slipstream is under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like. A few parts of the engine are taken from others and keep their own licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Who made what is in [CREDITS.md](CREDITS.md).
