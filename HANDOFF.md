# NCAA goalkeeper history chart: handoff, Dec 16, 2026 (written about 2:30 PM ET, refreshed about 2:40 PM ET, updated about 3:20 PM ET, and about 4:05 PM ET, and about 6:31 PM ET)

You are taking over Billy V's "History of College Goalkeepers" chart on everybodysoccer.com from his previous bot, which ran on a different account. You can't see that bot's computer, memory or chat history. This folder has what you need. Read this file first.

Folder: `/Users/williamreno/grok/ncaahistory/handoff/2026-12-16/` on Billy's Mac
- `docs/`: this file, plus `standing-chart-rules-from-memory.md`, a copy of the long list of chart rulings Billy has made (scoring, gap board, halls, banners, UI and so on). Check it before changing scoring or layout.
- `tools/`: decode/re-encode scripts, the GitHub publish script, the Squarespace loader, the jsdom QA scripts, the survey standing rules and an example survey batch payload.
- `work/`: the survey scope and the five survey batches, the photo-rehost manifests, the Hofstra gap research and the Breen photo options.

## 1. Billy and how he likes to work
- Call him **Billy V** (his name is William Reno; he also goes by William).
- **Ask when unsure rather than guessing. Never invent facts or years.** Every fact you add needs a source.
- **Don't use internal shorthand or ticket codes** with him (things like "t1216u" or "batch 16bj"). Describe items in plain words.
- **Keep a checklist in chat** of what you're working on, so he can see what's on the plate.
- **Ship small verified chunks.** Prefer partial, incremental chart updates: one or two finished, verified items at a time. Never batch many changes into one update.
- **Folder rule:** no folder may hold both subfolders and loose files. Keep each folder to files only or folders only.
- **Squarespace: bots never upload, edit or publish anything on Squarespace (everybodysoccer.com).** Only Billy does. Hand him the code or content instead. A read-only sign-in just to copy image CDN links is OK, and Billy prefers to type his Squarespace login himself.
- **Approvals need Billy's own typed words.** An approval relayed by another bot doesn't count.
- Show Billy proposed chart changes (surveys, new keepers, photos) and wait for his OK before writing them to the chart. For photos, show him the candidates and let him say yes or no before adding one.
- Billy has newspapers.com and e-yearbooks access and can log an assistant in when research needs it.
- Billy uses a Mac (home `/Users/williamreno/`), Microsoft Excel and Google Sheets. Times are America/New_York.

## 2. Chart files and current state (Dec 16, 2026)
| File | Path on the Mac | MD5 |
|---|---|---|
| Chart code block | `/Users/williamreno/grok/ncaahistory/code-block.txt` | `247f8481a81455588bf4abdf6ad997f6` (764,710 bytes) |
| Local preview | `/Users/williamreno/grok/ncaahistory/preview/index.html` | `91be670cca150e59db3c15a5675a552a` (765,076 bytes) |

- The decoded JavaScript of both files is identical (MD5 `aca84b79ab476fdad529fb2ff43d226e`). `preview/index.html` is the code block wrapped in a standalone HTML page.
- PLAYER_PHOTOS has **442** entries. Every photo src is on Billy's Squarespace CDN except the 10 Getty srcs (section 5).
- Backups live in `/Users/williamreno/grok/ncaahistory/backups/<YYYY-MM-DD>/`, and that folder holds loose files only. Today's is `backups/2026-12-16/`.
- Prepared photos waiting for Billy go in `/Users/williamreno/grok/ncaahistory/uploadpics/`. After the photo rehost it held only `.DS_Store`.
- The ncaahistory root was tidied on Dec 16. Don't put loose files back in the root. The old build files were moved to `/Users/williamreno/grok/z.old/ncaahistory-old-build-2026-12-16`.
- Always check the MD5s before you start. If they differ from the table, someone changed the chart after this handoff. Work from what's on the Mac, not from old copies.

## 3. Data format: gzip/base64 `var b64`
The chart's JavaScript (data plus app code) is gzip-compressed, base64-encoded and stored in the code block as
`  var b64 = "...."` followed by lines `    + "...."`, ending in `;`. The page unpacks it in the browser with DecompressionStream.

Decode (writes the JavaScript to a file):
```
python3 tools/decode.py  /Users/williamreno/grok/ncaahistory/code-block.txt  decoded.js
```
Edit `decoded.js`, then re-encode it back into a copy of the chart file (the script replaces only the b64 block and checks the round trip):
```
python3 tools/reencode.py  new-code-block.txt  decoded.js
```
Do the same for `preview/index.html`, so both files carry the same decoded JavaScript. After re-encoding, decode both again and `cmp` them.

Inside the decoded JavaScript:
- `window.GK_HISTORY = {...}` holds the data. Top-level keys: title, sourceTitle, sourceUrl, pulled, men, women (year-by-year chart rows), schoolRanks, careerYears, schoolHalls, teamHalls, nationalHalls, caps, proCareers, youthLines, nationalRosters, schoolSurvey, careerSurvey, collegeProQueue. It's a JavaScript literal, not always strict JSON.
- `const PLAYER_PHOTOS = {...}` holds the photos (section 5).
- The decoded file also has a long change log in comments near the middle ("// ... Dec 16 2026 ..."). It's the best record of what changed and why. Search it by keeper name.

## 4. Scoring (summary; details in the chart code and the memory rules file)
The decorated score is computed by `collectStats(rows, gender)`, which adds these parts:
- **College tier points** (`addCollegeTierPoints`, from `careerYears` rows): each row has `starterPoints` and/or `awardPoints`. `collegeTierOf` uses awardPoints when it's above 0, otherwise starterPoints, so **awards replace starter credit and are never added to it**. Starter credit is normally 0.1 per starting season and adds across every school a keeper started at. College awards are capped at 0.5 awardPoints per keeper, however many they won. All-conference (any team, including honorable mention), all-region, conference player/GK of the year and freshman All-America each count 0.5. Pre-D1 honors count at 50% (D2, D3, NAIA) or 25% (NCCAA). If a keeper has no decorated cell and no career row points, `addUnlistedDecorated` falls back to schoolRanks.
- **Pro** (`addProPoints`, `proPointsForCount`): 0.4 per pro year, capped at 4. Post-college amateur leagues (PDL/USL2, NPSL, WPSL and similar) don't count. 1996 USISL Premier and 1997+ PDSL/PDL don't count. 1995 and earlier USISL Premier does count. A one-year pro gap is closed and counted, unless the year was explicitly removed under those rules.
- **National team**: senior caps add 4 (`CAP_POINTS`). World Cup, Olympic and youth World Cup rosters count even without games.
- **Hall of Fame bonus** (`careerSurveyHallBonus` and the school-page score): school hall 6 when inducted individually, 3 as part of a team. National and state soccer halls 6. Only halls honoring a playing career count. No MLS club halls.
- **estScore**: a surface estimate stored on a `careerYears` row for a keeper not yet surveyed. It's used only where the computed score is 0, shows "est.", never sets complete, and the keeper stays on the need-to-survey board. Replace or drop it when a real survey supplies starter or award values.
- Year-sheet cells (the men/women year rows) also add decorated points. A decorated year-sheet cell blocks generic award/starter points for that keeper.

### careerSurvey record format
`DATA.careerSurvey = { keepers: [...], removed: [...] }`
- `keepers`: keepers explicitly queued for a career survey, as `{"name": "...", "gender": "men"|"women"}`.
- `removed`: keepers whose survey is done, as `{"name", "gender", "lastSurveyed": 2026}` (some older entries have no lastSurveyed, and some carry a "note").
- On the live chart: 342 in keepers, 2,330 in removed.
- When a survey is stored, the keeper gets `complete: true` on their careerYears rows, is added to `careerSurvey.removed` with `lastSurveyed` set to the survey year, and is taken off `careerSurvey.keepers` if listed. Billy's standing rule: don't leave a surveyed keeper on the board.
- Automatic re-survey (`careerSurveyDue`): a keeper who played college or pro in season t is due again in year t+2 unless surveyed in t+2 or later. Keepers with no lastSurveyed count as last surveyed in 2026. After a re-survey, update lastSurveyed on the removed entry.

## 5. Photos
- Key: `PLAYER_PHOTOS[norm(name)]`, where `norm` lowercases, strips accents and punctuation and collapses spaces (so "Mary Lou Breen" becomes `"mary lou breen"`).
- Shape: `{ src, caption?, more: [ { src, caption? }, ... ] }`. Some entries also have `video`, `youtube` or `title`.
- Captions: **roster or portrait headshots get no caption. Action shots get "Year, Source"** (for example `"2014, Army-Navy Cup"`, `"2023, UConn Athletics"`). Group or team shots get team and year.
- Missing-photo priority: 1 action or clear field shot, 2 school portrait, 3 college team photo, 4 national team, 5 pro team or portrait, 6 older person.
- **Photo pipeline:**
  1. Prepare the image and save it to `ncaahistory/uploadpics/` with a clear filename such as `firstname_lastname_1_main.jpg`.
  2. Billy uploads it to Squarespace himself.
  3. Get the CDN link. It contains Billy's Squarespace site id `52b21c53e4b0f4d6ae2f6fc7`, as in `https://images.squarespace-cdn.com/content/52b21c53e4b0f4d6ae2f6fc7/<uuid>/<file>`. A photo counts as "on Billy's site" only if its URL has that id.
  4. Put the CDN URL into PLAYER_PHOTOS, back up, verify, and publish.
  5. After the verified write, delete only the exact uploadpics files involved.
- **Getty photos stay on Getty.** Billy said "leave them on getty. it's fine". The 10 Getty srcs are the main photos of Zac MacMath, Lakeysia Beene, Adin Brown, Chris Seitz, Byron Foss, Jenni Branam and Sabrina D'Angelo, plus Jenni Branam's first extra and both of Jaime Pagliarulo's photos.
- Billy also said "the older photos are fine" about older mixed photo folders. Leave them alone.
- `work/rehost/manifest.csv` and `work/rehost/cdn-links.csv` record the Dec 16 rehost, when 229 off-site srcs moved to the CDN.

## 6. Backup, edit and verify procedure
1. Check the MD5s of `code-block.txt` and `preview/index.html`.
2. **Back up both files** into `ncaahistory/backups/<YYYY-MM-DD>/` with a descriptive name before writing anything (for example `pre-<change>-<HHMM>-code-block.txt`). Billy wants a backup before every change.
3. Decode, make the small change in the decoded JavaScript, check that the JS parses (`node -e "new Function(require('fs').readFileSync('decoded.js','utf8'))"`), and re-encode into both files.
4. Verify independently:
   - MD5s of the new files, and decode both to confirm they give the same JavaScript.
   - Diff the decoded JavaScript against the backup's decoded JavaScript and confirm only the intended lines changed. Never overwrite or strip existing entries unless Billy explicitly says so.
   - jsdom check: load the decoded JavaScript in jsdom with `runScripts: "outside-only"` and `requestAnimationFrame = () => 0`, confirm there are no runtime errors, and confirm DATA and PLAYER_PHOTOS are as expected. `tools/dump.js` and `tools/datacheck.js` do this. `tools/qa.js` is the rehost QA and expects a swaps spec, so adapt it.
   - Watch for **"ind" artifacts**: stray text like " ind" or digits glued to "ind" (`\dind` or `ind\d`) introduced by a bad edit. `qa.js` counts them before and after.
   - Open `preview/index.html` to look at the result.
5. Write both files to the Mac, re-check the MD5s there, then publish to GitHub (section 7).

jsdom setup: `cd tools && npm install` installs jsdom into `tools/node_modules`. The QA scripts load jsdom from `tools/node_modules/jsdom`. **The Mac had no Node.js installed** when this handoff was written (checked Dec 16). Python 3, git, curl, md5sum and sha256sum are on the Mac. Run Node steps wherever you have Node, or install it (for example `brew install node`) if Billy agrees.

## 7. GitHub publishing
- Repo: https://github.com/billreno/ncaa-gk-history (branch main). Since Dec 16, chart updates go to GitHub instead of Billy pasting code into Squarespace.
- Repo layout: `chart.html` (byte-identical to code-block.txt), `v/<hash>/chart.html` (immutable copy per version; hash = first 12 hex characters of the file's sha256), `index.html` (standalone preview), `version.json` (current version, path, MD5, sha256, bytes, published time), `README.md`, `.nojekyll`.
- Current published version: `fd9d4b88249f`, MD5 `247f8481a81455588bf4abdf6ad997f6` (includes the Breen photo swap to the full 1981 Hartford Courant page; publish commit `316f3b2`, published 6:30 PM ET). Previous: `0dec531b51b1`, MD5 `d60f1d858ff64602f05292d1e244720a` (commit `3a7b073`); before that `e3f450e8abb5`, MD5 `079034e9396554fdb5aa46ea1c41dfe5` (commit `3b3aa9e`), and `934c06e2f774`, MD5 `c23295456e70ea04973164a5af0e8a96` (commit `26f814c`).
- **Loader:** `tools/squarespace-loader.txt` is the snippet Billy pastes once into a Squarespace Code Block. It reads `version.json` from `https://raw.githubusercontent.com/billreno/ncaa-gk-history/main/` (about a 5-minute cache), loads `v/<hash>/chart.html`, injects it into the page and re-creates its script tags. It falls back to GitHub Pages if Billy turns Pages on.
- **Publish after any chart change:** `DRY_RUN=1 EXPECT_MD5=<md5> bash tools/publish.sh <code-block.txt>` to test, then `EXPECT_MD5=<md5> bash tools/publish.sh <code-block.txt>` to commit, push and verify. By default it reads the Mac's `code-block.txt`. It refuses the preview index.html, refuses a big shrink unless ALLOW_SHRINK=1, and does nothing if the chart is unchanged. It clones the repo into `handoff/2026-12-16/publish-repo/` (kept outside tools/ for the folder rule).
- The handoff copy of publish.sh was adjusted: paths point next to the script instead of `/workspace`, and on macOS, which has no `flock`, it uses a lock folder. It was tested with DRY_RUN=1 on the old bot's Linux computer: no change, nothing pushed.
- **Token:** the script reads `GITHUB_PAGES_TOKEN` from the environment. On the old account this was Billy's personal secret. **You need Billy to supply a GitHub token on your account.** Never print it or write it into a file, a URL or git config. The old token can push but can't create repos or enable Pages.
- **GitHub Pages is not enabled.** Publishing still works because the loader uses raw.githubusercontent.com. Turning Pages on is optional and Billy's choice (repo Settings, Pages, deploy from branch main, folder / root).
- **Billy still has to paste the loader into Squarespace once**, on the page https://everybodysoccer.com/even-the-goalkeepers-like-to/history-of-college-goalkeepers (in Squarespace: Pages, then "everybody soccer, even the goalkeepers like to", then the Aug 25, 2026 post "history of college goalkeepers"). Until he does, GitHub updates won't show on the site. Only Billy pastes it.

## 8. Teammate bots on the old account
The old account had other bots working on related projects: portraits bots (photo hunts), college.pro (pro leagues and audits), year by year, surveybot1 (career surveys), the women's Elo bot, GKHOF and the w.intl soccer history bot. **They won't be reachable from a new account.** Don't count on them for research, approvals or files. Billy's college historian bot scores players with a point system that includes hall of fame bonuses.

## 9. Open work

### (a) Survey of the 43 keepers at 0.4 or higher not yet fully surveyed: 30 applied earlier, 4 answered since, 9 still on the board

- **Update, Dec 16 about 4:05 PM ET. Chunk A, survey answers (Billy: "98-00 is fine" and ".3 is fine").** Published as code block `079034e9…`, index `b7652cef…`, version `e3f450e8abb5`, commit `3b3aa9e`. Backup: `backups/2026-12-16/pre-survey-answers-1553-code-block.txt` and `-index.html`. jsdom QA 54/54.
  - **Tom Tate: done.** Pro kept at 1998–2000. San Diego 1990–1994 marked complete:true; added to careerSurvey.removed with lastSurveyed 2026. Score stays 1.7. **He is off the need-to-survey board** (checked in jsdom for 2026, 2027 and 2028).
  - **Katie Marcy, Rachel Bachtel, Stacy Himes: 0.3.** starterPoints 0.4 → 0.3 on each row, using the batch 4 payload. Marcy's Wagner row widened from "2010–2011, 2013–2014" to "2010–2014" as the payload proposed. All three marked complete:true and added to careerSurvey.removed with lastSurveyed 2026. None is still in college. All three are off the board.
  - careerSurvey.removed 2330 → 2334. Need-to-survey board 457 → 453.
- **Chunk B, Division II starter credit halved chart-wide (Billy pt1457u: "half d2 ya").** Published as code block `d60f1d85…`, index `5ff950fc…`, version `0dec531b51b1`, commit `3a7b073`. Backup: `backups/2026-12-16/pre-d2-half-1556-code-block.txt` and `-index.html` (the chunk A state).
  - `careerYears` has no division field. D2 rows were identified by school and era, from chart comments, year-sheet [D2] tags and school histories.
  - starterPoints halved on **54 D2 college rows**. Joyner's 0.045 was not halved again.
  - **39 keepers' board scores moved** (29 men, 10 women). The other 15 halved rows sit behind an award at the same school, or behind a decorated year-sheet cell, so the score did not change.
  - Biggest movers: Platter 4.4 → 4.2, Phillips 4.0 → 3.8; Farrell, Siljander, Derrick, Andreozzi and Lindsay Allen 0.4 → 0.2; Gascoigne, Meckien, Schott, Bratel and Lipsey 0.3 → 0.15. Murray 0.25 → 0.1 (shows 0.1). McCrory 0.05 → 0.025, which **shows 0.1** because of the floor rule (it showed 0.05 before).
  - Board order: only the moved keepers changed place; the relative order of everyone else is unchanged. On the current need-to-survey board, Lindsay Allen dropped from 5th to 225th. The board still has the same 453 keepers.
  - **Not halved, left for Billy:** NAIA rows (West Florida before 1995, Lipscomb before 2001, Erskine 1975–76, Missouri Southern, Cal Baptist 2010–13, Grand Canyon 1990, USC Upstate before 1992); D3 rows (Albany before 1999, Castleton State, Stevenson); D1 rows (Philadelphia Textile 1978–82, St. Francis, Longwood 2004 in D1 reclassification); rows ending in 1972 or spanning 1972 (Rigby, Benben, DuChateau 1972–75, Tusinski 1972–73), treated like the honors rule that keeps pre-1973 at full; rows spanning D2 and another division (Joye 2005–08, Daughtry 2006–09, Ambrose 1989–92, Frasca 2004–06 and 2008); women's rows before the 1986 NCAA Division II women's championship (Missouri-St. Louis women 1981–85, Missouri-Rolla 1982–84, Lewis and Clark 1979–80).
  - **estScore unchanged.** D2 estimates not changed, because an estimate is a whole-keeper rating, not clearly a starter estimate: Buhrkuhl (Auburn Montgomery) 0.2, Keegan O'Brien (Cal State Dominguez Hills) 0.2, Roehrich (Fort Hays State) 0.2, Lanier (Seattle Pacific) 0.1, Okoroafo (West Florida) 0.1, Justin Stewart (Western Oregon) 0.3.
- **Still on the need-to-survey board: 9 of the 10 listed, plus nobody else from the 13.** Mullen, Mozynski, Haynes, McCabe, Joye, Allen, Reginio, Myers, Adams are all still on it, unchanged except **Lindsay Allen**, whose USC Upstate 2000–2003 starter credit was halved by chunk B (0.4 → 0.2). Tate is off. Marcy, Bachtel and Himes are off.

- Billy asked: "wonderful thank you. can you survey every gk that's at or over .4?" Of 2,162 keepers at 0.4 or higher, 43 weren't fully surveyed. Asked which to survey, **Billy answered: "Just the 43 that aren't fully surveyed."** Another 323 keepers were surveyed before and come due for re-survey in 2027. Those are not in scope.
- **All 43 are now surveyed**, in five batches: `work/survey-04/batch1/` to `work/survey-04/batch5/`, each with historian-payload.md (the proposed row changes), summary.md and questions.md.
- **Update, Dec 16 about 3:17 PM ET: the 30 keepers proposed complete are now on the chart and published.** Billy typed his own approvals: "d2 starts as half", "figure out the correct spelling for Stojakovic", and "remove martin, wommack, and shippee for now but any current gk in college (like them) need to resurface in 2027". The 13 that stay on the board got no change.
- **Rules used:**
  - Starter points = 0.1 × starts ÷ team games per season (the batch-50 fractional method in the payloads).
  - **D2 starts count at half.** The only Division II starter credit among the 30 is Weston Joyner (Chico State): payload 0.09 at full scale, stored as 0.045, shown as 0.05. D2 starter credit elsewhere on the chart was not rescored.
  - **Current college keepers resurface in 2027.** Martin, Wommack and Shippee, and every other keeper in this chunk still in college in 2026, are off the current need-to-survey board but come back on the 2027 board. With `lastSurveyed: 2026`, the due rule brings back any keeper whose college or pro span includes 2025, so no special value was needed. Verified in jsdom.
- Still in college in 2026 among the 30: **Reiley Fitzpatrick** (Georgetown 2026), **Sarah Martin** (Minnesota), **Sarah Wommack** (Mississippi State), **Alessandra Bastidas** (Texas Southern), **Olivia Shippee** (Boston College). All five are off the current board and on the 2027 board. **Weston Joyner** also returns on the 2027 board, but under the ordinary t+2 rule (his last college season is 2025; he is not on the 2026 Chico State team).
- **Spelling:** renamed the chart's "Nevena Stojokovic" to **"Nevena Stojakovic"**. The FIU rosters (2014, 2015, 2017), FIU stats pages (2014, 2015, 2017), the FIU record book, the UEFA player profile and Soccerdonna all spell it Stojakovic, and no source was found using Stojokovic. The careerYears row and the careerSurvey entry were updated; she has no PLAYER_PHOTOS entry. The old changelog note that kept "Stojokovic" was left as history.
- Final scores (board display; stored value in brackets where different): Kokodynski 0.4, Gordon 0.1 [0.08], Velez 0.2, Stepovich 0.4, Zambetti 0.3 [0.25], Gardan 0.2, Ryan Curtis 0.2 [0.23], Gaffney 0.2 [0.23], McConnell 0.4, Joyner 0.05 [0.045], Watson 0.1 [0.12], Stojakovic 0.3 [0.26], Fitzpatrick 0.3 [0.33], Martin 0.3, Wommack 0.2 [0.17], Bastidas 0.2 [0.23], Lang 0.4, Cook 0.4, Malcolm 0.4, Miki Wilson 0.4, Markert 0.4, Loseke 0.4, Onstad 0.4, McDowell 0.4, Shippee 0.4, Elsby 0.4, Middleman 0.4, DeCrane 0.4, Susan Curtis 0.4, Vogler 0.4. All 30 have complete:true on their college rows and are in careerSurvey.removed with lastSurveyed 2026. The batch-5 school-rank keepers already had careerYears rows, so those rows were marked complete instead of added again.
- **The 13 that remain on the need-to-survey board, unchanged:** Tom Tate, Brian Mullen, Matt Mozynski, Brie Haynes, Carly McCabe, Heather Joye, Katie Marcy, Lindsay Allen, Rachel Bachtel, Sarah Reginio, Stacy Himes, Shannon Myers, Stacey Adams. Their questions below are still open.
- Backups: `backups/2026-12-16/pre-survey04-1515-code-block.txt` and `-index.html`. The need-to-survey board went from 487 to 457 keepers.
- Proposed outcome: **30 proposed complete** (complete:true, added to careerSurvey.removed with lastSurveyed 2026) and **13 stay on the board**. Note: the count relayed at handoff time said 29 complete and 14 on the board, but the five batch summaries list 30 complete and 13 on the board. Go by the summaries and payloads.
- **Starter-credit method:** the applied scores use 0.1 × starts ÷ team games per season (the batch-50 fractional method), as the task specified.
- `work/survey-04/scope/keepers.csv` lists all 2,162 keepers with score, est flag, survey status and so on. `work/survey-04/scope/scope43.json` is the list of the 43. Saved source pages are in `work/survey-04/src/`, and search and stats pulls are in `work/survey-04/scope/`.
- Survey rules: `tools/survey-standing-rules.md`. Format example: `tools/example-survey-batch-payload.md`. Include starter status in every survey.

The 43 (chart schools and years; "est" means the score is an estimate):
1. Tom Tate (men) — San Diego 1990–1994; score 1.7; on board, not fully surveyed; in careerSurvey.keepers: no
2. Brian Mullen (men) — San Francisco 1995–1997; Gonzaga 1998; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
3. George Kokodynski (men) — Northwestern 1987–1990; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
4. Lorenzo Gordon (men) — American 2020–2023; Old Dominion 2024; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
5. Marco Velez (men) — South Carolina 2013–2016; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
6. Mark Stepovich (men) — San Diego State 1979–1982; score 0.4; on board, complete flag but not removed; in careerSurvey.keepers: no
7. Matt Mozynski (men) — Campbell 2013–2017; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
8. Matt Zambetti (men) — Virginia Tech 2020–2021; UMass 2022–2023; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
9. Pierre Gardan (men) — VCU 2014–2017; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
10. Ryan Curtis (men) — Sacramento State 2018–2021; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
11. Sawyer Gaffney (men) — Davidson 2016–2019; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
12. Tom McConnell (men) — Marquette 1978–1981; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
13. Weston Joyner (men) — Chico State 2022–2025; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
14. Will Watson (men) — Princeton 2021–2024; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
15. Alessandra Bastidas (women) — Texas Southern 2023–2026; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
16. Brie Haynes (women) — Georgia State 2013–2017; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
17. Brooke Lang (women) — St. Bonaventure 1989–1992; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
18. Carly McCabe (women) — Holy Cross 2011–2014; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
19. Heather Joye (women) — Central Arkansas 2005–2008; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
20. Karen Cook (women) — California 1993–1996; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
21. Katie Marcy (women) — Wagner 2010–2011, 2013–2014; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
22. Lauren Malcolm (women) — St. Bonaventure 2016–2019; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
23. Lindsay Allen (women) — USC Upstate 2000–2003; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
24. Meghann Loseke (women) — Colorado College 2001–2004; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
25. Melissa Onstad (women) — Oregon State 2003–2006; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
26. Miki Wilson (women) — Charleston Southern 2002–2005; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
27. Natalie McDowell (women) — Washington State 1990–1993; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
28. Nevena Stojokovic (women) — FIU 2015; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
29. Nicole Markert (women) — St. Bonaventure 2007–2010; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
30. Olivia Shippee (women) — Boston College 2023–2026; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
31. Rachel Bachtel (women) — Vanderbilt 2007–2010; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
32. Rachel Elsby (women) — Miami 1999–2002; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
33. Rachel Middleman (women) — Ohio State 2010–2013; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
34. Reiley Fitzpatrick (women) — Northwestern 2022–2025; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
35. Rhylee DeCrane (women) — Mississippi State 2014–2018; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
36. Sarah Martin (women) — Minnesota 2023–2026; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
37. Sarah Reginio (women) — Central Connecticut 1996–1999; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
38. Sarah Wommack (women) — Appalachian State 2023–2024; Mississippi State 2025–2026; score 0.4 est; est-only, unsurveyed; in careerSurvey.keepers: yes
39. Shannon Myers (women) — Syracuse 2001–2004; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
40. Stacey Adams (women) — West Virginia 1996–1998; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
41. Stacy Himes (women) — Sacramento State 1994–1997; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
42. Susan Curtis (women) — Rutgers 1993–1996; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no
43. Valerie Vogler (women) — LSU 2004–2007; score 0.4; on board, not fully surveyed; in careerSurvey.keepers: no

#### Proposed results, copied from batch summaries 1–5
| # | Batch | Keeper | Old score | Proposed score | Proposed status | Why |
|---|---|---|---|---|---|---|
| 1 | 1 | Tom Tate | 1.7 | 1.7 | stays on board | Award and 1998–2000 Flash confirmed; a 4th Flash year is claimed but unsourced |
| 2 | 1 | Brian Mullen | 0.4 | 0.3 | stays on board | Gonzaga 1998 was a sit-out year, so its 0.1 is dropped; USF starts still a fallback |
| 3 | 1 | George Kokodynski | 0.4 | 0.4 | complete | NU record book: 1987–90, 330 saves, 16 shutouts; no honors (no Big Ten before 1991) or pro |
| 4 | 1 | Lorenzo Gordon | est 0.4 | 0.08 (0.1) | complete | 14 starts over 4 AU seasons; ODU 2024 backup |
| 5 | 1 | Marco Velez | est 0.4 | 0.2 | complete | 40 starts over 4 seasons; only All-Freshman/All-Tournament honors |
| 6 | 1 | Mark Stepovich | 0.4 | 0.4 | complete (already complete:true; only needs the careerSurvey.removed entry) | Only needs the careerSurvey.removed entry |
| 7 | 1 | Matt Mozynski | est 0.4 | 0.5 | stays on board | 2017 2nd-team All-Big South; post-college pro unconfirmed |
| 8 | 2 | Matt Zambetti | est 0.4 | 0.25 | complete | VT 2019 bench (row widened), 10+2 VT starts; 34 UMass starts |
| 9 | 2 | Pierre Gardan | est 0.4 | 0.2 | complete | 41 starts, mostly 2015–16; no scored honors; amateur clubs only |
| 10 | 2 | Ryan Curtis | est 0.4 | 0.23 (0.2) | complete | 40 starts in three seasons; 2020 canceled; NPSL only after |
| 11 | 2 | Sawyer Gaffney | est 0.4 | 0.23 (0.2) | complete | 2016 bench; 39 starts 2017–19; Kickers 2016 was during college |
| 12 | 2 | Tom McConnell | 0.4 | 0.4 | complete | Already fully sourced; only lacked the complete flag/removed entry |
| 13 | 2 | Weston Joyner | est 0.4 | 0.09 (0.1) | complete | D2; 14 starts in 2025 only; not on the 2026 team |
| 14 | 2 | Will Watson | est 0.4 | 0.12 (0.1) | complete | 19 starts over 2022–24 |
| 15 | 3 | Nevena Stojokovic | est 0.4 | 0.26 (0.3) | complete | FIU 2014–15, 2017 starts 18/18, 12/19, 15/15; no scored honors, no pro |
| 16 | 3 | Reiley Fitzpatrick | est 0.4 | 0.33 (0.3) | complete | NU 2022–25 (7 starts, 18/18, 19/19, none) + NEW Georgetown 2026 16/17 |
| 17 | 3 | Sarah Martin | est 0.4 | 0.3 | complete | Minnesota 2023 bench, then 22/22, 17/17, 18/18; no all-conference |
| 18 | 3 | Sarah Wommack | est 0.4 | 0.17 (0.2) | complete | App State 19/19 (2024), Miss. State 14/20 (2025), 0 starts in 2026 |
| 19 | 3 | Alessandra Bastidas | 0.4 | 0.23 (0.2) | complete | split starts 12/21, 12/18, 14/19, 6/19; never All-SWAC |
| 20 | 3 | Brie Haynes | 0.4 | 0.4 | stays on board | starts known, team game totals missing |
| 21 | 3 | Brooke Lang | 0.4 | 0.4 | complete | SBU 1989–92 record-book four-year starter; no honors/hall |
| 22 | 3 | Carly McCabe | 0.4 | 0.4 | stays on board | years confirmed, per-season starts not found |
| 23 | 3 | Heather Joye | 0.4 | 0.4 | stays on board | roster 2005–08 confirmed, starts not found |
| 24 | 3 | Karen Cook | 0.4 | 0.4 | complete | Cal 1993–96 record holder; only All-Academic honors |
| 25 | 4 | Katie Marcy | 0.4 | 0.4 | stays on board | years widened to 2010–2014 (2012 redshirt); 2014 starts not found |
| 26 | 4 | Lauren Malcolm | 0.4 | 0.4 | complete | SBU 2016–19 four-year starter (record book); no honors/hall |
| 27 | 4 | Lindsay Allen | 0.4 | 0.4 | stays on board | no source found (D2 era) |
| 28 | 4 | Miki Wilson | 0.4 | 0.4 | complete | CSU 2002–05 career saves leader; only all-tournament honors |
| 29 | 4 | Nicole Markert | 0.4 | 0.4 | complete | SBU 2007–10 starter (record book); only academic honors |
| 30 | 4 | Rachel Bachtel | 0.4 | 0.4 | stays on board | 2007–09 started every game; 2010 not confirmed |
| 31 | 4 | Sarah Reginio | 0.4 | 0.4 | stays on board | no source found |
| 32 | 4 | Stacy Himes | 0.4 | 0.4 | stays on board | 48 starts in 1994–97 but 1995 role unclear; may be about 0.3 |
| 33 | 5 | Meghann Loseke | 0.4 | 0.4 | complete | Colorado College 2001–2004 |
| 34 | 5 | Melissa Onstad | 0.4 | 0.4 | complete | Oregon State 2003–2006 |
| 35 | 5 | Natalie McDowell | 0.4 | 0.4 | complete | Washington State 1990–1993 |
| 36 | 5 | Olivia Shippee | 0.4 | 0.4 | complete | Boston College 2023–2026 |
| 37 | 5 | Rachel Elsby | 0.4 | 0.4 | complete | Miami 1999–2002 |
| 38 | 5 | Rachel Middleman | 0.4 | 0.4 | complete | Ohio State 2010–2013 |
| 39 | 5 | Rhylee DeCrane | 0.4 | 0.4 | complete | Mississippi State 2014–2018 |
| 40 | 5 | Shannon Myers | 0.4 | 0.4 | stays on board | Syracuse 2001–2003 (2004?) |
| 41 | 5 | Stacey Adams | 0.4 | 0.4 | stays on board | West Virginia 1996–1998 (1995?) |
| 42 | 5 | Susan Curtis | 0.4 | 0.4 | complete | Rutgers 1993–1996 |
| 43 | 5 | Valerie Vogler | 0.4 | 0.4 | complete | LSU 2004–2007 |

#### Open questions (Q1–Q17, from the batch questions.md files; Q5, Q6, Q7 and Q9 answered by Billy's approvals above, the rest still open for the 13 on the board)
1. **Tom Tate**: USD's guide says four Flash seasons; StatsCrew shows 1998–2000. Default: keep pro 1998–2000 (1.2), mark complete. Or hold him until a fourth year is sourced?
2. **Brian Mullen**: Gonzaga 1998 was a sit-out year (Spokesman-Review), so I propose dropping its 0.1 starter credit (0.4 → 0.3). His USF 1995–97 0.3 is still a fallback ("three good seasons"), with no record book found. Default: apply the drop, leave him on the board.
3. **Lorenzo Gordon**: ODU 2024 starts not found (Arnesen was the main keeper). Default: 2024 row with no points, mark complete.
4. **Matt Mozynski**: post-college pro "in Canada, the Dominican Republic, Charlotte and Chattanooga" (Chattanooga FC per Transfermarkt; Charlotte likely Stumptown Athletic, NISA). No years or leagues are confirmed. Default: no pro added, stays on the board. Or count Chattanooga FC/Stumptown if Billy knows the seasons?
5. **Weston Joyner** (Chico State, D2): should D2 starter credit run at 50% like D2 honors? Default: full scale (0.09). At 50% it would be 0.04 (still shows 0.1 under the "nothing rounds to 0" floor, though the stored value would differ). Precedent: Quinnipiac NAIA-era keepers got full 0.1 starter seasons.
6. **Starter-credit method** (all est.-only keepers): I used the batch-50 rule (0.1 × starts ÷ team games per season). The Dec 16 gap rounds used 0.1 per season as primary starter and 0.05 for a split season, which would raise most of these by about 0.05–0.1. Default: the batch-50 fractional values in the payload; I can recompute under the other rule if Billy prefers.
7. **Nevena Stojokovic**: the chart spells her name "Stojokovic"; FIU and the record book spell it "Stojakovic." Rename the chart entry? Default: no rename (payload keeps the chart spelling).
8. **Reiley Fitzpatrick 2022**: she started NU's first 7 games, but the 2022 team game count wasn't found. I used about 18 games (0.04). If the real count is different, the total moves by about 0.01.
9. **Sarah Martin / Sarah Wommack**: both were still in school in 2026 and might play in 2027. I marked them complete with lastSurveyed 2026, so they come back up under the t+2 rule. Should they stay on the board instead?
10. **Brie Haynes**: her starts are known (17, 14, 2, 17, 14), but team game totals for 2014, 2015 and 2017 weren't found. Under the fractional rule she'd be about 0.32–0.37 (shows 0.3 or 0.4). Under the 0.1-per-primary-starter-season rule she stays at 0.4. Default: keep 0.4 and leave her on the board.
11. **Carly McCabe / Heather Joye**: their years are confirmed, but per-season starts weren't found (the Holy Cross and old UCA stats pages don't load). Both stay on the board at 0.4. Could Billy check e-yearbooks or newspapers.com for them?
12. **Katie Marcy, Rachel Bachtel, Stacy Himes**: each keeper's confirmed seasons add up to about 0.3. 0.4 needs one more full starting season: Marcy 2014, Bachtel 2010, or Himes 1995 (where a different keeper made most of the saves). Keep 0.4 until someone checks, or drop to 0.3 now? Default: keep 0.4 and leave them on the board.
13. **Lindsay Allen (USC Spartanburg, D2 2000–03) and Sarah Reginio (Central Connecticut 1996–99)**: no source turned up for either keeper's years, starts or honors. These are good newspapers.com or e-yearbook targets. Both stay on the board.
14. **Rachel Elsby**: the 2002 student paper says she spent five years with the team, but the Miami rosters I found show 1999–2002. Should the row be 1998–2002?
15. **Shannon Myers** (Syracuse 2001–03 confirmed, Senior listed) and **Stacey Adams** (WVU 1996–98, a sophomore in WVU's first season): is there a 2004 Syracuse season for Myers, or a 1995 year somewhere else for Adams? Both stay on the board until that's confirmed. Their score is fixed at 0.4 either way.
16. **Olivia Shippee**: listed as a senior in 2026 after a 2023 redshirt-style year, so she may play in 2027. She's marked complete with lastSurveyed 2026, so she comes back up under the t+2 rule.
17. **Rank-6 keepers in general**: none of the 11 has a pro career, caps or hall credit in my searches. The search was web-only, so a deeper newspapers.com check could still turn up W-League or WUSA years. Note that the W-League counts as amateur under the standing rules, the same way USL W is treated.

### (b) Hofstra's gap: women done (Wachsberger added, approved by Billy); men still open
Billy asked: "also find a gk for hofstra's gap". The chart's Hofstra keepers are all men: John Szaro 1979–1981, Matthias Gumbrecht 2002–2005 and Wessel Speel 2020–2023. No Hofstra women are on the chart.
Result, as reported by the research:
- **Women:** the candidate is **Becky (Rebecca) Wachsberger, 2001–2005**, a confirmed starter, NSCAA All-Region 2003–05, likely 0.5 points.
- **Men, gap 1954–78:** **no confirmed starter.** Candidates are **Tom McGinley** (All-MAC 1967–68, All-NY Region 1968) and **George LasCaris** (goalkeeper 1976–79). Their starts still need checking in newspapers.com or the Hofstra Nexus yearbooks.
- **Women: done.** Billy approved with "add her ya". On Dec 16, 2026 (about 3:08 PM ET) Becky (Rebecca) Wachsberger was added as `{"name":"Becky Wachsberger","school":"Hofstra","years":"2001–2005","gender":"women","complete":true,"awardPoints":0.5}`, with `{"name":"Becky Wachsberger","gender":"women","lastSurveyed":2026}` in careerSurvey.removed. Score 0.5. Hofstra women left the gap board's empty-program placeholder (#91, gap 1993–2026) and now sits at #385 as a normal gap row (gap 2005–2026). The years come from the Hofstra rosters (Rebecca Wachsberger listed 2001 Fr. through 2005 R-Sr.) and the record book's career saves line "2001-05". Backups: `backups/2026-12-16/pre-wachsberger-hofstra-1508-code-block.txt` and `-index.html`.
- **Men, gap 1954–78: still open.** No men's keeper has been added.

The full research folder is `work/hofstra-gap/`: Hofstra roster pages by year (`rost/` men 1954–1982, `wrost/` women), player bio pages (`bio/`), record books, year-by-year pages, LA84 archive texts (`la84/`) and helper scripts. For the folder rule, the folder's loose top-level files were moved into `work/hofstra-gap/pages/`. There was no separate written report file in the folder.

### (c) Mary Lou Breen: better photo, search finished
Billy said: "and there's GOTTA be a better pic of mary lou breen". Her current chart photo:
https://images.squarespace-cdn.com/content/52b21c53e4b0f4d6ae2f6fc7/2652572f-4ccd-4721-b5e3-cc8e8b4ebccc/mary_lou_breen_1_main.jpg (caption "1981, UConn Athletics").
- **No better photo was found, so the current one stays.**
- ~~Pending Breen photo swap~~ (superseded, see below): a new 1981 Hartford Courant action shot is in `uploadpics/mary_lou_breen_1_main.jpg` (MD5 `1aedc8d64ee7c2df837395d35e3e28d9`). It is waiting on Billy's Squarespace upload and the CDN link. The caption will be "1981, Hartford Courant". Don't touch uploadpics until then.
- **Prepared, not applied (Dec 16, about 4:05 PM ET):** Billy wants Breen's current main photo and the 1977 Spartan option dropped, replaced by the Hartford Courant shot, with no extra photos. The chart's PLAYER_PHOTOS entry `"mary lou breen"` currently has only the main src `…/2652572f-4ccd-4721-b5e3-cc8e8b4ebccc/mary_lou_breen_1_main.jpg`, caption "1981, UConn Athletics", and no `more` list; the 1977 Spartan option is only in `work/breen-photos/`, not on the chart. When the CDN link arrives, set that entry to `src: "<CDN link>"`, `caption: "1981, Hartford Courant"`, with no `more`. This plan was superseded by the swap below.
- **Breen photo swap: done (Dec 16, 6:30 PM ET).** Billy approved a new photo and said "nono i want the whole thing": the full 1981 Hartford Courant page, photo plus headline and article. `PLAYER_PHOTOS["mary lou breen"]` is now:
  - src: `https://images.squarespace-cdn.com/content/52b21c53e4b0f4d6ae2f6fc7/b19a7c7c-a2d2-4859-b104-1d6c0941fd83/IMG_6508.png?content-type=image%2Fpng`
  - caption: "1981, Hartford Courant"
  - more: []
  The old main photo ("1981, UConn Athletics") is gone from the chart. The 1977 Spartan option was never on the chart. No other photo, career, survey or score changed. Backup: `backups/2026-12-16/pre-breen-photo-1828-code-block.txt` and `-index.html` (d60f1d85 / 5ff950fc). jsdom QA 21/21, including the rendered card showing one image with the new caption and no "ind" artifacts. Published: code block `247f8481…`, index `91be670c…`, version `fd9d4b88249f`, commit `316f3b2`.
  `uploadpics/mary_lou_breen_1_main.jpg` (MD5 `1aedc8d64ee7c2df837395d35e3e28d9`) was not used and was left in place, not deleted.
- The only alternative found is a grainy 1977 Spartan (Castleton State) action shot.
- Leads not yet checked: the UConn Nutmeg yearbooks 1979–82 on e-yearbooks, newspapers.com, and the CT Soccer Hall of Fame 2015 photos. Billy has e-yearbooks and newspapers.com access and can log an assistant in.
- **Billy has seen this result.**
- `work/breen-photos/` holds the finished output: `current.jpg` (the current photo), `opt-1.jpg` (the 1977 Spartan alternative) and `breen_options.jpg` (the options sheet).

### (d) Parked items
Status from the previous bot's chat history, as relayed for this handoff:

- **Erin Fahey:** done. Her pro years are 1996–2002, and Billy said fine (Oct 15).
- **Puerto Rico red and New Zealand black banners:** done, on the chart.
- **Koleilat:** on Oct 15 Billy said to change his New Hampshire years to 2021–22. On Oct 29 he reversed that, so Koleilat stays at 2020–22. **The current 2020–22 on the chart is correct.**
- **Sydney Schneider (UNC Wilmington):** Billy said "17-present is what it should be". It was flagged on Oct 29 as the one loose end. Memory also records "stays college 2017–2020 and pro 2021–present". **Confirm with Billy how the years should display.**
- **Kogut:** Billy said "look more into this" about whether Mike Kogut's Philly Soccer 7 counts as pro. Research was started, but no final decision is recorded.
- **Still open, no details recorded here; ask Billy about each:** delete z.old? (`/Users/williamreno/grok/z.old/` holds the old ncaahistory build files moved there on Dec 16; don't delete anything without his typed OK), the rankings audit, the Rupp rehost, LaBerge 1999, Swallen, and Bellamy's 2027 re-survey (on Dec 1 Billy asked that Bellamy, Osborn and Knox be re-surveyed in 2027, when he asks for it).
- **Shared AA cells** was on the earlier parked list, but no status was provided for this refresh. A standing rule says that when two or more keepers share an All-America slot, each gets full value unless they're teammates on the same team, in which case the value is split. Ask Billy if it comes up.

## 10. Tools reference (`tools/`)
| File | What it does |
|---|---|
| `decode.py` | `python3 decode.py CHART_FILE OUT.js` decodes the b64 payload. |
| `reencode.py` | `python3 reencode.py CHART_FILE NEW.js` writes NEW.js back into the b64 payload of CHART_FILE (in place). |
| `publish.sh` | Publishes code-block.txt to GitHub (section 7). |
| `squarespace-loader.txt` | The one-time loader for Billy to paste into Squarespace. |
| `dump.js` | `node dump.js DECODED.js OUT.json` loads the chart in jsdom and writes PLAYER_PHOTOS plus any errors. |
| `datacheck.js` | Compares DATA between two decoded files (`live0-cb.js` and `final-cb.js` in the working folder; edit the names). |
| `qa.js` | The photo-rehost QA (before/after decoded JS, folder, chunk number). Needs `<folder>/decoded.js.swaps.json`. Use it as a template. |
| `run.sh` | The rehost chunk runner (`run.sh N PARENT_DIR`). It calls a chunk-specific `apply.py` that isn't included. Use it as a reference for the decode, parse, re-encode, compare, QA sequence. |
| `package.json`, `package-lock.json` | jsdom dependency (`npm install` in tools/). |
| `survey-standing-rules.md` | Billy's standing survey rules (redshirt years count, rostered pro years count, best effort for old uncertain years). |
| `example-survey-batch-payload.md` | Survey batch 1 payload, as an example of the payload format. It mentions `/workspace/...` paths from the old bot's computer; the same files are in this handoff. |

Hardcoded `/workspace/...` paths in the old scripts were changed to paths next to the script. Old `/workspace` paths in copied research files refer to the previous bot's computer, which you can't reach.
