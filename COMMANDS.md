# Bot Commands Reference

All commands are Discord slash commands — type `/` in any channel and they'll autocomplete.

Permissions:
- **Public** — any server member can use
- **Admin** — requires the `League Admin` Discord role
- **Owner** — only the user whose ID matches `OWNER_DISCORD_ID` (you)

---

## Player commands (public)

### `/link <riot_id>`

Submit a request to link your Discord account to a League of Legends account.

**Argument:**
- `riot_id` — Your Riot ID in the form `GameName#TAG` (e.g., `Faker#KR1`)

**What happens:**
1. Bot validates the Riot ID against Riot's API
2. Creates a pending link request
3. **DMs the bot owner** with Approve / Reject buttons
4. Owner clicks Approve → bot pulls your solo queue rank and recent match history, seeds your inhouse elo accordingly, and DMs you the confirmation. If you're unranked this split, it falls back to your most recent past-season Solo/Duo rank (via OP.GG), decayed by how long ago that was; with no ranked history at all you start at 1200.
5. Owner clicks Reject → opens a reason prompt, then DMs you with the reason

You can't use other commands that depend on linking until your request is approved.

**Restrictions:**
- You can have only one approved Riot account linked at a time
- Re-linking is blocked while a previous request is pending or approved — run `/unlink` first

### `/unlink`

Removes your Riot account link. Works whether your link is pending or approved.

Your inhouse elo is **preserved** — it persists across unlink/relink cycles. Only the Riot ID association is removed.

### `/profile [user]`

Shows the inhouse profile for yourself or another user.

**Optional argument:**
- `user` — A Discord member to look up. Defaults to yourself.

**Shows:**
- Their linked Riot ID (or "Pending admin approval" if not yet approved)
- Solo queue rank and LP
- Inferred main role from recent ranked games
- Per-role inhouse elo (μ, σ, conservative skill, games played)

### `/leaderboard [role] [sort]`

Shows the inhouse leaderboard: every player with at least one game, with their series record, game record and overall (INHOUSE) Elo.

**Optional arguments:**
- `role` — only count games played in that role: `TOP`, `JUNGLE`, `MID`, `BOT`, or `SUPPORT`
- `sort` — how to rank:
  - `series` *(default)* — most series won, then fewest series lost, then net game wins, then Elo
  - `net` — net game wins (game wins minus losses), then series won, then Elo
  - `elo` — overall Elo

Games are counted per game actually played, so a substitute who played one game of a 2-1 gets one game. A series counts for everyone who played at least one game in it.

The list isn't capped — it shows the whole field (trimmed only if it would exceed Discord's message-size limit).

### `/elo-history [user]`

Shows a player's match-by-match inhouse elo history (defaults to you). Each line is a game: date, win/loss, series score, role, the `±` change to their INHOUSE rating, and the running cumulative modifier. The header shows current INHOUSE elo broken into rank-base + inhouse modifier + games played. Shows the last 15 games (with a count of any earlier ones).

### `/player-stats [user]`

Full per-player stat card (defaults to you):
- **Overall** — series W-L + win%, INHOUSE elo, and per-**game** W-L total.
- **By role** — series record + elo for each role they've played.
- **KDA** — KDA ratio, per-game average, and totals (from per-game data).
- **Champions played** — each champ with games + W-L, most-played first.

KDA and champions come from the **per-game `game_stats`** table, which is populated manually from end-game screenshots (no server-side OCR). Sections show *"not recorded yet"* until that per-game data is entered.

### `/recent-games [user] [count]`

A player's most recent **individual games** (defaults to you, last 10; `count` up to 25). Each line: win/loss, champion, role, KDA (with ratio), and which series/game it was. Reads from the per-game `game_stats` table. Use this for "what did I play last few games"; use `/elo-history` for the per-**series** elo timeline.

---

## Recruitment commands

### `/recruit-now <game_date> [channel] [open_ended]` (admin)

Post a recruitment for a specific Thursday. This is the only way recruitments get posted — there is no scheduled auto-post.

**Arguments:**
- `game_date` — The Thursday in YYYY-MM-DD format (must be a Thursday)
- `channel` *(optional)* — where to post
- `open_ended` *(optional, default false)* — if true, signups stay open **indefinitely** until you run `/close-signups`; the auto-close skips it. Use this while you're gathering elo data and closing/drafting by hand.
- `close_day` *(optional, default Monday)* — `Monday`, `Tuesday` or `Wednesday`: the evening of game week (9:30 PM ET) when signups auto-close and the top 3 options are DM'd. Ignored when `open_ended` is true.

**Behavior:**
- Posts to the `channel` you pass, else the configured `recruit` channel (`/set-channel recruit`), else the channel you ran the command in.
- Pins the post, and unpins the bot's posts for earlier events in that channel (pins made by people are left alone). The teams post takes over the pin once teams are picked or entered with `/manual-match`.
- Adds the three RSVP buttons: 🎮 Playing, ❌ Not Playing, 📺 Commentator
- 🎮 Playing opens a private role picker. If the player has signed up to play before, they are signed up immediately with the roles they chose last time and the picker is pre-filled, so ignoring the picker still counts them in; they can change the roles and click Done. A first-time player has no previous roles and must pick at least one (or Fill) and click Done to be signed up.
- The recruitment embed footer shows `Session #N` — use that id with `/signups`, `/close-signups`, `/manual-match`, `/report-manual`, etc.

### `/close-signups [session_id]` (admin)

Closes signups for **one specific** recruitment — locks the RSVP buttons (status → `closed`) and posts a notice with the playing count. Then draft teams with `/manual-match session_id:<N>`.

- Pass `session_id` to close that exact recruitment.
- With no id: closes the open one if there's exactly one; if several are open, it **refuses and lists them** so you pick the right one (it never closes more than the one you mean).
- Mainly for `open_ended` recruitments, but also works to close a scheduled one early.
- To have the bot build teams from a closed session, run `/make-teams session_id:<N>`.

### `/make-teams [session_id]` (admin)

Closes signups now and DMs the owner the top 3 team options, without waiting for the scheduled close. Works on a `recruiting` or `closed` session; defaults to the current one. The reply says what actually happened: options sent, owner DM failed, or not enough players yet.

**Re-running:** run it again on a session that is waiting on a pick (options sent, none chosen) to generate the options afresh from the current signups and ratings. The earlier DM's buttons stop working, signups stay closed and nothing is posted in the recruit channel. With no `session_id` it takes an open session first, and otherwise the one awaiting a pick. Once an option has been picked it refuses, unless you pass `discard_teams:true`: that deletes the picked match (only if no result has been reported for it) and sends fresh options so you can pick again. The old teams post and any team channels stay up; run `/clear-match-channels` first if channels were built for the discarded teams. To edit picked teams rather than redo them, use `/manual-match`. To change who is playing before re-running, use `/reopen-signups`.

### `/reopen-signups <session_id>` (admin)

Re-opens signups for a session that is `closed`, `cancelled`, or waiting on a team pick (`matched` with no teams chosen yet). Use it when someone drops out after the close, or a tenth player turns up late.

- Any unanswered team options are voided (the old DM buttons will say so).
- The session no longer auto-closes. Once the list is right, run `/make-teams session_id:<N>` to generate new options.
- Refused once teams exist for the session; edit the roster with `/manual-match` instead.

### `/resend-options [session_id]` (admin)

Re-sends the team options to the owner's DMs for a session that is waiting on a pick. Use it when the original DM failed (DMs closed) or got lost. Defaults to the current session awaiting a pick.

### `/match-preview` (admin)

Shows the top 3 matchmaker proposals for the currently active recruiting session. Ephemeral — only you see the result. Doesn't commit anything.

Useful for sanity-checking what the matchmaker will produce before signups close.

Requires at least 10 `playing` signups.

### `/signups [session_id]` (admin)

Lists everyone who signed up for a session and **the role(s) each playing player picked** — info that's hidden from the public recruitment message (role choices are private). Output looks like:

```
🎮 Playing (7)
 • @Alice — TOP, MID
 • @Bob — FILL
❌ Not Playing (2): @Dave, @Eve
📺 Commentators (1): @Finn
```

Ephemeral, so it doesn't leak role picks publicly. Defaults to the soonest active recruiting session; pass `session_id` (shown on the recruitment post footer as `Session #N`) to view a specific one.

> **Reference IDs:** every night's messages carry a `Session #N` (recruitment post, signups-closed notice, teams post); match/result messages carry `Match #M`. Use the **session id** for session-scoped commands (`/signups`, `/manual-match`, `/report-manual`) and the **match id** for match-scoped ones (`/report`, `/match-roster`, `/unreport`). You never have to type a date. The final teams post made when you pick an option carries no ids. The line under its title is the season's series number (`Season 1 - Series 17`: one more than the series reported so far, which is not the match id), and its footer is the lane/team diff and then the elo key: the match id is in the pick confirmation in your DM, and `/matches` lists it too.

### `/cancel-session [session_id]` (admin)

Cancels a recruiting or matched session (marks it `cancelled` and posts a notice in the recruit channel). Defaults to the soonest active session; pass `session_id` to target a specific one.

### `/remove-signup <user> [session_id]` (admin)

Removes a player's signup from a session (e.g. a no-show or someone who left the server) and refreshes the public counts. Defaults to the soonest recruiting session. Before teams are made this re-orders who's in the first 10; after teams are set, edit the roster with `/match-roster` instead.

> **Note on signups:** if someone clicks 🎮 Playing without an approved Riot link, the bot warns them to `/link` (they'd otherwise be seeded at the default 1200), and `/signups` flags them with ⚠️ not linked.

---

## Admin commands

### `/set-channel <purpose> <channel>` (admin)

Configures which channel the bot uses for various purposes.

**Arguments:**
- `purpose` — `recruit` or `results`
- `channel` — The channel to use

**`recruit`** — Where `/recruit-now` posts by default (unless you pass it an explicit `channel`).

**`results`** — Currently scaffolded but not actively used. Match outcomes are posted in the same channel as the recruitment.

### `/set-match-category <category>` (admin)

Sets the Discord **category** under which `/match-channels` creates the per-team private channels.

**Arguments:**
- `category` — the category channel to nest the team channels under

The bot warns immediately if it's missing **Manage Channels** / **Manage Roles** (both are required for `/match-channels`), and its own role must sit **above** the team roles to assign them.

### `/match-channels [match_id] [screenshot]` (admin or Commentator Admin)

Creates the two per-team private comms for a match:
- A Discord **role** per team — `lo gang` (team 1) and `team 10` (team 2) — reused if it already exists. The matching **channels** use the hyphenated form (`lo-gang` / `team-10`) since Discord channel names can't contain spaces.
- Assigns that role to each of the team's 5 players (members who've left the server are skipped and reported).
- A **private text channel** per team under the configured category (`/set-match-category`), visible only to that team's role, the bot, and the League Admin role. Posts an intro message tagging the team.

**Arguments (pass exactly one):**
- `match_id` — the match whose rosters to build channels from (see `/matches`)
- `screenshot` — an image showing both teams: a roster table/spreadsheet (Team 1 / Team 2 columns with role rows), a lobby list, or a game scoreboard. The bot reads it with vision, resolves each name through the alias index (same names `/resolve-names` accepts), and shows an ephemeral preview — nothing is created until you click **Create channels**. Names it can't match are flagged and skipped; add them with `/set-alias` and re-run, or confirm without them. No match record is created — this only builds channels/roles.

Requires a category set via `/set-match-category` first. Idempotent: re-running reuses existing roles/channels and refreshes their permissions.

### `/clear-match-channels` (admin or Commentator Admin)

Deletes the `lo-gang` / `team-10` private channels and **strips the `lo gang` / `team 10` roles from every member** (the roles themselves are kept for reuse). It pulls the full member list from the API so it works even on a cold cache, runs channel-deletion and role-stripping as independent steps, and reports if it can't remove a role (e.g. the bot's role needs to sit above it). Run this between matches to tear down the previous game's comms.

### `/link-user <member> <riot_id>` (admin)

Link a Discord member directly to a Riot ID, bypassing the approval flow.

**Arguments:**
- `member` — The Discord member to link
- `riot_id` — Their Riot ID in the form `GameName#TAG`

Useful when:
- Onboarding new members and you want to skip the back-and-forth
- A user can't run `/link` themselves for some reason
- You're transferring a known account

The same uniqueness checks apply (one Riot account can't be linked to two Discord users).

### `/resolve-names` (admin)

Turns a list of **plain names** (like the ones in a signup screenshot — `Robo`, `carter_k`, `JR`) into the `<@id>` mention block that `/manual-match` requires. Discord popups have no @-autocomplete, so this is how you avoid hand-typing mentions.

Opens a popup with one text box. Paste either:
- a bare list, one name per line, **or**
- a full roster with role labels (`TOP: kaari`, `TEAM 1`, …) — headers and `ROLE:` prefixes are preserved.

For each name it tries, in order:
1. a stored **alias** (exact, trusted),
2. an **exact** match against linked players' Riot name / Discord display name / username / nick (case-insensitive; a `(...)` suffix on a display name is ignored, so `kaari` matches `kaari (inhouse arena champ)`),
3. a **fuzzy** guess — emitted but flagged `← guess, verify` and **never** saved automatically.

It replies (ephemerally) with the rewritten block to copy into `/manual-match`, plus notes for anything ambiguous, guessed, or unmatched. **Confident exact matches are saved as aliases automatically**, so they're instant next time. Only linked-and-approved players are candidates (they're the only ones valid in a match).

### `/set-alias <member> <alias>` (admin or Commentator Admin)

Teach the bot that a name maps to a Discord member — e.g. `/set-alias member:@RobertX alias:Robo`. Use this to fix the ambiguous/guessed/unmatched names `/resolve-names` flags. Re-running with an existing alias re-points it.

### `/aliases [member]` (admin)

Lists stored aliases (all, or filtered to one `member`). Ephemeral.

### `/remove-alias <alias>` (admin)

Deletes one stored alias.

### `/manual-match` (admin)

Override the matchmaker by submitting your own roster. Opens a popup with a multi-line text box.

> **Tip:** Discord popups don't offer @-autocomplete, so type plain names into `/resolve-names` first and paste its `<@id>` output here.

**Format:**
```
TEAM 1
TOP: @alice
JUNGLE: @bob
MID: @charlie
BOT: @dave
SUPPORT: @eve
TEAM 2
TOP: @frank
JUNGLE: @grace
MID: @henry
BOT: @iris
SUPPORT: @jack
```

**Tolerated variations:**
- Headers: `TEAM 1`, `TEAM1`, or `T1` (case-insensitive)
- Role aliases: `JG`/`JUNG` for `JUNGLE`, `MIDDLE` for `MID`, `ADC`/`BOTTOM` for `BOT`, `SUP`/`SUPP` for `SUPPORT`

**Validation:**
- All 10 players must already be `/link`'d and approved
- Both teams must be complete (5 distinct roles each)
- No player can be on both teams
- All entries must be Discord @-mentions (won't accept plain names like "alice")

When validated, the match is created and posted publicly to the recruit channel, and that post becomes the bot's pinned post there. Works even after the auto-matchmaker has already run.

Targets the soonest active session by default; pass `session_id` (from the recruitment post footer) or `game_date` to target a specific night.

**Optional argument:**
- `create_channels` *(default false)* — if true, immediately builds the per-team roles + private channels for the new match (same as running `/match-channels` on it afterward). Requires a category set via `/set-match-category`; if none is set it still creates the match and just tells you to configure one. The result message reports the channel outcome alongside the match confirmation.

### `/match-roster [match_id]` (admin)

Prints an existing match's roster in the exact format `/manual-match` and `/pickup-series` accept, inside an ephemeral code block — so you don't have to retype @-mentions when editing teams. Defaults to the most recent match if `match_id` is omitted.

Two ways to edit from here:
- **Edit teams** button — if the match isn't reported yet, click it to open the roster modal **pre-filled** with the current teams. Submitting **updates the existing match in place** (no duplicate match created).
- **Copy/paste** — copy the code block, change whatever lines you need, then paste into `/manual-match` (sets teams) or `/pickup-series` (sets teams + a score).

The output also lists each player's Riot name so you can tell who's who. The message is ephemeral (only you see it). A reported match can't be edited — `/unreport` it first.

### `/matches [session_id]` (admin)

Lists recent matches with their `Match #` IDs and report status, so you can find the id to use with `/report`, `/match-roster`, or `/unreport`. Each line shows the match id, its session/date (or `pickup`), and status (`⏳ unreported` or the final score + winner). Defaults to the last 20 matches; pass `session_id` to filter to one night. Ephemeral.

### `/roster-template` (admin)

Builds an editable roster from the **current signups** before any teams exist. Takes the first 10 playing signups, runs the matchmaker for a balanced starting point, and prints it as a copy/paste block (falling back to arbitrary seating if role coverage makes a balance impossible). Copy it, tweak the roles/players, and paste into `/manual-match`. Ephemeral.

### `/sync-ranks` (admin)

Refreshes every linked player's base seed from their current solo queue rank. The same refresh also runs automatically every Monday at 6 PM ET and just before teams are generated.

- Updates `base_seed` on every role for each player; inhouse gains and losses are kept, so displayed Elo is the new seed plus the existing inhouse modifier.
- Currently unranked players are seeded from their most recent past-season rank, minus 100 Elo per season elapsed (capped at 400).
- The reply lists each change with the reason (rank change, past-season decay, became unranked), who was skipped because of a manual seed (`/set-seed`), and who could not be checked.
- If Riot is unavailable for a player, their seed is left alone and they are listed as an error. A rejected API key stops the sync with nothing changed.

### `/report <match_id> <game1> [game2] [game3]` (admin)

Report a series from end-of-game screenshots, one per game (PNG/JPEG/GIF/WebP, up to 5 MB each).

**Arguments:**
- `match_id` — The match number: from the pick confirmation in your DM, the `/manual-match` teams post footer, or `/matches`
- `game1`, `game2`, `game3` — one scoreboard screenshot per game played

**Flow:**
1. Each screenshot is read by a vision model: player names, K/D/A, the team kill totals, the VICTORY/DEFEAT banner and which player took the screenshot.
2. You get a confirmation view showing each game's lineup, the suggested winner and any notes. Nothing is saved yet.
3. Check every game has the right winner (a game with no clear winner is left blank and must be set), fix anything that was misread, then **Commit**.
4. On commit, Elo is applied game by game to whoever actually played, and per-game stats are saved. The reply says what happened; if someone else already reported the match, it says so instead of claiming success.

**How the read is interpreted:**
- **Roles come from the match roster, not from the row order in the screenshot.** A rostered player keeps their rostered role wherever they appear. Only someone on neither roster is treated as a substitute, in the slot of the rostered player who is missing from that game.
- **Winner:** the banner is the game's own verdict, applied to the team of whoever took the screenshot. Kill totals are a cross-check. If the two strongly disagree, or there is no banner and the kills are close, no winner is suggested and a note tells you to set it.
- **Team orientation:** if too few names can be matched to tell which screenshot team is which match team, the game is flagged and a **Swap teams** button lets you flip it.
- **Champions** are recorded only from the post-game lobby screen, which prints champion names. The match-history screen shows only portraits, so those games have no champion unless you add them with the champions button.
- **Substitutes** must be linked players. Picking someone corrects that slot; a new name is remembered as an alias only when the name was unrecognised, and an existing alias is never overwritten.
- If a screenshot can't be read at all (bad file, vision service down), the view says so. You can still enter the lineup by hand or use `/report-manual`.

The confirmation view expires after about 13 minutes of inactivity; nothing is saved when it does, so run `/report` again.

### `/report-manual <series_score> [match_id | session_id | game_date]` (admin)

Same as `/report` but with no screenshots. Use it when you only know the score.

**Arguments:**
- `series_score` — from team1's perspective: `2-0`, `2-1`, `1-2` or `0-2` for a best-of-3, or `1-0` / `0-1` for a single game. Anything else is rejected.
- Exactly **one** of: `match_id` (the match number), `session_id` (reports that session's latest unreported match), or `game_date` (`YYYY-MM-DD`, must be a Thursday)

Updates ratings the same way as `/report`. No KDAs or champions are recorded.

### `/unreport <match_id>` (admin)

Undo a reported series. Reverses the elo deltas that the report applied (on both the role and INHOUSE ratings), decrements each player's `games_played`, deletes the performance rows, and clears the result so the match can be re-reported with the correct score.

Use this to fix a mis-entered series score — e.g. you reported `2-0` but it was `0-2`. Run `/unreport <match_id>`, then `/report-manual` again with the right score.

Note: reversal is exact for matches reported after this feature shipped (deltas are stored per match). Matches reported earlier have no stored deltas, so `/unreport` will clear the result and decrement games but cannot restore the old modifier precisely.

---

## Test/dev commands (admin)

These exist for testing the matchmaking pipeline without needing 10 humans.

### `/test-fake-signups [count] [clear_first]`

Fills the active recruiting session with fake players.

**Optional arguments:**
- `count` — How many fake players to add (default 10, max 30)
- `clear_first` — If true (default), wipes existing signups and old fake players before adding

The fakes get realistic-looking ranks (Bronze through Diamond) and a mix of role preferences (specialists + Fills) so the matchmaker can produce valid teams.

**Important:** these are not real Discord users — their `discord_id` values are 1, 2, 3, ..., which won't collide with real IDs. They show up in `<@1>` mentions as "Unknown User" since Discord can't resolve them. That's fine for testing the matchmaker math; you just won't see nice names.
---

## Owner-only DM interactions

These aren't slash commands — they're button clicks on DMs the bot sends you.

### Link approval (DM)

When someone runs `/link`, you get a DM with the request and two buttons:
- **✅ Approve** — Pulls their rank, seeds their elo, notifies them
- **❌ Reject** — Opens a popup for a rejection reason, then notifies them

### Match option choice (DM)

When a recruitment reaches its signup close time (or `/make-teams` is run), you get a DM with the top 3 proposals (Option A to Option C, most balanced first) and one button per option:
- Each player is listed as `name - role elo (INHOUSE elo)`: their current elo in the role that option gives them, then their INHOUSE elo in brackets. The key is in the footer of the last option. The lane and team diffs are worked out from the role elos
- **Pick A** (green) — the most balanced
- **Pick B** and **Pick C** (gray)

There can be fewer than 3 when the signups don't allow that many options that differ by at least 2 player swaps.

Click one → bot creates the Match record, posts the chosen teams publicly to the recruit channel (each player as `name - role elo (INHOUSE elo)`, with the key at the bottom of the post), pins that post in place of the recruitment post, and builds the per-team roles and private channels, the same as `/match-channels`. The DM tells you how the channel build went; with no category set (`/set-match-category`) the match is still saved and you are told to configure one. The match is then ready for `/report` once games finish.

Roles left over from an earlier match are not cleared by the build: run `/clear-match-channels` after each week so last week's players don't keep access to this week's team channels.

If you don't pick, the proposal sits there — no auto-pick. `/resend-options` sends it again. The buttons refuse to act if the options were replaced, the session was cancelled, or teams were already set by hand.

---

## Scheduled jobs (no command)

These run automatically. (Recruitments themselves are posted manually via `/recruit-now` — there is no auto-post job.)

### Every 5 minutes — close due signups, send proposals

Each recruitment stores its own close time (9:30 PM ET on the `close_day` you chose). On every pass, for each recruiting session whose close time has arrived:
1. Counts `playing` signups (ignores Not Playing and Commentator).
2. Fewer than 10, or the picked roles can't fill two teams: signups **stay open**, one notice is posted in the recruit channel, and the bot tries again on the next pass. Teams are made as soon as it becomes possible.
3. 10 or more: refreshes ranks, runs the matchmaker, and DMs you the top 3 options. Nothing is posted in the recruit channel until you pick one.

Because it polls, a close that was missed while the bot was restarting is picked up within minutes. Sessions still open more than a day after their game date are marked cancelled automatically.

You then click an option in your DM to commit it.

### Monday 6:00 PM ET — refresh ranks

Refreshes every linked player's base seed from their current solo queue rank, whether or not a game is scheduled that week.

---

## Reading the elo numbers

When you see something like `**MID**: 24.3 (μ=27.1, σ=0.93) · 14 games`:

- **μ (mu)** — The mean of the player's skill estimate. Higher = better.
- **σ (sigma)** — The uncertainty of that estimate. Lower = more confident. Drops as the player plays more games.
- **Conservative skill** — `μ - 3σ`. The "we're 99.7% sure they're at least this good" number. Used for matchmaking and leaderboard ranking. New players have a wide σ and so a low conservative skill, even if their mu is high — they have to play a few games to "prove it."
- **Games played** — Inhouse games specifically. Riot ranked games don't count here.

A fresh-from-link Plat IV player starts roughly μ=28, σ=6.0 → conservative skill 10. After ~10 games, σ drops to ~3.0 → conservative skill ~19. The matchmaker will weight them more heavily once σ is small.
