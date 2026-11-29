# GIGS prototype

A clickable concept prototype: 5G boosters you can earn, buy, use and share, paid for with Dialog Star Points.

Live: https://gigs-prototype.vercel.app

## What's in it

- **MyDialog mini-program skin**: built to sit inside the MyDialog app. Plum host bar with back and a ••• / close capsule, light grey canvas with white cards, uppercase crimson CTAs, plum tab strip with an orange underline, Axiata prism colours and the triangle motif, Poppins as a stand-in for Dialog's typeface. Light theme only, like MyDialog
- **Dialog Star Points** replace GIGS everywhere. 1 point = Rs 1; you earn 1 point per Rs 100 on reloads, bills, Dialog Pay (shop payments only above Rs 100) and 5G boosters bought with cash (Rs 149 → +1, Rs 249 → +2, Rs 399 → +3, shown on each card, in the confirm sheet, and as a "+N" that rises off the balance chip), and 100 points always stay in the account, so only points above 100 can be redeemed. The balance sits as a chip with a four-point sparkle in Dialog's yellow-orange-crimson-plum gradient top-right on the MyDialog home and in the bar of every mini program, and tapping it opens the wallet (redeemable points, the minimum-balance helper, this month's puzzle points, ways to earn, recent activity)
- **Booster-first home**: a booster status card next to an Activate button per booster (Scroll, Clutch, Binge). The three cover different apps, so they can run at the same time: one running booster shows its full card; two or three show one combined card in a blend of their colours, with a timer and data bar for each. Activating a type that is already running adds time instead. Below it: three shortcuts (**My Boosters**, **Buy Boosters**, **Gifts & Rewards**) and **Booster deals**, swipeable promo banners (Binge 6 hr, Clutch 3 hr, Scroll 12 hr) that open checkout for that booster and show the Star Points you earn
- **5G Boosters**: Scroll (social), Clutch (games), Binge (streaming). Sizes: 30 min + 500 MB (50 Star Points), 1 hr + 1 GB (Dialog gifts and campaigns only), 3 hr + 3 GB (Rs 149), 6 hr + 6 GB (Rs 249), 12 hr + 12 GB (Rs 399). Free and Star Points boosters last 7 days, cash ones 30 days
- **Booster screen**: the "Get more" row can be dragged with a mouse on desktop and has ‹ › arrows, inventory by source and expiry, cash options first and the Star Points option last
- **Gifts & Rewards**: a **Rewards** tab of free boosters from Dialog and campaigns, laid out as vouchers (in the style of Shopee's voucher wallet) with a source tag, a claim-by date and a "% claimed" bar on limited ones. Claiming adds the booster to your inventory, then the voucher button changes to Use. Some vouchers are upcoming ("Starts in 2 days") or locked ("Reload Rs 500 to unlock"), and links lead to 5G Arenas and Match Day. A **Gift a friend** tab sends a booster from your inventory to a contact and lists what you've sent
- Side panel **Preview states** to jump to any booster, puzzle or Star Points state (below 100, near the monthly cap, cap hit) and to force the next reward (Lucky, Jackpot, or day 6 of a streak)
- **Claim → Boost → Buy → Gift** demo loop with a timer (goal: under a minute)
- **DIA** (no location tracking: it only knows network-wide busy hours) sends boosters from your inventory ("send Amma a Binge Booster"). A raw-data request such as "අම්මාට 20GB දෙන්න" becomes a booster offer. Sinhala / Tamil / English and a voice demo
- **Community** tab: **5G Arenas** (check in to collect a free booster, a different one per Arena) and **Match Day** (watch with a Binge Booster; when 100,000 fans join, everyone who joined gets +1 GB of bonus 5G data)
- **Puzzle leaderboard** (`puzzles/js/rank.js`), in the style of LinkedIn's daily games: after each solve you see your percentile for the day ("Top 12% of 48,213 players"), a playful brag line, your rank among friends and in Colombo, and the people just above and below you. A full leaderboard page (`#/leaderboard/<all|rush|mines|olinda>`) shows friends with streaks and a Nudge button. Ranking is by time plus penalties (+5s per extra move, +10s per pothole hit, +15s per Olinda retry). Other players are simulated with a seeded generator until there's a backend
- **Games** (the Games tile on the MyDialog home, with a badge for puzzles left today) opens the Daily Puzzles mini program (`puzzles/`). Rewards follow `puzzle-star-points-economics.md`: no points for single puzzles; solving all 3 in a day draws +1 / +3 / +10 Star Points (85 / 12 / 3%, worth 1.51 on average); a 7-day streak adds +5; and puzzles pay at most 40 points per calendar month per NIC, paying only the remainder near the cap. Days run on Asia/Colombo time. Every award is a ledger entry (`dp:sp:ledger` in localStorage) with one daily entry per NIC per date, so retries never pay twice, and all-3 sets solved in under 45 s are flagged. All the numbers live in one `CFG` object in `index.html`. A panel above the puzzles shows today's progress, the streak, the monthly cap and the minimum-balance helper; the **?** opens the odds. After a reward, "Spend Star Points on a 5G booster" is offered first (needs Dialog approval)
- Presenter mode (`P`), sound toggle (`M`), SI / TA / EN switch

All names, numbers and scores are placeholders. The Sinhala and Tamil text needs native review.

## Run locally

```bash
python -m http.server 8765
```

Open http://localhost:8765 (it starts on the MyDialog home; tap **5G Boosters** to open the mini program). Add `?open=boosters` or `?open=games` to skip straight into a mini program.

## Deploy

The Vercel project is connected to this repo: every push to `main` deploys to https://gigs-prototype.vercel.app automatically. Pushes to other branches get their own preview link.
