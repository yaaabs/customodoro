<!-- markdownlint-disable MD033 -->

# 🍅 Customodoro

> A customizable, local-first Pomodoro timer for structured sprints, open-ended
> focus, and everything in between.

[![Live app](https://img.shields.io/badge/Live_app-Open_Customodoro-e53935?style=for-the-badge)](https://www.customodoro.app/)
[![Reverse mode](https://img.shields.io/badge/Reverse_mode-Try_Flowmodoro-24292f?style=for-the-badge)](https://www.customodoro.app/reverse)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

![Customodoro social preview](images/customodoro_card.png)

Customodoro is a free productivity timer built for people who want more control
than a fixed 25-minute countdown. Use the familiar **Classic Pomodoro**, switch
to **Reverse Pomodoro** when you want to earn breaks from time already focused,
and shape the experience with themes, tasks, music, analytics, and
distraction-free modes.

No account is required. Your timer, settings, tasks, and productivity history
work locally in the browser; an optional account adds cross-device sync and
leaderboard participation.

## Two ways to focus

| Mode | How it works | Best for |
| --- | --- | --- |
| **Classic** | Counts down through customizable work, short-break, and long-break sessions | Study blocks, planned sprints, and repeatable routines |
| **Reverse** | Counts focused time upward and awards a break based on the work completed | Deep work, creative flow, and tasks with uncertain duration |

## Monthly leaderboard badges

1. Add the four month-prefixed WebP badge images to `images/badges/custom-badges/YYYY-MM/` (for December 2026: `dec-focus.webp`, `dec-session.webp`, `dec-streak.webp`, and `dec-champion.webp`). The command checks that every expected asset exists.
2. Preview and then run the command for that completed month. It needs a local `.env` with `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`.
3. The command uses an existing finalized Global Leaderboard snapshot when available. If none exists, it calculates winners from synced productivity data and saves a snapshot first; the saved snapshot is then the source for the badges.
4. It adds each winner's badge to their existing entry in `js/database-achievements.js`, or creates an entry for a new username. Badges already listed are skipped, so rerunning is safe. Review and commit the JS diff manually.

```bash
npm run monthly-badges -- --dry-run 2026-12  # preview without saving a snapshot or changing the JS file
npm run monthly-badges -- 2026-12            # save a missing snapshot and add the badges
```

If a `winners.txt` is present beside the assets, it can override calculated winners only when a snapshot is first created. An already-finalized snapshot always takes precedence. Use `--force-correct` only for a reviewed correction to a finalized month.

When creating a snapshot, accounts whose month data is an exact copy of an older account are counted once. Apply [`supabase/migrations/20260903000000_monthly_badges.sql`](supabase/migrations/20260903000000_monthly_badges.sql) and [`20261004000000_fix_monthly_badges_month_key_check.sql`](supabase/migrations/20261004000000_fix_monthly_badges_month_key_check.sql) once first.

To freeze months that were announced before snapshots existed, run `npm run monthly-badges -- YYYY-MM --snapshot-only`. It skips the images and the achievements file, and keeps the announced winners from `js/database-achievements.js` wherever the calculation disagrees.

For a verified incorrect finalized month, review and apply [`supabase/manual/force-correct-monthly-badges.sql`](supabase/manual/force-correct-monthly-badges.sql) before using `--force-correct`.

Reverse mode includes a standard one-hour workflow and a dynamic mode for
longer sessions with configurable break tiers.

<p align="center">
  <img
    src="images/customodoro_asset1.jpg"
    alt="Reverse Pomodoro running alongside pharmacy study notes"
    width="620"
  />
</p>

## Highlights

- **Flexible timers** — customize durations, cycle counts, break tiers,
  auto-start behavior, alerts, and timer ambience.
- **Distraction-free focus** — Focus Mode, fullscreen controls, and Locked-In
  Mode with configurable timer, progress, session, and exit controls.
- **Tasks that stay useful** — add, complete, focus, reorder, and retain tasks
  while moving between Classic and Reverse modes.
- **Progress you can see** — contribution-style history, focus points, streaks,
  completed sessions, productive-day insights, and Classic/Reverse usage.
- **A space that feels yours** — light and dark modes, built-in visual themes,
  custom backgrounds, color palettes, and a compact music player.
- **Local-first by default** — core productivity data and preferences remain in
  `localStorage`; registration is optional.
- **Optional cloud features** — account restoration, cross-device data sync,
  achievements, and a Supabase-backed global leaderboard.
- **Installable web app** — PWA metadata and limited static asset caching support
  an app-like experience on modern browsers.

<p align="center">
  <img
    src="images/customodoro_asset2.jpg"
    alt="Customodoro Focus Mode running beside a developer workspace"
    width="720"
  />
</p>

## About Customodoro

**Customodoro was never planned. It started with a problem.**

While preparing for the Pharmacist Licensure Examination, my girlfriend,
Clarissa, told me that the usual Pomodoro technique did not work well for her.
Stopping after a fixed 25-minute session could interrupt her concentration just
when she had found her rhythm. I asked what kind of timer would fit the way she
actually studied.

Her answer became Reverse Pomodoro: start like a stopwatch, keep working without
an approaching countdown breaking your flow, and earn a longer break from the
time you have focused.

The first version followed the break system she imagined:

| Focus time | Break earned |
| --- | --- |
| 5–20 minutes | 2 minutes |
| 21–30 minutes | 5 minutes |
| 31–45 minutes | 10 minutes |
| 46–55 minutes | 15 minutes |
| 56–60 minutes | 30 minutes |

I built the first MVP while working as an intern. There was no product roadmap,
database, account system, or plan to find an audience—I simply wanted to make
an app that worked for her while she reviewed for her board exam. As far as I
knew, Clarissa would be its only user.

<p align="center">
  <img
    src="images/customodoro_asset0.jpg"
    alt="Building Customodoro beside pharmacy review materials during its early development"
    width="620"
  />
</p>

That changed just after midnight on July 9, 2025. Clarissa posted a TikTok to
show her appreciation for the timer I had made for her. We expected nothing
from it, but the story resonated. Students, reviewees, professionals, and people
trying to protect their own focus discovered Customodoro and began suggesting
features. A personal project suddenly had a community, and their feedback
helped shape the Classic and Reverse timers, customization, analytics, sync,
and everything Customodoro has become.

The most meaningful milestone came a few months later: the person who inspired
the app, its first user, and the reason it exists passed the November 2025
Pharmacist Licensure Examination. She is now **Clarissa Mhae C. Pascual, RPh**.
What began as a timer for one important goal became a tool that could support
many other people through theirs.

Thank you to Clarissa for the idea and for believing it was worth sharing, to
every early user who sent feedback or reported a bug, and to
[Yuya Uzu](https://uzu.works/), creator of
[Pomofocus](https://pomofocus.io/), for generously sharing advice and
supporting our Product Hunt launch.

**Follow the journey:** read the
[full origin story](https://customodoro-blog.vercel.app/posts/midnight-tiktok-post-changed-everything),
see the [original TikTok post](https://www.tiktok.com/@wtvrclari/photo/7524766513920773384),
or follow Customodoro on
[LinkedIn](https://www.linkedin.com/company/customodoro) and
[X](https://x.com/customodoro).

## Try it

- [Classic Pomodoro](https://www.customodoro.app/)
- [Reverse Pomodoro / Flowmodoro](https://www.customodoro.app/reverse)
- [Pomodoro Technique guide](https://www.customodoro.app/pomodoro)
- [Feedback and bug reports](https://www.customodoro.app/feedback)

To install Customodoro, open the live app in a supported browser and choose
**Install app** or **Add to Home Screen**.

> **Coming soon:** The Customodoro Browser Extension is on its way to the
> Chrome Web Store and Microsoft Edge Add-ons, bringing quick access to your
> focus timer directly from the browser toolbar.

## Run locally

Customodoro has no frontend build step. Clone the repository and serve its
static files:

```bash
git clone https://github.com/yaaabs/customodoro.git
cd customodoro
npx serve .
```

Then open the local URL printed by `serve`. Opening the files through a local
HTTP server is recommended because service workers and some browser APIs do not
behave correctly on `file://` URLs.

## Development

The web app deliberately keeps a small footprint:

- semantic HTML pages;
- feature-oriented CSS;
- vanilla JavaScript loaded directly in the browser;
- `localStorage` for local-first state;
- a separate Express backend for optional account sync;
- Supabase-backed leaderboard reads;
- first-class Privacy Policy and Terms and Conditions pages;
- Node's built-in test runner for timer coverage.

There is no bundler or framework runtime. Scripts communicate through a small
set of `window.*` APIs, so script order in `index.html` and `reverse.html` is
part of the application contract.

### Useful commands

```bash
npm test                 # smoke and regression suites
npm run test:smoke       # timer lifecycle checks
npm run test:regression  # focused regression coverage
```

Node.js 14 or newer is required for the repository scripts.

## Project map

```text
index.html                 Classic Pomodoro app
reverse.html               Reverse Pomodoro app
pomodoro.html              Educational Pomodoro guide
feedback.html              Feedback page
privacy.html               Privacy Policy
terms.html                 Terms and Conditions
css/                       Shared and feature styles
js/                        Timers, settings, sync, stats, audio, and UI
tests/                     Browser harness and timer tests
extensions/pomodoro/       Separate browser extension
manifest.json / sw.js      PWA metadata and service worker
robots.txt / sitemap.xml   Search crawl signals
```

For deeper implementation details, see
[`architecture/FRONTEND_ARCHITECTURE.md`](architecture/FRONTEND_ARCHITECTURE.md).

> [!NOTE]
> Customodoro is installable and caches its core timer and legal pages, but it
> should not be described as fully offline: account sync, leaderboard data, the
> external feedback form, and some restoration paths still require network
> access.

## Contributing

Bug reports, focused fixes, and thoughtful feature improvements are welcome.
Please preserve the static architecture, local-first data model, timer
single-completion guards, and behavior across both timer pages. Run the
narrowest relevant test suite before opening a pull request.

## License

Customodoro is available under the [MIT License](LICENSE).

Built by [Brian Yabut (YabuTech)](https://github.com/yaaabs) for anyone trying
to make focus fit the way they actually work.
