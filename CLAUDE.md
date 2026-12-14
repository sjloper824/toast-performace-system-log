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
- Google Apps Script web app at cfg.url with cfg.token. Source of truth: `apps-script/Code.gs` in this repo (bound to the "Toast Performance System Log" Sheet). The user pastes it into Extensions ▸ Apps Script and redeploys (Manage deployments ▸ edit ▸ New version) — laptop only. Not served by the app; editing it costs no Netlify credits.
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

## RELEASE QUEUE -- waiting for Netlify credits (next reset Dec 1, 2026)
Live-site deploys are paused until credits reset (14 left in Nov; one deploy = 15). Everything below is stacked on branch `claude/nice-planck-4qwzq5` in PR #3 (https://github.com/sjloper824/toast-performace-system-log/pull/3) and goes live with ONE merge.
- [ ] Strength sync fix: upload starts before the form resets (save-crash on self-made workouts), auto-retry of unsynced sessions, re-entry dedupe, "waiting to sync · Sync now" notice.
- [ ] Today dashboard (new home screen): "Today's briefing" (2-3 lines above the card: hard/easy day + what's going up, general plan note, morning email's top tip), today's planned session from the Plan tab with each movement's change vs last time on its own row, LOAD THIS WORKOUT fills Workouts with the plan's weights (Recommend fills any the plan leaves open), tomorrow, this week (status per day + sessions / run miles / calories / weight), and Progress (best recent set vs ~10 weeks ago, estimated-1RM).
- [ ] Menu bar stays pinned at the top while scrolling.
- [ ] Overall session rating (1-5) and session notes removed from the Workouts tab; new sessions save no rating.
- [ ] Plan chat on the Today screen ("Adjust my plan"): say what changed (sore, ran instead, short on time); the coach proposes changes to today and the next 6 days; APPLY saves them to the Plan tab (updated_by app-chat) so the Today card, week list and morning email all follow. Needs backend script Version 22 (action=adjust + applyPlan). Demo mode gives a canned sample reply.
- [ ] Demo mode for previews: open the app with ?demo=1 to see the Today screen with sample data (shows a sample midweek day, never reads or writes the Sheet).
- [ ] Workout picker from the Sheet's Workouts tab + Rename / Remove / Save Workout in the app; phone-only presets (e.g. "[OS] Day B - Trap bar") copied into the Sheet on first load.
- Merge-day checks: credits show reset in Netlify Usage -> merge PR #3 -> on the phone: picker lists the Sheet workouts, Day B appears in the Workouts tab, and a saved session shows up in the Strength tab within seconds.
- Add new app changes to this same branch/PR and to this list; don't merge to main before Dec 1.
Already live (no deploy needed): backend script Version 21 (adds tab=plan for the Today screen), Version 20 (Recommend name matching + similar movements, meal_type saving, Workouts endpoints, secrets in Script Properties), Sheet exercise-name cleanup, Workouts tab, Nutrition meal_type column.
Backlog (no deploy needed, not started): stop the run importer filling Script Properties (it makes the settings page read-only); remove the duplicate Oct 1 run rows in Runs.
