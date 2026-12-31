# Whist with Twists: how it was made

A free, real-time multiplayer card game based on Rung, Court Piece and Hokm. Play it at **[rewhistify.com](https://www.rewhistify.com)**; no download or account needed.

I designed the game, the interface and the visual system, and built it by directing AI coding agents, without a development team. The source is private because the game is live. This page shows how it fits together.

<p><img src="images/hero-table.png" width="30%" alt="A four-player table during a hand"> <img src="images/hero-weapons.png" width="30%" alt="Choosing a weapon during play"> <img src="images/hero-hidden.png" width="30%" alt="A hand played with a hidden trump"></p>

## What it does

- Tables for 2, 3 or 4 players: public matchmaking, private tables by invite link, and bots that fill empty seats
- Twists on the classic rules, including Hidden Trump, Double Trick and Weapons
- Guest play, accounts, profiles, a coin shop and an admin panel
- 15 languages, including right-to-left

## How it fits together

| Part | Job |
|---|---|
| Rules engine | The only source of truth for the rules. Pure TypeScript with no interface, network or database code, so the server, the bots and the browser all use the same rules |
| Protocol | The messages between server and players. Each player is sent only what their seat may see |
| Game server (Colyseus) | Runs each table: seats, move clock, reconnection, and a bot takeover when someone drops out |
| Economy | Coins, rewards and shop prices as pure functions, tested on their own |
| Supabase | Postgres, sign-in, profiles, live settings and saved tables, built up over 15 migrations |
| Web app (React, Vite) | The game, the site and the admin panel |

There are 50 test files, and checks run on GitHub Actions.

## Decisions I would defend

- **The server deals every card.** Players of these games complain about rigged deals, so fairness had to be built in.
- **A bot sees only what a player in its seat could see.** It cannot cheat, even by mistake.
- **A dropped connection does not end the game.** The seat is held and a bot plays until the player returns.
- **Bot levels are proven, not guessed.** Bots play tournaments against each other to confirm that each level beats the one below.

## Working with AI agents

I write the rules, specs and design decisions first, and the agents build from those documents. I review the result in the running game, then revise the document or the build. The tests keep the rules fixed while the design changes.

---

Designed and built by [AbdurRehman Habib](https://abdurrehmanhabib-design.vercel.app/). I'm happy to walk through the code on a call.
