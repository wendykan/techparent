# wendyhackermom.com (techparent)

Wendy's personal Hugo blog + Remy's swim tracker. Owner: Wendy (GitHub `wendykan`). She often talks by voice; check names that look mistranscribed.

## Build & deploy
- Hugo **0.110.0 extended**, pinned on purpose: the theme (`themes/beautifulhugo`, git submodule at a Jan 2021 commit) breaks on newer Hugo. Don't upgrade casually; if you do, build both versions on a branch and screenshot-compare every page first.
- Push/merge to `master` → `.github/workflows/deploy.yml` builds and deploys to Firebase automatically. No manual deploy.
- `config.toml` sets `markup.goldmark.renderer.unsafe = true`. Required: old posts embed raw HTML (Instagram `<blockquote>` + `embed.js`, `<center>`). Without it Goldmark strips them ("raw HTML omitted").
- `.gitignore` has `*.html`. New templates (e.g. under `layouts/`) need `git add -f`.
- Local check: `hugo -d /tmp/site`, then screenshot at 390px and 900px.

## Swim tracker
- Template: `layouts/shortcodes/swimboard.html`, used as `{{< swimboard >}}` (Remy, `data/swimming.json`) or `{{< swimboard data="swimming_oliver" >}}`.
- Shows: Ribbon Quest milestones (25/50/100/250/500/1000; `ribbon_count` = number of races, `ribbon_goal` unused), cards grouped by stroke across distances, distance badge, "Avg /25" = time ÷ (distance ÷ 25) (an average pace, not an official 25Y time), ⭐ PR per distance (only with 2+ swims), pace sparkline, 🎥 when `video_url` is set. Mobile (<600px) hides Heat and PR Delta.
- Race fields: `date, meet, event, time, heat_place, overall_place, improvement, video_url`. `overall_place` = rank within that exact event (same gender/age), all heats/divisions, DQ/NS excluded. DQ swims are not recorded.

### Pages
- `/swimming/` = Remy (public, in menu).
- `/swimming/oliver/` = teammate Oliver, **first name only, never commit his surname anywhere in this repo**. Preview for his parents: `noindex: true` (meta robots via `layouts/partials/head_custom.html`) + `_build.list: never`, not in menu. To publish: remove those two front-matter keys and add a menu entry. Not auto-updated (scraper only looks for Remy); update by hand.

### Data sources
- Spring Marin Swim League (dual meets): team schedule page `gomotionapp.com/team/recmrssca/page/2026-springmsl/2026-msl-meet-schedule`, TouchPad/TeamUnify PDFs.
- Fall/USA meets (Seals Aquatics, team code `SRBY-PC`): pacswim.org HY-TEK result pages, listed at `pacswim.org/swim-meet-results?year=YYYY`; older meets are zip/PDF only.
- 2026 fall so far: Vallejo "Sprint for the Golden Ticket" (2026-10-11), Fort Bragg "Thankswimming Classic" (2026-11-21/22).

### Scraper `scripts/sync_times.py`
- Weekly GitHub Action (`scrape.yml`, Tue) on `master`; local pypdf parser first, Gemini fallback (`GEMINI_API_KEY` secret).
- New meet PDFs must be added to `date_map`; unknown PDFs are skipped with a warning (they used to be silently mislabeled as May 16).
- Known PDF quirks handled: events grouped by raw "Event # N" header (not `clean_event_name`, which is display-only); some PDFs glue the age onto the time (`26.167` = 26.16, age 7); some relay headers have no seed time.
- Dedup key is `date-event`; to refresh a season, remove those rows first.
- The workflow was auto-disabled by GitHub once for 60 days of inactivity; re-enable in Actions if runs stop.

## Working conventions
- One PR per bug/feature. Data changes in their own PRs.
- Stacked PRs: merge bottom-up, and only after GitHub has retargeted the next one to `master` (or turn on "Automatically delete head branches"). Otherwise children merge into intermediate branches and never ship.
- Verify after deploy by checking the live page.
