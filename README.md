# ⚔️ Who Plays Who

**Who Plays Who** is a web app that automatically builds balanced teams for custom games with friends, on **League of Legends** and **Valorant**.

Add your players, set their rank, and let the algorithm split them into the fairest teams possible, with random roles and champions/agents.

No install, no server, no account: everything runs in the browser.

👉 **Live: https://lemerg.github.io/Who-Plays-Who/**

![Home](screenshots/home.png)
![Generated teams](screenshots/teams.png)

## ✨ Features

- **Automatic team balancing** based on each player's rank (exact partition algorithm that minimizes the gap between both teams)
- **Game modes**: Custom (2 to 10 players, 2 teams) and Flex / Five Stack (1 to 5 players, one team)
- **Random roles**: Top / Jungle / Mid / ADC / Support for LoL, Duelist / Initiator / Controller / Sentinel for Valorant (agent to role mapping strictly respected)
- **Random champions / agents**, unique per game, assigned according to each player's role
- **Bravery mode** for LoL: random runes and items
- **Separate rerolls**: reroll everything, only roles, only champions/agents, or **a single player** (handy if they don't own the champion they got)
- **Saved players** stored locally with search and autocomplete
- **Map roulette** for Valorant
- **English and French** interface
- No data sent to any server: everything stays in your browser

---

© 2026 LeMerg. All rights reserved. Source available for viewing only, see [LICENSE](LICENSE).
League of Legends and Valorant assets belong to Riot Games.
