# NCAA goalkeeper history chart: handoff, Dec 16, 2026 (written about 2:30 PM ET)

You are taking over Billy V's "History of College Goalkeepers" chart on everybodysoccer.com from his previous bot, which ran on a different account. You can't see that bot's computer, memory or chat history. This folder has what you need. Read this file first.

Folder: `/Users/williamreno/grok/ncaahistory/handoff/2026-12-16/` on Billy's Mac
- `docs/`: this file, plus `standing-chart-rules-from-memory.md`, a copy of the long list of chart rulings Billy has made (scoring, gap board, halls, banners, UI and so on). Check it before changing scoring or layout.
- `tools/`: decode/re-encode scripts, the GitHub publish script, the Squarespace loader, the jsdom QA scripts, the survey standing rules and an example survey batch payload.
- `work/`: survey scope and partial survey batches, the photo-rehost manifests, the Hofstra gap research and partial Breen photo material.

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
| Chart code block | `/Users/williamreno/grok/ncaahistory/code-block.txt` | `0aab6b545788717ff40e1136b425c431` (759,965 bytes) |
| Local preview | `/Users/williamreno/grok/ncaahistory/preview/index.html` | `3851e52a102a024502bad50c4fdc73dc` |

- The decoded JavaScript of both files is identical (MD5 `a868c603453ed74681ad6250d0285ee9`). `preview/index.html` is the code block wrapped in a standalone HTML page.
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
- On the live chart: 354 in keepers, 2,299 in removed.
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
- Current published version: `e6f23640a9b7`, MD5 `0aab6b545788717ff40e1136b425c431`.
- **Loader:** `tools/squarespace-loader.txt` is the snippet Billy pastes once into a Squarespace Code Block. It reads `version.json` from `https://raw.githubusercontent.com/billreno/ncaa-gk-history/main/` (about a 5-minute cache), loads `v/<hash>/chart.html`, injects it into the page and re-creates its script tags. It falls back to GitHub Pages if Billy turns Pages on.
- **Publish after any chart change:** `DRY_RUN=1 EXPECT_MD5=<md5> bash tools/publish.sh <code-block.txt>` to test, then `EXPECT_MD5=<md5> bash tools/publish.sh <code-block.txt>` to commit, push and verify. By default it reads the Mac's `code-block.txt`. It refuses the preview index.html, refuses a big shrink unless ALLOW_SHRINK=1, and does nothing if the chart is unchanged. It clones the repo into `handoff/2026-12-16/publish-repo/` (kept outside tools/ for the folder rule).
- The handoff copy of publish.sh was adjusted: paths point next to the script instead of `/workspace`, and on macOS, which has no `flock`, it uses a lock folder. It was tested with DRY_RUN=1 on the old bot's Linux computer: no change, nothing pushed.
- **Token:** the script reads `GITHUB_PAGES_TOKEN` from the environment. On the old account this was Billy's personal secret. **You need Billy to supply a GitHub token on your account.** Never print it or write it into a file, a URL or git config. The old token can push but can't create repos or enable Pages.
- **GitHub Pages is not enabled.** Publishing still works because the loader uses raw.githubusercontent.com. Turning Pages on is optional and Billy's choice (repo Settings, Pages, deploy from branch main, folder / root).
- **Billy still has to paste the loader into Squarespace once**, on the page https://everybodysoccer.com/even-the-goalkeepers-like-to/history-of-college-goalkeepers (in Squarespace: Pages, then "everybody soccer, even the goalkeepers like to", then the Aug 25, 2026 post "history of college goalkeepers"). Until he does, GitHub updates won't show on the site. Only Billy pastes it.

## 8. Teammate bots on the old account
The old account had other bots working on related projects: portraits bots (photo hunts), college.pro (pro leagues and audits), year by year, surveybot1 (career surveys), the women's Elo bot, GKHOF and the w.intl soccer history bot. **They won't be reachable from a new account.** Don't count on them for research, approvals or files. Billy's college historian bot scores players with a point system that includes hall of fame bonuses.

## 9. Open work

### (a) Survey of the 43 keepers at 0.4 or higher not yet fully surveyed
- Billy asked: "wonderful thank you. can you survey every gk that's at or over .4?" Of 2,162 keepers at 0.4 or higher, 43 weren't fully surveyed. Asked which to survey, **Billy answered: "Just the 43 that aren't fully surveyed."** Another 323 keepers were surveyed before and come due for re-survey in 2027. Those are not in scope.
- Plan: batches of about 10, every fact sourced, proposed scores sent to Billy before anything goes on the chart. Nothing from this survey has been written to the chart.
- `work/survey-04/scope/keepers.csv` lists all 2,162 keepers with score, est flag, survey status and so on. `work/survey-04/scope/scope43.json` is the list of the 43.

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

- **Batch 1 (men 1–7)** is researched: `work/survey-04/batch1/` (historian-payload.md, summary.md, questions.md). Proposed: Tom Tate 1.7, unchanged, stays on board (question about a possible fourth San Diego Flash year). Brian Mullen 0.4 to 0.3, stays on board (Gonzaga 1998 was a sit-out year). George Kokodynski 0.4, complete. Lorenzo Gordon est 0.4 to 0.08, complete. Marco Velez est 0.4 to 0.2, complete. Mark Stepovich 0.4, already complete, only needs a careerSurvey.removed entry. Matt Mozynski est 0.4 to 0.5, stays on board (post-college pro unconfirmed).
- **Batch 2 (men 8–14)** is researched: `work/survey-04/batch2/`. Proposed: Matt Zambetti est 0.4 to 0.25, Pierre Gardan to 0.2, Ryan Curtis to 0.23, Sawyer Gaffney to 0.23, Tom McConnell 0.4 (only lacked the complete flag and removed entry), Weston Joyner to 0.09 (D2), Will Watson to 0.12, all marked complete. Open questions: whether D2 starter credit should be halved, and whether starter credit should be fractional (0.1 × starts ÷ team games, the batch-50 rule) or 0.1 per season as primary starter and 0.05 for a split.
- **Women 15–43 (29 keepers): research had started but no batch was written yet** as of this handoff (about 2:27 PM ET). Partial women's stats pulls are in `work/survey-04/scope/stats-w1.json` and `search-w3.json`.
- Neither batch had been shown to or approved by Billy when this was written. Source pages saved during research are in `work/survey-04/scope/` and `work/survey-04/src/`.
- Survey rules: `tools/survey-standing-rules.md`. Format example: `tools/example-survey-batch-payload.md`. Include starter status in every survey.

### (b) Hofstra's gap: research finished, nothing approved
Billy asked: "also find a gk for hofstra's gap". The chart's Hofstra keepers are all men: John Szaro 1979–1981, Matthias Gumbrecht 2002–2005 and Wessel Speel 2020–2023. No Hofstra women are on the chart.
Result, as reported by the research:
- **Women:** the candidate is **Becky (Rebecca) Wachsberger, 2001–2005**, a confirmed starter, NSCAA All-Region 2003–05, likely 0.5 points.
- **Men, gap 1954–78:** **no confirmed starter.** Candidates are **Tom McGinley** (All-MAC 1967–68, All-NY Region 1968) and **George LasCaris** (goalkeeper 1976–79). Their starts still need checking in newspapers.com or the Hofstra Nexus yearbooks.
- **Billy hasn't approved any chart add yet.** Show him the findings and ask before adding anyone.

The full research folder is `work/hofstra-gap/`: Hofstra roster pages by year (`rost/` men 1954–1982, `wrost/` women), player bio pages (`bio/`), record books, year-by-year pages, LA84 archive texts (`la84/`) and helper scripts. For the folder rule, the folder's loose top-level files were moved into `work/hofstra-gap/pages/`. There was no separate written report file in the folder.

### (c) Mary Lou Breen: better photo, search in progress
Billy said: "and there's GOTTA be a better pic of mary lou breen". Her current chart photo:
https://images.squarespace-cdn.com/content/52b21c53e4b0f4d6ae2f6fc7/2652572f-4ccd-4721-b5e3-cc8e8b4ebccc/mary_lou_breen_1_main.jpg (caption "1981, UConn Athletics").
- The search was still running. No options or contact sheet had been produced: the output folder was still empty.
- `work/breen-photos/` has partial material: `current-chart-photo.webp` (the current photo), `crop23.jpg` and `pg-000.jpg` (yearbook page candidates), `rb_sheet.jpg` and `cmp.jpg` (record-book image sheets and a comparison), and `wb_breen_*.jpg` (small images from archived hall-of-fame pages). None of these has been reviewed or shown to Billy.
- Next: finish the search, show Billy options on a contact sheet, and follow the photo pipeline in section 5 after he picks one.

### (d) Parked items
The previous bot's chat history couldn't be read from here, so the exact status of each parked item isn't known. Below is what the chart data, the chart's change log and saved memory show. Ask Billy what each one is waiting on before acting.

- **Delete z.old?** Undecided. Billy asked whether to delete z.old. `/Users/williamreno/grok/z.old/` holds the old ncaahistory build files moved there on Dec 16. Don't delete anything without his typed OK.
- **Fahey:** Erin Fahey (Portland women, 1991–1995, score 7.3, already surveyed) has three photos on the CDN. The parked question isn't recorded here.
- **Schneider:** memory records that Sydney Schneider (UNC Wilmington) stays college 2017–2020 and pro 2021–present. The parked question isn't recorded here.
- **Koleilat:** Jassem Koleilat (Iowa Western 2019, New Hampshire). On Oct 15, 2026 his New Hampshire years were changed from 2020–2022 to 2021–2022 at Billy's request. The chart now shows New Hampshire 2020–2022, so check whether that's intended. The parked question isn't recorded here.
- **Kogut:** Mike Kogut (La Salle men, 1980–1983) has awardPoints 0.5 for a 1982 D1 all-region honor. An earlier note says to ignore "Philly Soccer 7" because he already has that 0.5. The parked question isn't recorded here.
- **Shared AA cells:** a standing rule says that when two or more keepers share an All-America slot, each gets full value unless they're teammates on the same team, in which case the value is split. The parked question isn't recorded here.
- **Rankings audit:** no record found here. Ask Billy.
- **Rupp rehost:** Roger Rupp's (St. Louis men) photo `rupp_team_hi.jpg` is already on Billy's CDN. The parked question isn't recorded here.
- **LaBerge 1999:** Michael LaBerge (Yavapai 1993, Evansville 1994–1996). His stored pro span is 1995 plus 1997–2000. A Dec 1 rule says his 1996 stays out because it was USISL Premier. The parked question about 1999 isn't recorded here.
- **Swallen:** John Swallen (Ripon College) was listed as "still held" and "not added" in the college.pro USISL logs from Nov 25 and Nov 30, 2026. He isn't in the chart data.
- **Bellamy's 2027 re-survey:** on Dec 1, 2026 Billy said to make sure Bellamy, Osborn and Knox get re-surveyed in 2027, which he would ask for later. Sydney Bellamy (Southern women, 2021–2024) has lastSurveyed 2026.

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
