# Indie Player One for game publishers

Indie Player One (IPO) provides player accounts, game data services and a public game catalog. A catalog listing can stand alone. In-game services require integration with the game. Reading this document requires no account, game files or repository access.

## Available today

### Discovery and player communication

A published game can have a public page with a description, screenshots and links to playable builds or stores. A studio can use one link across platforms and publish news. Players can opt into game, publisher or platform news and unsubscribe separately. Connecting a game does not automatically grant permission to email the player. A listing does not guarantee traffic.

### Player identity

Players can approve a connection through an OpenID Connect device flow. A stable game-specific player ID can link progress across devices without a studio maintaining its own password system. Display names can change. Existing accounts and saves need an explicit linking or migration plan. A game with working platform accounts may gain little from a second sign-in.

### Cloud saves

A player can resume on another device or recover an earlier save. Each signed-in player has up to 20 slots per game, each holding a complete JSON object of up to 128 KiB. IPO retains the latest ten versions per slot. Reads and writes require the corresponding save permissions.

The game handles serialization, offline play and conflicts between devices. Version checks detect conflicting writes but do not merge saves. Large binary worlds or an existing cloud sync service can make this a poor fit.

### Analytics and progression

Games report complete snapshots of selected values, such as a build version, attempts and the last milestone reached. Publishers can compare versions, distinguish guests from linked accounts and see where fewer players reach the next chapter. A drop in reach alone does not explain why players stopped.

Linear progression counts earlier milestones as reached. Open-world progression counts only reported milestones. Skippable content can distort a linear report. Detailed field history requires configuration. Snapshots are limited to 128 KB with at least 30 seconds between accepted uploads per connection. They are unsuitable for capturing every input or hit.

Guest statistics require separate consent and a persistent random installation identifier. Clearing local storage can count one person again. Guest history can be merged into a linked account with consent. Signed-in uploads require statistics permission. A read-only publisher API and publisher MCP connection support reporting outside the dashboard.

### Leaderboards

A configured numeric field can rank players by latest value, personal best or gain over a period. Best and gain need history. This can support repeat runs or weekly challenges. Client-reported scores are unverified. Competitive rewards need a trusted source of results. The general server API requires a backend key. The player-facing Tournament trophy endpoint is specific to that game.

### Friends and invitations

IPO friends can exchange game invitations and predefined replies. Games can report active sessions to show presence. This can help friends return for another round. Social features require player authorization and respect visibility settings. Invitations do not provide matchmaking, game networking or automatic device push delivery. A game backend can handle push through signed webhooks.

## Integration requirements

A developer account and game draft provide a public Dev client ID. Test connections, statistics and saves are separate from production. Production requires a publisher and a published game. The game requests permissions for the services it uses. Server keys belong only on a trusted backend.

The [Godot SDK](https://github.com/indie-player-one/sdk-godot/blob/main/ipo_login.gd) and [JavaScript SDK](https://github.com/indie-player-one/sdk-js/blob/main/ipo-login.mjs) provide sign-in and game service helpers. Other runtimes need compatible authentication and HTTP support. Integration effort depends on existing identity, storage, consent UI and network error handling. Online services require connectivity.

## Planned features

Cross-game achievement displays are planned. There is no release date specified here. Current progress statistics and leaderboards are separate from achievement unlocks.
