# Toast Performance System — Web App

## How to reply to Steve (read first)
- Keep replies short, in plain everyday language. Lead with the answer.
- Give just enough context for each point to make sense on its own (e.g. not just "it's fixed", but what was fixed and where; not just "live Dec 1", but why it waits).
- Skip technical detail (code, file names, tests) unless he asks. Offer more in one line if it might help.
- Multi-step instructions: short overview, then one step at a time.

## Stack & architecture
- Single-file React 18.3.1 app, no build step, loaded via CDN, all JSX written as React.createElement (no JSX transform).
- Tailwind via CDN. Dark theme tokens: bg #09090b, panel #1f1f1f, inset #141414, accent #A66CFF (purple).
- State via useState/useRef/useEffect/useCallback destructured from React.
- Deploys: push to main -> Netlify auto-deploys (toastperformancesystem site). Never go back to manual upload.
- Before committing: extract the <script>...</script> body and run `node --check` on it to catch syntax errors. Nested React.createElement calls are easy to miscount parens on -- prefer breaking large render blocks into small named intermediate variables rather than one giant nested expression.

## Backend
- Google Apps Script web app at cfg.url with cfg.token. Source of truth: `apps-script/Code.gs` in this repo (bound to the "Toast Performance System Log" Sheet). Self-updating since Version 23 (Dec 14): every 15 min `selfUpdate` pulls `apps-script/Code.gs` from main, replaces the project's Code file, saves a version and repoints the web app deployment(s) (URL unchanged); results log to the Sheet's "Script updates" tab (code_md5 = first 10 hex of md5 of the file). So script changes go live by landing on main: get Steve's go first, commit with `[skip netlify]`, `node --check` a .js copy first, and keep `function selfUpdate(`/`doGet(`/`doPost(` in the file (the updater refuses copies without them or under 20k chars). Apps Script allows ~200 versions per project. The script runs on its own Google Cloud project "Toast Script" (number 930383736101; Apps Script API enabled; OAuth consent screen External + published so authorization doesn't expire weekly) — the default project blocked the Apps Script API. New OAuth scopes still need Steve to edit appsscript.json (see `apps-script/appsscript-scopes.txt`) and re-run installSelfUpdate on the laptop. Not served by the app; editing it costs no Netlify credits.
- Secrets live in Script Properties (TOKEN, ANTHROPIC_API_KEY), never in the code — this repo is public. Missing TOKEN = every request refused.
- GET via `tab` query param: no tab/date = strength log, tab=recap, tab=nutrition&date=X (single day), tab=nutrition alone (full history), tab=weight, tab=workouts. GET action=recommend|estimate|build calls Claude. GET action=adjust (today, msg, history) asks Claude (ADJUST_MODEL, reads Plan rows, rules doc, last 14 days of lifts/runs) to propose Plan changes without writing; POST {token, applyPlan:{today, changes}} upserts Plan rows by date.
- POST with JSON body: {token, session} | {token, meal} | {token, weight} | {token, deleteMeal} | {token, saveWorkout|renameWorkout|deleteWorkout}.
- Nutrition tab has a meal_type column (added Nov 2026; earlier rows are blank → show as Lunch).
- Recommend matches history by normalized movement name (case/plural/"dumbbell"→db etc.) and, when an exercise has <2 dated sessions, adds up to 2 similar movements as a guide.
- Plan tab (tab=plan): one row per date (date, weekday, session, day_type, prescription, status, note, updated_by, updated_at), written by planning chats + the morning email. The Today view parses `prescription` text ("trap bar deadlift 3x6 @ 285; ... + ...") with parsePrescription.
- Workouts tab = the app's workout picker: one row per movement (workout_id, workout, exercise, target, sets, per_side). Rows without an id are keyed "sheet:<title>" by both app and script. If the backend doesn't serve it, the app falls back to built-in TEMPLATES + local presets.

## Strength sync (app -> Sheet)
- POST text/plain to the web app; Apps Script answers 302 -> googleusercontent JSON, which fetch follows and can read (`postToSheet` checks `data.ok`). Not an opaque/no-cors call.
- doSave starts the upload before resetting the draft (a draft-reset crash for non-built-in workouts used to skip the upload entirely — fixed Nov 2026).
- Unsynced sessions auto-retry on open, on foreground/online, and every 90s (`syncPending`); auto only covers the last 7 days, manual "Sync now" sends all. Resends are safe because the backend upserts by session_id. An unsynced session identical (`sessionSignature`) to a synced one is marked done, not uploaded; saving an identical workout twice asks first.

## Nutrition logging (current design -- do not revert to the old timeline)
- 4 meal-type buckets: Breakfast / Lunch / Dinner / Snack (MEAL_TYPES, DEFAULT_MEAL_TYPE = "Lunch"). New/typed/estimated entries default to Lunch.
- Drag the grip handle on a logged item to move it between buckets, via native Pointer Events (not HTML5 DnD).
- mealType persists via pushMeal -> POST; reads back via mapMealRow (r.meal_type).
- Previous design was an 8am-10pm hourly timeline -- explicitly replaced with the 4-bucket version. Don't bring it back.

## WOD module (Workouts tab, under Finisher)
- 7 formats (AMRAP, For Time, EMOM, Chipper, RFT, Tabata, Ladder); "Log my own", local "Randomize" (WOD_POOL, full-gym), "Past WODs" to repeat. Lives on draft/session as `wod`.
- Timer is timestamp-based (startedAt/pausedAt/pausedMs on draft.wod) so it survives backgrounding/reloads; WebAudio beeps + Screen Wake Lock while running.
- Sheet storage needs no Apps Script change: sessionForSheet appends one exercise row named "WOD — <title>", target = wodSpec (parseable), reps = numeric score, set_note = "Score: ...", exercise_note = movements (one per line) + "Notes: ...". rowsToSessions turns it back into `wod`. Keep wodSpec/parseWodSpec and wodScoreText/parseWodScore in sync.
- A WOD-only session saves with type "WOD — <title>". Progress = "Your history on this WOD" (matched by wodSignature: spec + normalized movements).

## OPEN ISSUE -- Suggested meals / Quick Add look stale
mealCombos groups history by date+mealType, finds 2+-food combos repeated on 2+ occasions, ranks by same-weekday then total frequency, shows top 6. Requires fetchAllMeals (tab=nutrition, no date) to actually return full history. User reports Quick Add/Suggested Meals look like the same static list, not reflecting recent/real logs. Not yet root-caused -- check: stale cached deploy vs. fetchAllMeals actually returning full history vs. not enough repeated combos logged yet.

## OPEN ISSUE -- Floating numeric-keypad toggle unconfirmed on device
Weight/reps inputs should default to a numeric keypad (inputMode=decimal/numeric) with a way to switch to a full keyboard for things like "BW" or "AMRAP". Current implementation is a floating toolbar pinned above the iOS keyboard using window.visualViewport offset math, with a 123/ABC toggle that blurs/refocuses the input to force inputMode to re-apply. Not yet confirmed working on a real device/live deploy -- verify this first.

## Workflow notes
- Preview before live (Steve's rule, every update, no exceptions): never push app changes straight to main. Steve tries each update himself on the deploy preview before launch; nothing merges until he has used it and said go.
- Preview mechanics: never push app changes straight to main. Push to a branch, open a PR, wait for the Netlify deploy preview (deploy-preview-<N>--toastperformancesystem.netlify.app), share that URL with the user, and merge to main only after they confirm it looks right.
- Netlify credits (free plan = 300/month, hard limit; running out pauses the live site until the next cycle): every production deploy (any push/merge to main) costs 15 credits; deploy previews cost 0.
  - Batch: stack multiple changes on the branch/PR and review them on the same preview; merge to main once, not per change. Ask the user before merging if more changes are likely coming in the same session.
  - Docs/notes-only commits to main (e.g. this file) must include `[skip netlify]` in the commit message so they don't trigger a deploy.
  - Never push throwaway/test commits to main.
- Preview caveats: previews are a different origin, so Settings (Sheet URL/token) saved on the live site don't carry over -- re-enter them on the preview to see real data. Non-production deploys require Netlify team login.
- Pushes happen exclusively via local Claude Code -> GitHub -> Netlify auto-deploy.
- GitHub auth: fine-grained PAT scoped to this repo only, Contents: Read/write.
- Keep styling consistent with the dark theme tokens and "bebas" header class across the app.

## HOSTING MOVE -- Netlify -> Cloudflare (in progress, Dec 16 2026)
- Cloudflare Workers project "toast-performace-system-log" (Steve's account) builds from this repo's main via Workers Builds (no build command, deploy = `npx wrangler deploy`, root /). Live at https://toast-performace-system-log.stephenj-loper.workers.dev; preview URLs (*-toast-performace-system-log.stephenj-loper.workers.dev) enabled for non-production branches. Free plan: 500 builds/month, static traffic free.
- Steve's phone moved to the new address Dec 16 (Settings re-entered). Netlify still deploys on main pushes (15 credits each) unless the commit has [skip netlify]; next step after a few days of normal use: remove Netlify, then rewrite the Netlify credit/preview rules in Workflow notes.
- Cloudflare previews: each branch push gets a new URL (https://<id>-toast-performace-system-log.stephenj-loper.workers.dev), posted by the Cloudflare bot as a PR comment. Branch builds run `npx wrangler preview`, which needs the `"previews": {}` block in wrangler.jsonc. Each preview URL is a new origin: Steve taps Copy setup code in his live app's Settings, then Paste setup code on the preview. `.assetsignore` keeps repo files (CLAUDE.md, apps-script, .git) from being served.

## RELEASES
- Dec 14, 2026: PR #3 merged live (one deploy, 15 credits): strength sync fix + auto-retry; Today dashboard (home screen, no briefing text); "Adjust my plan" chat (needs script Version 22, live); pinned menu; session rating/notes removed; ?demo=1 demo mode; workout picker from the Sheet's Workouts tab (Day A updated, Day B + "Day B - Hotel (DB only)" added Dec 14).
- Merge-day checks (pending, on Steve's phone): picker lists the Sheet workouts incl. Day B, a saved session shows up in the Strength tab within seconds, the chat works on the live site.
- New app changes: start a fresh branch + PR, batch them, preview, merge once after Steve says go.
- Dec 17, 2026: PR #4 merged live on Cloudflare (merge commit had [skip netlify], so no Netlify credits): Today movement rows redesigned (name, then labeled "Today / Last time / Note" lines in plain words; small +/- lb tag only when weight changes, never on cable/band/machine moves); day note shown once under the session title; Settings trims link/token + "bad token" message; history/Today refetch when the token changes; "Copy setup code" (Settings) / "Paste setup code" (Today + Settings) carries the Sheet link+token to a new address; wrangler.jsonc + .assetsignore for Cloudflare previews.
- Dec 18, 2026: PR #5 merged live (Cloudflare, [skip netlify]): session title + movement names purple, more space between Today/Last time/Note lines, notes sentence-cased in the app.
- Dec 18, 2026: PR #6 merged live (Cloudflare, [skip netlify]): plan-chat proposals show one line per changed day ("Thu  Day B → Longer easy run", or "· targets updated"), no prescription/note. Script: chat reply is one short sentence, reasons only if he asks.
- Plan tips (text in brackets after a movement) are shown word for word under "Note". Every movement gets one, even when nothing changes, explaining why that weight/reps vs his last logged sets, in plain English (capitalized sentences, no shorthand like "beat 3,5@65,4,3", no ";" " + " or brackets inside). Rule is in the adjust prompt in Code.gs and the "Daily Plan Update (no email)" scheduled task (Dec 17). Plans made in a regular Claude chat aren't covered.
- Stable preview address: Cloudflare also serves each branch at https://<branch>-toast-performace-system-log.stephenj-loper.workers.dev (confirmed working for claude-nice-planck-4qwzq5); Steve pasted the setup code there once, so keep pushing to that branch to reuse it.
- New app changes: start a fresh branch + PR, batch them, preview, merge once after Steve says go.
Also live (no deploy needed): backend script Version 23 (self-update from GitHub main), Version 22 (plan chat: action=adjust + applyPlan), Version 21 (adds tab=plan for the Today screen), Version 20 (Recommend name matching + similar movements, meal_type saving, Workouts endpoints, secrets in Script Properties), Sheet exercise-name cleanup, Workouts tab, Nutrition meal_type column.
Backlog (no deploy needed, not started): stop the run importer filling Script Properties (it makes the settings page read-only); remove the duplicate Oct 1 run rows in Runs.
