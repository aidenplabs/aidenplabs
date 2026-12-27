# Aiden Park

I study **Software Systems at Simon Fraser University** in Vancouver, BC. I’m looking for a **Summer 2027 software engineering co-op**, in web or mobile development.

[Portfolio](https://aidenplabs.github.io/) / [LinkedIn](https://www.linkedin.com/in/aiden-park-61287728b/) / [Email](mailto:aiden.gw.park@gmail.com)

## Products I built

### [Still on Campus](https://stilloncampus.com/) | Multiplayer browser game

I wanted to give students and alumni a reason to talk to someone new. I built and run a game where people can explore SFU Burnaby and UBC Vancouver, visit each other’s rooms and meet up for a match.

With only a few people online, waiting alone in a lobby felt like a dead end. I let hosts post an invitation in global chat and keep exploring. Players on either campus can join from the invitation. A countdown brings everyone back when the match starts.

- **Player activity.** From December 3–26, 2026, I tracked **177 distinct accounts, 556 visits and about 52 hours of active play**. On their first visit, 96 accounts tried a game, including solo games.
- **First week.** Of the first 129 accounts, 75 tried a game on their first visit. During that week I adjusted the games based on feedback, and daily average session length rose from about 3 minutes to over 7.
- **Player feedback.** Some students told me they kept in touch with alumni on LinkedIn after meeting in the game.
- **Real-time updates.** I used Cloudflare Durable Objects and WebSockets to send match updates to the players in each room. In snowball fights, I skip database writes when an idle player’s input hasn’t changed.
- **Concurrent moves.** When two players act on the same version of a match, I check the SQLite row version before saving and retry a conflicting move against the latest state.

### [TryMyDays](https://trymydays.com/) | iOS social app

I wanted to make it easier to film a routine and try one I’d seen in a vlog. I built an iPhone app in React Native where each post doubles as a step-by-step plan.

- **Playback.** Returning to the feed could mean waiting over a second for video. Briefly keeping the iOS audio session active across screens cut that delay from about **1.2 s to 0.4 s**.
- **Feed queries.** I rewrote the PostgreSQL query to use partial indexes. In a local benchmark it took **0.56 ms**, down from **90.4 ms**.
- **Recovery.** I kept the same media ID across upload retries so an interrupted upload could resume after an app restart without creating a second asset.

[Read my engineering notes on playback, caching, and infrastructure costs](https://medium.com/@rjsdn9911/a-2-second-video-delay-taught-me-why-system-design-matters-ed3d1a2236ad)

## Code you can inspect

**[Preflight Guard](https://github.com/aidenplabs/preflight-guard)** / TypeScript, Node.js, GitHub Actions  
I wanted people building their first app to have a free security check before launch. My open-source CLI flags exposed Supabase service-role keys and potential Next.js access-control gaps. I tested it on eight public repositories. The [GitHub Action](https://github.com/aidenplabs/preflight-guard-action) lets teams choose which findings should fail a build.

**[Reaction Rush](https://github.com/AmrajKoonar/CMPT371_A3_Reaction_Rush)** / Python, TCP, Tkinter  
Amraj Koonar and I built the original game so friends could race each other’s reflexes from different computers. When a player disconnected, the server could freeze the match. [My fix](https://github.com/AmrajKoonar/CMPT371_A3_Reaction_Rush/commit/5f3a65e0ac5e0bd93eea31bc46ca007b1cf2f0ef) moved broadcasts outside the shared-state lock so the remaining players could finish.

## Team engineering

**Social Gaming Platform** / C++, Tree-sitter, CMake, GoogleTest  
Our team built a platform for creating party games without rewriting the server for each game. I built the part that turns game scripts into rules the engine can reuse across matches. The loader catches duplicate definitions and invalid player counts before a game starts. I also worked with teammates on the loader interface and tests. The course repository is private.

## A bit about me

I served as a **Telecommunications Network Specialist** in the Republic of Korea Army. Restoring phone and IP connections after a move meant tracing cables, checking switch ports, and figuring out where the network had failed. That curiosity about how systems connect brought me to Canada to study computing.

Outside of software, I follow markets, debate what AI might change next, and practise flying a mini drone. I listen to just about everything, especially hip-hop and jazz lately. Vancouver iced Americano recommendations are welcome year-round.

[More of my writing on Medium](https://medium.com/@rjsdn9911)
