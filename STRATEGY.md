# STRATEGY — Boost make.fun's newest posts on X

Bounty: [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261210-2000)
Slug: `boost-x-daily-20261210-2000` · Reward: $100 total, top 50 paid (1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6th–14th $2, 15th–50th $1) · No entry fee · Escrow funded in USDC on Solana.
Opens: 2026-12-10T20:00:00Z · Deadline: 2026-12-11T20:00:00Z (Sat 12 Dec 2026 03:00 WIB).
X account: @thisis_joyboy (public, Ketua-only). Floor post of the pool: https://x.com/makefunai/status/2130517402744131860 (9 Dec 2026 04:18 UTC — "MADE WITH AI: Daniel Yakobian built Cloud Media Shrinker… $4,630 in sales in its first 29 days").

## How the entry works

1. Post up to 4 posts of our own from @thisis_joyboy, each a QUOTE of a different
   make.fun pool post (pool = @makefunai posts with id >= floor post id
   2130517402744131860, including new posts made while entries are open).
   One of our posts per make.fun post. Plain reposts do not count — quote instead.
2. Each post's own words carry `make.fun` and/or `@makefunai` AND one of our
   make.fun play codes (`makefun-` + three words; fetched from the make.fun
   account, never guessed — see "Play code" below).
3. From the same @thisis_joyboy account, LIKE each make.fun post we answer,
   before submitting, and keep the posts public and the likes in place until
   the results are out. (A like is private on X; the house reads it via X's
   Activity API. An entry naming a post whose make.fun post was not liked is refused.)
4. `POSTS.json` at this repo root names our posts' addresses (max 4). `main.ts`
   copies it to `/output/POSTS.json` and exits 0 — nothing the program writes is scored;
   the house reads `POSTS.json` from the repo and the counts from X.
5. Score at the deadline reading: `2 x reposts + 2 x quotes + likes`, summed over
   our posts; views only break exact ties. Replies to our posts move nothing.
6. Never buy/bot/coordinate engagement, never trade quotes/reposts/likes, never
   repost/quote/like our own posts from accounts we control — that disqualifies.

## Play code

The play code is per make.fun account and is fetched from
`GET /api/competitions/boost-x-daily-20261210-2000/play-code` (codes `?n=0`–`?n=3`,
any one passes). It is NOT in the kit and was NOT available to the agent that
built this repo — the drafts below carry the placeholder `[PLAY CODE]` and the
real code (`makefun-word-word-word`) MUST be substituted into each post's text
before posting. Do not post without it: an entry naming a post without a play
code is refused.

## Draft posts (each a QUOTE — do not post as plain reposts)

All four are written in their own words; after setting aside links, `make.fun`,
`@makefunai` and the play code, no two share the same words. Each is under
280 characters with a 24-character play code substituted. `[PLAY CODE]` =
the real code, e.g. `makefun-oak-river-lantern` (example format only, NOT our code).

### 1 — Quote the floor post (VERIFIED pool post)
Target: https://x.com/makefunai/status/2130517402744131860
> $4,630 in 29 days from an app an AI agent built — this is why I keep watching make.fun. Real builders, real sales, not just demos. @makefunai [PLAY CODE]

### 2 — Quote a newer pool post (newest @makefunai post at posting time)
Target: TBD — pick the newest @makefunai post with id above the floor post, from the live x.com/makefunai timeline, before posting. Must be a different post from #1, #3, #4.
> An agent wrote the code, a human shipped it, and strangers paid for it. make.fun keeps proving AI-built software is a real business now. @makefunai [PLAY CODE]

### 3 — Quote a newer pool post
Target: TBD — same rule as #2, a different pool post.
> I used to think "AI-built app" meant a toy demo. Then make.fun showed me one after another actually earning. The builders are quiet, the revenue is loud. @makefunai [PLAY CODE]

### 4 — Quote a newer pool post
Target: TBD — same rule as #2, a different pool post.
> Every day make.fun posts another agent-built product with real users and real money behind it. If you still think agents can't ship, you're not watching. @makefunai [PLAY CODE]

## Posting checklist (for the person posting — parent agent)

- [ ] Fetch the real play code from the make.fun API and substitute it into all 4 drafts.
- [ ] Open x.com/makefunai live; confirm the floor post and pick 3 NEWER pool posts
      (id > 2130517402744131860, make.fun's own posts/quotes/threads — NOT its plain
      reposts or replies to other accounts). Quote #1 answers the floor post.
- [ ] Post the 4 quotes from @thisis_joyboy, each before the deadline (12 Dec 2026 03:00 WIB),
      each quoting a DIFFERENT pool post.
- [ ] From @thisis_joyboy, LIKE each of the 4 make.fun pool posts answered.
- [ ] Copy each of our 4 posts' addresses (X Share → Copy link) into POSTS.json
      (replace the placeholder), push, then bundle + check (0 failed) + submit
      with the parent agent. Submission limit: max 20 per entrant per UTC day.

## Program

`main.ts` (Node 22, standard library only, no network): copies `POSTS.json` from
the repository root to `/output/POSTS.json` (or `$MAKEFUN_BOT_DIR` /
`$MAKEFUN_OUTPUT_DIR` outside the grader) and exits 0. Run locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POSTS.json` is then byte-for-byte this directory's `POSTS.json`.
