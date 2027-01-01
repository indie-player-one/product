# Indie Player One for game publishers

Indie Player One (IPO) provides player accounts, game data services and a public game catalog. A catalog listing can stand alone. In-game services require integration with the game. Reading this document requires no account, game files or repository access.

## Available today

### Discovery and player communication

A published game can have a public page with a description, screenshots and links to playable builds or stores. A studio can use one link across platforms and publish news. Players can opt into game, publisher or platform news and unsubscribe separately. Connecting a game does not automatically grant permission to email the player. A listing does not guarantee traffic.

### Marketplace modules

Publishers can unlock the following [Marketplace](https://indieplayerone.com/marketplace) modules for free. Enable each module for selected games or for all current and future games. Disabling a module keeps its data.

- **Changelog** — Publish release notes on a published game's public page and in its player profile. Connected players receive an inbox notification. A studio can announce a new level or patch without updating the game client.
- **Feedback** — Give selected signed-in players access to an in-game reporting tool. With the [Godot feedback overlay](https://github.com/indie-player-one/sdk-godot/blob/main/ipo_feedback.gd), playtesters can mark a problem on a screenshot, describe it and send it to the studio. Publishers can review reports and reply from the dashboard. The overlay requires integration in the game.
- **Marketing** — Plan campaigns, track posts by channel and organize screenshots, trailers and copy in a private asset library. Compare marketing activity with daily new player counts. With Changelog enabled, releases appear on the same timeline.
- **Short Links** — Create links on `goto.indieplayerone.com` without changing your game or installing an SDK. Use separate links for Discord and a newsletter even when both point to the same store page. Each link shows lifetime clicks and daily counts for the last 14 days. Change the destination without losing the URL or its history. Disabling Short Links pauses redirects until you re-enable it.

Marketing and Short Links work independently. With both enabled for the same game, create and share links before launch, then attach them to a marketing action after publication. You can also start an action from a link with its title and creation date prefilled. The marketing log shows total clicks across the linked URLs, including earlier clicks. Expand the list to see each link’s count and open its chart. Deleting the action leaves the links and counts intact.

The publisher MCP connection lets an assistant manage links, read click counts and link campaigns from the same game. For example, use `create_short_link` before publication, `create_marketing_action_from_short_link` afterwards and `get_short_link` to review results. Repeat visits and automated requests can count as clicks. These figures cannot tell you how many distinct people clicked or which clicks led to new players.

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

## Estimated AI working time

**All times below cover AI work only. Allow additional time for manual testing, code review and any setup you perform yourself.** The checks listed below describe what to verify manually after the AI finishes.

These rough estimates are unverified. They assume a working Godot 4 or JavaScript project, an existing account menu, a developer account, a test player and an AI assistant with access to the tools needed for each step.

### First sign-in

| Step | Manual check (extra time) | Estimated AI time |
| --- | --- | ---: |
| Create a game draft and copy its Dev client ID | The test configuration uses the Dev ID | 5 min |
| Add the official SDK and configure the connection | The project starts with the SDK loaded | 5 min |
| Connect the existing menu to the sign-in flow | A player can open the approval page and cancel | 10 min |
| Prepare automated checks for approval, cancellation and sign-out | The menu reflects each state and guest progress remains intact | 10 min |

We estimate about 30 minutes of AI work for the initial sign-in setup, plus manual testing and review. Skip steps already completed.

### Optional features

Each row estimates the AI work needed to prepare one feature for a first manual test once its prerequisites are in place. Choose only the rows relevant to the game.

| Feature | Setup and manual checks | Additional AI time |
| --- | --- | ---: |
| Game listing | With copy and artwork ready, add a screenshot and a playable link, then check the preview | 5–10 min |
| Email subscriptions | With a published game, check that a test player can opt in and unsubscribe | 5–10 min |
| Changelog | Enable the module for a published game, publish a release note and check a connected player's inbox | 5–10 min |
| Marketing | Enable the module, add a campaign link and check its date against existing player counts | 5–10 min |
| Short Links | Enable the module, create a link and check the redirect and click count. Optionally attach it to a marketing action and verify the earlier click appears. | 5–10 min |
| Feedback | With Godot sign-in working, enable access for a tester, add the overlay, submit an annotated screenshot and reply | 15–30 min |
| Cloud saves | With save permissions and an existing JSON save, write and reload one test slot and compare progress | 15–30 min |
| Analytics | With statistics permission, send one existing milestone and check the reported value | 10–20 min |
| Leaderboards | With score data and a trusted backend in place, configure a ranking and verify the order of two test scores | 15–30 min |
| Invitations | With two authorized friends, send an invitation and verify a reply | 15–30 min |

These estimates exclude account migration, custom backends, offline conflict handling, new UI design, cross-platform QA and release work. If a prerequisite is missing, assess it separately.

## Planned features

Cross-game achievement displays are planned. There is no release date specified here. Current progress statistics and leaderboards are separate from achievement unlocks.
