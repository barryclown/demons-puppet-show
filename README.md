# The Demon's Puppet Show — a puppet party game

English | [繁體中文](README.zh-TW.md)

**Play in the browser: <https://barryclown.github.io/demons-puppet-show/>** (desktop browser, mouse or keyboard; no install)

Christmas Eve. A blizzard shuts the island town in. Four strangers follow the only light left on the street into a theatre, the doors slam behind them, and a demon turns them into string puppets. Only the winner gets one string cut.

![Gameplay: the demon's teeth, every tooth that can be pressed glows](docs/gameplay.png)

## Games

| Game | What you do |
|---|---|
| Strike a Pose | Press the keys shown, in order, to copy the dummy's pose. The slowest puppet is hooked off. |
| Nutcracker Roulette | Watch the soldiers swap, load, unload and repaint, then take turns picking one. A loaded one fires. |
| Paper Cut | Move your heart on the demon's sheet. It cuts across the paper and tapes it back; then it gets serious. |
| The Demon's Teeth | Walk into the mouth and press a tooth. Whoever finds the cavity gets a "thank you". |

- Rounds are drawn from the four games. Points go by finishing order; first to 10 points ends the match.
- Single player against three computer puppets, or up to 4 players online: one player hosts and shares a 4-letter room code.
- Each game shows the keys it uses before it starts. M mute, L language (English / 繁體中文), F old-film effect.

## Play locally

The whole game is one file. Download `index.html` and open it in a browser. Multiplayer loads PeerJS from unpkg.com and uses the free PeerJS broker to connect players (WebRTC, peer to peer; no game server).

## Limits

- Made for the GameDev.tv Holiday Jam 2026 (theme: Snowed In).
- Tested in desktop Chrome. Phones and tablets are not supported.
- Multiplayer between different home networks has not been widely tested.
- Code comments are in English and some Chinese.

## License

Code: MIT, see [LICENSE](LICENSE). The opening comic pages are image files supplied by the author and are not covered by the MIT license (all rights reserved). Everything else is drawn in code; music and sound are synthesized with Web Audio. Multiplayer uses [PeerJS](https://peerjs.com/) (MIT), loaded at runtime.
