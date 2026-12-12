# The Demon's Puppet Show — a puppet party game

English | [繁體中文](README.zh-TW.md)

**Play in the browser: <https://barryclown.github.io/demons-puppet-show/>** (desktop browser with a keyboard; no install)

Four travellers snowed in at a mountain lodge have been turned into string puppets by a demon puppeteer. On his Christmas stage, the demon sets a wooden dummy in a pose; copy it by pressing the keys that appear, in order, before the clock runs out. Whoever is too slow gets hooked off the stage.

![Gameplay: the demon's dummy shows a pose, the keys to press appear below](docs/gameplay.png)

## How to play

- The dummy in the middle strikes a pose, then a 3-2-1 countdown starts.
- Press the keys shown at the bottom, left to right. Each correct key pulls one string and moves one body part.
- Not done when the clock hits 0: you are hooked off. Poses get longer (5 → 7 → 9 → 13 keys).
- From pose 5 the stage is on fire: the slowest puppet is out every pose, and a single wrong key gets you hooked at once.
- Single player against three computer puppets, or multiplayer with friends: one player hosts and shares a 4-letter room code.
- Keys: M mute, L language (English / 繁體中文), F old-film effect.

## Design notes

| Choice | Why |
|---|---|
| Keys drive strings, strings drive limbs | The player is a puppet: control is indirect on purpose |
| The demon's hand drums, its dummy sways with it | Everything on stage hangs from a hand, so idle motion travels down the strings |
| Fire mode: a slip is fatal | The last stretch rewards accuracy over raw speed |
| Clock shows 13 but runs fast | Feels like more time than it is |

## Play locally

The whole game is one file. Download `index.html` and open it in a browser. Multiplayer loads PeerJS from unpkg.com and uses the free PeerJS broker to connect players (WebRTC, peer to peer; no game server).

## Limits

- Built for the GameDev.tv Holiday Jam 2026 (theme: Snowed In). Work in progress; only the Strike a Pose stage is in the rotation right now.
- Tested in desktop Chrome. Phones and tablets are not supported (needs a keyboard).
- Multiplayer between different home networks has not been widely tested.
- Code comments are in English and some Chinese.

## License

MIT, see [LICENSE](LICENSE). All art is drawn in code; music and sound are synthesized with Web Audio. No third-party assets.
