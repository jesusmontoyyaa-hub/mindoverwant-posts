# @mindoverwant posting strategy

The weekly autopilot reads this file first, follows the CURRENT CADENCE, and updates the LOG and, when a decision point is reached, the cadence itself.

## CURRENT CADENCE
Mode: REELS_ONLY_2_PER_DAY (started 2026-11-04, owner decision: quote cards get no traction, only Reels do)
- Every day 10:00 AM America/Denver: REEL
- Every day 6:00 PM America/Denver: REEL
- NO quote-card posts. Do not render or schedule cards (generate.py is kept only in case the owner asks for them again).
- No voiceover.
- BRAND VOICE (owner, 2026-10-29, applies to all content): hard GRIND MODE. Everyone doubted you, prove them wrong, outwork them, revenge-through-results, lock in, stay hungry, silence the doubters. Aggressive and defiant, not soft or gentle. Light censored profanity is OK in a minority of posts ("F*ck the excuses"), always censored with *, never slurs or attacks on real people. Sunday stays a rest theme but in fighter language (recover, sharpen, come back colder).
- MUSIC (owner, 2026-10-29): dark grind-mode trap beat. reel.py default music_style "grind": dark drone + bell intro with impact on frame 1, beat drops when the quote starts (distorted 808, hard kick, clap, hat rolls). Never the old soft/pad music.
- EVERYTHING TYPEWRITER (owner, 2026-10-29): hook, quote and end card all type out (reel.py does this).
- REEL TIMING (owner, 2026-10-29): hook on screen 2.0 s, quote types 2.1-5.1 s, holds to 6.55 s, SHORT outro 6.55-7.1 s. Beat drops at 2.1 s.
- REEL HOOKS (owner, 2026-10-29): hooks must be EMOTIONAL, not instructional. Speak to a feeling the viewer has right now: guilt, regret, lost time, self-doubt, being unseen, almost quitting (e.g. "You promised yourself this weekend would be different.", "How many 'next weeks' have you already lost?", "For the days you almost didn't show up."). Avoid flat openers like "Read this..." or "Send this to...". Max 9 words.
- REEL FORMAT (owner, 2026-10-30): exactly 7.1 seconds, quote typed out with a typewriter effect (reel.py does both), and a TRENDING Instagram audio attached in Metricool via instagramData.audioConfiguration {"audioId":"<song title artist>","audioVolume":100,"videoVolume":0}. Each run, web-search this week's trending Instagram Reels audio and pick tracks that fit motivational/discipline content; vary tracks across the week. If Metricool rejects a track (ambiguous match, or not available to this account), retry with the numeric id it lists or the next track; never leave a Reel scheduled without audio unless every option fails, and say so.

## FALLBACK CADENCE (use if 2 Reels/day saturates)
Mode: REELS_ONLY_1_PER_DAY
- Every day 6:00 PM America/Denver: REEL. No cards.

## THE TEST (superseded 2026-11-03: owner cut cards; next test is 10 AM vs 6 PM Reels)
- The owner started 2-per-day immediately, so there is no 1-per-day baseline week. The test checks for saturation instead.
- Test: two weeks of 2-per-day, 2026-10-23 to 2026-11-05 (week 1 = Oct 23-29, week 2 = Oct 30-Nov 5).
- Decision run: the Thursday run on 2026-11-05 (or the first run after it with a full 2 weeks of data).
- Decision rule:
  - KEEP 2-per-day if average reach per Reel in week 2 is at least 70% of week 1 AND followers gained in week 2 is at least what week 1 gained (or still clearly growing).
  - Also compare cards vs Reels: if quote cards average under a third of Reel reach and get few shares/saves, keep the daily Reel but cut cards to Mon/Wed/Fri.
  - Otherwise switch to the FALLBACK CADENCE (or, if Reels clearly beat cards on reach and shares, a Reel-heavy variant: daily Reel at 6 PM + quote cards Mon/Wed/Fri 10 AM).
  - If analytics are missing or too thin to judge, extend the test one more week and say so.
- Record the decision and the numbers behind it in the LOG, update CURRENT CADENCE, and tell the owner in the weekly message.

## LOG
- 2026-10-22: Page launched. First Reel published 9:04 PM and reported doing well by the owner. Baseline week scheduled at 1 post/day. Owner delegated the cadence decision; chose a 2-week 2-per-day test with the rule above.
- 2026-10-23: Owner requested an extra Reel today; posted 1:15 PM (on top of the 10 AM card), so the baseline week has 4 Reels and 4 cards.
- 2026-10-23: Owner said to start 2-per-day immediately. Filled Sat Oct 24 - Thu Oct 29 so every day has a 10 AM card and a 6 PM Reel (Tue card moved from 6 PM to 10 AM). Test window moved to Oct 23 - Nov 5.
- 2026-10-27 (mid-week check): 5 Reels so far = 301 views total (122, 36, 14, 110, 19). Avg watch time only 1.6-3.6s on 14.6s Reels, so most viewers swiped during the old 2.2s fade-in hook. 5 quote cards reached ~0-1 people each (feed posts barely reach non-followers on a ~1-follower page). Saturday 8 PM Reel (Metricool shifted it) was worst at 14 views; Thu 9 PM and Sun 6 PM best. Fix shipped: reel.py now shows the hook on frame 1 and Reels run ~10s; Oct 27-29 Reels re-rendered. Next: judge whether watch time rises; if cards stay near zero by Nov 5, cut them per the decision rule.
- 2026-10-29 (weekly run, test week 1 Oct 23-29): 6 Reels published through Oct 28 = 311 views / 282 reach (avg ~47 reach; 122, 36, 14, 110, 19, 10). 5 quote cards = 3 reach total (avg 0.6), 0 shares/saves. Reels interactions: 1 like + 1 save total. Followers: 1 (+0 net this week per Metricool). Account reach by day: 109 Oct 22, 34 Oct 23, 97 Oct 25 (Sun Reel), single digits otherwise. First frame-1-hook Reel (Tue) had best avg watch time (3.9s) but only 10 views. Best Reels: direct "you/tonight" callouts and "quiet work" theme. Cards are far below 1/3 of Reel reach - on track to be cut on the Nov 5 decision run. Not a decision run; kept 2-per-day for week 2 (Oct 30-Nov 5), 10 AM / 6 PM confirmed as peak hours by Metricool best-time. Content leans into direct-address hooks and "send this to" share prompts.
- 2026-10-30: Owner asked for typewriter text, 7.1 s Reels and trending Instagram audio. reel.py updated; Oct 30 - Nov 5 Reels re-rendered (7.1 s, typewriter) and swapped into Metricool at the same times. Trending audio could NOT be attached: Metricool returned 403 'Instagram audio catalog not available' (account must be an Instagram Business account linked to a Facebook Page). Reels still carry the built-in original music. Each run: try audioConfiguration once; if it 403s, schedule without it and remind the owner.
- 2026-10-29: Owner asked for an extra Reel to preview the new 7.1 s typewriter format; posted ~8:00 PM.
- 2026-10-29: Owner asked for more emotional hooks. Rewrote hooks on the Oct 30 - Nov 5 Reels, hook now shows 1.6 s (typing 1.7-4.7 s), still 7.1 s total; re-rendered and swapped in Metricool.
- 2026-10-29: Owner: 'everything typewriter', music 'horrible' -> dark grind trap, messages 'more grind, everyone doubted you'. Rebuilt reel.py (typed hook + end card, new grind_track), rewrote all Oct 30 - Nov 5 Reels and quote cards in grind voice, swapped all 14 in Metricool.
- 2026-10-29: Owner: hook 2 s, shorter outro, post the Monday 'Nobody believed in you' Reel tonight. Posted it ~8:20 PM; new Monday 6 PM Reel 'They wrote you off last year.' All week's Reels re-rendered with the new timing.
- 2026-11-03: Owner: 'the cards aren't getting any traction, just the reels.' Matches week 1 data (cards avg 0.6 reach vs Reels ~47; Metricool analytics not updated since Oct 28). Cut quote cards. Nov 4 and Nov 5 10 AM cards replaced with Reels. From the next weekly run on, the cadence is 2 Reels a day (10 AM + 6 PM). Next decision (Thu Nov 12 run): compare 10 AM vs 6 PM Reel reach. If the 10 AM Reels average under half of the 6 PM ones, or 6 PM reach drops more than 30% vs before the switch, go to 1 Reel a day at 6 PM.
- 2026-11-05 (weekly run, original decision date): Metricool Instagram analytics are STILL frozen at Oct 28 (no reel, post or follower rows for Oct 29 - Nov 5) even though Reels are publishing fine (Nov 5 10 AM Reel published). Week-2 numbers unavailable, so the 10 AM vs 6 PM comparison can't be judged yet. Last known: 6 Reels Oct 22-28 = 311 views / 282 reach, 1 like, 1 save, 0 shares; followers 1. The Nov 3 owner decision (Reels only, 10 AM + 6 PM) stands; no cadence change. Scheduled 14 Reels Nov 6-12. Next decision (Nov 12 run) needs the analytics sync fixed; if still frozen, extend again.
