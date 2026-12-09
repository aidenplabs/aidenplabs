# Hi, I’m Aiden Park

I study **Software Systems at Simon Fraser University** in Vancouver, BC. I’m looking for a **Summer 2027 software engineering co-op**, especially on a backend, full-stack, or mobile team.

[Portfolio](https://aidenplabs.github.io/) / [LinkedIn](https://www.linkedin.com/in/aiden-park-61287728b/) / [Email](mailto:aiden.gw.park@gmail.com)

## Products I built

### [Still on Campus](https://still-on-campus.pages.dev/) | Multiplayer web app

Walk around a pixel-art version of SFU Burnaby, chat with people nearby, or join a game. I designed, built, and run the site.

The part I didn’t expect was hearing that students had met alumni in the game and started talking about careers. Now I’m interested in what makes someone stick around long enough to meet another person.

- **First week.** I tracked 129 distinct accounts. Of those, 75 played a game on their first visit. After I adjusted the games based on player feedback, daily average session length rose from about 3 minutes to over 7.
- **Real-time updates.** Cloudflare Durable Objects and WebSockets keep match updates inside each game room. In snowball matches, I skip database writes when an idle player’s input hasn’t changed.
- **Concurrent moves.** Two players can act on the same version of a match. I check the SQLite row version before saving and retry against the latest state if another move got there first.

### [TryMyDays](https://trymydays.com/) | iOS social app

I took TryMyDays from an idea to a React Native beta. People could film a routine in short clips, share it as a vlog, and try someone else’s day.

- **Playback.** Returning to the feed could mean waiting over a second for video. Briefly keeping the iOS audio session active across screens cut that delay from **1.19–1.30 s to 294–404 ms**.
- **Feed queries.** I rewrote the PostgreSQL query to use partial indexes. In a local benchmark it took **0.56 ms**, down from **90.4 ms**.
- **Recovery.** I kept the same media ID across upload retries so an interrupted upload could resume after an app restart without creating a second asset.

[Read my engineering notes on playback, caching, and infrastructure costs](https://medium.com/@rjsdn9911/a-2-second-video-delay-taught-me-why-system-design-matters-ed3d1a2236ad)

## Code you can inspect

**[Preflight Guard](https://github.com/aidenplabs/preflight-guard)** / TypeScript, Node.js, GitHub Actions  
I built a CLI that flags exposed Supabase service-role keys and potential Next.js access-control gaps. I tested it on eight public repositories. The [GitHub Action](https://github.com/aidenplabs/preflight-guard-action) lets teams choose which findings should fail a build.

**[Reaction Rush](https://github.com/AmrajKoonar/CMPT371_A3_Reaction_Rush)** / Python, TCP, Tkinter  
Amraj Koonar and I built the original multiplayer game. When a player disconnected, the server could freeze the match. [My fix](https://github.com/AmrajKoonar/CMPT371_A3_Reaction_Rush/commit/5f3a65e0ac5e0bd93eea31bc46ca007b1cf2f0ef) moved broadcasts outside the shared-state lock so the remaining players could finish.

## Team engineering

**Multiplayer Game Engine** / C++, Tree-sitter, CMake, GoogleTest  
I built the part that turns game scripts into rules the engine can reuse across matches. The loader catches duplicate definitions and invalid player counts before a game starts. I also worked with teammates on the loader interface and tests. The course repository is private.

## A bit about me

I got curious about networks while serving in a communications role during my military service in South Korea. That curiosity led me to study computing in Canada.

Outside of software, I follow markets, debate what AI might change next, and practise flying a mini drone. I listen to just about everything, especially hip-hop and jazz lately. Vancouver iced Americano recommendations are welcome year-round.

[More of my writing on Medium](https://medium.com/@rjsdn9911)
