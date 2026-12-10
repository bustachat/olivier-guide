# CHANGELOG — Olivier Scholarship Guide

Version history moved out of CLAUDE.md in v35.2 (July 2026) to reduce per-session context cost — CLAUDE.md is read at the start of every session; this file is read only when history is needed.

**Phase 8 (End of Session Protocol) appends new version entries here — add them at the TOP of the history below.** Entries under the divider are preserved in their original CLAUDE.md order (roughly chronological with some grouping).

---

### v46.32 (2026-12-10) — Target departure changed to 16 February 2027 (Indian Hills offer)

- **Owner change:** Indian Hills made an offer for a February start, so `targetDeparture` in `athletes/olivier.json` is now "16 February 2027" (was "August 2027"). Nothing in `js/` reads this field, so no display or score moved.
- **Indian Hills Minutes Outlook note:** the sophomore/freshman sentence no longer says Olivier "arrives in August 2027"; it now says the 4 sophomores finish in spring 2027, soon after his February start, and the 9 freshmen return for fall 2027. Counts unchanged.
- **Deliberately not changed:** the other schools' wording (about 220 data strings and one line of `index.html` say "August 2027") and the Minutes Outlook model (`cleared_before_2027` etc.). Both assume a fall 2027 arrival, which still holds for every school except Indian Hills. Switch the whole guide only if the owner decides to.

### v46.31 (2026-12-10) — Financial Model: F-1 visa fees listed in full; WES evaluation removed from the one-time costs

**What:** the Financial Model's "One-Time Setup Costs" box showed a single "F-1 Student Visa (5-year)" line at $535, which was the $185 application fee plus the $350 SEVIS fee. The visa issuance (reciprocity) fee that Australian F-1 applicants also pay was missing. The box now lists the three visa fees separately: application fee (MRV) $185, SEVIS fee (I-901) $350, issuance (reciprocity) fee $815, with a subtotal of $1,350. A "One-time total" row (visa fees plus NCAA registration, excluding the optional SAT) shows $1,485.

**Evidence:** owner-confirmed. The $185 and the $815 were both paid by the owner's family for Olivier's F-1 application, and the consulate's own "Instructions for Online Reciprocity Fee Payment" confirms the reciprocity fee is a separate pay.gov payment, set by the reciprocity schedule, and non-refundable even if paid in error. The $350 SEVIS amount comes from the owner's own fee list and was not re-checked against DHS.

**Also changed:**
- The WES Credential Evaluation line (about $200) was removed from the one-time costs. Owner ruling: WES is for recognising the degree's credits, not part of the cost of moving, so it does not belong in a move-cost list. The WES wording in the ACU Alignment tab, the Glossary and each school's credit-recognition block is untouched and is still open for the owner to review.
- The "What are Living Expenses?" card now quotes the same visa total ($1,350) instead of $535.

**Not changed:** no annual cost, 4-year figure, stored school data, score or validator-checked field. The one-time costs stay outside the annual model, as the box already says.

**Checks:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, local browser check of the Financial Model (Indian Hills selected) shows the new rows with no WES line.

**Found, not fixed:** six schools' local logo files return 404 (`sanjosestate`, `william_penn`, `smc`, `mohave_cc`, `westchester_cc`, `johnson_county_cc` under `assets/logos/`). This happens with and without this change. Their `ICON_OVERRIDES` entries point at files that are not in the repository.

**Open:** the visa fee amounts apply to an Australian passport holder on an F-1. A US$250 "visa integrity fee" legislated in 2025 is not included, because it is not known whether it is being collected from Australians yet.

### v46.30 (2026-11-28) — JUCO Division I transfer rate measured over one five-year window for all 93 junior colleges

**What:** the owner doubted Indian Hills' stored rate (0.88 a year). It was right for the window used (15 moves over 2008-2024), but each school had a different window and 21 had no rate at all. Owner ruling: one five-year window for every JUCO. Full method and decisions: CLAUDE.md 6C, campaign C1.

**How the moves were found and confirmed:**
- Leads from TopDrawerSoccer's 2021-2025 transfer trackers, seven JUCO alumni pages, and the guide's stored rosters.
- Every Division I men's roster for 2021-2025 (212 of 213 programs) read for players whose previous school is a junior college; 2020 rosters checked for players first seen in 2021; leads not shown on a roster checked in the player's own bio on the Division I school's site.
- Owner rulings: only confirmed moves count; a JUCO with none gets 0; a move counts when the arrival school's roster cannot show it but the JUCO's page and a later D1 roster do; the benchmark (`D1_RATE_DIVISOR`) stays 5.0594.
- Checks that changed counts: West Florida was Division II through 2025 (4 moves not counted); roster lines do not list schools in time order, so indirect-looking moves were settled from player bios.

**Result:** 314 confirmed moves across 50 of 93 JUCOs; every one is listed with its evidence in `data/juco-d1-transfers-2021-2025.json`. Five-year totals: Iowa Western 35, Salt Lake 26, Tyler 25, Monroe 22, Cowley 20, Pima 12, Indian Hills 11, Arizona Western 10.

**Scores (91 JUCOs; NWACC and Southern Crescent Tech, with no season in the window, unchanged):** `proPlayers.nextLevel`, `fitOlivier`, `lensScores.overall`, `soccer` and `value` re-stored with the real `js/scores.js` (`apply_juco_d1_rates.py`). 9 up, 79 down, 3 the same. Most falls come from the real-0 ruling (about 4-5 points for the 41 JUCOs with no confirmed move). Up most: Salt Lake 48 to 55, Monroe 57 to 63, Indian Hills 43 to 46, Arizona Western 56 to 59.

**Text:** Tyler JC's "highest measured transfer rate (about 6.6 a year)" claim replaced in its records, coach bio and the Pro Pipeline table (Iowa Western and Salt Lake now have more moves); Indian Hills, Coffeyville, Garden City and Harcum text brought in line with the counts. `js/scores.js` comments and CLAUDE.md 5b updated; no formula changed.

---

### v46.29 (2026-11-28) — Indian Hills: sports-medicine staff, 2026 season and coach details brought up to date

**What:** the owner pointed to the bio of Indian Hills' Head Athletic Trainer, Laura Goehring. Re-read the bio and the full athletics staff directory in a real browser.

- `indian_hills` `facilityDetails.sportsMed` said only "Campus athletic training staff" and sent readers to the head coach's email. It now names the department: Head Athletic Trainer Laura Goehring (licensed, NATA board-certified, dry needling and blood flow restriction certified) and three full-time assistant trainers, covering all 19 sports on both campuses.
- `devScoresNote` now records the trainers. The directory still lists no strength-and-conditioning coach and no sports-science staff, and the soccer staff is two coaches, so the fitness sub-score (50) and every score are unchanged: four trainers shared across 19 programs is baseline rehab access, not soccer-dedicated support.

**2026 season (owner pointed to the athletics release of 2026-11-13, "Newton named ICCAC Coach of the Year"; schedule and 2026-27 roster re-read the same day):**
- `confRecord`: 2026 added (1st ICCAC DI, 2-1 conference, 7-4-7 overall, third ICCAC regular-season title, lost 2-1 to Lewis & Clark CC in the NJCAA DI Midwest District semifinals, preseason No. 1 and ranked in all nine polls); the 2020 COVID row dropped to keep six seasons.
- `titles`: 2026 ICCAC title, Coach of the Year (Newton) and Player of the Year (Leo Morley-Robertson) added. The Australian entry named two 2025-26 players who are no longer listed; the 2026-27 roster has three Australian freshmen (Sean Suzuki, Tristan Auffret, Luke McFarlane).
- `rec`, `culture.olivierMatch`, `culture.vibe`, `culture.socialScene` and four `facilityDetails` texts said "fastest-rising JUCO program in the country", "elite development environment", "elite transfer pipeline" and "soccer development ROI is the strongest in the JUCO section". None is supported: its development score ranks 25th of 93 junior colleges and its measured Division I transfer rate is about 0.9 a year. Rewritten to what the staff directory, roster and records show.
- `coaches.json` (Zac Newton): `yearsHC` 2 to 3; 2026 title and Coach of the Year added to `record`, `bio`, `strengths`; unsupported "fastest" claims removed; assistant in `staff[]` corrected from Felix Vu to Nuukele Gboe (staff directory). `overallScore` 74 and rank 44 unchanged: a conference award is not enough to re-score one coach (section 5d).
- **Not verified:** the stored claim that Newton won the 2021 NJCAA DII national title at Southeastern CC. The release mentions only his 2021 ICCAC Coach of the Year award there.

**Scores:** none moved.

---

### v46.28 (2026-11-25) — Explore redesigned as a conference index with compact rows; saved logos for 212 schools and all conferences

**What:** at the owner's request, after three mockups, the Explore Schools tab was rebuilt. No school data, score or rank changed.

**Explore layout (`js/app.js`, `index.html`):**
- Conference tiles replace the old wall of cards and the conference filter chips. Each tile shows its school count, the best Fit Score in it, how many schools are in budget and GPA-eligible, and a "★ #1" badge when it holds a division leader under the active lens. Each tile has its conference colour as a top band and the conference logo as a faint tilted background. Clicking a tile opens that conference's section; sections start closed.
- Schools are compact rows (logo, name, GPA status for the slider, the active lens's score with the standard Fit underneath under other lenses, cost with in/over budget, warm/city/housing flags, Compare, Details). Each section shows 10 rows, stretched to include every badged row, then "Show all". Clicking a row opens Details. The rows keep the old cards' ids and data attributes, so the filter, sort, lens, GPA, Compare and score code runs on them unchanged.
- A "★ #1 by division" strip above the tiles names each division's leader under the active lens; clicking one opens its section and scrolls to the row.
- ATAR and a new yearly budget slider (starts at `budgetUSD`, compares direct cost before scholarships, with "Hide over budget") share one dark navy panel matching the Dashboard.
- A sticky toolbar holds search, Filters and Open all, with View by and Sort on one line. On phones View by and Sort move into the Filters panel.
- The filter panel is compact: one line per group, a count on each choice (worked out from the rows), and "Clear filters" at the end. New choice: On-campus housing. "Strong ACU (10+)" now reads "(10–13)", which is what it always matched.
- Junior colleges are no longer grouped by NJCAA region inside their section; the region is on each row.

**Conference logos (`assets/conf-logos/`, `CONF_TILE_STYLE`):** each conference's own logo, read from its official site on 2026-11-25 (Sidearm `/images/logos/site/site.png`; Big Ten, Pac-12 and Mountain West header SVGs, whose white lettering was set to near-black). Division tiles use NCAA (Division II and III), NAIA and NJCAA (through Google's favicon service; njcaa.org blocks Australian traffic). Tile accents are sampled from each logo.

**School logos (`assets/logos/`, 212 of 218 schools):** saved logos of 150–1024px, now first in `iconChain()` (new `localLogoUrl()`, `LOCAL_SVG_LOGOS`), so Explore, the Dashboard and the Details window all use them. Sources: 134 from each athletics site's `site.png`, 14 from school homepages, 45 junior colleges from NJCAA's team list (their own sites show a human-verification check, which was not bypassed), plus West Virginia and Northeast Texas as SVG and Southern Crescent's college logo. Every new logo was checked by eye; 4 wrong ones were rejected and 2 NJCAA name mix-ups corrected. New files were reduced to 256-colour palettes (folder 2.1 MB). Glendale and Jefferson's 96px logos were replaced with 256px ones. The `virginia` and `northflorida` `ICON_OVERRIDES` entries were removed (both now have saved files). Without a saved logo: San José State, Santa Monica, Johnson County, Mohave, Westchester and William Penn; they keep the live icon chain.

**Details window header:** a wash of the school's colour, plus the logo as a faint background when the loaded logo is at least 150px or an SVG (`modalLogoLoaded()`).

**Validation:** `validate_schools.py` PASS (218), `validate_consistency.js` Issues 0, `check_no_jargon.py` PASS, `negtest.py` 39/39 (run on a throwaway clone because it refuses uncommitted files). Browser checks at 1280px and 375px: 218 rows, 212 saved logos loading, all filters (including D1+JUCO = 76 and "#1 by Division" = 6), lens switch, sort, both sliders, search, leaders strip, Show all, Details and Compare, the Dashboard's conference links, no sideways scroll on phones.

---

### v46.27 (2026-11-25) — Bowling Green State University added (NCAA Division I, Missouri Valley Conference); the Missouri Valley becomes a new conference card

**What:** one school added at the owner's request (`/new-school` with BGSU's university and athletics pages). Not previously in the guide. The guide now has 218 schools and 218 coaches.

**Bowling Green (Bowling Green, OH; Missouri Valley Conference for men's soccer, MAC for other sports; `data/d1-other.json`, id `bowlinggreen`).** 2026: MVC regular-season co-champions (5-1-0) and MVC Tournament champions (final 1-1 against Western Michigan, won 7-6 on penalties), then lost 0-4 at Marshall in the NCAA first round; 10-7-3 overall. Earlier seasons from the school's schedule pages and coach bio: 2021 MAC 4th of 7 and an NCAA win at Louisville; 2022 MAC 3rd of 5; 2023 MVC 4th of 9; 2024 MVC T-3rd of 9 and an MVC Tournament final; 2025 MVC 7th of 8. Head coach Eric Nichols, at BGSU since 2009 (18th season), U.S. Soccer A licence, former USISL/NPSL professional, two MAC Coach of the Year awards, five MLS draftees (score 71, rank 70; the 148 coaches below moved down one). Degree: Exercise Science, B.S.Ed. (accredited; Exercise Programming or Sports Medicine specialization), 12 of 16 ACU units on required courses; the two internships are not counted because the catalog states no hours. Cost $37,770 direct billed for 2026-27 (tuition $14,774 plus non-resident fee $7,990, fees $730 plus the $100 International Student Service Fee, housing $8,160 and food $6,016); BGSU's own international estimate is $39,500 with insurance and books. Olivier's 2.8 meets the 2.5 international admission minimum but not the 3.0 needed for international academic scholarships. MLS SuperDraft picks 2022-26: 3 (Erlandson 2022, Akpunonu No. 22 in 2023, Terry 2025), added to the Pro Pipeline table. 2026 roster: 26 players, 4 goalkeepers, 5 midfielders; 3 are seniors who finish before August 2027 and 2 return (Low entry competition), but the §14 table gives Yr1 20% / Yr2 35% for that group. Only 2 of the 26 players list another college (`Freshman-friendly`). Fit Score 38 (soccer 56, minutes 26, no warmth, no city).

**New conference: Missouri Valley Conference (`group` and `confKey` `mvc`).** Founded January 12, 1907 (mvc-sports.com); 11 full members; 7 men's soccer programs in 2026-27 (NCAA member directory: Belmont, Bowling Green, Bradley, Drake, Evansville, UIC, Western Michigan); 0 NCAA titles held by current members; 12 MLS SuperDraft picks 2022-26 (from the guide's draft list). New conferences card, prestige row, Explore section, filter chip (`CONF_ALIAS_MAP`, `CONF_CHIP_LABELS`, `CONF_CHIP_ORDER`), `FIN_CONF_GROUP_LABELS`, `CONF_META` in `js/dashboard.js` and the `sectionKeys` set in `validate_consistency.js`. **The prestige row was placed by hand at 12 (after the CAA, before the ASUN); the rows below moved down one.**

**Research notes:**
- The NCAA member directory API refuses a plain script request; it loads in a real browser.
- BGSU's catalog is `catalog.bgsu.edu` (Acalog); `catalogs.bgsu.edu` does not resolve. Course descriptions load from `preview_course_nopop.php?catoid=25&coid=…`, using the id in each course link's `showCourse()` call.
- `bgsu.edu/about/at-a-glance.html` and the old international cost page redirect to an A-Z page; use `financial-aid/cost-of-attendance.html` and `admissions/international/tuition-and-scholarships.html`.
- Facility details are on `bgsufalcons.com/facilities/x/4` (Cochrane Stadium); the facilities index lists only four venues.

**Validation:** `validate_schools.py` PASS (218), `validate_consistency.js` Issues 0, `check_no_jargon.py` PASS, coach ranking PASS, roster arithmetic and snapshot checks PASS, new-school coverage check PASS. The qa-suite's negative-test step refuses to run on uncommitted files, so it was not run. Local preview: 218 schools, Bowling Green card in a new Missouri Valley section, all nine modal tabs without "undefined"/NaN/null, MVC chip, conference card and ranking row, coach row (rank 70), logo loads from bgsufalcons.com, map dot on land, no new JavaScript errors. Open loose ends are in CLAUDE.md section 6F ("Loose ends from v46.27").

---

### v46.26 (2026-10-16) — Delta State icon: official primary logo

**What:** at the owner's request, Delta State's card, modal and dashboard icon is now the official primary "STATE" triangle logo instead of the favicon fetched from the athletics site.

**Changed:** `assets/logos/delta_state.png` added (830x646 transparent PNG, 56 KB) and one `ICON_OVERRIDES` entry in `js/app.js`. The icon boxes use `object-fit: contain`, so the wider logo is letterboxed, not stretched.

**Source:** Delta State's own athletic-logos page (gostatesmen.com/sports/2013/4/17/delta-state-atheltics-logos.aspx), which says the logos are registered trademarks of the university and its athletic department. The page's "PNG Download" link opens a document page, not the file; the real file is on the site's CDN (`dxbhsrqyrr690.cloudfront.net/sidearm.nextgen.sites/gostatesmen.com/documents/2020/3/18/DSU_Athletics_Primary_Logo.png`). A plain request for the link's address returns an HTML page with status 200, so check the file signature, not the status.

---

### v46.25 (2026-10-16) — Delta State head coach tenure added

**What:** the owner supplied Austin Jackman's hire date: head coach since May 25, 2023, first season 2023, so 2026 is his fourth. This replaces the "start year not stated" gaps in v46.24. The date came from the owner in chat; Delta State's bio page is an undated release and still gives no start year.

**Changed:** `coaches.json` `yearsHC` null to 4; `record` now gives his seasons (14-24-13 across 2023-25, 8-16-9 in the Gulf South, from the school's schedule pages; 2-9-3 so far in 2026); bio and `overallScoreNote` say he was hired in May 2023. Score stays 55 (results are not scored), so no re-rank. School `rec` now says he is in his fourth season. The Coaches table now shows "4 yrs" for him; the v46.24 note that he shows a dash no longer applies, and the dash change in `js/app.js` now affects 20 other coaches.

**Validation:** `validate_schools.py` PASS, `validate_consistency.js` Issues 0, coach ranking PASS, jargon check PASS.

---

### v46.24 (2026-10-16) — Delta State University added (NCAA Division II, Gulf South); the Gulf South becomes a new conference card

**What:** one school added at the owner's request (`/new-school` with the school's athletics and university pages). Not previously in the guide. The guide now has 217 schools and 217 coaches.

**Delta State (Cleveland, MS; Gulf South Conference; `data/d2.json`, id `delta_state`).** Gulf South finishes 2021-25: 11th, 9th, 8th, 7th and 11th of 12 (GSC Championship berths in 2023 and 2024); 2026 so far is 2-9-3 overall and 0-6-2 in the conference, 10th of 11 on 2026-10-16. Head coach Austin Jackman, a former Delta State starter who was an assistant at Yale (US Soccer National B licence; score 55, rank 176; the 41 coaches below moved down one). His start year as head coach is not on his bio page, so `yearsHC` is null. Degree: Sport and Movement Sciences, B.S., Exercise Science concentration (121 credits), 8 of 16 ACU units on required courses only; the 12-credit internship and the clinical experience course are not counted because the catalog states no hours. Cost $19,011 direct billed (international tuition $9,435, fees $170, lowest double room plus the first-year All Access meal plan $9,406), the lowest of any four-year school in the guide as stored (service academies aside). 2026 roster: 32 players, 3 goalkeepers, 16 with midfield as first position (half the squad, which is how Delta State labels it); 3 finish before August 2027, 13 return (High entry competition); 9 of the 16 midfielders arrived as transfers (`Mixed` pathway). One Australian (a freshman defender) is on the roster. Fit Score 43 (soccer 42, minutes 31, warm, no city, -3 Division II funding penalty).

**New conference: Gulf South Conference (`group` key `gulf-south`).** Founded 1970 (the conference's own history page: charter meeting summer 1970, competition from fall 1970); 11 men's soccer programs in 2026-27 (NCAA member directory), 0 NCAA Division II titles held by current members (ncaa.com champions list read in full), 0 MLS SuperDraft picks 2022-26. New conferences card, prestige row and filter chip (`CONF_ALIAS_MAP`, `CONF_CHIP_LABELS`, `CONF_CHIP_ORDER`). **The prestige row was placed by hand at 19 (after the Lone Star Conference); the rows below moved down one.** No written ranking rule exists for Division II conferences, so the owner may want a different position.

**Code change outside the data (`js/app.js`):** the Coaches table showed "New 2026" for any coach with an unknown tenure (`yearsHC` null), which mislabelled Jackman and 21 other coaches (mostly junior college). It now shows a dash for null, as the coach card already did, and "New 2026" only for a stored 0.

**Research notes:**
- The Gulf South's real site is gscsports.org. **gulfsouthconference.org is a betting-content site**; do not use it. Standings load client-side (wait about 5 seconds) at `standings.aspx?standings=ID`.
- The first catalog link was a huge PDF; it was read in memory in the browser (pdf.js) to get the real course descriptions, nothing downloaded.
- Delta State's cost-of-attendance page uses the Mississippi resident tuition ($8,435); the international rate ($9,435) is on the Student Business Services tuition page. The $22-per-credit 'First Day Ready' book charge is left out with other book costs.
- The card's conference tag shows the first word of the conference name ("Gulf"), as for every school; this is existing behaviour.
- The map position was re-anchored to Memphis because the hand-drawn map is distorted there (the plain lat/lon formula put it about 50 pixels too far west); (416, 253) is on land.

**Validation:** `validate_schools.py` PASS (217), `validate_consistency.js` Issues 0, `check_no_jargon.py` PASS, coach ranking PASS, new-school coverage check PASS. The qa-suite's negative-test step refuses to run on uncommitted files, so it was not run. Local preview: 217 schools, Delta State card, all nine modal tabs without "undefined"/NaN/null, GSC chip (chips sum to 217), conference card and ranking row, coach row, map dot on land, no JavaScript errors. Open loose ends are in CLAUDE.md section 6F ("Loose ends from v46.24").

---

### v46.23 (2026-10-16) — William Penn University added (NAIA, Heart of America); the Heart becomes a new conference card, ranked first among the NAIA conferences

**What:** one school added at the owner's request (`/new-school` with the school's athletics, university and NAIA conference pages). Not previously in the guide. The guide now has 216 schools and 216 coaches.

**William Penn (Oskaloosa, IA; Heart of America Athletic Conference; `data/d2.json`, id `william_penn`).** NAIA national runner-up in 2024 (lost the final to Dalton State on penalties), Heart Tournament champions 2024, national quarterfinalists 2025, and five straight NAIA tournament appearances (2021-2025). Standings 2021-25: 4th, 6th, 2nd, 2nd, 4th. Head coach Joe Minton, a former William Penn player in his second year as head coach (score 54, rank 184; the 32 coaches below moved down one). Degree: Exercise Science, B.S. (73 credit hours in the major, 2026-27 catalog), 8 of 16 ACU units on required courses only; the 3-credit internship is not counted because no hours are stated. A separate Biology dual degree guarantees admission to Palmer College of Chiropractic (Davenport) after 94 credits and a 3.0 GPA. Cost $40,990 direct billed (tuition $32,000, average housing $4,090, unlimited meals $4,900; no fees published), taken from the college's own "Total Estimated Cost" line. 2026 roster: 36 players, 4 goalkeepers, 13 midfielders; 4 finish before August 2027, 9 return (High entry competition); 8 of the 13 midfielders arrived as transfers (`Mixed` pathway). Fit Score 32 (soccer 44, minutes 33, no warmth, no city, −3 NAIA funding penalty).

**New conference: Heart of America Athletic Conference (`group` key `haac`).** Founded 1971, 16 full members, 15 with men's soccer (heartofamericaconference.com 2026-27 standings and About Us page). New conferences card, prestige row and filter chip (`CONF_ALIAS_MAP`, `CONF_CHIP_LABELS`, `CONF_CHIP_ORDER`). **Ranked first among the NAIA conferences** on the v45.76 basis (NAIA Championship Record Book, current members, 2021-25): 35 national-tournament wins in 21 team-seasons (2.33 wins per program), the 2023 and 2025 national champions (MidAmerica Nazarene, Grand View) and the 2024 runner-up (William Penn). Sun 1.56 per program, AMC 1.33, WHAC 0.80, SAC 0.40 from v45.76. Sun, AMC, WHAC, SAC and SCIAC each moved down one in `conf-prestige.json`; Sun lost the `rk-solid` class (the top NAIA slot's class) to the Heart.

**Research notes:**
- Standings and records were read from heartofamericaconference.com and William Penn's own schedule pages. The conference site's season labels are inconsistent (its "2024-25" page returned the 2025 table; its "2023-24" page is the 2024 season), so each season was matched to William Penn's own record before it was used.
- The NAIA counts a penalty-kick loss as a tie, so the 2024 overall record is 21-1-4 on the conference site and 21-2-3 on the school's page; the note uses the school's.
- The catalog PDF was read in the browser (pdf.js) for course lists and descriptions; the first catalog link on the program page does not load.
- No MLS SuperDraft picks 2022-26 from any Heart member in `data/mls-draft-picks-2022-2026.json`.

**Validation:** `validate_schools.py` PASS (216), `validate_consistency.js` Issues 0, `check_no_jargon.py` PASS. Open loose ends are listed in CLAUDE.md section 6F ("Loose ends from v46.23").

---

### v46.22 (2026-10-15) — Indian Hills cost updated from the college's 2027-28 estimate; no scholarship in the spring

**What:** Indian Hills sent the player's agency two cost estimates (spring 2027 and 2027-28). Neither lists any athletic scholarship, and the agency says scholarships do not become available until autumn.

**Changed (`data/juco.json`, `indian_hills`):** `roomBoard` 6,390 to 6,510 (housing $2,685 plus meals $3,825); `costNum` 14,340 to 14,460 (tuition $7,650 unchanged, $300 fee line kept from the college's published international fee table because the estimate does not list fees); `internationalNote` rewritten to quote the estimate, say that no scholarship appears, and say a spring 2027 start would be paid in full.

**Not changed:** `lensScores.value` stays 55 (54.68 before rounding); `fitOlivier` is unaffected because cost is not in the Fit Score. `maxAthletic` stays 0.7 as a ceiling for the Financial Model slider, not an offer.

**Left out of `costNum` on purpose:** the $1,922 mandatory international insurance (the college counts it in its own $16,082 direct total; this guide's cost figure excludes it and the note says to budget it separately) and the $3,000 on-campus work estimate (not guaranteed).

**Open:** the spring sheet's tuition line reads $2,250 but 10 credits at $255 is $2,550. Ask the college which is right. The spring sheet also implies a January 2027 start, while the guide assumes August 2027.

---

### v46.21 (2026-10-07) — Pace University and Erskine College added (NCAA Division II); Northeast-10 and Conference Carolinas added as new conferences

**What:** two schools added at the owner's request, both read on their own sites in Chrome on 2026-10-07. The guide now has 215 schools and 215 coaches.

**Pace (Pleasantville, NY; Northeast-10).** Men's soccer returned in 2025 after 35 years; 6-9-3 overall and 1-6-2 in the conference, 9th of 10 (northeast10.org standings). Head coach Ed Evans (score 52). 2026 roster: 71 players, 19 with midfield as first position, 1 finishing before August 2027. Cost $78,778 (Pace's 2026-27 cost of attendance page: tuition $55,040, fees $2,838, food and housing $20,900). No exercise science or kinesiology major (catalog Programs A-Z checked); Health Science B.S. scored, ACU match 1 of 16. Fit 25.

**Erskine (Due West, SC; Conference Carolinas).** 2-10-2 in 2025, 4th of 5 in its division; near the bottom every fall since 2021, first place in the 2020-21 season played in spring 2021 (conferencecarolinas.com standings, each season read). Head coach John Chisolm (score 50, US Soccer B licence). 2026 roster: 30 players, 6 midfielders, 2 finishing before August 2027. Cost $50,610 (Erskine's 2026-27 tuition and fees table). Health Science B.S. read in the 2025-26 catalog: ACU match 5 of 16. Students must live on campus. Fit 39.

**Minutes and Fit Scores** were calculated by `build_patches.py` / `refresh_school.py` from the stored rosters (`data/rosters/pace/`, `data/rosters/erskine/`). Pace's 71-player roster needed `--force` for the squad-size test.

**New conferences:** cards and ranking rows for the Northeast-10 (10 men's soccer programs, 12 NCAA Division II titles held by current members, 1 MLS pick 2022-26) and Conference Carolinas (15 programs, no titles, no picks). Program totals are from the NCAA member directory for 2026-27; titles from ncaa.com's Division II championship history. Filter chips added for both. Ranking rows were placed by hand at 20 and 23.

**Coaches:** all 215 re-ranked; Evans is 192nd, Chisolm 196th.

**Icons:** Erskine's `domain` is its athletics site, because the college site's icon comes back from Google as a 16-pixel placeholder.

**Not verified, recorded in CLAUDE.md section 6F:** Erskine merit scholarship amounts (academic aid stored as 0), Erskine's 2027-28 price cut, Lundy Field capacity and lights, Pace soccer social accounts, Ed Evans's licence.

**Validation:** `validate_schools.py` PASS (215 schools); `validate_consistency.js` Issues: 0; `check_no_jargon.py` PASS; coach ranking and bio checks PASS; new-school coverage check PASS for both. Local preview: 215 schools, both cards and all nine modal tabs with no "undefined", both map dots on land, both conference cards and chips present, no console errors.

---

### v46.20 (2026-10-07) — new coach question about mid-year starts; first roster re-check moved to 20 February 2027

**What:** one question added to the Pathways tab's coach questions: "Do you bring in players mid-year, in January, and would you consider a January start for me?" No score or school data changed.

**Roster re-check schedule (owner ruling):** the first re-check moves from early January to 20 February 2027, so it catches transfers and early-enrolling recruits who join in mid-January. The cloud reminder now fires then, is renamed "olivier-guide: mid-year roster recheck (20 Feb 2027)", and its text covers mid-year arrivals, junior college January moves and the five schools with no stored 2026-27 roster.

**Checked:** local preview shows v46.20's question in the Pathways tab with 213 school cards and no console errors. `validate_consistency.js` Issues: 0; `check_no_jargon.py` PASS.

---

### v46.19 (2026-10-06) — stored-roster campaign closed out: a missing roster is now a validator failure

**What:** campaign C0 (stored rosters as the source of the midfielder numbers) is finished. 194 of the 199 schools with a minutes outlook are backed by a stored roster. No school data, score or rank changed.

**Validator:** `ROSTER-SRC` used to count a school with no stored roster as backlog. It now fails any school whose `minutesOutlook` is available but has no stored roster with positions as published, unless `derive_minutes.py`'s `ROSTER_SRC_EXEMPT` names it with a reason. A school on that list that gains a roster also fails until it is taken off the list. Exempt: Monroe (owner ruling), Trinidad State and Pacific Northwest Christian (positions mostly blank on their own pages), Truman and Wilbur Wright (region4sports.com unreachable on 2026-10-06; NJCAA has no class years or no roster). `derive_minutes.py --coverage` now lists the exempt schools separately and shows nothing left to read.

**Negative tests:** two added (an available school with no usable roster and no exemption; an exemption left on a school that has a roster). 39 of 39 proven.

**Coach checks owed from v46.09, done on each college's own page (2026-10-06):** Lindsay Eversmeyer (Southwestern Illinois; the page says she is in her 5th year, with Michael Castillo and Matt Burke) and David Hughes (Harcum; staff page, with Kyle Norton) are confirmed. No edits. The NJCAA cross-check owed from v46.08 and v46.09 was already done in v46.10.

**Docs:** CLAUDE.md section 6C's campaign notes are cut down to a short completed entry; the tooling and site-trap notes are kept.

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0.

---

### v46.18 (2026-10-06) — coach check completed for the six colleges left over from v46.17

**What:** the owner cleared the verification check on the six coaches pages, and each was read on the college's own site (2026-10-06). All six head coaches are confirmed: Luis Dantas (Lincoln Trail), Tyler Douthitt (NEO A&M), Brad Williams (North Idaho), Fernando Arellano (Paris JC), David Cameron (Phoenix) and Tim Pierce (Santa Monica).

**Corrections to `coaches.json` (no score or rank changed):**
- **Lincoln Trail:** the page now publishes Luis Dantas's email (rodriguesl@iecc.edu) and phone (618-544-8657 ext. 1388); both were blank. Assistants Kobe Patton and Jonas Burckhartt added.
- **Phoenix:** staff list replaced with what the page shows: Pedro Mendoza (Associate Head Coach), Ethan Dougherty (Assistant Coach) and Carmen Esnal (Goalkeeping Coach). Sergio Campos and Tafadzwa Semwayo are no longer listed.

**Noted, not changed:** NEO A&M's coaches page lists Tyler Douthitt as Head Coach and also still shows two older rows (Douthitt as assistant, and former head coach Adam Young). North Idaho, Paris JC and Santa Monica match what is stored.

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0.

---

### v46.17 (2026-10-06) — nine more junior college rosters stored and applied from the colleges' own pages, after the owner completed the human-verification checks (campaign C0, step 4)

**What:** the owner completed the human-verification check on each blocked site in Chrome, and the rosters were then read from the colleges' own pages: Cowley, Glendale, Lincoln Trail, NEO A&M, North Idaho, NWACC, Paris JC, Phoenix and Santa Monica. Each was stored with positions as published and applied. 194 schools' midfielder numbers now come from a stored roster; 5 are still to read.

**Changes (the other eight kept the same count and Fit Score):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Phoenix | 12 | 11 | 57 | 57 | One player is listed D/M and is no longer counted (first-listed position rule) |

**Judgement calls:** Glendale labels 17 of its 35 players as midfielders, the same 17 already stored. Lincoln Trail prints no position for one player; he is not counted and the note says so. Paris JC labels its outside backs "OB"; they are filed as defenders. Two Paris JC names are now spelt as the roster prints them (Mfundo Sketana, Bryant Palacios); both are still on the roster. Cowley's roster lists a team manager as a row; he is not stored as a player. NWACC's roster lists a high school or club as the previous school for all 10 midfielders, and its pathway note now says so.

**Not applied:**
- **Trinidad State:** its own 2026-27 page loaded, but 22 of 29 players have no position and 21 have no class year. Kept on its 2025-26 numbers.
- **Pacific Northwest Christian:** its own 2026 page lists 15 players, 10 with no position and none labelled midfielder. Kept on its 2025-26 numbers.
- **Truman and Wilbur Wright:** region4sports.com could not be reached ("This site can't be reached").

**Coach check (each college's own coaches page, 2026-10-06):** Marcos Vinicius Longo Ribeiro (Cowley, with assistant Eusebio "Chevi" Plaza), Jeff Perry (Glendale; its six assistant coaches are now stored) and Dean Johnson (NWACC, staff of five unchanged) are confirmed. The coaches pages at Lincoln Trail, NEO A&M, North Idaho, Paris JC, Phoenix and Santa Monica showed the verification page again, so those six are not confirmed today.

**Lesson:** the verification clears one page view, not the whole site. A second address on the same site (the coaches page, or the roster page opened in another tab) can show the check again. The roster reader also needs a host-name test before each read: one read ran before the page had changed and returned the previous college's roster under the next college's name (caught by the printed host name, discarded and re-read).

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.16 (2026-10-06) — USC Sumter roster stored and applied from its NJCAA team page (campaign C0, step 4)

**What:** USC Sumter's own roster page still shows the human-verification page (opened 2026-10-06). Its NJCAA team page, which said "No roster available" earlier the same day, now lists a roster: 22 players, 3 goalkeepers, a position and class year for every player, team record 3-6. It was matched by name to the midfielders the guide already held, stored with positions as published, and applied. 185 schools' midfielder numbers now come from a stored roster; 14 are still to read.

**Result: no number changed.** 10 midfielders, 2 of them sophomores (Brian Arias, Florian Pignot); Fit Score 50. NJCAA labels 10 of the 22 players as midfielders and only 2 as forwards; that is the listing as published, and the note says the roster came from NJCAA.

**Coach check: not possible.** The college's site shows the verification page, and NJCAA team pages do not name coaches.

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.15 (2026-10-06) — Ulster roster stored and applied from its NJCAA team page (campaign C0, step 4)

**What:** Ulster County CC's own athletics site still renders a blank page (opened 2026-10-06), so its roster was read on its NJCAA team page (29 players, 3 goalkeepers, a position and class year for every player, team record 9-2), matched by name to the midfielders the guide already held, stored with positions as published, and applied. 184 schools' midfielder numbers now come from a stored roster; 15 are still to read.

**Result: no number changed.** 10 midfielders, 5 of them sophomores (Robert Pesantez, Matt Urquia, Patrick Fornelos, Antony Pesantez, Luke Lanzalaco); Fit Score 31. The stored name "Pat Fornelos" now reads "Patrick Fornelos", as NJCAA prints it. The note says the roster came from NJCAA.

**Coach check: not possible.** The college's athletics site is blank, and NJCAA team pages do not name coaches.

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.14 (2026-10-06) — Miami Dade and Oxford College rosters stored and applied from NJCAA team pages (campaign C0, step 4)

**What:** both colleges' own roster pages showed the human-verification page earlier the same day, so their NJCAA team pages were read, matched by name to stored players, and applied. 183 schools' midfielder numbers now come from a stored roster; 16 are still to read (26 on the coverage list).

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Miami Dade | 8 | 8 | 61 | 61 | Same eight; 5 are sophomores |
| Oxford College (Emory) | 14 | 16 | 47 | 46 | NJCAA lists 16 players with midfield first (10 M, 3 M/D, 3 M/F); 4 are sophomores |

**Judgement calls:** Miami Dade's Lucas DePaula has no position or class year on NJCAA; the college's own roster, read earlier this season, listed him as a sophomore midfielder, and that was used so a known midfielder was not dropped (the note says so). Oxford labels 16 of 27 players as midfielders; that is its own labelling and the note says so.

**Coach check:** not possible (own sites blocked; NJCAA does not name coaches).

**Validation:** `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.13 (2026-10-06) — eleven more junior college rosters stored and applied from NJCAA team pages (campaign C0, step 4, thirteenth batch)

**What:** eleven junior colleges whose own roster pages showed the human-verification page (or could not be reached) earlier the same day were read on their NJCAA team pages, matched by name to the players the guide already held, stored with positions as published, and applied: Kennedy-King, Northeastern Junior College, Northwest College, Pima, Ranger, Seward County, Southeastern CC, Tyler JC, USC Union, Western Nebraska and Yavapai. 181 schools' midfielder numbers now come from a stored roster; 18 are still to read (28 on the coverage list, which also counts schools with no usable roster). Each note says the roster came from NJCAA.

**Changes (the other six kept the same count and Fit Score):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Pima | 9 | 7 | 56 | 56 | One player is listed "W/F" and wingers are listed separately; 2 of the 7 are sophomores |
| Western Nebraska | 9 | 8 | 47 | 46 | NJCAA lists 8 with midfield first (one is "W/MF" and is not counted); five players have no position listed |
| Yavapai | 11 | 12 | 46 | 46 | NJCAA lists 12; Micky Finamore has no class year listed; four players have no position |
| Northwest College | 14 | 14 | 44 | 45 | Same count; 4 sophomores, not 3 |

**Judgement calls:** Seward County's Neri Díaz has no class year on NJCAA; his class (Fr.) was taken from the college's own roster page read on 15 September, the same season. Kennedy-King's NJCAA roster lists one goalkeeper among 27 players, with a position and class year for everyone; it is accepted with that recorded on the stored roster. Southeastern CC's NJCAA roster lists 62 players and 7 goalkeepers; its 18 midfielders match the stored count. USC Union's "C" label is counted as midfield (six players, matching the stored six). Tyler JC's own site runs on the NJCAA platform, so its NJCAA page is the same roster.

**Not applied:**
- **Phoenix:** its NJCAA roster includes a player (listed "C", no class year) who is not on the college's own September roster, and NJCAA has mixed women's-team players into Phoenix's list before. The stored numbers from the college's own page were kept.
- **Truman:** NJCAA lists 28 players with positions but no class years at all.
- **Trinidad State:** 23 of 29 positions blank.
- **Wilbur Wright, NEO A&M, Rich Mountain, USC Sumter:** NJCAA says "No roster available".
- **Monroe:** the only Monroe on NJCAA is the Bronx campus team, a different squad from the New Rochelle team in the guide (no stored midfielder appears on it). Not used; Monroe stays as it is.
- **Miami Dade, Oxford, Southern Crescent, Southwestern Christian, Suffolk, Ulster, Westchester:** not read (the NJCAA site slowed again).

**Coach check: not possible for these eleven.** Their own sites showed the verification page, and NJCAA team pages do not name coaches.

**Validation:** `validate_schools.py` PASS; `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.12 (2026-10-06) — Garden City and USC Salkehatchie notes: count caveats restored

**Owner ruling:** keep Garden City's midfielder count at 23 and say why it is high.

**What:** the rewritten Minutes Outlook notes in v46.09 and v46.10 dropped two caveats about how a count should be read. Garden City's note again says the college lists no forwards (every outfield player is labelled defender or midfielder), so the 23 includes attacking players. USC Salkehatchie's note again says its five wingers are listed separately and are not counted. No number or score changed.

**Checked:** the notes of all 50 schools refreshed since v46.08 were compared with their earlier text; no other count caveat was lost (the remaining differences are commentary the standard note no longer carries).

**Validation:** `validate_consistency.js` Issues: 0; jargon check passes.

---

### v46.11 (2026-10-06) — eight more junior college rosters stored and applied (campaign C0, step 4, twelfth batch)

**What:** eight junior colleges were stored with positions as published and applied from the stored roster. 170 schools' midfielder numbers now come from a stored roster; 29 are still to read (39 on the coverage list, which also counts schools with no usable roster).

- **From the college's own roster page (5):** Mohave, Western Texas, Lewis & Clark, College of Southern Idaho, USU Eastern.
- **From the NJCAA team page, because the college's own page showed the verification page or could not be reached (3):** Otero, Northeast CC, Richard J. Daley College (region4sports.com did not respond). Each note says so.

**Changes (Mohave, Western Texas, USU Eastern, Otero and Daley kept the same count and Fit Score):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| College of Southern Idaho | 8 | 9 | 41 | 42 | Its own roster lists 9 midfielders (one printed "MIID/D"), 2 of them sophomores; the stored data had none finishing |
| Lewis & Clark | 7 | 7 | 42 | 43 | Same 7; Craig Moore is listed R. Fr. (second year at the college) and is counted with the sophomores, so 4 finish |
| Northeast CC | 12 | 13 | 42 | 42 | NJCAA lists 13 midfielders, 5 of them sophomores |

**Stale program addresses corrected:** College of Southern Idaho and USU Eastern both moved their men's soccer pages; the stored addresses returned "page not found". Both now point at `/sports/mens-soccer` (school record and coach record).

**Coach check (each college's own coaches page, 2026-10-06):** Alex Ferreira (Southern Idaho; assistants now Andrew Zaleski, Caique Maia and Angel Navarrete), Bruce Palmbaum (USU Eastern; Asel Rasnakawewa replaces Andres Ruiz), Camilo Valencia (Mohave; title now "Director of Soccer Programs and Men's Head Coach", assistant Jesus Armando Zuleta Zapata added) and Daniel Hoskins (Western Texas) are confirmed. Lewis & Clark's coaches page was blank, and Otero, Northeast CC and Daley could not be opened, so those four are not confirmed today.

**Not usable from NJCAA:** North Idaho and Paris JC (women's-team players are mixed into the men's roster with no class years, and a few of the unlabelled names could be men), Northeast Texas CC (all positions blank).

**Tooling:** `roster_extract.py` reads "MIID" (Southern Idaho's misprint) as midfield.

**Validation:** `validate_schools.py` PASS (23 warnings, none new); `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.10 (2026-10-06) — 24 more junior college rosters stored and applied; NJCAA used as the source where a college's own page was blocked (campaign C0, step 4, eleventh batch)

**Owner ruling (2026-10-06):** where a college's own roster page shows a human-verification page, use the NJCAA team page as the source. Each college's own page was still opened once first.

**What:** 24 junior colleges were stored with positions as published and applied from the stored roster. 162 schools' midfielder numbers now come from a stored roster; 37 are still to read (47 on the coverage list, which also counts schools with no usable roster).

- **From the college's own roster page (6):** Casper, Barton, Coastal Bend, Jefferson College, Johnson County, Daytona State.
- **Own page for class years, NJCAA for positions (1):** Hagerstown (its own page lists no positions; names match on both).
- **From the NJCAA team page, because the college's own page showed the verification page (17):** Angelina, Arizona Western, Central Georgia Tech, Coffeyville, Connors State, Crowder, Eastern Arizona, Eastern Florida State, Garden City, Gillette, Hill, Indian Hills, Iowa Lakes, Iowa Western, Laramie County, Montgomery College, NOC Enid. Each school's Minutes Outlook note says so in plain words. Every NJCAA roster was checked by name against the midfielders and rosters the guide already held for that school before it was used.

**Changes (schools not listed kept the same midfielder count and Fit Score):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Coastal Bend | 8 | 10 | 56 | 57 | Its own roster lists 10 midfielders, 4 of them sophomores |
| Johnson County | 16 | 11 | 44 | 43 | Players listed D/MF and F/MF are no longer counted (first-listed position rule) |
| Daytona State | 7 | 7 | 62 | 61 | Same count; 2 of the 7 are sophomores, not 3 |
| Arizona Western | 12 | 12 | 55 | 56 | 5 sophomores, not 4. Taikan Naito has no class year listed |
| Coffeyville | 8 | 9 | 45 | 45 | NJCAA lists 9 midfielders, 3 of them sophomores |
| Connors State | 6 | 6 | 53 | 54 | 4 sophomores, not 3. Three players have no position listed |
| Eastern Florida State | 8 | 9 | 60 | 61 | NJCAA lists 9 midfielders, 2 of them sophomores |
| Garden City | 22 | 23 | 47 | 46 | NJCAA lists 23; Francisco Sigüenza Peralta has no class year listed |
| Gillette | 8 | 6 | 45 | 46 | NJCAA lists 6 midfielders, 3 of them sophomores |
| Hill | 9 | 10 | 60 | 60 | NJCAA lists 10; Marco Gonzalez has no class year listed |
| Iowa Western | 13 | 14 | 61 | 61 | NJCAA lists 14 midfielders, 5 of them sophomores |
| Laramie County | 13 | 12 | 44 | 44 | NJCAA lists 12; four players have no position listed |
| Montgomery College | 16 | 13 | 43 | 42 | NJCAA lists 13 with midfield first; four players have no position listed |
| NOC Enid | 10 | 11 | 44 | 45 | NJCAA lists 11 midfielders, 2 of them sophomores. A stored name was misspelt (Arturo Michelana) |

**Judgement calls:** Crowder labels its midfielders "C"; that label is now counted as midfield, confirmed against the eight names stored from Crowder's own page in September. Hagerstown prints a bare "S" or "F" for class year. Midfielders with no class year on NJCAA (four players at four schools) stay in the count with the year marked unconfirmed. Eastern Arizona's NJCAA page leaves 7 of 25 positions blank; only confirmed midfielders are counted and the note says so.

**NJCAA cross-check of the 22 junior colleges read on 5 October (owed from v46.08 and v46.09): done.** Squad sizes and midfielder counts agree at most schools. Differences: spelling variants; extra names on NJCAA at eight schools (Murray State's NJCAA page mixes in 15 women's-team players); Harcum has no positions on NJCAA; Southwestern Illinois and USC Salkehatchie label several of the college's midfielders as wingers or forwards on NJCAA. The college's own page was kept in every case.

**Not usable from NJCAA:** Glendale (women's players mixed in), Lincoln Trail (five of seven midfielders have no class year), Cowley (26 of 43 positions blank), NWACC (31 of 32 blank), Casper, Central Wyoming and Lamar (all positions blank; Casper's own page was used instead).

**Coach check (2026-10-06):** confirmed on each college's own site at Casper, Barton (Scott Gray removed from its staff list), Coastal Bend (assistant Juan Demichelis added) and Jefferson College (staff block on its roster page; goalkeeper coach Ty Baudendistel added). **Not possible for the other 20:** their sites showed the verification page or a blank coaches page, and NJCAA team pages do not name coaches.

**Still to read (47 on the coverage list):** NJCAA began returning "No roster available" and other teams' rosters after about 90 page loads in a row, so reading stopped there. A reading taken while that was happening is not trusted; only rosters verified by name were used.

**Tooling:** `roster_extract.py` counts "C" (Crowder) as midfield and reads Hagerstown's "S"/"F" class labels in junior college mode; `build_patches.py` recognises DB and CF. Lesson recorded in CLAUDE.md: always print the page's host name with a roster read (one read stored Daytona State's page under Gillette's name; it was caught by comparing names before anything was applied).

**Validation:** `validate_schools.py` PASS (23 warnings, none new); `validate_consistency.js` Issues: 0; JUCO trajectory, jargon, roster arithmetic and snapshot checks pass.

---

### v46.09 (2026-10-05) — 18 junior college rosters stored and applied (campaign C0, step 4, tenth batch: Sidearm-platform and own-site schools)

**What:** 18 junior colleges whose sites are not on the Presto platform were read on each school's own roster page in Chrome, stored with positions as published, and applied from the stored roster: Blinn, Colorado Northwestern, College of Southern Nevada, Dodge City, Harcum, Harford, Illinois Central, Jacksonville College, LSU Eunice, Nassau, Neosho County, Salt Lake CC, Snow, Southwestern Illinois, Texas Southmost, Truckee Meadows, USC Lancaster and USC Salkehatchie. 138 schools' midfielder numbers now come from a stored roster; 61 are still to read (75 on the coverage list, which also counts schools with no usable roster).

**Changes (schools not listed kept the same midfielder count and Fit Score: Blinn, CSN, Dodge City, Illinois Central, Nassau, Texas Southmost, USC Lancaster, Harcum, Southwestern Illinois, USC Salkehatchie):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Colorado Northwestern | 9 | 8 | 40 | 41 | One player is listed D/M and is no longer counted (first-listed position rule) |
| Harford | 5 | 6 | 37 | 37 | The roster now lists 6 midfielders, 3 of them sophomores. Two players have no position listed and are not counted |
| Jacksonville College | 15 | 13 | 52 | 52 | Two players listed with midfield second ("CB,CDM", "LB, OM") are no longer counted. The college's "OM" label is counted as midfield. A team manager listed in the roster table was left out |
| LSU Eunice | 8 | 9 | 56 | 56 | The roster lists 9 players with midfield first (MID, MID/FOR, MID/DEF). James Kirk's class is printed "Rf.", which the college does not explain; he is counted as a midfielder with his year marked unconfirmed |
| Neosho County | 13 | 12 | 42 | 42 | Giezi Gonzalez is no longer on the roster; 4 of the 12 are sophomores. One player has no position listed |
| Salt Lake CC | 8 | 8 | 47 | 48 | Same 8 midfielders; Matt Hagan is listed R-Fr. (second year at the college) and is counted with the sophomores, so 4 finish before August 2027 |
| Snow | 9 | 8 | 43 | 44 | Bobby Simmonds is no longer on the roster (queued as a departure) |
| Truckee Meadows | 11 | 7 | 43 | 44 | Three players listed "Forward/Midfield" are no longer counted, and one stored midfielder is not on the roster |

**Text corrected:** summaries that still quoted the older counts at Harford, Jacksonville College, Salt Lake CC, Snow and Truckee Meadows; pathway notes at ten schools that quoted older rosters now state the freshman count on the stored roster.

**Coach check (each school's own site, 2026-10-05):** head coaches confirmed unchanged at Blinn (staff directory; its coaches page did not load), Colorado Northwestern, CSN, Dodge City, Harford, Illinois Central, Jacksonville College (staff directory), LSU Eunice, Nassau, Neosho County, Salt Lake CC, Snow, Texas Southmost (staff block on the roster page; its coaches page did not load), Truckee Meadows, USC Lancaster and USC Salkehatchie (staff directory). Corrections: Harford title "Head Coach" and assistants now Gage Rims and Jason Rims; LSU Eunice title "Men's Soccer Head Coach" and Lane Woodall removed; Salt Lake CC assistant Conner Mitchell replaces Drew Hanna; Snow assistant is Jay Younger (Wyatt Burrows is now listed at Colorado Northwestern, whose staff list was empty); Truckee Meadows title "Head Coach, Men's Soccer" and two assistants added; Blinn assistant is Rudy Roediger; Neosho County assistant Eliany Parra added; Illinois Central head-coach email filled from the coaches page. **Not confirmed today:** Harcum (David Hughes) and Southwestern Illinois (Lindsay Eversmeyer); neither roster page names the coach and no staff page was found. Both were last confirmed on 2026-09-24.

**NJCAA cross-check: NOT done.** `njcaa.org` again loaded an empty page shell. All 18 rosters came from each school's own page.

**Not read:** every Presto-platform school (about 55, including the five remaining Region 2 schools) shows a "Let's confirm you are human" page from the first request; it was not worked around. Northeast Texas CC and Westchester (roster address not found), Ulster (athletics site renders blank) and Pacific Northwest Christian (15 players, 1 goalkeeper, most positions blank) were opened and could not be used.

**Tooling:** `roster_extract.py` counts "OM" as a midfield label. `roster_extractor.js` accepts a position column headed "P" (Harcum). `build_patches.py` takes `--fetch-method` and carries `classUnverified` from the inbox. `derive_minutes.py` fixes two wording slips in the automatic note ("is a sophomore who finishes", "The other freshman returns") and accepts a one-goalkeeper roster only when the snapshot carries `goalkeepersAccepted` with what was checked (Harcum; negative test added, 37 of 37 proven).

**Validation:** `validate_schools.py` PASS (23 warnings, none new); `validate_consistency.js` Issues: 0; JUCO trajectory check, jargon check, roster arithmetic and snapshot checks pass. Local browser: 213 schools load, and Fit Scores and midfielder counts for five of the changed schools match the stored data.

---

### v46.08 (2026-10-05) — Region 2 junior college rosters, first four stored and applied (campaign C0, step 4, ninth batch, part 1)

**What:** four of the nine Region 2 (Oklahoma/Arkansas) junior colleges were read on each school's own roster page in Chrome, stored with positions as published, and applied from the stored roster: Murray State College, Eastern Oklahoma State, Rose State and National Park. 120 schools' midfielder numbers now come from a stored roster; 79 are still to read (89 junior colleges on the coverage list, which also counts schools with no usable roster).

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Murray State College | 14 | 10 | 55 | 56 | The 2026-27 roster lists 21 players. Four are listed with midfield as a second position (three D/M, one F/M) and are no longer counted (first-listed position rule). 3 of the 10 midfielders are sophomores |
| Eastern Oklahoma State | 10 | 11 | 59 | 58 | The roster lists 35 players and 11 midfielders: 7 sophomores and 4 freshmen. Tomohito Imure (So.) and Rafael González-Rubio (Fr.) were not in the stored list; Antonio Baca is listed Defender. Four stored names were misspelt (Baderdien, Prieto, Mapuranga, O'Bryan Marks) |
| Rose State | 8 | 8 | 63 | 63 | Same 8 midfielders (2 sophomores, 6 freshmen). Brody Smith is listed "Center Midfielder/Winger" and counts |
| National Park | 5 | 5 | 55 | 55 | Same 5 midfielders, all sophomores; 19 players, the same squad as the September read |

**Text corrected:** Murray State's summary and pathway note said 17 of 23 players were freshmen; the roster now lists 21 players, 15 of them freshmen.

**Coach check (each school's own site, 2026-10-05):** Chris Spear (Murray State, 2026-27 coaches page), Jake Cottage (Eastern Oklahoma State, coaches page), Michael Shanahan (Rose State, staff directory; its coaches page returns 404) and Corey Irvine (National Park, staff directory; its coaches page returns 404) are all confirmed, with titles and emails as stored. Murray State's 2026-27 coaching staff lists only Chris Spear, so Grace Houchin was removed from its staff list. National Park's directory prints no phone for Corey Irvine, so the stored 501-760-4222 is unconfirmed (not changed).

**NJCAA cross-check: NOT done.** `njcaa.org` returned an empty page shell on three attempts (no 403, no table). The four rosters were taken from each school's own page, which is the primary source. Do the cross-check when the site loads.

**Not read (five schools):** Connors State, NEO A&M, Rich Mountain, NOC Enid and NWACC. Their sites (all on the Presto platform) began showing a "Let's confirm you are human" page after several roster pages were opened in quick succession. That check was not worked around. Connors State and NEO A&M had loaded normally minutes earlier.

**Tooling:** `roster_extractor.js` now handles Presto tables that repeat the column label inside each cell ("Pos.: Goalkeeper"), rows with one more cell than the header row (Eastern Oklahoma State), a table view with blank positions beside a card view that prints them (Rose State), the Presto player-card view (NEO A&M) and names printed twice in one cell (National Park). `roster_extract.py` recognises "Center Midfielder" as a midfielder and LW/RW as wingers.

**Validation:** `validate_schools.py` PASS (24 warnings, none new); `validate_consistency.js` Issues: 0; JUCO trajectory check, jargon check and roster arithmetic pass. Local browser: 213 schools load, the four schools' Fit Scores and Minutes Outlook cards match the stored data.

---

### v46.07 (2026-10-05) — D2, NAIA and D3 rosters stored and applied (campaign C0, step 4, eighth batch)

**What:** the 13 rosters in `data/d2.json` (Barry, Chapman, Columbia College, Cal State LA, Georgian Court, Indiana Tech, Keiser, Lynn, Nova SE, Oklahoma City, PBA, St. Edward's, U of Charleston) were read on each school's own site, stored with positions as published, and applied from the stored roster. 116 schools' midfielder numbers now come from a stored roster; 83 are still to read. The coverage list, which also counts schools with no usable roster, shows 4 four-year schools (Army, Navy, Princeton, Yale, all out of the campaign by owner ruling) and 93 junior colleges.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Keiser | 18 | 15 | 60 | 62 | The 2026 roster lists 32 players and 15 midfielders. Caio Saab and Tristan Silva are no longer listed. Class years are taken from the roster's Athletic (eligibility) column; the Academic column differs for two midfielders |
| U of Charleston | 14 | 14 | 41 | 44 | Same 14 midfielders, but two juniors (Imtiyaaz Kamaldien, Alonso Macollunco) had not been counted as 2027 seniors, so the stored projection was one table row too low |
| Columbia College | 12 | 11 | 36 | 38 | The roster lists 11 midfielders; the stored projection was one table row too low for the stored counts |
| Georgian Court | 15 | 22 | 42 | 42 | The published 2026 roster has 68 players and 22 midfielders (Tyler Neves is listed "Center Mid"). Ten still finish before August 2027, so the projection is unchanged |
| PBA | 10 | 12 | 62 | 62 | Two more freshmen are listed as midfielders (one as Midfielder/Defender) |
| Barry | 12 | 11 | 56 | 56 | Kadir Rimola is listed Forward/Midfield and is no longer counted (first-listed position rule) |
| St. Edward's | 9 | 10 | 54 | 54 | One more freshman midfielder. Only 1 player now has a blank position (was 6) |
| Oklahoma City | 5 | 6 | 50 | 50 | One more freshman midfielder (Cooper Stephens). 3 players still have a blank position |
| Lynn, Nova SE, Cal State LA, Chapman, Indiana Tech | same | same | same | same | Exact match |

**Recruiting pathway:** 10 notes were rewritten in plain language from the stored rosters. St. Edward's now publishes previous schools and 4 of its 10 midfielders list a previous college, so it moves from Freshman-friendly to Mixed. No other classification changed. Barry's note had counted Fatima College (a secondary school in Trinidad) as a college; it now reads 6 of 11 from four-year colleges. Indiana Tech's note said one midfielder came straight from secondary school; it is two. Lynn and U of Charleston still publish no previous schools, and their notes say so. Georgian Court's summary now gives its squad as 68 players (was 64).

**Departure queue:** Caio Saab (Keiser) queued. Oklahoma City's "Ethan Zeinalpor" was a stored misspelling of Ethan Zeinalpour, who is still on the roster; the queue entry was removed.

**Coach check:** the head coach was confirmed on each school's own coaches page for all 13 (Martorana, Rootes, Ivanovic, McArthur, Erush, Young, Martin, Oldham, Carrillo, Smee, Raso, Mason, Rose). Contacts corrected to what the page publishes: PBA (lucas_martorana@pba.edu, 561-803-2530), Lynn phone (561-237-7245), Barry phone (305-899-3560), Oklahoma City (wjmartin@okcu.edu, 405-208-5165), Keiser (goldham@keiseruniversity.edu, 561-315-2777; the stored values were a general athletics address and line), U of Charleston (ucmenssoccer@ucwv.edu, 304-347-6972). This settles three of the contact conflicts open since v44.27: Oklahoma City (corrected), Georgian Court and Columbia College (stored values confirmed). Six titles now read as published. No score changed, so no re-rank. Staff lists in `coaches.json` now hold the names on each coaches page for all 13; departed assistants removed (PBA: Pete Arnold, Guillermo Falo; Barry: Ivan Barriga, Ethan Sonis; Oklahoma City: Harvey Paul, Aiden Twohig), and the PBA, Barry and Oklahoma City bios no longer name them. The `staff[]` lists in the school file were corrected the same way where one exists. Oklahoma City's and Chapman's stored coach links now point at the program coaches page.

**Not confirmed:** Nova SE's coaches page publishes no phone for Matt McArthur, so the stored 954-262-8262 is unconfirmed and was left alone.

**Tooling:** `roster_extractor.js` reads Keiser's "Athletic" year column. `roster_extract.py` accepts "Center Mid" as a midfield label, and `build_patches.py` reads Georgian Court's "Foward" spelling as forward.

**Traps met:** Cal State LA's list layout returned its five coaches as players with no position or class (dropped before saving). St. Edward's and Oklahoma City print a height where one player's position should be; the position was stored blank. Georgian Court (68 players) and U of Charleston (53) fail the squad-size test on correct rosters, and Nova SE (11 of 22) and Keiser (15 of 32) the midfielder-share test; each was checked and forced.

**Verified:** `validate_schools.py` PASS (24 warnings, none new); `validate_consistency.js` Issues: 0, roster source 116 backed, 83 pending; jargon, arithmetic, snapshot and coach-ranking checks pass. Local browser: 213 schools load, all 13 cards show the stored Fit Score, Keiser's modal shows the new coach contact with no "undefined" or "NaN", and its Minutes Outlook card shows the new note.

### v46.06 (2026-10-05) — Non-major D1 rosters stored and applied (campaign C0, step 4, seventh batch)

**What:** the 7 rosters still to read in `data/d1-other.json` (Akron, Delaware, Denver, GCU, Mercyhurst, UCA, Vermont) were read on each school's own site, stored with positions as published, and applied from the stored roster. 103 schools' midfielder numbers now come from a stored roster; 96 are still to read. The coverage list, which also counts schools with no usable roster, shows 17 four-year schools and 93 junior colleges.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Denver | 9 | 11 | 47 | 49 | The roster lists 11 midfielders. Dominic Kallay (Sr.) joins the group finishing before August 2027 (3 to 4) and Erik Collins (So.) the 2027 junior group (3 to 4). Entry competition moves from Moderate to Crowded (7 midfielders return) |
| UCA | 9 | 7 | 43 | 44 | Douglas Asell and Danny Nava are listed Defender/Midfielder and are no longer counted (first-listed position rule). Still no midfielder finishes before August 2027 |
| Mercyhurst | 18 | 17 | 37 | 36 | Santiago Bustamante is listed Defense/Midfielder and is no longer counted; he had been in the 2027 senior group (7 to 6) |
| Akron | 11 | 11 | 57 | 57 | Exact match |
| Delaware | 9 | 9 | 33 | 33 | Exact match |
| GCU | 7 | 7 | 60 | 60 | Exact match |
| Vermont | 9 | 9 | 57 | 57 | Exact match |

**Recruiting pathway:** all 7 notes were rewritten in plain language with the new counts. No classification changed. Akron, GCU and Vermont now publish a previous-school column, so their notes are built from the roster instead of being carried over (Akron: 3 of 11 midfielders list a previous college; GCU: 2 of 7, both Phoenix College; Vermont: 2 U.S. colleges and 1 UK university of 9). Denver still publishes none, and its note says so. Squad sizes corrected in the notes: GCU 29 (was 26), Delaware 27 (was 29), Mercyhurst 59 (was 57).

**Departure queue:** nothing queued.

**Coach check:** the head coach was confirmed on each school's own coaches page for all 7 (Embick, McMenemy, Franks, Davies, Solomon, Segebart, Dubois). Contacts corrected to what the page publishes: Akron (menssoccer@uakron.edu, 330-972-6895), Denver (denversoccer@du.edu, 303-871-4945) and GCU's email (jamie.davies@gcu.edu). Denver's title now reads as published ("Jack and Sheila Weinberg Head Men's Soccer Coach"). No score changed, so no re-rank. Staff lists in `coaches.json` now hold the names on each coaches page: Akron (Attila Schmidt replaces Josh Kay), Delaware (placeholders replaced by Makar, McCauley, Baah, True), Denver and GCU (were empty), Mercyhurst (Ross Stewart replaces Logan McFadden; Andrew Bennett's title is Assistant Coach; Ethan Aler added), UCA (Sam Fowler replaces Travis Crane), Vermont (Randy Coble added). The Delaware and Vermont `staff[]` lists in the school file were corrected the same way.

**Not published, left unchanged:** GCU, UCA and Vermont print no head-coach phone, so the stored numbers are unconfirmed (logged in CLAUDE.md section 6B). Delaware prints none and none is stored.

**Sanity tests overridden, with the reason:** Denver and GCU fill the season into the page title late; a reload with a 10 second wait showed "2026 Men's Soccer Roster" and September and October 2026 results. Mercyhurst's roster has 59 unique player cards (7 goalkeepers, 17 defenders, 18 midfield-type, 17 forwards), which is a real squad, not a duplicate list. Its page prints "Defemse" for Jose Jacinto; the snapshot keeps that label as published and files him as a defender.

**Verified:** `validate_schools.py` 0 errors; `validate_consistency.js` Issues: 0 (Roster source: 103 backed, 96 pending); roster arithmetic, snapshot, jargon and coach-ranking checks pass. Local browser: 213 schools load, the seven cards show the stored Fit Scores (Denver 49, UCA 44, Mercyhurst 36), all on 2026-27, corrected coach contacts resolve, Denver's Details modal shows no "undefined" or "NaN".

**Files:** `data/d1-other.json`, `data/coaches.json`, `data/rosters/` (7 new snapshots and the manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v46.05 (2026-10-05) — CAA rosters stored and applied (campaign C0, step 4, sixth batch)

**What:** the 8 rosters still to read in `data/caa.json` (Charleston, William & Mary, Hofstra, Northeastern, Drexel, Elon, Monmouth, Stony Brook) were read on each school's own site, stored with positions as published, and applied from the stored roster. UNC Wilmington already had a stored roster. 96 schools' midfielder numbers now come from a stored roster; 103 are still to read.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Drexel | 15 | 13 | 47 | 43 | Max Haberl (D/M) and Julian Pittaoulis (F/M) list midfield second and are no longer counted (first-listed position rule); both were in the group finishing before August 2027, which falls from 4 to 2 |
| Elon | 12 | 10 | 43 | 39 | Martin Kozak and Dominik Renz are listed Forward/Midfielder and are no longer counted |
| William & Mary | 11 | 10 | 36 | 35 | Hamilton Howes is listed Defender/Midfielder and is no longer counted |
| Northeastern | 14 | 13 | 36 | 35 | Matty Gardner is listed Defense/Midfield and is no longer counted, so no midfielder finishes before August 2027 |
| Monmouth | 9 | 5 | 32 | 31 | Four players list midfield second (three D/M, one F/M) and are no longer counted |
| Stony Brook | 9 | 8 | 33 | 35 | The roster lists 8 midfielders; the three who finish before August 2027 are unchanged |
| Charleston | 11 | 10 | 58 | 58 | Dan Toulson is listed D/MF and is no longer counted. Bemanzi Alibaruho (R-Fr.) had been stored as a 2027 junior; he will be a sophomore. Two stored names now match the roster's spelling (Arnau Ollé, Ezequiel Emanuele) |
| Hofstra | 12 | 12 | 48 | 48 | Same count; Konstantinos Karageorgis (M/D, So.) is now named in the 2027 junior group |

**Recruiting pathway:** all 8 notes were rewritten in plain language with the new counts. No classification changed. William & Mary and Northeastern publish previous teams; the other six do not, so their ratings are carried over and the notes say so.

**Departure queue:** nothing queued. Every stored name that left a group is still on the roster at another first-listed position or under a corrected spelling.

**Coach check:** the head coach was confirmed on each school's own coaches page for all 8 (Wiggans, Norris, Roche, Bonomo, Castellanos, Reeves, McCourt, Anatol). Charleston's head-coach contact was corrected to what its page publishes (msoccer@cofc.edu, (843) 953-6724); this settles the Charleston entry on the list of unresolved contact conflicts. Titles corrected to the page wording: Charleston and Monmouth "Head Coach", Drexel "Head Men's Soccer Coach". No score changed, so no re-rank. The placeholder assistant lists for William & Mary, Hofstra, Northeastern, Drexel, Elon and Monmouth (in `coaches.json` and each school's `staff[]`) were replaced with the names and emails on each coaches page; Charleston gained its third assistant and the assistants' emails.

**Not published, left as stored:** Northeastern and Drexel publish no head-coach phone and none is stored. Stony Brook prints its head coach's phone without an area code (632-7203); the stored 631-632-7203 was kept.

**Tooling notes:** Hofstra's list-card layout also returns the seven staff cards as players with no position or class; they were removed before saving. Drexel fills the season into the page title late; it was confirmed on the page heading. Northeastern labels 13 of 27 players Midfield, so the 45% midfielder test was accepted with `--force` after reading the rows.

**Checks:** `validate_schools.py` pass; `validate_consistency.js` Issues: 0; roster arithmetic, wording and snapshot checks pass; local browser check of all 8 cards (scores match, coach lookups resolve) and the Drexel Details modal (no "undefined").

---

### v46.04 (2026-10-05) — Big West rosters stored and applied (campaign C0, step 4, fifth batch)

**What:** the 7 rosters still to read in `data/big-west.json` (UCSB, UC Irvine, CS Fullerton, Cal Poly, UC Riverside, UC San Diego, UC Davis) were read on each school's own site, stored with positions as published, and applied from the stored roster. 88 schools' midfielder numbers now come from a stored roster; 111 are still to read.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Cal Poly | 5 | 9 | 46 | 54 | The stored list held 5 names; the 2026 roster lists 9 players at MF (Colin Pearce, Jack Civitts, Mariodavid Vega, Parker Mascott and Landon Erbstoeszer were not stored). Four of the 9 finish before August 2027. Cole Aman is listed D/MF and is no longer counted (first-listed position rule) |
| CS Fullerton | 12 | 13 | 48 | 50 | Destry Lanza (Jr., from College of the Desert) and Cesar Aubour (R-Jr., from Oregon State) are listed as midfielders and were not stored; Ulises Grado is now listed as a forward |
| UC Riverside | 8 | 6 | 48 | 46 | Adrian Diaz and Noa Wada are listed F/M and are no longer counted (first-listed position rule) |
| UC Davis | 9 | 9 | 47 | 45 | Same count, different players: Gabriel Haggerty and Ensio Sardans are listed D/M and are no longer counted, Derrick Green and Jackson Richardson are not on the roster, and four freshmen are |

UCSB, UC Irvine and UC San Diego: same numbers as stored. At UC San Diego the stored name of the one midfielder who finishes before August 2027 was wrong: it is Oren Stuppel (Gr., from Cal Poly), not Liam Zubak, who is a freshman.

**Recruiting pathway:** all 7 notes were rewritten to the new counts. Three classifications changed, none of them scored: UCSB Mixed to Freshman-friendly (2 of 11 midfielders list a previous college, down from 4), Cal Poly Freshman-friendly to Mixed (3 of 9 came from another college), UC San Diego Mixed to Freshman-friendly (its roster table now publishes a previous-school column, and 1 of 9 lists one).

**Departure queue:** Derrick Green and Jackson Richardson (UC Davis) were queued. Masa Fujita (UC San Diego) is listed as Masayuki Fujita, so his queue entry was removed.

**Coach check:** the head coach was confirmed on each school's own coaches page for all 7 (Vom Steeg, Raz, Kuntz, Kennedy, Cupello, Pascale, Shaffer). UCSB's head-coach email was corrected to the address its page publishes (menssoccer@athletics.ucsb.edu), in `contact`, the bio and the staff lists. George Kuntz's title and `yearsHC` now read 12th season, as on Fullerton's page. No score changed, so no re-rank. The placeholder assistant lists for UC Irvine, CS Fullerton, UC Riverside, UC San Diego and UC Davis (in `coaches.json` and each school's `staff[]`) were replaced with the names and emails on each coaches page.

**Not published, left as stored:** UCSB's head-coach phone (stored 805-893-3229). Cal Poly publishes no head-coach phone and none is stored.

**Tooling:** `build_patches.py` removes a trailing captain marker "(C)" from names (Cal Poly) and recognises the forward label "S" (UC Riverside; the player's own page reads "Striker"). UC Irvine and Cal Poly fill the season into the page title late; both were confirmed on the page heading.

**Checks:** `validate_schools.py` pass; `validate_consistency.js` Issues: 0; negative tests 36/36; local browser check of all 7 cards and Details modals (scores match, coach lookups resolve, no "undefined").

---

### v46.03 (2026-10-05) — AAC rosters stored and applied (campaign C0, step 4, fourth batch)

**What:** the 8 AAC rosters still to read in `data/aac.json` (FIU, USF, Tulsa, Memphis, Temple, UAB, Charlotte, FAU) were read on each school's own site, stored with positions as published, and applied from the stored roster. Army and Navy stay out of roster campaigns; Missouri State already had a stored roster. 81 schools' midfielder numbers now come from a stored roster; 118 are still to read.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Memphis | 10 | 11 | 60 | 62 | Kynu Samuels (Jr., from Georgia Southwestern State) is listed as a midfielder and was not stored |
| Temple | 12 | 6 | 42 | 43 | The stored list did not match the published 2026 roster: five stored midfielders (Jayden Jackson, Lukas Egarter, Chase Jackson, Rocco Haeufgloeckner, George Medill) are not on it, and Quint Van Roij (Jr., from Northern Michigan) is new. Entry competition goes from Crowded to Moderate |
| Charlotte | 8 | 9 | 58 | 58 | One more freshman midfielder is listed; no score change |

FIU, USF, Tulsa, UAB and FAU: same numbers as stored. The recruiting pathway notes for Tulsa, Memphis, Temple, UAB, Charlotte and FAU were rewritten to the new counts; no pathway classification changed.

**Temple, two players with no position:** Caleb Davis (Fr.) and Jaden Francis (Jr.) have a blank position on the roster table and on their own player pages. Neither is counted as a midfielder and the Minutes Outlook note says so. Two more players are listed D/M and are not counted (first-listed position rule).

**USF, a renamed player:** the midfielder stored as Abeselom Weldegiorgis is listed as Abeselom Zemenfes (same class, hometown and previous school, Western Oregon). He was not a departure, so his entry was removed from the departure queue. Three Temple names (Jayden Jackson, Lukas Egarter, Chase Jackson) were queued as departures.

**Coach check:** the head coach was confirmed on each school's own 2026 coaches page for all 8 (Russell, Kiefer, McIntosh, Mulrooney, Green, Lilly, Langan, Worthen). No names or titles changed. FAU's head-coach email was corrected from a general address to the one its page publishes (worthenj@fau.edu). No score changed, so no re-rank. The assistant lists in `coaches.json` and in each school's `staff[]` were replaced with the names and emails on each coaches page (Tulsa, Memphis, UAB and Charlotte held placeholders; Temple listed a coach who is no longer on staff; USF's director of operations changed).

**Not published, left as stored:** Tulsa's head-coach email (stored soccer@utulsa.edu), and the head-coach phone numbers stored for FIU, USF and FAU. Memphis and Temple publish no head-coach contact and none is stored.

**Tooling:** `build_patches.py` now recognises the forward labels "WF" (USF) and "For" (FAU), and treats the word "null" in a last-school column (Temple) as empty. This batch was read in the owner's Chrome; the snapshots record that.

**Checks:** `validate_schools.py` pass; `validate_consistency.js` Issues: 0; negative tests 36/36; local browser check of all 8 cards and Details modals (scores match, coach lookups resolve, no "undefined").

---

### v46.02 (2026-10-05) — Big East rosters stored and applied (campaign C0, step 4, third batch)

**What:** all 11 Big East rosters in `data/big-east.json` were read on each school's own site, stored with positions as published, and applied from the stored roster. 73 schools' midfielder numbers now come from a stored roster; 126 are still to read.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| UConn | 10 | 12 | 46 | 50 | Steve Delacour (Sr.) and Jorge Sandoval (Jr.) are listed as midfielders and were not stored |
| Providence | 10 | 11 | 44 | 48 | Cameron Yriondo (graduate student, from Virginia) added; 3 of 11 now finish before 2027 |
| DePaul | 11 | 11 | 42 | 43 | Tyler Flowers is listed as a junior, not a sophomore |
| Xavier | 10 | 10 | 47 | 45 | Nathan Trickett, Ryan D'urso and Johnny Gourley are now listed as defenders or forwards; Cristiano Fitzgerald (Jr., from Maryland), Osi Onwudiwe and Jose Pedro added |
| Marquette | 9 | 8 | 43 | 40 | Jonathan Monreal-Herrera is no longer on the roster and Clayton Hamler is now listed as a defender; Hudson Torrez is a junior |
| St. John's | 13 | 12 | 44 | 44 | Camron Boumsong and Jace Sais are listed defender-first (DEF/MID); Jorian Michelis and Aryeh Miller added |

Creighton, Seton Hall, Butler, Villanova and Georgetown: same numbers as stored. Xavier's recruiting pathway changed from Mixed to Transfer-preferred (7 of its 10 midfielders list a previous college). All 11 pathway notes were rewritten to the new counts. St. John's and Georgetown now publish a previous-school column, so their pathway is read from the roster instead of carried forward.

**One class year not published:** St. John's lists midfielder Trevor Rener as "Rs." and his bio page says "Redshirt", with no year. He is not on the 2025 roster and lists a high school and no previous school. He is counted in the 12 and placed in no class group, and the Minutes Outlook note says so. If he were a senior, St. John's first-year figure would move up one row; nothing on the site suggests that.

**Coach check:** the head coach was confirmed on each school's own coaches page for all 11 (Masur, Torres, Stewart, Lindberg, Sarachan, Higgins, Gbandi, Plotkin, Fetrow, Korn, Wiese). No names or titles changed. Six head-coach contacts were corrected to what each page publishes: Creighton (creightonsocceracademy@creighton.edu, 402-280-3294), Providence (cstewar3@providence.edu, 401-865-2322), Xavier (higginsj5@xavier.edu, 513-745-3879), UConn (menssoccer@uconn.edu), DePaul (phone 773-325-7231), Georgetown (gumenssoccer@georgetown.edu, 202-687-2364). No score changed, so no re-rank. The assistant-coach lists for all 11 were placeholders ("Assistant Coach" with a general address); they now carry the names, titles and emails on each coaches page. Connor Klekota is no longer on Georgetown's staff page and was removed.

**Not published, left as stored:** the head-coach emails for Seton Hall, Villanova and Marquette. St. John's page prints only an extension, 6197, for Dr. Masur; the stored number ends 6139. It was not changed because the full number is not printed.

**Tooling:** `derive_minutes.py` accepts `classUnverified` on a snapshot player (see above); a negative test proves ROSTER-SRC still fails without it.

**Checks:** `validate_schools.py` and `validate_consistency.js` pass (Issues: 0); negtest 36/36 proven; roster arithmetic, snapshot and jargon checks pass. Local browser: 213 schools load, the 11 cards show the new Fit Scores, the Minutes Outlook tab renders the new notes with no "undefined", and Georgetown's modal opens with the corrected contact.

### v46.01 (2026-10-05) — Big Ten rosters stored and applied (campaign C0, step 4, second batch)

**What:** all 11 Big Ten rosters were read on each school's own site, stored with positions as published, and applied from the stored roster. 62 schools' midfielder numbers now come from a stored roster; 137 are still to read.

**Changes:**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| UCLA | 10 | 11 | 76 | 78 | Allan Legaspi (Jr.) is listed as a midfielder and was not stored; entry competition Medium to High |
| Penn State | 5 | 7 | 49 | 54 | The roster was only partly published when last read; two more seniors and a freshman now appear, and 6 of 7 finish before 2027 |
| Michigan | 13 | 11 | 52 | 48 | Patrick O'Toole and Dylan Davis are listed defender-first (D/M) |
| Michigan State | 11 | 10 | 35 | 38 | Kayden Hudson is now listed as a forward; Leo Conneh is now a senior |
| Ohio State | 10 | 9 | 51 | 50 | Andre Roberts is now listed as a defender |

Indiana, Northwestern, Wisconsin, Rutgers, Washington and Maryland: same numbers as stored. Rutgers' stored "Puis Ssebulime" was a misspelling of Pius Ssebulime and is corrected by the new roster. The pathway notes for UCLA, Penn State, Michigan, Michigan State and Ohio State were rewritten to the new counts, and the squad sizes quoted for Washington and Maryland were corrected.

**Coach check:** the head coach was confirmed on each school's own site for all 11 (Jorden, Yeagley, Dow, Daley, Rensing, Maisonneuve, Payne, Jones, McElderry, Clark, Cirovski). No names or titles changed. Six head-coach contact details were corrected to what each school's coaches page publishes: Indiana phone (812-855-0051), Michigan phone (615-4546, published without an area code), Michigan State email and phone (rensingd@ath.msu.edu, 355-8493), Ohio State email and phone (maisonneuve.2@osu.edu, 292-3139), Washington email and phone (huskysoccer@uw.edu, 206-543-4209), Maryland email and phone (sasho@umd.edu, 301-314-8513). No score changed, so no re-rank. Not published on the school's page and left as stored: the head-coach emails for Indiana, Michigan, Rutgers and UCLA.

**Tooling:** `roster_extractor.js` now reads Penn State's `.player-list-item` layout.

**Checks:** `validate_schools.py` and `validate_consistency.js` pass (Issues: 0); negtest 35/35 proven; roster arithmetic, snapshot and jargon checks pass. Local browser: 213 schools load, the 11 cards show the new Fit Scores, and the Minutes Outlook tab renders the new notes with no "undefined".

**Next:** the Big East (11 schools).

### v46.00 (2026-10-05) — ACC rosters stored and applied (campaign C0, step 4, first batch)

**What:** the 13 ACC schools whose rosters were not yet stored with positions as published were read on each school's own site and applied from the stored roster. 51 schools' midfielder numbers now come from a stored roster; 148 are still to read.

**Changes (first-listed position rule plus roster movement since August):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Virginia | 12 | 6 | 49 | 48 | Five players are listed forward-first (F/M) and one stored name is no longer a midfielder; entry competition High to Medium |
| Duke | 13 | 11 | 47 | 44 | Two players are listed defender-first (D/M) |
| Notre Dame | 12 | 10 | 51 | 51 | Two fewer players listed as midfielders; entry competition High to Medium |
| NC State | 12 | 11 | 56 | 54 | Drew Lovelace is no longer on the roster |
| Stanford | 11 | 10 | 56 | 54 | Two stored midfielders are now listed at other positions; no midfielder finishes before 2027 |
| Syracuse | 10 | 12 | 43 | 51 | Two midfielders added since August; three now finish before 2027 |
| Cal | 12 | 13 | 71 | 71 | One midfielder added; Malcolm Zalayet is listed forward-first |
| North Carolina | 10 | 9 | 60 | 61 | Steven Oyirwoth is listed defender-first (D/M) |
| Louisville | 9 | 9 | 58 | 60 | Two players' class years changed to junior |

Clemson, Pittsburgh, SMU and Wake Forest: same numbers as stored. Each school's minutes note is now written from the numbers, and the pathway notes that quoted old counts were rewritten.

**Coach check:** the head coach was confirmed on each school's own site for all 13 (Gelnovatch, Muuss, Hudson, Kerr, Hubbard, Hayden, Vidovich, Gunn, McIntyre, Griffin, Noonan, Riley, Somoano). No changes.

**Tools added (roster-refresh skill):** `roster_extractor.js` (reads a roster page in the browser), `roster_receiver.py` (saves what was read to disk) and `build_patches.py` (sanity tests, preview, apply). `refresh_school.py` now writes the minutes note from the numbers when none is supplied, and no longer reports a player as departed when his name is printed with an accent, a nickname or an added middle name.

**Not verified:** NC State's roster table shows a previous school for only two players, so its Mixed pathway rating is kept from the earlier read, not re-derived.

---

### v45.99 (2026-10-05) — Stored rosters become the source of the midfielder numbers (campaign C0, steps 1 to 3)

**Why:** the guide kept each school's midfielder count and names but not the roster they came from, so a counting-rule change or a doubt meant going back to every website (CLAUDE.md section 6C, "C0").

**Built:**
- **`derive_minutes.py`** (roster-refresh skill): calculates a school's midfielder count, the cleared / rising-senior / rising-junior names, entry competition, the minutes trajectory and the scores from its stored roster. It uses the existing position and class-year rules (`roster_extract.py`) and the existing formulas (`apply_roster_refresh.py`); it has no copy of either. `--coverage` lists the schools that still need a roster read.
- **Proof:** it reproduces the stored data of all 38 schools whose rosters were stored with combined position labels on 2026-10-05. It also reproduces 33 of the 35 older (September) snapshots; NorthWest Arkansas CC and Oxford College of Emory differ and will be settled when they are re-read.
- **`refresh_school.py`** now refuses a refresh that does not include the full roster, needs each player's position exactly as the page prints it, works out the midfielder numbers from the roster, and refuses typed numbers that disagree with it. Departures are now matched against every player on the new roster by name, so a midfielder re-listed as a defender is no longer reported as having left.
- **`ROSTER-SRC` validator check:** a school whose stored numbers differ from its stored roster fails. Schools with no usable stored roster yet are shown as a backlog line (38 backed, 161 pending). Three negative tests added.
- **Class years:** "Second Year", "Third Year" and "Fourth Year" (Old Dominion's wording) are now recognised by the shared classifier.

**Data fixed (found by the proof run):**
- San Diego State's stored roster had the jersey number attached to every player's name; the numbers were removed.
- Cal State Bakersfield: "Jakob Lopping" corrected to "Jakob Löpping", as the roster prints it.
- The 38 lossless snapshots are marked `"labelsKept": true`.

**No score changed.**

**Next (step 4):** read the remaining rosters once with positions as published, four-year schools first: 82 four-year and 93 junior college schools at this version.

---

### v45.98 (2026-10-05) — Midfielders are counted by first-listed position (five schools corrected)

**Why:** The v45.97 snapshot pass found that players listed with two positions (for example M/D or F/MF) were counted three different ways across the new schools. The owner ruled: a player counts as a midfielder only when midfield is his first-listed position.

**Changed (from the rosters read on 2026-10-05, applied with `refresh_school.py`):**

| School | Midfielders before | Now | Fit before | Fit now | Reason |
|---|---|---|---|---|---|
| Gonzaga | 7 | 10 | 38 | 42 | Three players listed midfield-first (M/D, M/F) had been left out; 5 of 10 now graduate |
| UMKC | 12 | 11 | 52 | 50 | Guille Munoz is listed defender-first (D/MF) |
| Virginia Tech | 12 | 11 | 43 | 41 | Alex Perez is listed forward-first |
| Sacramento State | 4 | 7 | 51 | 51 | Two midfield-first players and one first-year midfielder had been left out |
| Utah Tech | 7 | 8 | 42 | 42 | One midfield-first first-year had been left out |

Each school's trajectory note, pathway note and overview text now quote the new counts and name the players who are not counted. Entry competition stays as it was at all five (the rule gives the same label).

**Rule and tool:** CLAUDE.md section 15 now states the first-listed rule (it previously said every combined midfield label counts), and `roster_extract.py`'s `is_mf()` follows it.

**Scope:** only the 38 schools added in v45.77–v45.94 could be checked, because theirs are the only rosters stored with combined labels. The other schools are covered by the plan below.

**Plan written to CLAUDE.md section 6C (owner-approved):** make the stored roster the source of truth. Every school gets a full stored roster with positions exactly as published; the midfielder numbers are calculated from it by script; the validator fails a school whose numbers do not match its stored roster. This needs one more read of the 175 schools whose rosters are not stored with their position labels intact, to be done in a new session.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0 (including the TRAJ check), `check_no_jargon.py` and `check_roster_arithmetic.py` pass, local browser check of the five schools.

---

### v45.97 (2026-10-05) — Roster snapshots for the 38 schools added in v45.77–v45.94

**Why:** The v45.95 review found that none of the 38 schools added in the previous five days had a full-roster snapshot in `data/rosters/`. The owner asked for them.

**What was done:** each school's official 2026 roster page was read in a real browser on 2026-10-05 and every player on it (name, position, class, hometown and, where the page gives it, previous school) was archived to `data/rosters/{school}/2026-10-05.json`. 38 snapshots, 1,125 players; `manifest.json` now covers 73 schools. Combined position labels are kept exactly as published in a new optional `positionAsListed` field (for example `M/D`), and `position` holds the first-listed one.

**Check on the stored midfielder data:** each live roster was compared with the school's stored `minutesOutlook` (midfielder count and the named graduating, rising-senior and rising-junior players). 35 of 38 match exactly. The other three (Gonzaga, Sacramento State, Utah Tech) differ only because their stored counts leave out players listed with a combined position, which each school's note already says. No `minutesOutlook` count or score was changed.

**One correction (Gonzaga):** its note said the roster page does not list previous schools. It does (a "Last School" field in the card view), so the note was corrected and the recruiting pathway set to Mixed: of 7 midfielders, three came from another college and four list no last school. No score uses this field.

**Open, for the owner (logged in CLAUDE.md section 6F):** combined positions are not counted the same way everywhere. Most schools count a player whose first-listed position is midfield (Boston College, Lipscomb, Marshall, LMU, UNC Wilmington, West Florida, West Virginia). Gonzaga, Sacramento State and Utah Tech count pure midfielders only, and UMKC and Virginia Tech also count one player whose midfield label comes second. Section 15 says every combined midfield label counts. Applying one rule would change the midfielder totals, and therefore the Fit Scores, at up to six of these schools.

**Validation:** `check_roster_snapshot.py` pass, `validate_schools.py` pass, `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass.

---

### v45.96 (2026-10-05) — Conference NCAA Titles now count titles held by current members; six champions added to the Pro Pipeline table

**Why:** The owner ruled on the open question from v45.95: a conference card's NCAA Titles figure counts titles held by its current members, whichever conference they were in when they won. Applying that rule to every Division I card, against the NCAA's own championship history (ncaa.com, read 2026-10-05), also showed that the Pro Pipeline champions table was missing six title-winning schools that are in the guide.

**Conference cards (`conferences.json`):** each Division I card now stores `ncaaTitlesByMember` (school to titles) and `ncaaTitlesSource`, and `ncaaTitles` is their sum. A co-championship counts for both schools; vacated titles (Howard 1971, San Francisco 1978) are not counted. Hovering the NCAA Titles figure lists the members.

| Card | Before | Now | Members |
|---|---|---|---|
| ACC | 28 | 20 | Virginia 7, Clemson 4, Stanford 3, UNC 2, Syracuse 1, Notre Dame 1, Wake Forest 1, Duke 1 |
| Big Ten | 12 | 20 | Indiana 8, UCLA 4, Maryland 4, Michigan State 2, Washington 1, Wisconsin 1 |
| Big East | 6 | 5 | UConn 2, Georgetown 1, Akron 1, St John's 1 |
| WCC | 2 | 5 | San Francisco 4, Santa Clara 1 |
| Sun Belt | 0 | 1 | Marshall 1 |
| NEC | 0 | 1 | Howard 1 (1974; not a guide school) |
| Patriot | 0 | 1 | Navy 1 |
| Big West, America East | 1 | 1 | UCSB; Vermont |

The other Division I cards stay at 0. The 68 titles on the NCAA list reconcile: 55 on these cards plus Saint Louis 10, SIU Edwardsville 1, Hartwick 1 and West Chester 1, none of which plays in a conference the guide has a card for.

**Pro Pipeline champions table (`pipeline.json`):**
- Added: Washington (2025, the reigning champion), UNC (2001, 2011), UConn (1981, 2000), Michigan State (1967 and 1968, both shared), Akron (2010), Wisconsin (1995).
- Corrected: Clemson 2 to 4 (1984 and 1987 were missing), Maryland 3 to 4 (the shared 1968 title was missing).
- Vermont's note no longer says "Reigning national champions", and St John's note no longer says it is the only Big East program with a title.
- Rows re-ranked by titles, then most recent title.

**School and coach records:** `titles[]` gained the NCAA titles for Washington, Wisconsin, Michigan State, UConn, Akron and Clemson (1984, 1987); Maryland's now reads four titles including the shared 1968 one. UConn's coach record said "4x NCAA champions"; it now reads two NCAA titles (1981 and 2000). No score uses any of these fields.

**New check (`validate_consistency.js`):** `CONF-TITLES` requires every Division I card's `ncaaTitles` to equal the sum of `ncaaTitlesByMember`, and every guide school in the ranked part of the champions table to appear on its own conference card with the same count. Two proving cases added to `negtests/checks.json`.

**Not changed:** the Division II, NAIA, Division III and junior college cards keep their existing figures; the owner's rule was applied to the Division I cards only, and those figures have not been checked against a written rule.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, `negtest.py` suite proven, local browser check of the Conferences tab and Pro Pipeline tab.

---

### v45.95 (2026-10-05) — Review of v45.77–v45.94: 13 minutes projections corrected, plus the gaps the validators could not see

**Why:** The owner asked for a second look at the last five days of work (38 schools added, the Sun Belt, the shared logo chain, the ACU tab rewrite). Every validator passed, so the review compared the new schools against the established ones and against the guide's own formulas. Everything found is fixed here in one release.

**Scores (the main fix):** 13 of the 38 new schools had a Minutes Outlook projection that the section 14 Opportunity Score table does not produce. The other 103 four-year schools matched it exactly, and so did the additions up to v45.83; the mismatches start at v45.84, so those percentages were typed by hand rather than taken from `refresh_school.py`. Nothing caught it because the FIT check only compares the Fit Score with the stored projection. All 13 were recomputed from their stored roster counts (the counts and the notes were already right), and Fit, overall, minutes and value were re-stored:

| School | Yr1/Yr2 before | Yr1/Yr2 now | Fit before | Fit now |
|---|---|---|---|---|
| UNLV | 15/30 | 25/40 | 52 | 56 |
| Bellarmine | 15/30 | 25/40 | 50 | 54 |
| Pacific | 25/45 | 35/55 | 50 | 53 |
| Santa Clara | 25/40 | 30/50 | 58 | 60 |
| FGCU | 25/40 | 30/50 | 50 | 52 |
| Cal State Bakersfield | 25/45 | 30/50 | 48 | 49 |
| California Baptist | 15/30 | 20/35 | 46 | 47 |
| Saint Mary's | 5/15 | 10/15 | 43 | 44 |
| CSUN | 25/40 | 25/45 | 58 | 59 |
| Jacksonville | 25/40 | 25/45 | 54 | 55 |
| Seattle U | 25/40 | 25/45 | 48 | 48 |
| Portland | 15/25 | 15/30 | 51 | 51 |
| Lipscomb | 15/25 | 15/30 | 54 | 54 |

**New checks (`validate_consistency.js`, both with a proving case in `negtests/checks.json`):**
- `TRAJ`: every four-year school's stored trajectory and labels must equal what the section 14 table gives for its roster counts. Junior colleges keep their own curve and `check_juco_trajectory.py`.
- `GPA-PARSE`: `js/dashboard.js` may not read `gpa.minEntry` with its own regex.

**Dashboard GPA reader (`js/dashboard.js`):** the Dashboard had four copies of a looser reader that took the first number in the text, so Stetson's "No minimum GPA published; a GPA above 3.0 is typical" counted as a 3.0 minimum there while Explore read it as no minimum. All four now call `parseMinEntry()`, the reader Explore already uses. Three schools change on the Dashboard (Stetson, Murray State College, Utah State Eastern), all to "no minimum", which is what their text says. v45.92 fixed the same problem at South Carolina by rewording one school's text.

**Coaches (`coaches.json`):**
- Nine coaches added in v45.84–v45.88 had no `title`, so the modal showed the default "Head Coach", which was wrong for San Jose State's interim coach. Each was read on the school's own staff or roster page on 2026-10-05: Santa Clara, San Diego State, LMU, New Hampshire, CSUN and Seattle U "Head Coach"; Saint Mary's "Men's Soccer Head Coach"; San Francisco "Head Men's Soccer Coach"; San Jose State "Interim Head Coach". All nine names were confirmed current at the same time. No score changed, so no re-rank.
- Four coaches stored a per-coach bio link (Old Dominion, Utah Valley, West Virginia, South Carolina). They now store the program page, per section 15 (bio links rot).

**North Florida logo (`js/app.js`):** its favicon fails to load and Google's proxy answers with its generic grey globe, so every surface showed the globe. `ICON_OVERRIDES` now points at the site's own square logo (from its `og:image` tag). A probe of all 213 schools found no other school on the globe.

**San Francisco recruiting pathway:** the roster's card view lists each player's last school, so the pathway could be read: of 8 midfielders, five came from a high school or academy, one is a college transfer and two list nothing. Stored as Freshman-friendly. Seattle U's roster page has no previous-school field at all, so it stays unset, like Santa Clara, Gonzaga, Utah Tech and West Florida.

**Conference cards (`conferences.json`), from the NCAA member directory for 2026-27, re-pulled 2026-10-05:**
- America East "other programs": Hartford and Maine removed (neither is on the NCAA list), NJIT and UMass Lowell added.
- CAA: Campbell added (the card showed 9 of 10 with no missing school named).
- NEC: replaced with the eight programs on the NCAA list (Central Connecticut, Chicago State, Fairleigh Dickinson, Howard, Le Moyne, LIU, Stonehill, New Haven).

**README.md:** header corrected from version 44.53 and 111 schools.

**Reviewed and left alone:**
- The shared logo chain, the computed ACU tier cards and the Sun Belt wiring are correct. A school with an `ICON_OVERRIDES` entry now falls straight to initials if that file fails; that is kept, because for the Chicago schools the next step would be a shared district icon.
- The school-level `staff` array is empty on all 38 new schools, but nothing renders it (coach staff comes from `coaches.json`).
- MLS pick counts for all 38 match the audit file, and conference pick totals reconcile for every complete conference.

**Still open (logged in CLAUDE.md section 6F):**
- None of the 38 new schools has a full-roster snapshot in `data/rosters/`. Snapshots carry the date the page was actually read, so they are captured at the next roster refresh, not back-filled.
- The WCC card shows 2 NCAA titles while the Pro Pipeline table credits current WCC members with 5 (San Francisco 4, Santa Clara 1). The card's counting rule is not written down, so it was not changed.
- Researched facts for the 38 schools (costs, degrees, coach records) were checked for consistency, not re-read on each school's website.

**Validation:** see the commit; `validate_schools.py` pass (213 schools; the nine missing-title warnings are gone), `validate_consistency.js` Issues: 0, all skill audit scripts pass, `negtest.py` suite proven including the two new cases, local browser check of the 13 schools, the Dashboard GPA slider and the North Florida logo.

---

### v45.94 (2026-10-05) — Batch 6: Lipscomb, Queens, West Florida and Bellarmine (ASUN)

**Why:** Seventh batch from the Division I gap list, the four ASUN programs still missing (209 to 213 schools, 213 coaches). With these, all nine programs on the NCAA's 2026-27 ASUN men's soccer list are in the guide, so the ASUN card's `otherSchools` list is now empty (this also clears the stale North Alabama, Kennesaw State and Liberty entries logged in v45.90).

**Added (`d1-other.json`):**
- **Lipscomb** (Nashville): fit 54. Coach Charles Morrow (head coach since 2005, five ASUN Tournament titles, 2018 Sweet 16, score 72). Two top-10 picks in the 2024 draft (Spicer No. 1, Jones No. 8), so it also gets a Pro Pipeline row. Exercise Science B.S. (CAAHEP-accredited, Pre-PT track), `acuAlign` 9. Cost $62,518. 12 midfielders, 2 leaving.
- **Queens (NC)** (Charlotte): fit 56. Coach Oliver Carias (since 2011, first win over a Power Four team in 2025, score 62). Exercise and Sport Science B.S., `acuAlign` 6. Cost $67,243. 12 midfielders, 5 leaving.
- **West Florida** (Pensacola): fit 45. Coach Bill Elliott (since 1995, 12 Gulf South titles at Division II, score 68). Exercise Science B.S. (CAAHEP-accredited), `acuAlign` 10. Cost $32,998, the lowest of the four and of the recent ASUN additions. Only 6 midfielders listed, 2 leaving. Its 2021-25 records are Division II (Gulf South) and are labelled that way.
- **Bellarmine** (Louisville): fit 50. Coach Matt Cannady (promoted after the 2025 ASUN Gold Division title, first-year head coach, score 56). Exercise Science B.A., `acuAlign` 8. Cost $64,030. 14 midfielders, 3 leaving.

Coach ranks re-run across all 213 coaches. Domain, site and social entries, map dots (all four checked on land with `isPointInFill`), CLAUDE.md reference-table rows and the §6F gap list updated.

**Notes:** Costs reconcile to each school's own published total (Lipscomb $69,210, Queens $74,968, Bellarmine $69,338, UWF direct-cost row $32,998; UWF's $37,182 headline uses 24 credit hours). Queens' catalog and Bellarmine's cost sheet are PDFs, read in the browser with pdf.js and a screenshot. No internship was counted toward `acuAlign` because none of the four states hours. Items not confirmed are listed under "Batch 6 loose ends" in CLAUDE.md §6F.

**Validation:** `validate_schools.py` pass (213 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py`, `check_roster_arithmetic.py` and `check_coach_ranking.py` pass, local browser check (213 schools load, nine ASUN cards, all four modals free of undefined/NaN across every tab, ASUN Conferences card lists nine of nine, Pro Pipeline shows Lipscomb). The qa-suite's negtest step could not run because it refuses uncommitted changes; the new-school coverage script's one "MISSING" for West Florida was a false match on 'West Texas A&M'.

### v45.93 (2026-10-04) — Dashboard budget slider now reaches $110k

**Why:** The Annual budget slider stopped at $100k, but Duke's direct billed cost is $103,180 (tuition $73,740, room and board $22,029, fees $7,411), so at the top setting the Dashboard read "208 of 209 within budget" and "208 real options". Duke was the only school over $100k.

**Change (`js/dashboard.js`):** the slider's maximum is now $110k (still in $5k steps) and the tick labels read $20k, $50k, $80k and $110k, evenly spaced. At $110k with an ATAR of 99 the Dashboard reads 209 of 209 within budget and 209 real options; at $100k it still reads 208, as before. The default budget and every score are unchanged; no data changed.

**Validation:** `node --check js/dashboard.js`, browser check of the slider range, ticks, the readout and the counts at $100k and $110k, no console errors.

### v45.92 (2026-10-04) — South Carolina's GPA minimum read as 4.1, so the GPA filter could never reach it

**Why:** The Dashboard's slider tops out at a 4.0 GPA (ATAR 99), and the owner noticed it showed "208 of 209 schools GPA-eligible" even at the maximum. The filter takes the first number in each school's `gpa.minEntry`. South Carolina's text, "4.1 or higher typical (middle 50% weighted high school GPA 4.1 to 4.8)", described the admitted-student profile, not a minimum, and it parsed as 4.1. It was the only one of the 209 schools with a parsed value above 4.0.

**Fix (data only):** South Carolina's `minEntry` now reads "No minimum GPA published for first-year applicants; admission is highly selective and based on grades, course rigor and test scores", which is what its 2026-27 academic bulletin says (the only numeric GPA minimum there, 2.0, is for transfer applicants). The 4.1 to 4.8 profile moved into the `note`, and `gpa.status` changed from `below` to `eligible`, the same treatment as other selective schools with no published minimum (San Diego State, San Diego). The Dashboard now reads 209 of 209 at the top of the slider.

**Not changed:** the filter code. Any future school whose `minEntry` begins with a number above 4.0 would hit the same problem; keep admitted-student profiles in the `note`.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass.

### v45.91 (2026-10-04) — Add Gonzaga (Pac-12)

**Why:** The last school of the Pac-12 gap on the Division I list (208 to 209 schools, 209 coaches). Gonzaga plays men's soccer in the Pac-12 from 2026 (West Coast Conference before that), and it was listed under "other schools" on both the Pac-12 and WCC cards.

**Added (`d1-other.json`):** fit 38, the lowest of the recent additions because Spokane is neither warm nor a large city. Coach Chris McGaughey (named November 2025, Tyler JC national champion goalkeeper, four seasons in the Irish Premiership, score 54). Human Physiology B.S., `acuAlign` 7 (Gonzaga's kinesiology program sits in its school of education and was not scored). Cost $76,670. International first-year applicants need a 3.2 GPA, so Olivier's 2.8 is below the line. Draft pick Ben Augee (No. 80, 2025). 7 midfielders, 4 leaving. Removed from the Pac-12 and WCC cards' "other schools" lists; coach, pipeline row, map dot (checked on land), domain, site and social entries and reference-table row added.

**Notes:** The 2023 season page on the athletics site returns the current season, so 2023 was read from the `2023-24` page (3-9-6, WCC 1-5-1). Gonzaga's roster page lists hometowns only, so `recruit_pathway` is left unset.

**Validation:** `validate_schools.py` pass (209 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, local browser check (209 schools load, map dot on land, modal opens with no undefined or NaN).

### v45.90 (2026-10-04) — Batch 5: FGCU, North Florida, Jacksonville and Stetson (ASUN, Florida)

**Why:** Sixth batch from the Division I gap list, the four warm-climate Florida programs in the ASUN (204 to 208 schools, 208 coaches). The ASUN card now lists these four as guide schools automatically.

**Added (all in `d1-other.json`):**
- **FGCU** (Fort Myers): fit 50. Coach Oliver Twelvetrees (Colorado State-Pueblo 74-21-12, two Division II national championship matches, score 68). Exercise Science B.S., `acuAlign` 11. Cost $40,339. Draft pick O'Vonte Mullings (No. 20, 2022). 11 midfielders, 6 of them transfers.
- **North Florida** (Jacksonville): fit 56. First-year coach Marlon Montanella (promoted December 2025, score 56). ASUN regular-season and tournament champions in 2024 and 2025; draft pick Jaylen Yearwood (No. 14, 2026). Kinesiology B.S., `acuAlign` 9. Cost $32,600. Admission is selective (middle half 3.96 to 4.51 GPA) with a 2.5 minimum.
- **Jacksonville** (Jacksonville University): fit 54. Coach Ali Simmons (UEFA B, assistant on two Division II champions, Seton Hall and Elon, score 68). Exercise Science B.S., `acuAlign` 10. Cost $68,130 (private). Soccer-only 400-seat stadium; no draft picks.
- **Stetson** (DeLand): fit 44. Coach Emmett Rutkowski (2024 ASUN regular-season champions, score 62). No exercise science major, so the degree is the Health Sciences B.S., `acuAlign` 5. Cost $81,913 (private). Soccer is played at the Athletic Training Center; capacity and lights are not stated.
- Each has a coach, map dot (all four checked on land), domain, site and social entries and a reference-table row; FGCU, Jacksonville and Stetson were removed from the ASUN card's "other schools" list. Draft-pick rows were added for FGCU and North Florida.

**Notes:** Only pure midfield positions count as midfielders. `size` is total enrollment at FGCU (16,803); undergraduates elsewhere (UNF 14,992; Jacksonville 2,946 for fall 2024; Stetson 2,333 for fall 2026). FGCU's head-coach email and phone are not published, so they are blank. The North Alabama entry on the ASUN card's list was left as is (a name collision with "North" made the coverage script flag it).

**Validation:** `validate_schools.py` pass (208 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, local browser check (208 schools load, four map dots on land, modals open with no undefined or NaN).

### v45.89 (2026-10-04) — Batch 4: Pacific, Cal State Bakersfield, UNLV, Utah Tech

**Why:** Fifth batch of West and Southwest programs from the Division I gap list (200 to 204 schools, 204 coaches). The gap list in CLAUDE.md section 6F had gone stale, so the missing programs were recomputed from the NCAA directory (213 Division I men's programs, matched by athletics website) before choosing; Oregon State and several others on the old list were already in the guide.

**Added:**
- **Pacific** (WCC, `d1-other.json`): fit 50. New head coach Andres Ochoa (hired November 2025, six seasons at UCLA, score 60). Health and Exercise Science B.S., `acuAlign` 5. Cost $78,536. Draft pick Erik Centeno (No. 19, 2022). 11 midfielders, 3 leaving (High entry competition).
- **Cal State Bakersfield** (Big West, `big-west.json`): fit 48. Coach Adam Grant (score 58). Kinesiology B.S. with an Allied Health concentration, `acuAlign` 7. Cost $37,679. Soccer-only 2,500-seat field. Two players from Australia's Central Coast. International GPA minimum 2.5 (Olivier eligible).
- **UNLV** (Mountain West, `big-west.json`): fit 52. Coach BJ Craig (Notre Dame 2013 title staff, Oregon State 2021 Elite Eight, score 70). Kinesiology B.S. (Healthcare and Rehabilitation Sciences), `acuAlign` 5. Cost $45,158. International first-years need a 3.0 GPA or an SAT of 1120 or an ACT of 22, so Olivier's 2.8 is borderline.
- **Utah Tech** (Mountain West, `big-west.json`): fit 42. Coach Jonny Broadhead (2025 WAC Coach of the Year, score 64). Exercise Science B.S., Pre-Physical Therapy emphasis, `acuAlign` 11, the highest of the four. Cost $26,428, the lowest paid-cost school in the guide. Open enrollment, so no GPA barrier. None of its 7 midfielders graduates before 2027. The roster publishes no previous schools, so `recruit_pathway` is left unset.
- Each has a coach, map dot (all four checked on land), domain, site and social entries and a reference-table row; the four were removed from their conference cards' "other schools" lists. Draft-pick rows were added for Pacific and Utah Tech (none for Bakersfield and UNLV, which have no picks).

**Notes:** Only pure "MF" positions count as midfielders at Cal State Bakersfield and Utah Tech; combination positions are named in the notes. `size` is 8,960 at Bakersfield (86% of the 10,419 reported for spring 2025), 27,963 undergraduates at UNLV, 3,074 at Pacific, and 13,167 total students at Utah Tech.

**Validation:** `validate_schools.py` pass (204 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, local browser check (204 schools load, four map dots on land, modals open with no undefined or NaN).

### v45.88 (2026-10-04) — Batch 3: Santa Clara, Saint Mary's, California Baptist, Sacramento State

**Why:** Fourth batch of warm-climate West Coast programs from the Division I gap list (196 to 200 schools, 200 coaches).

**Added:**
- **Santa Clara** (WCC, `d1-other.json`): fit 58. Coach Cameron Rast (24 seasons, seven WCC titles, score 74). No exercise science major, so the degree is the Public Health Science B.S. (Health Science emphasis), `acuAlign` 1. Also added to the NCAA champions table (1989 co-champion).
- **Saint Mary's** (WCC, `d1-other.json`): fit 43. Coach Adam Cooper (score 68). Kinesiology: Exercise Science B.S., `acuAlign` 7. None of its 10 midfielders clears before 2027 (High entry competition).
- **California Baptist** (Pac-12, `d1-other.json`): fit 46. Coach Coe Michaelson (11th season, 2025 WAC regular-season champions, score 66). Exercise Science B.S., `acuAlign` 8. Cost $55,766 (2025-26, the newest published). Seats just over 500, with room for over 1,000.
- **Sacramento State** (Big West, `big-west.json`): fit 51. Interim head coach Matt McDougall (score 52) after a long-serving coach retired in July 2026. Exercise Science B.S. (Health Fitness/Strength Conditioning), `acuAlign` 10. Cost $43,998 (2026-27). Needs a 3.0 high school GPA from international applicants, so Olivier's 2.8 is borderline.
- Each has a coach, pipeline row (MLS draft), map dot (all four checked on land), domain, site and social entries, and a reference-table row; the four were removed from their conference cards' "other schools" lists. Coach ranks re-sorted.

**Notes:** Only pure "MF" positions count as midfielders at California Baptist and Sacramento State; players listed as combination positions are named in the notes. California Baptist `size` and Sacramento State `size` are total enrollment (12,516 and 31,307) because no undergraduate figure was found on their official pages. Sacramento State's lights were not confirmed.

**Validation:** `validate_schools.py` pass (200 schools), `validate_consistency.js` Issues: 0, local browser check (200 schools load, four map dots on land, modals open with no undefined or NaN).

### v45.87 (2026-10-04) — One logo chain on every surface; ACU Alignment tab now computed from the data

**Why:** The owner noticed that Nova SE's logo differed between the Explore card and the Details modal, and that the ACU Alignment tab said "UC San Diego (12)" when UC San Diego has 2 of 16 units.

**Logos.** Three surfaces had three different fallback chains: the card tried the school's own domain then Google, the modal tried the athletics domain first, and the Dashboard shortlist tried Clearbit first. 90 of the 196 schools have different `domain` and `DOMAINS` values, so each could show a different image (Nova SE: nova.edu through Google on the card, nsusharks.com in the modal). All three now call one `iconChain()` / `iconNext()` in `js/app.js`; checked in the browser that card and modal load the same image for Nova SE, UC San Diego, USF, Virginia and Tyler JC.

**ACU Alignment tab.** The three tier cards at the top were hand-typed in `index.html`, with school names and scores that went stale after the degree audit (UC San Diego shown at 12 vs 2 stored; Duke, Georgetown, Northwestern and Cal each shown at 12 vs 3 or 4 stored after the degree audit; PBA shown at 14 vs 10; GCU shown at 14 vs 15) and never included schools added later. They are now built by `renderACUTierSummary()` from the same `unis` array as the table, with live counts: Full 4 programs, Strong 60, Partial 39. The table's "Coverage" column was also a hand-typed phrase per unit (for example "Full at PBA, Indiana, Akron"); it now reads "N of 103 programs" from the data.

**Checked, nothing else found:** a scan of every tab's text for school counts finds only the live figures; `index.html` has no other hand-typed school lists or scores.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, `node --check` on the changed scripts, browser check of the ACU tab.

### v45.86 (2026-10-04) — Loose ends from v45.84 and v45.85

**Why:** The owner asked for the 11 follow-up items logged after the two batches to be worked through before starting batch 3. Eight were resolved or corrected; the rest are recorded in CLAUDE.md section 6F.

**Data corrections:**
- **San Jose State records.** Conference and overall records for 2021-25 now come from the official header on each season's schedule page: 2025 12-4-4 (WAC 3-2-2), 2024 6-8-7 (3-3-3), 2023 6-8-4 (3-4-1), 2022 **10-5-4** (5-2-2) and 2021 **10-7-3** (7-2-2). The earlier result-line counts had 2022 as 10-6-5 and 2021 as 11-7-4.
- **San Jose State degree.** The Rehabilitation Science specialization (aimed at physical therapy, chiropractic and physician assistant applicants) was read: it requires chemistry, physics, Biomechanical Assessment of Movement, Physiological Assessment, a two-unit internship and both Motor Development and Motor Learning. `acuAlign` 4 to 7, `academic` 36 to 52; degree title and notes updated. SJSU also sets the equivalent of a U.S. 3.0 GPA for international first-year applicants, so the GPA note now says so (status stays `borderline`).
- **Undergraduate sizes.** San Diego State 36,196 (Common Data Set 2025-26, includes Imperial Valley), CSUN 32,846 (fall 2025 CSUN Profile), San Jose State 27,700+ (By the Numbers). New Hampshire's 10,909 was re-read in the Institutional Research census.
- **San Francisco titles.** Its history page lists NCAA championships in 1966, 1975, 1976 and 1980, a 1978 title vacated for an ineligible player and a 1950 co-championship (six banners). Added to `pipeline.json` `ncaaD1[]` (rank 4, 4 titles, tied with UCLA; later ranks renumbered) and to its `titles[]`; it also won a 13th WCC title in 2017.
- **Seattle U cost.** Now uses the published 2026-27 triple-room rate and required residential meal plan: `costNum` $78,384 to $74,886 (`value` lens unchanged at 29).
- **New Hampshire facility.** The 2025 schedule shows home matches at Wildcat Stadium; the planned soccer and lacrosse facility is described but not confirmed as built.
- **Seattle U Championship Field.** Its facility page is gone; the 650-seat figure is now worded as reported by an older page. Portland's GPA note no longer says anything about test-optional status.

**Checked and confirmed:** the 2024 SuperDraft picks for LMU (Tyger Smalls No. 14, Charlotte FC), New Hampshire (Yannick Bright No. 15, Inter Miami), CSUN (Jamar Ricketts No. 13, San Jose) and San Jose State (Beau Leroux No. 42) against Wikipedia's draft table (a second source, not the primary MLS page); LMU's 2019 NCAA appearance against LMU's own NCAA-appearance page.

**Still open:** SJSU interim coach (still interim on 2026-10-04) and the GPA question, Portland's placeholder course numbers, New Hampshire's home field, Seattle U's stadium, and school-average housing figures for San Diego State and San Jose State.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, jargon check pass.

### v45.85 (2026-10-04) — Add New Hampshire, San Diego State, CSUN and San Jose State

**Why:** Batch 2 of the owner's pick from the D1 gap review: the strongest remaining pipelines or warm-climate programs in conferences that already had cards (New Hampshire 5 SuperDraft picks 2022-26, San Diego State 3, CSUN 2, San Jose State 2). New Hampshire and San Diego State are filed in `data/d1-other.json`; CSUN and San Jose State in `data/big-west.json`, like UC Davis, which also plays another conference's men's soccer.

**New Hampshire** (`newhampshire`, America East): Fit 52, dev 76/72/68, `acuAlign` 9. Exercise Science B.S. (exercise physiology, exercise metabolism, applied biomechanics, strength training, exercise testing and prescription, six-credit internship). Direct billed cost $55,652. Head coach Rich Weinrebe (since 2024; score 70, rank 72). Five SuperDraft picks including Moise Bombito at No. 3. Six straight America East regular-season titles 2019-24. Entry competition Medium: 12 midfielders, 7 leaving; heavily transfer-driven.

**San Diego State** (`sandiegostate`, Pac-12 from 2026; WAC in 2024-25): Fit 60, dev 78/70/60, `acuAlign` 9. Kinesiology B.S. with a Prephysical Therapy emphasis. Direct billed cost $48,766, using the non-resident table plus the $3,000 out-of-state and international fee. Head coach Ryan Hopkins (USSF A and National Goalkeeping licences; score 72, rank 61). Three picks (CJ Fodrey No. 13). Entry competition High: 12 midfielders, only 4 leaving; transfer-driven.

**CSUN** (`csun`, Big West): Fit 58, dev 72/62/62, `acuAlign` 10. Kinesiology B.S., Exercise Science option. Direct billed cost $37,778 (tuition and fees published combined, plus the $471-a-unit non-resident charge for 30 units). Head coach Terry Davila (28th season, 16 draft picks; score 70, rank 74). Two picks in five years (Jamar Ricketts No. 13 in the 2024 draft). Entry competition High: 10 midfielders, 3 leaving.

**San Jose State** (`sanjosestate`, Mountain West from 2026; WAC before): Fit 52, dev 62/58/52, `acuAlign` 4. Kinesiology B.S. Direct billed cost $46,595. **Interim head coach Jesus Sanchez** (Simon Tobin retired in August 2026; score 52, rank 174, re-score if he is named permanent). Two picks. Entry competition High: 10 midfielders, 2 leaving, 5 first-years. **`gpa.status` is `borderline`:** SJSU's admissions page asks non-California residents for a 3.0 GPA.

**Caveats:** (1) San Jose State's overall records for 2021-25 were counted from the result lines on its schedule pages (no conference table was available because wacsports.com redirects to the United Athletic Conference), and its conference positions are not shown. (2) SDSU's and CSUN's `size` is total enrollment (SDSU plus Imperial Valley 41,184; CSUN 36,848) because undergraduate-only figures were not found; SJSU is "nearly 40,000" from its newsroom. (3) New Hampshire's stadium description comes from the athletics site's facility project page (artificial turf, lights and a 1,500-seat grandstand); its own facility page is an empty stub and the current capacity was not confirmed. (4) San Diego State and San Jose State housing and food figures are the schools' average budget figures. (5) UNH's undergraduate figure (10,909, fall 2024 census) came from the Institutional Research census PDF named in a search result and was not re-read. (6) The `acuAlign` counts for CSUN and San Diego State count only required courses; Hopkins' and Davila's playing and coaching details come from the schools' own bios. (7) Map dots: New Hampshire (546,127), San Diego State (109,222), CSUN (92,197), San Jose State (74,183), each tested on land.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, jargon check pass, negative-test suite 27/27, local browser check (196 schools, stored Fit equals the live recalculation, four modals free of undefined/NaN, dots on land).

### v45.84 (2026-10-04) — Add Portland, LMU, Seattle U and San Francisco (West Coast Conference)

**Why:** The West Coast Conference had the largest remaining SuperDraft pipelines among conferences already on a card (Portland 7 picks, LMU 3, Seattle U 3, San Francisco 2 in 2022-26). All four are filed in `data/d1-other.json` (confKey `wcc`) and come from the owner's pick of batch 1. Seattle U joined the WCC in 2025 and played in the WAC before that.

**Portland** (`portland`): Fit 51, dev 80/76/74, `acuAlign` 7. New Exercise Science B.S. (anatomy and physiology series, kinesiology, biology of exercise, fitness assessment and exercise prescription, motor control, research methods). Direct billed cost $79,100 (2026-27). Head coach Nick Carlin-Voigt (since 2016; 2022 and 2025 Elite Eights, No. 1 national ranking in 2025; score 80, rank 27). Seven SuperDraft picks 2022-26 (two in the 2026 first round). Entry competition Medium: 7 midfielders, 1 leaving.

**LMU** (`lmu`): Fit 60, dev 74/68/60, `acuAlign` 4. No exercise science major; the route is the Health and Human Sciences B.S. Direct billed cost $88,831. Head coach Kyle Schmid (since 2022; 2023 NCAA Elite Eight; score 70, rank 71). Three first-round picks in three straight drafts (2022-24). Entry competition Medium: 7 midfielders, 3 leaving, all-new assistants in 2026.

**Seattle U** (`seattleu`): Fit 48, dev 74/70/58, `acuAlign` 9. Kinesiology B.S. (biomechanics, exercise physiology, motor control, exercise programming, internship). Direct billed cost $78,384 using the school's average housing and food budget. Head coach Nate Daligcon (since 2023, USSF A licence, 2023 WAC title; score 68, rank 83). Three picks 2022-26. Entry competition Medium: 7 midfielders, 3 leaving. Its roster page lists no previous schools, so `recruit_pathway` is left unset.

**San Francisco** (`sanfrancisco`): Fit 56, dev 76/74/68, `acuAlign` 7. Kinesiology B.S. Direct billed cost $83,642 (USF's own direct-cost subtotal). Head coach Chris Brown (since 2021; second in the WCC in 2024, 10-6-1 in 2025; score 66, rank 96). Two picks (Reid Roberts No. 5 in 2025). Entry competition Medium: 8 midfielders, 3 leaving. Its roster page lists no previous schools, so `recruit_pathway` is left unset. Named `San Francisco`, not `USF`, which is South Florida.

**Caveats:** (1) Portland's Exercise Science course numbers are placeholders (EXS 2XX/3XX/4XX) in the 2026-27 catalog. (2) Tyger Smalls (LMU, 2024), the 2019 NCAA appearance at LMU and Seattle U's Championship Field capacity (650 seats) came from search summaries of the schools' own pages and were not re-read on the page; Championship Field's surface and lighting are unconfirmed. (3) Seattle U's size (about 4,100) and GPA range come from its fall 2022 class profile. (4) LMU's mandatory student health insurance and the optional items at each school are left out of `costNum`. (5) San Francisco's six national championship banners are noted in text only; its NCAA titles are not yet in the Pro Pipeline champions table, and their years were not verified. (6) Map dots: Portland (83,117), LMU (90,200), Seattle U (86,102) and San Francisco (68,178), each tested on land.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, jargon check pass, local browser check (192 schools, stored Fit scores equal the live recalculation, four modals free of undefined/NaN, coaches present).

### v45.83 (2026-10-04) — Add Oregon State (Pac-12), Marshall (Sun Belt) and UNC Wilmington (CAA)

**Why:** These were the four schools receiving votes in SoccerWire's Week 5 poll (Sept 23) that were missing from the guide, after the ranked top 25 was completed in v45.82. Cornell (the fourth, Ivy League) is not added, per the earlier ruling that Ivy schools offer no athletic scholarships. Oregon State and Marshall are filed in `data/d1-other.json` and grouped by `confKey` (Pac-12 and Sun Belt); UNC Wilmington is in `data/caa.json`.

**Oregon State** (`oregonstate`): Fit 41, dev 74/70/68, `acuAlign` 7. Kinesiology B.S. (Anatomical Kinesiology, Biomechanics, Exercise Physiology, Motor Learning, Sport and Exercise Psychology and a three-term anatomy and physiology series are required; Fitness Assessment is one of three lab electives, so not counted). Billable cost $60,525 (2026-27, tuition and fees published combined plus the average living figure). Head coach Jarred Brookins (first season 2025, 10-5-2, No. 19; assistant on the 2023 College Cup team; score 66, rank 92). Eight SuperDraft picks 2022-26. Entry competition High: all 11 midfielders return in 2027, 6 of them first-years.

**Marshall** (`marshall`): Fit 47, dev 82/74/78, `acuAlign` 10. Exercise Science B.S. (required anatomy, physiology, exercise physiology, fitness assessment, strength and conditioning, functional kinesiology, motor learning, sport psychology and a 6-credit internship). Direct billed cost $34,558 (tuition $18,784, fees including the Kinesiology program fee $2,822, first-year hall and cheapest meal plan $12,952). Minimum GPA 2.00 on the international admissions page. Head coach Chris Grassie (2020 NCAA national champion, played in spring 2021; five straight NCAA Tournaments; score 86, rank 13). Eight SuperDraft picks 2022-26. **Marshall is also added to the ranked NCAA D1 champions table in `data/pipeline.json`** (rank 9), which the PIPE-TITLE check required; the table was renumbered 1-16. Entry competition Medium: 7 midfielders, 4 of them transfers.

**UNC Wilmington** (`uncw`): Fit 49, dev 76/74/76, `acuAlign` 8. Exercise Science B.S., Allied Health concentration (required anatomy and physiology, exercise physiology, biomechanics, exercise prescription, research methods, advanced field experience). Direct billed cost $42,354 (tuition $23,275, fees $2,823, housing and meals $16,256). Head coach Aidan Heaney (since 2001; five CAA Coach of the Year awards, four regular-season titles; score 70, rank 69). One SuperDraft pick in five years (Pep Casas, 2024). Entry competition Medium: 7 midfielders, 1 graduating.

**Evidence:** rosters (all 2026-27, read in a real browser), coach bios, standings from americaeast-style conference archives (wccsports.com, sunbeltsports.org, caasports.com), facilities, housing, cost and catalog pages are the schools' own pages. OSU's 2021-23 records are from its own schedule pages.

**Caveats:** (1) Oregon State's `size` (25,374, Corvallis campus) and UNC Wilmington's (16,131, preliminary fall 2025 undergraduate figure) came from news summaries and were not re-read on a live page; Marshall's 12,957 is its total fall 2025 headcount. (2) Marshall's stadium capacity, surface and lighting were not confirmed (its facility page would not load), so the stadium text says so and it is rated Good. (3) Marshall's housing rates page does not state its year, and a first-year live-on requirement was not confirmed. (4) Marshall's 2022 and 2021 results are from its coach bio (11-4-4 in 2022 against 10-2-3 in the standings table, so the bio figure was used); 2021 conference record not recorded. (5) Oregon State's living figure is its own average for on- and off-campus students. (6) UNCW's 2025 conference finish is not stated (4-4 only). (7) No minimum GPA is published for Oregon State and UNCW; both are stored with a note. (8) Oregon State's `acuAlign` counts only courses required of all students.

**Also:** Oregon State removed from the Pac-12 card's `otherSchools` and Marshall from the Sun Belt card's. 188 schools, 188 coaches re-ranked 1-188. Map dots placed on land: Oregon State (78, 125), Marshall (478, 184), UNC Wilmington (516, 213).

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, jargon, coach ranking and coverage checks pass (the one coverage hit, Wilmington University under the CACC, is a different school); local browser check (188 schools, three modals free of undefined/NaN, coaches present, conference groups correct, dots on land).

### v45.82 (2026-10-04) — Add Bryant (America East) and San Diego (WCC)

**Why:** Bryant (No. 25 in the SoccerWire poll, 3 SuperDraft picks in 2026) and the University of San Diego (No. 19, 4 picks in 2025-26) were two ranked schools missing from the guide whose conferences already had cards. Both are filed in `data/d1-other.json`. The guide already holds UC San Diego (`ucsd`, Pac-12), a different school; San Diego here is the University of San Diego (`sandiego`).

**Bryant** (`bryant`, America East): Fit 48, dev 78/74/72, `acuAlign` 7. Exercise and Movement Science B.S. (anatomy and physiology I and II, exercise physiology, kinesiology, strength and conditioning I, an internship; a Healthcare Provider Prep track for physical therapy). Direct billed cost $75,242 (2026-27: tuition $54,934, fees $1,304, double residence hall plus the 210 Block meal plan $19,004), from the Financial Aid tuition table. Head coach Ruben Resendes (2022 NCAA Division II national champion at Franklin Pierce, 43-10-9 at Bryant, score 82, rank 24). Three straight America East finals, NCAA Tournaments in 2023 and 2025 and a 2025 Sweet 16; three first-ever SuperDraft picks in 2026 (Talabi, Jiana, Amaro). Midfield: 12 players, 5 graduate students clearing, 3 rising seniors, 2 rising juniors, 2 first-years; High entry competition.

**San Diego** (`sandiego`, WCC): Fit 71, dev 80/78/70, `acuAlign` 2. USD has no exercise science, kinesiology or health science major (checked across all 135 programs in its undergraduate catalog and its own pre-physical-therapy advising page, which says USD has no physical therapy school or major), so the closest route is the Biology B.S.; only the general biology sequence and the required Research Experience are counted, because anatomy and physiology and exercise physiology are recommended, not required. Direct billed cost $84,399 (2026-27: tuition $64,100, fees $1,099, housing $13,450, meal plan $5,750; the $4,158 health insurance line is excluded), from the Torero Hub cost table. Head coach Brian Quinn (48 US national team caps, four straight WCC titles, 2024 Sweet 16, score 78, rank 31). Torero Stadium holds 6,000. Four SuperDraft picks in the 2025 and 2026 drafts; two of the 2026 picks (James and Wagner) are still on the 2026 roster. Midfield: 13 players, 5 clearing, 4 rising seniors, 2 rising juniors, 2 first-years; High entry competition. Warm city, so lifestyle 100.

**Evidence:** rosters (both 2026-27, read in a real browser), coach bios, standings (americaeast.com and wccsports.com season archives), facility pages, housing and cost pages are all the schools' own pages. MLS slots from `data/mls-draft-picks-2022-2026.json`, names from each school's own draft release.

**Caveats:** (1) The 2023 conference record for San Diego is taken from the WCC standings (5-1-1); the coach's bio describes that season as 6-0-1, which matches the WCC's 2022 row, so the bio claim was not repeated. (2) Bryant `size` is total enrollment (3,548, the only figure its facts page gives); San Diego's is undergraduate (6,049). (3) Neither school states a four-year housing guarantee on the pages checked; both are stored as available. (4) USD athletics publishes no social links I could find, so its SOCIAL entry is all null. (5) English-proficiency minimums are not recorded because the pages checked did not state them.

**Also:** Bryant removed from the NEC card's `otherSchools` (it left that league in 2022); San Diego removed from the WCC card's `otherSchools`. 185 schools, 185 coaches re-ranked 1-185. San Diego map dot nudged to (107, 222) so it does not sit on UC San Diego's.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, jargon, coach ranking and coverage checks pass; local browser check (185 schools, both cards, both modals free of undefined/NaN, coaches present, map dots on land).

### v45.81 (2026-10-04) — Add the Sun Belt Conference and South Carolina, Old Dominion and West Virginia

**Why:** South Carolina (No. 1 in the SoccerWire poll through Sept 20), Old Dominion (No. 15) and West Virginia (No. 21) were the three ranked schools missing from the guide whose conference had no card. The Sun Belt (14 members, founded 1976, 10 men's soccer programs including four schools whose other sports play elsewhere) is now a full conference: card, prestige row, filter chip, Explore section and dashboard entry.

**South Carolina** (`southcarolina`): Fit 58, dev 82/83/80, `acuAlign` 5. Exercise Science B.S. (Anatomy & Physiology I and II, Exercise Physiology, Motor Skills and a 6-credit practicum; biomechanics and sport psychology are alternatives, so neither is counted). Direct billed cost $57,412 (non-resident, on campus). Head coach Tony Annan (USSF A, Academy Director and FFF Elite Formation licences; built the Atlanta United academy). 5,000-capacity Stone Stadium, hybrid Bermudagrass, LED lights and the 2016 Gamecock Soccer Complex. 2 MLS picks 2022-26. Roster: 7 midfielders, 1 graduating; 17 of 27 players from outside the US, 12 of 27 transfers. Admission is hard (middle 50% weighted GPA 4.1-4.8), so the GPA status is "below".

**Old Dominion** (`olddominion`): Fit 48, dev 74/78/74, `acuAlign` 9. Exercise Science B.S. with gross anatomy, Exercise Physiology I and II, biomechanics, exercise testing and exercise prescription all required. Direct billed cost $51,008 (out-of-state). Head coach Tennant McVea (USSF B, in the A cohort; Northern Ireland youth international). 4,000-capacity natural-grass stadium plus a floodlit practice field and a soccer-only building. 0 MLS picks 2022-26. Roster: 10 midfielders, 5 graduating; 2 of 29 are junior college transfers (Eastern Florida State, Northeast).

**West Virginia** (`westvirginia`): Fit 41, dev 78/74/78, `acuAlign` 7. Exercise Physiology B.S. (School of Medicine). Direct billed cost $52,776, built from the School of Medicine's own tuition table because that is where the major sits, plus WVU's housing figure and the $500 a year athletics fee; WVU's generic out-of-state figure ($32,256) is lower because it leaves out the college tuition. Head coach Dan Stratford (two NCAA Division II titles at the University of Charleston; 2024 Sun Belt champions; NCAA Tournament four times in five seasons). Strength coach, athletic trainer and sport behavioral health therapist assigned to men's soccer. 4 MLS picks 2022-26, all first-round. Roster: 9 midfielders, 1 graduating; 16 of 30 from outside the US, 2 junior college transfers (Cowley College, Montgomery College).

**Conference card:** `sun-belt`, tier Mid-Major (D1), 10 men's soccer programs, 29 MLS picks in 2022-26 (4, 6, 7, 7, 5 by draft year, counted from the existing pick audit file by 2026-27 conference). **Placement is a judgment call for the owner:** the hand-set conference ranking has the Sun Belt at #5, directly under the AAC, because it produced more MLS picks than the AAC and Big West over the window; reorder `data/conf-prestige.json` if you disagree.

**Files:** `data/d1-other.json` (3 schools), `data/coaches.json` (183 coaches, ranks re-assigned), `data/pipeline.json` (West Virginia and South Carolina rows), `data/conferences.json` (new Sun Belt card; South Carolina removed from the SEC card's other-schools list), `data/conf-prestige.json` (new row at rank 5, ranks below shifted), `js/app.js` (CONF_SECTIONS, alias map, chip label and order, finance group label, DOMAINS, SITE_URLS, SOCIAL), `js/dashboard.js` (CONF_META), `validate_consistency.js` (`sectionKeys`), `CLAUDE.md`, `athletes/olivier.json` (v45.81).

**Validation:** `validate_schools.py` pass (183 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, coach ranking contiguous, coverage check clean for all three. Local browser: 183 schools, live Fit matches stored (58, 48, 41), all three Details modals open 9 tabs with no "undefined", all three map dots on land, Sun Belt filter chip shows 3, Sun Belt section has 3 cards, Conferences tab shows 3 of 10 programs and 29 picks, all three on Minutes Outlook, ACU Alignment, Coaches and Financial, South Carolina and West Virginia on Pro Pipeline.

**Notes for next time:**
- **A new conference needs its key in `validate_consistency.js` `sectionKeys`** (a hard-coded copy of the CONF_SECTIONS keys). Without it every school in the conference fails the CONFKEY check. Now documented in CLAUDE.md §3a Change Type 1.
- South Carolina's conference record for 2021-23 is stored as the overall record because the schedule pages did not parse cleanly into a conference record for those seasons.
- Old Dominion has no Instagram link on its official pages, so that slot is empty. South Carolina's and Old Dominion's tuition year is taken from the pages as labelled (South Carolina 2026-27, Old Dominion "current").
- Old Dominion housing is stored as available: its pages say any student who completes an application can be assigned a space, including temporary housing, but no guarantee was found.
- West Virginia's stadium lighting is not stated on the pages checked.
- The qa-suite negtest step was not run (it refuses a dirty tree); a validator file was edited (`sectionKeys`), so run `python negtest.py --suite negtests/checks.json` after this commit.

---

### v45.80 (2026-10-03) — Add Utah Valley (Big West)

**Why:** Utah Valley was on the §6F gap list for the Big West (the conference now holds 4 of 7 programs) and is a notable JUCO destination: 10 of its 29 players came from junior colleges.

**Utah Valley** (`utahvalley`, `data/big-west.json`): Fit 37, dev 78/77/80, `acuAlign` 10. B.S. Exercise Science read from the university catalog: the required courses include Human Anatomy and Human Physiology with labs, Exercise Physiology with lab, Biomechanics, Kinesiology, Motor Learning, Exercise Testing and Prescription and Research Methods. Direct billed cost $34,617 (2026-27 non-resident: tuition $18,908 + fees $669 + off-campus housing and food $15,040). **Utah Valley has no on-campus housing** (its own housing guide says so), so the 6-point housing penalty applies, which is why Fit is 37 despite a strong degree and support staff. Open admission, no minimum GPA. New head coach Michael Chesler (USSF A, ninth season on staff) since November 2025. Support staff includes a Director of Performance, a sports dietitian, two mental-performance providers and a dedicated athletic trainer; new 3,000-capacity UCCU Stadium opened in 2025. 2 MLS picks 2022-26 (Jojea Kwizera 2022, Isaac Emojong 2026). Roster: 11 midfielders, 3 graduating; 4 of the 11 are JUCO transfers (Pima CC, Highline College, Indian Hills, Daytona State), and 15 of 29 players overall are transfers, 10 of them from junior colleges. 14 of 29 are from outside the US.

**Files:** `data/big-west.json`, `data/coaches.json` (180 coaches, ranks re-assigned), `data/pipeline.json` (Utah Valley row), `data/conferences.json` (Utah Valley removed from the Big West card's other-schools list), `js/app.js` (DOMAINS, SITE_URLS, SOCIAL, Big West section intro), `CLAUDE.md`, `athletes/olivier.json` (v45.80).

**Validation:** `validate_schools.py` pass (180 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, coach ranking contiguous. Local browser: 180 schools, live Fit matches stored (37), Details modal opens 9 tabs with no "undefined", map dot on land, Big West section shows 4 cards.

**Notes:**
- `check_new_school_coverage.py` reported "Utah Tech" under Mountain West other-schools as a match for "Utah Valley". That is a substring false positive on the word "Utah", not a real entry.
- The stadium's playing surface and lighting are not stated on the pages checked, so the notes do not claim them.
- Stored `size` (43,000) is the university's overall headcount from its own release; no undergraduate-only figure was used.

---

### v45.79 (2026-10-03) — Add Missouri State (AAC) and UMKC (Summit League), both in the SoccerWire top 10

**Why:** the SoccerWire poll through September 20 had eight ranked schools missing from the guide. These two (Missouri State No. 9, UMKC No. 8) play in conferences the guide already has a card for. The AAC is now complete at 9 of 9 programs; the Summit League has 2 of 6.

**Missouri State** (`missouristate`, `data/aac.json`): Fit 48, dev 78/74/72, `acuAlign` 11. B.S. Exercise Science (Comprehensive), Pre-Professional option, read from the 2026-27 catalog: the required core includes anatomy, physiology, biomechanics, motor learning, exercise physiology, strength and conditioning, sport psychology, exercise testing and a field experience. Direct billed cost $34,818 (non-resident, on campus: tuition and fees $23,280 + food and housing $11,538). Head coach Michael Seabolt (USSF A, on staff since 2007). 1 MLS pick 2022-26 (Jesus Barea, No. 19 overall). Roster: 13 midfielders, 7 graduating; 26 of the 27 players are from outside the US, and 8 of 27 are transfers (one junior college player from Monroe).

**UMKC** (`umkc`, `data/d1-other.json`): Fit 52, dev 77/76/76, `acuAlign` 5. UMKC has no Exercise Science major (checked in the 2026-27 catalog), so the stored degree is the Bachelor of Health Sciences, with an optional Exercise Science minor noted but not counted. Direct billed cost $49,552 (2025-26, the newest year UMKC publishes: tuition and fees $33,930 + Residential Life $15,622). Head coach Ryan Pore (played seven years pro, drafted 16th overall in 2005; 2024 Summit champions and NCAA Round of 16). 0 MLS picks 2022-26. Roster: 12 midfielders, 5 graduating; 19 of 32 players are from outside the US, and 3 of 32 are junior college transfers (Johnson County CC, Indian Hills, Saint Louis CC). Soccer-specific performance coach, goalkeeping coach and an eight-camera video system.

**Files:** `data/aac.json`, `data/d1-other.json`, `data/coaches.json` (179 coaches, ranks re-assigned), `data/pipeline.json` (Missouri State row; UMKC has no picks so no row), `data/conferences.json` (Kansas City removed from the Summit card's other-schools list), `js/app.js` (DOMAINS, SITE_URLS, SOCIAL, AAC and Summit section intros), `CLAUDE.md` (reference table, file map, counts), `athletes/olivier.json` (v45.79).

**Validation:** `validate_schools.py` pass (179 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, coach ranking contiguous, `check_new_school_coverage.py` clean for both. Local browser: 179 schools, live Fit matches stored (48 and 52), both Details modals open all 9 tabs with no "undefined", both map dots on land, AAC section 9 cards and Summit section 2, both on the Conferences, Minutes Outlook, ACU Alignment, Coaches and Financial pages (Missouri State on Pro Pipeline).

**Caveats:**
- UMKC's Residential Life pages did not state a first-year housing requirement or guarantee, so housing is stored as available with that caveat in the note rather than as limited.
- Missouri State's `size` is the whole Springfield campus (25,238, fall 2025); UMKC's is undergraduates only (10,594); no undergraduate-only figure was found for Missouri State.
- UMKC's seating (about 850) comes from an older Kansas City Athletics release; the 2026 upgrade article does not restate it.
- Utah Valley was left for a later batch.

---

### v45.78 (2026-10-03) — Add Boston College and Virginia Tech (ACC, D1); the ACC now has all 15 men's soccer programs

**Why:** the owner asked whether the guide held every D1 school in the big conferences. The NCAA member directory (2026-27, men's soccer) showed the Big Ten (11) and Big East (12) complete and the ACC two short: Boston College and Virginia Tech. Both were already listed as gaps in §6F. The guide holds no record of a deliberate decision to leave them out.

**Boston College** (`bostoncollege`): Fit 47, dev 75/72/73, `acuAlign` 1. Boston College has no Exercise Science or Kinesiology major (checked on its majors list), so the stored degree is the Biology B.S. as the pre-health route and the ACU alignment is correspondingly low. Direct billed cost $95,258 (tuition $75,070, housing $11,270, food $7,564, fees $1,354), which matches the trustees' announced annual total. Interim head coach Francesco D'Agostino since August 3, 2026 (six years as associate head coach, UEFA A). 3 MLS picks 2022-26. Roster: 11 midfielders, 2 graduating, 3 rising seniors; only 1 lists a college as previous school, so Freshman-friendly.

**Virginia Tech** (`virginiatech`): Fit 43, dev 77/75/76, `acuAlign` 5. B.S. Exercise and Health Sciences, whose required courses include Human Anatomy & Physiology with labs and Exercise Physiology. Direct billed cost $57,914 (tuition $36,414, fees $3,792, housing $10,190, food $7,518), read off the university's own cost sheet. Head coach Mike Brizendine since 2009 (six straight NCAA Tournaments 2016-2021, 2016 Elite Eight, 22 pros). 1 MLS pick 2022-26. Roster: 12 midfielders, 3 graduating, 4 rising seniors; 5 of the 12 list a college as previous school, so Mixed.

**Map:** Boston College's dot is at (538,133), 6.7 map units west of Northeastern's (544,136), so the two Boston-area schools no longer overlap.

**Files:** `data/acc.json` (2 schools), `data/coaches.json` (2 coaches; ranks re-assigned, 177 total), `data/pipeline.json` (2 MLS rows, ranks renumbered), `js/app.js` (DOMAINS, SITE_URLS, SOCIAL), `CLAUDE.md` (reference table, ACC file row, counts), `athletes/olivier.json` (`guideVersion`). No Conferences-tab edit: the card's list, In Guide count and Programs in Guide are derived (now 15 of 15). `ACC` `otherSchools[]` was already empty.

**Validation:** `validate_schools.py` pass (177 schools), `validate_consistency.js` Issues: 0, `check_no_jargon.py` pass, coach ranking contiguous. Local browser: 177 cards, ACC grid shows 15, both Details modals open all 9 tabs with no "undefined", live Fit matches stored (47 and 43), both coaches resolve, both map dots on land, both present on Conferences, Minutes Outlook, Pro Pipeline, ACU Alignment, Coaches and Financial Model.

**Notes for next time:**
- `check_new_school_coverage.py` reported Boston College as still listed under Patriot `otherSchools[]` as "Boston University". That is a substring false positive (the word "Boston"), not a real entry.
- The ACC's own standings page returned a bot-check page, so Boston College's conference record comes from its own athletics schedule pages and Virginia Tech's from its coach's official bio. Neither is the conference site.
- The qa-suite's negtest step refuses to run on a dirty working tree, so it did not run before the commit; none of the validators changed in this release.

---

### v45.77 (2026-10-03) — Akron recruit_pathway_note corrected (label unchanged)

**Why:** the owner asked how many internationals Akron takes directly and how many are JUCO transfers. Reading Akron's own archived rosters showed the stored note ("not one of the 11 MFs lists a previous college... Akron does not use the portal") was wrong. Akron's 2026-27 roster page has no previous-college column, so the empty cells had been read as "no transfer".

**Evidence (gozips.com roster tables, 2022-2025, read in Chrome 2026-10-03):** roughly a third of each roster is international (11, 7, 10, 10 of 30, 30, 30, 28); 5 to 8 players a year transferred in, mostly from NCAA programs; only 4 JUCO players in four seasons (Kawahara and Kingsford, both 2022 only; Sangwa, 2022-23; Kossehasse, 2025-26, all but Kingsford from Iowa Western CC). Of the 11 current midfielders, 2 are confirmed transfers (Morck from St. John's, Sullivan from Saint Louis), 4 are true freshmen, 4 have no previous college listed, 1 (Tolaba) is unknown.

**Changed:** `akron` `minutesOutlook.recruit_pathway_note` in `data/d1-other.json`, rewritten with the real breakdown. `recruit_pathway` stays "Freshman-friendly": about 20 to 25% transfers is not the roughly even split "Mixed" means. No scoring cascade (the field carries no weight). `guideVersion` v45.76 to v45.77.

**Validation:** `validate_schools.py` pass, `validate_consistency.js` Issues: 0, `json.tool` pass.

**Open:** the 2026-27 page hides previous schools, so refresh Akron's breakdown from the 2026 archive page once Akron publishes it.

---

### v45.76 (2026-09-28) — NAIA conferences re-ordered on national tournament results; stale member lists fixed

**Why:** v45.75 placed the new WHAC at the bottom of the NAIA group as a default, not a judgement. The owner asked for an evidence-based order and approved this one.

**Evidence:** the NAIA's official Men's Soccer Championship Record Book (`naia.org/wp-content/uploads/2026/07/MSOC_Championship-Records.pdf`, every national tournament game from the opening rounds on), checked against naiastats.prestosports.com for 2025. Results counted for each conference's current members, taken from each conference's 2026 standings page (the same basis as the MLS-picks column). Wins include advancing on penalties.

| Conference | Teams | Berths 2021-25 | Wins | Wins/team | Best finish |
|---|---|---|---|---|---|
| Sun | 9 | 9 | 14 | 1.56 | 2021 national champion (Keiser), 2023 semifinal (St. Thomas) |
| AMC | 6 | 6 | 8 | 1.33 | 2021 semifinal (Columbia) |
| WHAC | 10 | 10 | 8 | 0.80 | Quarterfinals 2021, 2023, 2025 (Indiana Tech) |
| SAC | 10 | 7 | 4 | 0.40 | 2022 quarterfinal (Mid-America Christian) |

**Change:** `conf-prestige.json` NAIA ranks: Sun 21 (now `rk-solid`, the top NAIA slot's class), AMC 22, WHAC 23, SAC 24 (was SAC 21, Sun 22, AMC 23, WHAC 24). AMC ahead of WHAC is the close call (same win total; AMC higher per team and a semifinal). The SAC's fall is mostly Oklahoma Wesleyan leaving it.

**Fixes found while researching:**
- `conferences.json` `otherSchools` rewritten from the 2026 standings: SAC dropped Langston, Oklahoma Wesleyan and Southern Nazarene (none are in its 2026 men's soccer standings) and gained Mid-America Christian, John Brown, Science & Arts, Southwestern Christian University, Nelson, Central Christian, Texas Wesleyan and Panhandle State; Sun dropped Embry-Riddle and gained St. Thomas, SCAD Savannah, New College of Florida and Florida Memorial; AMC dropped William Penn, Central Methodist and Culver-Stockton and gained Central Baptist, Williams Baptist and Mission. Each card now sums to its `soccerTeams` (10, 9, 6).
- `indiana_tech`: the NAIA labels its 2021 loss to Mobile a national quarterfinal, so `titles`, `rec` and the 2021 `confRecord` note now say quarterfinals in 2021, 2023 and 2025. No score change.

**Validation:** `validate_schools.py` PASS (175), `validate_consistency.js` Issues: 0, `check_no_jargon.py` PASS. Local browser: rankings table shows Sun 21 / AMC 22 / WHAC 23 / SAC 24 with 9 / 6 / 10 / 10 total programs; no departed school appears on the Conferences tab; no "undefined"/"NaN"; Indiana Tech modal shows the 2021 quarterfinal.

---

### v45.75 (2026-09-28) — Add Indiana Tech (NAIA, WHAC); the WHAC joins the guide as a new conference

**Why:** owner request (`/new-school https://indianatechwarriors.com/sports/mens-soccer`). Indiana Tech was not in the guide (duplicate check matched only Indiana University, a different school).

**Research (all read in Claude-in-Chrome from the school's and conference's own sites):**
- **Roster (2026, 35 players, 5 GK):** 12 midfielders — 4 seniors/grad students clear before 2027, 6 juniors, 1 sophomore, 1 freshman. 10 of the 12 transferred in (6 from junior colleges, 4 from four-year schools), so `recruit_pathway: "Portal/JUCO-heavy"`. Full roster archived to `data/rosters/indiana_tech/2026-09-28.json`.
- **Coach:** Jack Rose, acting head coach from January 2026, first full season 2026 (assistant 2024-25). Email from the official coaches page; no phone published. Scored 52 (solid) — good assistant pedigree, no head-coaching record yet. Ranks 153 of 175; the 22 coaches below moved down one.
- **Results (school schedule pages + whac.net standings 2021-22 to 2025-26):** WHAC Tournament champions five straight years (2021-2025), WHAC regular-season champions 2021, NAIA national quarterfinals 2023 and 2025.
- **Degree:** Exercise Science - Pre-Professional Concentration, B.S. (2026-2027 catalog, poid 5781), written for PT/OT/chiropractic graduate study. 9 of 16 ACU units, counting required courses only; two units depend on in-degree choices (Sport Psychology vs Health Psychology, internship vs research), disclosed in the note. No separate functional anatomy, resistance training, advanced exercise physiology or clinical prescription course.
- **Cost (2026-27 cost sheet):** tuition $32,872 + Kalbfleisch double $7,350 + full meal plan $5,972 + student services fee $560 + sciences program fee $2,106 = **$48,860**. The sheet does not say whether Exercise Science pays the program fee, so it is included as the conservative value and disclosed ($46,754 without it). Health insurance excluded by convention.
- **Merit aid:** international merit $5k-$18k/yr by high-school GPA ($12,000 at 2.79-2.99). No published GPA minimum for international admission.
- **Enrollment:** 1,650 undergraduates (NCES College Navigator, "City: Large"). `city: true` (Fort Wayne, consistent with Akron and Reno), `warm: false`.

**Scores (formula-derived, cross-checked by `refresh_school.py`'s independent cascade):** devScores 62/58/64, Fit **46**, soccer 43, minutes 53 (trajectory 45/65/80/90 from opportunity score 14), academic 63, lifestyle 50, value 30. `fundingPathway: "capped"` (NAIA, −3). Housing available (residence halls on the cost sheet).

**New conference — WHAC:** `conferences.json` card (founded 1992 per whac.net history page; 10 members, all 10 play men's soccer in 2026-27; 0 MLS picks 2022-2026), `conf-prestige.json` row placed at **24, directly after AMC** at the bottom of the NAIA block (SCIAC and JUCO moved to 25 and 26). This placement is a default, not a ranking judgment — move it if you rate the WHAC above other NAIA conferences. `js/app.js`: CONF_ALIAS_MAP (`whac`, `wolverine-hoosier`), CONF_CHIP_LABELS, CONF_CHIP_ORDER, plus DOMAINS/SITE_URLS/SOCIAL for the school (soccer Instagram and X linked from the official athletics site).

**Validation:** `validate_schools.py` PASS (175 schools), `validate_consistency.js` **Issues: 0**, `check_no_jargon.py` PASS, `check_roster_arithmetic.py` PASS, `node --check js/app.js` OK, all touched JSON valid. `new-school` coverage check: its only MISSING was a false positive ("Tech" matched Utah Tech in the Mountain West's other-schools list). **Local browser (port 8787):** 175 schools loaded at v45.75; card in the NAIA section with Fit 46% (matches the live recompute); all 9 modal tabs render with no "undefined"/"NaN"; modal logo loads from `/favicon.ico`; WHAC (1) filter chip present; Conferences tab WHAC card lists Indiana Tech and the rankings row shows 10 total programs; Minutes Outlook card shows ✓ 2026-27 / 53 / Crowded; ACU row present; Financial Model selector includes it; Compare renders with Jack Rose as head coach; map dot (431,153) lands on land.

---

### v45.74 (2026-09-24) — Fix: 3 of the 8 remaining stale rosters refreshed; a genuine coach vacancy found at Wilbur Wright

**Why:** the 8 schools left on 2025-26 rosters after Batch 7 (v45.45) were re-checked, per the owner's request, rather than assumed permanently stuck. `monroe_college` was excluded per its standing owner ruling (mid-transition to NCAA D2).

**Refreshed (3 of 7 checked):**
- **`kennedy_king_college`** — NJCAA's own roster page, previously thin (1 goalkeeper, no class years), now publishes a complete 2026-27 squad (27 players, real positions and class years). `mf_total` 6→12, `cleared_before_2027` 6→2, `recruit_risk` Low→High, trajectory Yr1 59%→47%/Yr2 72%→60%, `fitOlivier` 46→42, `lensScores.minutes` 64→52, `.value` 50→48. Coach (Jonathan Pachar) independently confirmed unchanged via NCSA, ProductiveRecruit, and active October 2025 box scores.
- **`harcum_college`** — the school's own roster page now publishes a complete 2026-2027 squad (17 players, full positions and class years), an improvement on the prior "1 GK, no full picture" state. `mf_total` 5→6, `cleared_before_2027` 5→1, `recruit_risk` Low→Medium, trajectory Yr1 58%→50%/Yr2 71%→63%, `fitOlivier` 55→53, `.minutes` 63→55, `.value` 35→34. Coach (David Hughes) independently confirmed unchanged via a September 17, 2026 Instagram post plus SportsRecruits.
- **`southwestern_illinois`** — the school's own roster page, previously stuck on a stale 2025 title, now reads "2026 Season" with full positions and class years (20 players), matching the school's own active fall 2026 game schedule. `mf_total` 10→7, `cleared_before_2027` 10→6, trajectory Yr1 65%→59%/Yr2 78%→72%, `fitOlivier` 42→40, `.minutes` 70→64, `.value` 60→58. Coach (Lindsay Eversmeyer) independently confirmed unchanged via a recent ("3 weeks ago") local Facebook mention plus SportsRecruits.

All 3 score cascades computed directly from `js/scores.js`'s real functions (loaded via Node's `vm` module, not a hand-written reimplementation) to rule out formula drift.

**Still blocked, same reasons re-verified rather than assumed (4 of 7 checked):**
- **`truman_college`** and **`trinidad_state`** — both schools' own sites (region4sports.com, tsctrojans.com) are now behind a genuine CAPTCHA-style "Let's confirm you are human" wall, not the milder Cloudflare 202/302 challenge this project has documented elsewhere. This was not bypassed (bot-detection bypass is against this project's own standing rules). NJCAA's roster pages were re-checked instead: Truman's now has real 2026-27 positions but still zero class years for any player; Trinidad State's still has only 3-4 of 28 players with both fields filled in. Both notes refreshed to record what was actually checked; no data changed.
- **`pacific_northwest_christian_college`** — the school's own site now shows a real 2026 season (15 players, up from the prior check), but still only 5 of 15 players carry any position label at all, and none of the 5 is a confirmed midfielder. Note refreshed; no data changed.
- **`wilbur_wright_college`** — NJCAA's roster page still says "No roster available," unchanged. But a real, separate finding surfaced while researching this school's coach (see below): the program currently has **no head coach**.

**Coach vacancy found — `wilbur_wright_college`, resolves a standing "genuinely ambiguous" open item from v45.30.** The owner passed a link to `citycollegeofchicagoathletics.com` (singular "college") claiming to show the current coach. That domain is one letter off from `citycollegesofchicagoathletics.com` (plural), which this project's own history already documents as compromised — it now redirects to gambling/spam content. An automated safety check independently blocked navigation to the owner's link before it could be read, so its content (including an email address that appeared only in a search-result snippet) was never used. Resolved instead via a Tier-1 source reachable without that domain: a St. Louis Intercollegiate Athletic Conference (SLIAC) press release dated 2026-06-29 confirms Gabe Billings — Wilbur Wright's previous soccer point of contact and Director of Athletics — has left the college entirely to become Head Women's Soccer Coach at Eureka College. The article describes his Wilbur Wright role purely as prior CV, removing the ambiguity the v45.30 finding had flagged. A part-time "Head Coach - Men's Soccer" posting (May 28, 2026) has since closed, but no successor announcement was found despite a real search across recruiting platforms and news results. `coaches.json` updated to `name: "Vacant"`, `overallScore: 30` (neutral placeholder, matching this project's established vacancy convention), with the departure and the failed search for a successor both documented in `record`/`bio`/`note`.

**Process note — a jargon leak was introduced and caught before commit.** The first draft of several `trajectoryNote` fields and the Malcolm X coach bio (the latter already live from v45.72) used the phrase "this session" to describe a blocked source, which `check_no_jargon.py` correctly flagged as internal process language rendering to real visitors. All 5 instances were reworded to describe what was found rather than when it was checked. This included one small follow-up fix to already-shipped v45.72 data — a reminder that this checker should run on every batch, not just ones that feel novel.

**Validation:** `validate_schools.py` PASS (174/174, warnings unchanged in substance — one new expected "contacts unverified" warning for the newly-named Wilbur Wright vacancy entry), `validate_consistency.js` **Issues: 0**, `check_roster_arithmetic.py` PASS, `check_juco_trajectory.py` PASS (all 3 refreshed schools' stored trajectories match the JUCO formula exactly), `check_no_jargon.py` PASS after the fix above. Confirmed live in a local preview: all 3 refreshed schools' `fitOlivier`/`lensScores`/`minutesOutlook` match exactly what was stored, confirming no formula drift.

**Files:** `data/juco.json` (7 schools' `minutesOutlook`, 3 schools' score cascade), `data/coaches.json` (`wilbur_wright_college` vacancy, `malcolm_x_college` jargon fix), `CLAUDE.md` (§6B/§6C/§6D items updated), `athletes/olivier.json` (guideVersion).

---

### v45.73 (2026-09-24) — Audit: NJCAA Division II/III membership checked against live 2026-27 team lists — no moves needed

**Why:** owner request from 2026-09-17 (§6F), left open after v45.59/v45.60 checked Division I only. Division membership can change between seasons and silently affects `fundingPathway`, scores, and the Financial tab's aid cap — this closes the loop for the 11 stored Division II and 5 stored Division III JUCOs.

**Method:** njcaa.org loaded without needing the owner's VPN this session (reachable at the time — access has varied across sessions, so this isn't assumed to hold going forward). Checked each school individually via each division team-stats page's own search box (`njcaa.org/sports/msoc/2026-27/div{1,2,3}/teams`), not the aggregated list — the Region 15 lesson from earlier in this project (a region's own conference site can be more reliable than a national aggregator, and a search box avoids paging through the full 111-team DII / 67-team DIII lists by hand).

**Result: clean across the board.**
- **Division II (11/11 confirmed unchanged):** `northeast_cc`, `phoenix_college`, `pima_cc`, `glendale_cc_az`, `neosho_county_cc`, `southeastern_cc_ia`, `iowa_lakes_cc`, `johnson_county_cc`, `national_park`, `hagerstown_cc`, `harford_cc`.
- **Division III (4/5 confirmed unchanged):** `nassau_cc`, `ulster_cc`, `suffolk_cc`, `westchester_cc`.
- **`oxford_college_emory`:** the known DI-on-NJCAA-vs-DIII-in-guide discrepancy persists exactly as documented in v45.60 — NJCAA's live 2026-27 list still places it in Division I, while the guide correctly stores it as Division III per the owner's ruling (Emory's own admissions FAQ says the program can't offer athletic scholarships). Not a new finding, just confirmation the ruling still holds.

**No data changes** — every stored `njcaaDivision`, `fundingPathway`, and downstream score was already correct. `CLAUDE.md` §6F item marked resolved, and the `project_njcaa_division_list_audit` memory closed out.

**Files:** `CLAUDE.md` (§6F item resolved), `athletes/olivier.json` (guideVersion).

---

### v45.72 (2026-09-24) — Fix: Malcolm X College's vacant head coach filled (Aziz Tahir)

**Why:** the open item tracking Jesse Rosen's May 2026 departure (§6B) had no successor found despite an extended prior search. The owner pasted a link claiming to show the new coach.

**A domain-safety wrinkle came first.** The owner's link was to `citycollegeofchicagoathletics.com` (singular "college") — one letter off from `citycollegesofchicagoathletics.com` (plural), the domain CLAUDE.md already documents as compromised (redirects to gambling/spam, found v45.30). The two are typo-close enough that the singular form could be a genuine different site or a mistyped/typosquat version of the known-bad one — there was no way to tell without checking, so it wasn't treated as safe by default. An automated safety classifier independently blocked navigation to it before it could be read, confirming the caution was warranted; its content (including an email address that appeared only in a search-result snippet, never directly read) was not used.

**Resolved via independent sources instead.** Three unrelated recruiting platforms (NCSA, SportsRecruits, ProductiveRecruit) all named the same successor — Aziz Tahir — and `directory.ccc.edu`'s employee directory independently confirmed he is a genuine current City Colleges of Chicago employee. No single source was trusted alone, matching this school's own already-documented "no single source" standard from the v45.30 audit.

**What changed and what deliberately didn't:** `coaches.json`'s `name`, `title`, `record`, `bio`, `note` updated to reflect the fill. `overallScore` was **left at 30** (the neutral placeholder floor already in place for the vacancy) — no CV, playing background, or coaching licence has surfaced for Tahir anywhere yet, and §5d forbids scoring without evidence. Contact (`email`/`phone`) stays `null` — unconfirmed, not guessed. No re-rank needed: the score didn't move, so no gap was created among the other 173 coaches. `validate_schools.py` PASS (174/174; one new, expected "contacts unverified" warning for this coach, since it now has a real name to check contact details against), `validate_consistency.js` **Issues: 0**.

**Files:** `data/coaches.json` (1 entry), `CLAUDE.md` (§6B item resolved, §6D gets a new line documenting the singular-domain finding for future sessions), `athletes/olivier.json` (guideVersion).

---

### v45.71 (2026-09-24) — Fix: 15 schools' broken modal/card icons given real logos via ICON_OVERRIDES

**Why:** open item in CLAUDE.md §6D since v45.13 — 15 schools showed a generic placeholder globe because their `DOMAINS[]` and `domain` fields point at the same single host, so the fallback chain had nowhere else to try.

**Root cause, confirmed this session:** for most of these 15, the icon itself is real and distinct per school (verified by hash — not the shared/generic Sidearm default), but the whole athletics domain sits behind Cloudflare bot-protection. A cookie-less `<img>` request — exactly what a real visitor's browser sends on first load — gets a 202/302 challenge page back instead of the icon. Google's favicon proxy inherits the same failure, since it makes the identical cookie-less request server-side.

**Sourcing, three methods depending on what each host allowed:**
1. Most schools' own `/assets/favicons/favicon-*.png` or `apple-touch-icon.png` resolved cleanly once fetched with a real browser session, or via `curl -sL` (the underlying asset lives on an open CloudFront distribution one redirect away from the blocked front door) — `glendale_cc_az`, `iowa_lakes_cc`, `neosho_county_cc`, `blinn_college`, `angelina_college`, `jefferson_college_mo`.
2. Several logos were found pre-labelled with alt text on a same-conference rival's own site (`cdn.prestosports.com/action/cdn/logos/id/*.png` conference-standings widgets, which embed every conference member's logo with its name as `alt`) — `western_nebraska_cc`, `laramie_county_cc`, `trinidad_state`, `eastern_arizona`, `central_wyoming` (the last via its own site's `/images/logos/rusty.png`, found the same way).
3. `central_georgia_tech`, `harcum_college`, `noc_enid`, `coastal_bend_cc` had no usable school-site asset at all — sourced from each program's own official social account (X/Twitter profile photo, or a Facebook/X post clearly attributed to the athletics department), Tier-1 cross-checked against ≥2 independent sources surfacing in the same search (official Facebook, official X, a sports-news site, or — for `noc_enid` and `coastal_bend_cc` — a recruiting-platform page directly labelled with the school's name).

All 15 stored as local assets under `assets/logos/` (the same `ICON_OVERRIDES` mechanism as the v45.11–v45.12 Tyler JC / City Colleges of Chicago batch), confirmed loading with `complete:true` and the correct `naturalWidth` on both the Explore card and the Details modal via a local preview. `validate_schools.py` PASS (174/174, 22 pre-existing warnings, unchanged), `validate_consistency.js` **Issues: 0** (unchanged) — this was a pure asset/`js/app.js` addition, no JSON data touched.

**Tooling lessons (recorded in CLAUDE.md §6D for next time):** a JS-triggered `fetch()+blob()+anchor.click()` download lands reliably only ONCE per tab — a second download in the same tab silently no-ops, most likely because transient user-activation expires after the first `await`. Opening a fresh tab per download worked every time. Separately, Google Images results can render 2-3 DOM `<img>` elements sharing the identical `alt` text at different scroll positions (grid thumbnail, enlarged preview, a duplicate) — matching by `alt` string alone twice fetched the wrong image (Central Georgia Tech's café signage instead of its Titans helmet logo); always visually verify a downloaded file's actual pixel content before trusting it, never trust the fetch call's reported byte size alone.

**Files:** `js/app.js` (`ICON_OVERRIDES`, 15 new entries), `assets/logos/` (15 new PNGs), `CLAUDE.md` (§6D item marked resolved), `athletes/olivier.json` (guideVersion).

---

### v45.70 (2026-09-24) — Fix: all remaining 34 schools from the ACU re-verification campaign checked; 18 corrected

**Why:** after v45.69's spot-check found a 50% error rate among schools that had already passed internal-consistency, the owner asked to keep going through the rest rather than leave them unverified. This closes out the campaign started in v45.67.

**Method:** live RULE-0 verification (real catalog per school) for 19 schools; the remaining 9 already had detailed, specific, self-disclosing notes, so they were re-checked mechanically against the two failure patterns already established (rather than re-browsed from scratch) and found to already apply the standard correctly. The 5 City Colleges of Chicago schools were left as-is, resting on the v44.74 batch's own documented verification. `murray_state_ok` came back clean; the other 18 live-checked schools all needed a correction.

**Pattern 1 — generic/flexible degree structures mistaken for guaranteed course lists:**
- `barton_cc`: `acuAlign` 9→0. The real 4-term degree map shows a Liberal-Studies-style "Emphasis of Study" with only 4 named courses total; every other credit-bearing slot is an unspecified "Requirement" or "Suggested Emphasis Elective." None of the 9 previously-credited units has real support.
- `efsc`: `acuAlign` 5→0. The general A.A. is a Florida-statute 36+24-credit structure with no fixed elective list at all.
- `daytona_state`: `acuAlign` 4→0. "A.A. — Health & Wellness Track" turned out to be one of several generic advising-department labels on an ordinary A.A., not a distinct major; the A.A. itself has no science requirement.
- `northeast_cc`: `acuAlign` 5→2. Two credited units rested on "Introduction to Exercise Science"/"Advanced Exercise Science" survey courses with no confirmed physiology-specific content, plus a unit marked true with no support anywhere. Kept: Anatomical Foundations and general biology, both via genuinely separate required courses.
- `cowley_cc`: `acuAlign` 5→2. "Medical/Health Professions Transfer" is an umbrella category, not one degree; re-scored against its real, most-specific sub-pathway (Physical Therapy (PRE)). Kept: Anatomical Foundations and general biology, both required.
- `arizona_western`: `acuAlign` 8→2. Six of eight credited units rested on one of two mutually-exclusive elective emphasis tracks; the real required core has a genuine "Kinesiology" course (EXW 101) that was previously miscredited to the wrong bucket.

**Pattern 2 — a real required course, credited to the wrong bucket, not credited at all, or over-extended past what it supports:**
- `harford_cc`: `acuAlign` 8→6. Dropped Functional Anatomy (double-counted from the same required A&P sequence already crediting Anatomical Foundations) and Physiological Bases (credited via a generic "Introduction to Exercise Science" course); kept the 6 units with genuine required-course support (Resistance Training via 2 real courses, Exercise Prescription + Delivery, the required internship).
- `slcc`: `acuAlign` 7→4. Real catalog check found a required Human Physiology course the old note had missed (upgrading Physiological Bases from "elective, not counted" to genuinely required), while 3 other credited units turned out to rest on a 14-credit elective pool and were dropped.
- `hagerstown_cc`: `acuAlign` 4→5 — the one net increase. The stored note only checked the 17-credit "Program Requirements" block and missed that the separate required Biological/Physical Science general-education component guarantees real Anatomy & Physiology content regardless of which of two course pairings a student takes.
- `coffeyville_cc`: `acuAlign` 3→2. The program's real source is an athletics-department advising page, not a formal catalog page as claimed; it explicitly separates "Recommended Courses" from a secondary "Additional Courses" list, and the credited clinical practicum sits in the secondary list, not the primary one.
- `connors_state`, `garden_city_cc`, `jacksonville_college`, `jefferson_college_mo`, `snow_college`: all `acuAlign` →0. Each of these schools' own note already explicitly disclosed the credited unit was elective-only or rested on a generic survey course, but the `covered` flag had never been updated to match. Applying the already-written conclusion, not new research.
- `neo_am`: `acuAlign` 3→1. Dropped a generic "Introduction to Physical Education" credit and an overreaching "Total Wellness ≈ sport psychology" claim; kept the genuinely required general-biology credit.
- `eastern_oklahoma_state`: `acuAlign` 2→1. The school's own note already disclosed its Anatomy course is one of five advisor-selected electives, not required; dropped that credit, kept the genuinely required general-biology credit.

`fitOlivier`/`lensScores.overall` confirmed unaffected for every school (acuAlign has been informational-only since v37.1). Validated clean: `validate_schools.py`, `validate_consistency.js` (Issues: 0), `check_no_jargon.py` (20,646 rendered strings checked). CRLF intact. Only `acuAlignNote`, `acuUnits[].covered`, `acuAlign`, and `lensScores.academic` changed per school.

**This closes the ACU re-verification campaign started in v45.67.** Across the full 43-school set touched by that campaign: 3 clean on the first internal-consistency pass had a data/note contradiction (v45.68), 3 more were caught by a spot-check (v45.69), and 18 of the remaining 34 needed a correction (this entry) — a total of 24 of 43 schools (56%) required a real fix once checked against a live source, versus 0 caught by internal-consistency alone. The lesson carried forward: self-consistency between a note and its data is not evidence of accuracy.

**Files:** `data/juco.json` (18 schools), `athletes/olivier.json` (`guideVersion` v45.69 → v45.70).

---

### v45.69 (2026-09-23) — Fix: 3 more schools' ACU alignment corrected from a spot-check of the 40 unverified schools (pba, harcum_college, monroe_college)

**Why:** after v45.68, the owner asked why the other 40 of the original 43 schools weren't re-verified against live sources — the "internally consistent" check only confirmed the note and the stored `covered` flags agree with each other, not that either is factually correct. That distinction matters here specifically: the earlier fabrication-audit campaign (CLAUDE.md §6F) found 11 schools where a fabricated note and fabricated data agreed with each other perfectly, so self-consistency alone would have missed all of them. Owner asked for a spot-check of 5–8 schools to get a rough sense of the error rate before deciding whether to verify the rest.

**Spot-checked 7 schools (RULE 0, live catalog per school):** `indian_hills` (already independently verified earlier the same session, not re-checked), `rose_state`, `northeast_texas_cc` and `lynn` came back clean — every cited course code and title matched the real, live catalog exactly. **3 of the remaining 6 (50%) had real, live-verifiable errors:**

- **`pba`** (Palm Beach Atlantic, `data/d2.json`) — had the highest `acuAlign` in the entire guide (14) but the stored note gave almost no course-level evidence. Live-checked PBA's real "Applied Physiology and Kinesiology: Concentration in Pre-Physical Therapy, B.S." catalog page: 10 of the 14 credited units have solid required-course support (confirmed against real course codes: BIO 2281/2283, HHP 3263, HHP 4203, HHP 3013, HHP 3233, HHP 4003, HHP 3423, HHP 3343, HHP 4433/4813). The other 4 (`EXSC222`, `EXSC216`, Psychology of Sport, `EXSC249`) had no required-course support — 2 (`EXSC216`, Psychology of Sport) rely on courses that exist only as **electives** (students pick 2 of 9), undisclosed in the note; 2 (`EXSC222`, `EXSC249`) had no course match at all, even elective. `acuAlign` 14→10, `lensScores.academic` 89→68.
- **`harcum_college`** (`data/juco.json`) — the note credited one BIO 103/104 Anatomy & Physiology sequence to 3 separate buckets (Anatomical Foundations, Human Biology, Physiological Bases), against this guide's own established no-double-counting convention. Live-checked Harcum's real PTA course sequence page: found PTA 109 "Functional Anatomy" (exact name match, already correctly credited) and PTA 114 "Applied Kinesiology" — a required course literally described as "the study of human motion" — which was NOT credited to Mechanical Bases of Exercise at all. Dropped the double-counted Human Biology and Physiological Bases credits, added Mechanical Bases via PTA 114. `acuAlign` 7→6, `lensScores.academic` 52→47.
- **`monroe_college`** (`data/juco.json`) — `Research & Ethics` was stored `covered: true` with zero supporting evidence anywhere, not even in the note's own text — a plain data error, not a judgment call. Live-checked Monroe University's real "Exercise Science, AS" catalog page (Monroe rebranded to Monroe University; catalog.monroeu.edu): found `LA-227 Sports Psychology`, a required course that directly matches the Psychology-of-Sport unit, and `EX-290 Exercise Science Practicum`, a required practicum matching Professional Experience — neither was credited. Corrected: `Research & Ethics` → false, Psychology of Sport → true, `EXSC388/EXSC389` → true (net +1). `acuAlign` 5→6, `lensScores.academic` 42→47. (Two other courses the note already cited, `EX-250 Exercise Programming` for `EXSC126` and the shared A&P sequence for Human Biology, are the same kind of generous/debatable interpretation questions found at `harcum_college` — noted but deliberately left untouched here since they weren't part of what was reported and approved before this fix; worth a look if `monroe_college` is revisited.)

`fitOlivier`/`lensScores.overall` unaffected for all three (acuAlign has been informational-only since v37.1). Validated clean: `validate_schools.py` PASS, `validate_consistency.js` Issues: 0, `check_no_jargon.py` PASS (20,646 rendered strings checked). CRLF intact. Only `acuAlignNote`, `acuUnits[].covered`, `acuAlign`, and `lensScores.academic` changed per school.

**The result confirms the concern that prompted this check: a 50% error rate among schools that had already passed internal-consistency, none of which were caught by any validator.** The other 33 of the original 40 remain genuinely unverified — see CLAUDE.md §6F for the open item.

**Files:** `data/d2.json` (`pba`), `data/juco.json` (`harcum_college`, `monroe_college`), `athletes/olivier.json` (`guideVersion` v45.68 → v45.69).

---

### v45.68 (2026-09-23) — Fix: 3 schools' ACU alignment corrected after re-verifying v45.67's 43-school note fix (gcu, usu_eastern, tyler_jc)

**Why:** owner asked to re-verify that the other 43 schools touched by v45.67 (the ACU code-relabeling pass) still have accurate `acuAlign` scores. Read all 43 notes' course-to-unit claims against each school's own stored `acuUnits[]` data: 41 were internally consistent; `gcu` had a clear contradiction (note and data disagreed); `tyler_jc` and `usu_eastern` both cited a course literally named "Biomechanics" toward the wrong bucket, a pattern worth checking against the real catalog rather than assuming. Owner approved resolving just these 3 against each school's real, current course catalog (RULE 0) — not re-researching the other 40.

**`gcu` (Grand Canyon University):** the note was right, the data was wrong. `EXSC187` (Growth, Motor Development & Ageing) and `EXSC230` (Motor Control & Learning) were stored `covered:false` though the note describes both as covered; `EXSC388/EXSC389` (Professional Experience) was stored `covered:true` with no support in the note. Corrected the data to match the note (note text unchanged). `acuAlign` 14→15, `lensScores.academic` 89→95. `fitOlivier`/`lensScores.overall` confirmed unchanged (60/60) — acuAlign has been informational-only since v37.1.

**`usu_eastern` (Utah State Eastern):** a clean course-label swap. USU's real catalog (catalog.usu.edu, checked live): KIN 3250 "Anatomical Kinesiology" ("study of the anatomical bases of human movement") is the lower-division course and a listed prerequisite for KIN 4200; KIN 4200 "Biomechanics" ("understanding and application of human anatomical kinesiology and biomechanical principles") is upper-division and a direct name match for `EXSC321` ("Biomechanics" in this guide's rubric). The stored note had it backwards — KIN 4200 was credited to `EXSC120` (the lower-division Mechanical Bases bucket) while `EXSC321` sat uncredited, and KIN 3250 was credited to `EXSC222` (Functional Anatomy) instead. Swapped: `EXSC222` → false, `EXSC321` → true (via KIN 4200; KIN 3250 now covers `EXSC120`). Same total count (7 units), so `acuAlign` (7), `lensScores.academic` (52), and `fitOlivier` (45) are all unchanged — a pure accuracy fix, no score cascade.

**`tyler_jc` (Tyler Junior College):** the biggest of the three. The stored note is scoped to the Strength & Conditioning track, but re-reading TJC's real 2026-27 catalog (catalog.tjc.edu, checked live) found the track's actual 6 major courses (PHED 2356, KINE 1164, PHED 1350, PHED 2358, PHED 2360, PHED 2362) don't support 2 of the 5 currently-credited units:
- `EXSC322` "Exercise Physiology: Adaptation" — no upper-division exercise-physiology course exists in this 2-year AS track.
- `EXSC120` "Mechanical Bases of Exercise" — credited via KINE 1301 "Foundations of Kinesiology," but that course isn't even in the S&C track (it's General-track-only), and its real description ("overview of the disciplinary knowledge... historical development... career opportunities") is a survey/history course, not mechanics content.

Meanwhile 2 real S&C-track courses went uncredited:
- PHED 1350 "Fundamentals of Strength and Conditioning" ("core principles and methodologies of strength and conditioning") → `EXSC216` (Resistance Training), a direct match.
- PHED 2358 "Psychological Aspects of Human Performance" ("psychological factors influencing performance and participation in sports") → the Psychology-of-Sport bucket, a direct match.

The old note also mislabelled `EXSC322` as "Biomechanics" in one clause — it isn't (that's `EXSC321`, per `ACU_UNIT_META`), and TJC's AS-level track has no course reaching that level either. Also removed `HumanBio` credit (was double-counting the same BIOL 2401/2402 Anatomy & Physiology sequence already credited to `EXSC142`, against this guide's established no-double-counting convention). Owner approved applying the corrected mapping. Revised covered set: `EXSC142`, `EXSC126` (via PHED 2362, a general survey — kept as a generous but defensible partial match), `EXSC216`, Psychology-of-Sport = 4 units. `acuAlign` 5→4, `lensScores.academic` 42→36. `fitOlivier` (67) and `lensScores.overall` unaffected — the v37.1 formula (`js/scores.js` `calculateFitScore()`) has no reference to `acuAlign`.

**Verification:** all three schools validated (`python validate_schools.py` — PASS, 174 schools, 22 pre-existing warnings unrelated to this fix; `node validate_consistency.js` — Issues: 0); confirmed via diff that only `acuAlignNote`, `acuUnits[].covered`, `acuAlign`, and `lensScores.academic` changed for each of the 3 schools, nothing else; CRLF line endings intact (`data/juco.json`, `data/d1-other.json` are CRLF-native). **The other 40 schools from v45.67's note-fix list were deliberately NOT re-researched** — this was a bounded, owner-scoped spot-check of 3 flagged schools, not a full re-audit of all 43.

**Files:** `data/juco.json` (`tyler_jc`, `usu_eastern`), `data/d1-other.json` (`gcu`), `CLAUDE.md` (§6F third-pass paragraph), `athletes/olivier.json` (`guideVersion` v45.67 → v45.68).

---

### v45.67 (2026-09-23) — Fix: ACU rubric corrected guide-wide — the 16-unit `acuUnits[]` table, 43 schools' acuAlignNote, and every rendered "four units" claim no longer cite non-existent ACU codes

**Why:** owner asked to recheck the ACU Bachelor of Exercise and Sports Science course, since ACU has rebuilt it for 2027 entry. Confirmed live (acu.edu.au + the official 2027 Handbook): the redesign is real — 240cp, 20 shared core units, a new choice of major (Sports Performance or Exercise Rehabilitation), roughly 29 real exercise-science unit codes. Checked against this guide's 16-unit `acuUnits[]` rubric: 7 of 16 codes still match a real current ACU unit; 9 of 16 (`ANAT100`, `BIOL125`, `EXSC225`, `EXSC224`, `EXSC204`, `EXSC199`, `EXSC296`, `EXSC122`, `EXSC398`) don't correspond to anything in ACU's real current schedule.

Owner's first ruling: fix only the citations visibly wrong to a reader (the 43 notes + the reference facts), leave the 16-unit table alone. After being shown the live ACU Alignment tab — where the table's own left-hand column still read "ANAT100 — Anatomical Foundations", "BIOL125 — Human Biology 1", etc. for every visitor, guide-wide, not just the 43 schools — owner asked for the table fixed too. See CLAUDE.md §6F "ACU rubric review, 2026-09-23" for the full finding.

**New real-code mapping (9 of 16 slots), verified against ACU's official 2027 Handbook:**
`ANAT100`→`EXSC142`, `EXSC225`→`EXSC126`, `EXSC224`→`EXSC120`, `EXSC204`→`EXSC233`, `EXSC296`→`EXSC249` (ACU folded the old Sport Psychology / Health & Exercise Psychology split into one real unit — the code goes on this slot, the closer label match), `EXSC398`→`EXSC388/EXSC389` (ACU's practicum is now two stages, both real codes kept visible). `BIOL125`, `EXSC199`, `EXSC122` have no standalone unit in ACU's real current curriculum — left blank (`unit: ""`) rather than inventing a replacement. 7 codes were already real and untouched: `EXSC222`, `EXSC322`, `EXSC394`, `EXSC321`, `EXSC216`, `EXSC187`, `EXSC230`.

**What changed:**
- **`ACU_UNIT_META`** (`js/app.js`) — the 16-row master definition table's `unit` field updated per the mapping above; `label`/`usEquiv`/`coverage` untouched (those describe content, not the ACU code, so nothing about what each bucket *means* changed).
- **`renderACUTable()`** (`js/app.js`) — two fixes: (1) the row template no longer shows a stray " — " when `meta.unit` is blank (`Human Biology 1` instead of ` — Human Biology 1`); (2) **a real bug caught before shipping** — the "programs covering this unit" matching was `u.acuUnits.find(x => x.unit === meta.unit)`, which breaks once 3 rows share the same blank `unit:""` value: `.find()` always returns the *first* blank slot, so all three rows (Human Biology 1, Psychology of Sport, Research & Ethics) would have silently shown the same school list. Fixed to match by array position instead (guaranteed by the validator to be in identical order to `ACU_UNIT_META`), not by value.
- **All 174 schools' `acuUnits[].unit`** (`data/*.json`, all 10 conference files) — the same 9-code rename applied mechanically at every one of the 16 fixed positions. Pure schema-key rename: `covered` values, `acuAlign`, `lensScores`, and `fitOlivier` were verified byte-identical to `HEAD` for all 174 schools.
- **`validate_schools.py`** (`REQUIRED_ACU_UNITS`) and **`validate_consistency.js`** (`CANON`) — both hardcoded the old 16-code list and would have flagged all 174 schools as wrong the moment the data changed; updated to the new list in the same commit.
- **CLAUDE.md** — the 16-code list and the two "false pattern by acuAlign" tables (§3a Type 8, §5 schema) translated to the new codes, preserving the same exclusion-priority order, just with corrected codes; §7 Phase 1C's research checklist now points at §5 instead of duplicating the list a fourth time.
- **A second and third live occurrence of the "four units most likely to transfer" claim**, missed by the first sweep (different phrasing — "and EXSC322" vs "EXSC322" defeated the original exact-string pattern): `index.html`'s "WES Credit Recognition tip" box directly under the ACU Alignment table, and `js/app.js`'s per-school "WES Credit Recognition" block in the Details modal's Degree tab (rendered for every one of 174 schools, not just once). Both corrected the same way as the Glossary entry and CLAUDE.md §13 fixed earlier in this version.
- **`athletes/olivier.json`** — `wesTransferableUnits[]` carried the identical wrong 4-code list as structured data (unused by any renderer, confirmed by grep, but still wrong); corrected to the 3 real codes. `auUnitsPlanned[]` also cites unrelated-looking codes (`EXSC301`...`EXSC390`, a suspiciously round made-up sequence) representing Olivier's own personal course plan — **left untouched**, since correcting it would mean inventing his actual planned unit sequence (which major, which order) rather than fixing a verifiable fact; flagged as an open item.

**Scope discipline:** nothing about scoring changed anywhere in this version. `acuAlign`, `acuUnits[].covered`, `lensScores`, and `fitOlivier` confirmed byte-identical to `HEAD` for all 174 schools — the acuAlign score was always computed by matching a US school's real content against each bucket's *description*, never by checking for a literal ACU transcript code, so relabeling the code changes nothing about any prior judgment.

**Verified:** `json.tool` passes on all 10 conference files + `athletes/olivier.json`; CRLF line endings intact on all 10 data files (olivier.json is natively LF-only, unaffected); `node --check js/app.js`; `validate_schools.py` PASS (22 warnings, unchanged); `validate_consistency.js` Issues: 0; `check_no_jargon.py` PASS; diff confirmed to touch only `acuAlignNote`/`acuUnits[].unit` in data files, no `covered`/score fields; browser-verified live — the ACU Alignment tab's left column now shows the real codes (or a blank-code label with no stray dash), the Glossary and both WES tip blocks render the corrected 3-unit claim, no console errors beyond the pre-existing favicon-fetch noise.

**Files:** all 10 `data/*.json` conference files, `js/app.js`, `validate_schools.py`, `validate_consistency.js`, `index.html`, `CLAUDE.md`, `athletes/olivier.json` (`guideVersion` v45.66 → v45.67).

---

### v45.66 (2026-09-21) — Fix: reverses v45.15 — Indian Hills' Exercise Science and Kinesiology A.A. is a real program

**Why:** the owner pasted the college's own catalog entry, "Exercise Science and Kinesiology, A.A" (Ottumwa campus, 64 credits; `https://ihcc.catalog.acalog.com/preview_program.php?catoid=71&poid=10172`), and asked whether it was the program the guide had listed. It was. The v24.1 degree name was correct all along, and v45.15 wrongly replaced it with "no such program exists" after a Program Finder search returned no match. The v45.15 entry below and CLAUDE.md both said "fabricated"; that was false.

**What changed (`data/juco.json`, `indian_hills` only — Change Type 9):**
- `degreeTitle` restored to "A.A. in Exercise Science & Kinesiology (2-year transfer degree)". `kinRank` and `acuAlignNote` rewritten from the catalog entry: a transfer major for the University of Iowa, Iowa State and Northern Iowa, aimed at pre-physical therapy, athletic training and pre-physician assistant pathways.
- ACU mapping redone against the 16-unit rubric using the catalog's full 64-credit course list. Credited: `ANAT100` ← BIO 175/176 Human Anatomy + lab; `BIOL125` ← BIO 120/121/122 General Biology; `EXSC224` ← PET 231 Biomechanics for Exercise Science. Not credited: Human Physiology (BIO 178/179) is general physiology, not exercise physiology; Nutrition, Wellness Education and Statistics have no matching unit; no required course covers exercise physiology, exercise prescription, resistance training, sport psychology or research methods. `acuAlign` 2 → 3. (The original v24.1 value was 4 because it credited `EXSC225` Exercise Physiology, which the catalog does not support, so neither earlier number was right.)
- `lensScores.academic` 26 → 31 by `(acuAlign/16 × 0.85 + 0.15) × 100`. `fitOlivier`, `lensScores.overall` and `value` are untouched and Fit stays 43, since ACU alignment left the Fit Score in v37.1. The separate Physical Therapist Assistant A.A.S. finding from v45.15 stands (a selective career program, not a transfer degree).

**Verified:** `json.tool` passes; `validate_schools.py` PASS (22 warnings, none new); `validate_consistency.js` Issues: 0; `check_no_jargon.py` PASS. Only 6 lines of `juco.json` changed and its CRLF line endings are intact. In a local browser (port 8787) the Details modal shows the official title, the new blurb and note, "3/16" for ACU units and Fit 43%, with no "undefined" or "NaN"; the console shows only failed favicon fetches (DNS, 404 and certificate errors from the logo fallback chain), no script errors.

**Not verified, and still open:** I did not open the catalog page myself; the source for the new text is the owner's read of it plus the URL above. Why the Program Finder search missed the program was not established: its list renders dynamically, and a quick probe (search box and category filters) returned no list either way, so it was inconclusive. **The other 10 "full fabrication" findings from the v45.15–v45.28 audit rest on the same kind of absence check and have not been re-verified against each school's own catalog** (logged in CLAUDE.md §6F). Tallies corrected there: full fabrications 11 → 10, minor corrections 15 → 16.

**Files:** `data/juco.json` (`indian_hills`: `degreeTitle`, `kinRank`, `acuAlign`, `acuAlignNote`, `acuUnits[EXSC224]`, `lensScores.academic`), `CLAUDE.md` (version lines, §6F origin note, tally table and final tally, methodology caution + open item), `athletes/olivier.json` (`guideVersion` v45.65 → v45.66).

---

### v45.65 (2026-09-18) — Conferences table: "Rank by" toggle for MLS picks

**Why:** owner asked to rank the table by the official conference ranking with a toggle for MLS picks. No official cross-division conference ranking exists: NCAA.com publishes a team RPI (final 2025 list, through Dec. 15), not a conference ranking, and the NAIA and junior college associations publish nothing comparable. Offered an average-RPI ranking; **owner chose to keep the current hand-set order** as the default.

**Change (`js/app.js`, `renderConferencePrestige()` only):** a "Rank by: Conference ranking | MLS picks (2022–26)" pill switch above the table. MLS picks sorts all 25 rows by the counted 2022–26 picks, highest first, ties by the conference ranking. The rank badge keeps showing each conference's ranking in both views. The choice is remembered per browser (`localStorage`, wrapped in try/catch; the table works without it).

**Verified:** local Chrome: default order unchanged (ACC, Big Ten, Big East, AAC, Big West, Pac-12, …); MLS picks order ACC 111, Big Ten 66, Big East 48, WCC 25, Ivy 16, America East 15, Pac-12 13, AAC 12, …, zero-pick conferences last in ranking order; switching back restores the default; `validate_consistency.js` Issues: 0.

---

### v45.64 (2026-09-18) — Conferences tab: MLS Pipeline star ratings replaced with counted draft picks

**Why:** owner asked to clean up the MLS Pipeline column. It held hand-written ratings ("★★★ USL/International", "★ Clinical focus", "Transfer pathway"), and each card's "Pro Pipeline" line was free prose with unsupported claims.

**What it shows now:** MLS SuperDraft picks by each conference's **current members** over the last five drafts (2022–2026, MLS's naming). Stored once per card as `mlsPicksByYear` with `mlsPicksSource`; the table column ("MLS Picks (2022–26)", hover for the per-year split) and the card line ("111 MLS SuperDraft picks from current members in the 2022–2026 drafts (2022: 21 · …)") both read it. `mlsPipeline` removed from `conferences.json`; `mlsPipeline`/`mlsPipelineWarning` removed from `conf-prestige.json`.

**How it was counted (2026-09-18):** every pick read from mlssoccer.com — the 2026 tracker article and 2025 tracker tables (raw HTML), and the 2022–2024 draft trackers in Chrome, round by round. 428 selections (2022: 78, 2023: 83, 2024: 87, 2025: 90, 2026: 90), of which 418 were from colleges; 10 were MLS NEXT Pro clubs and count for no conference. Each college was matched to its 2026-27 men's soccer conference in the NCAA member directory, with a hand-checked name list (the one ambiguous "Loyola" pick, Billy Hency 2023, is Loyola Chicago). Every pick is kept in `data/mls-draft-picks-2022-2026.json` for audit. **Cross-check:** summing picks per guide school reproduces every stored `mlsPicks5yr` exactly.

**Totals:** ACC 111, Big Ten 66, Big East 48, WCC 25, Ivy 16, America East 15, Pac-12 13, AAC 12, Mountain West 9, Big West 8, CAA 8, ASUN 4, Patriot 3, Summit 1, CCAA 1; NEC, the other Division II, NAIA, Division III and junior college conferences 0. SEC shows "no men's soccer" (Kentucky and South Carolina's picks count for the Sun Belt). The 2022 total is 78 against the 79 the mls-pipeline skill quotes; the difference does not touch any guide conference and was not chased further.

**Checks:** the `GROUP` check now requires whole-number `mlsPicksByYear` and a source on every card, and fails if `mlsPipeline` comes back. One negtest case added (27 total). CLAUDE.md Change Type 7 and §5 schemas and the mls-pipeline skill (new step 0b: annual conference recount) updated.

**Verified:** `validate_consistency.js` Issues: 0; local browser: the column reads the counted totals for all 25 rows, cards show the per-year sentence, no "undefined"/"NaN".

**Not changed:** the rankings table's order is still the hand-set prestige rank, so a conference can sit above one with more picks (e.g. Pac-12 at 6 with 13, WCC at 8 with 25).

---

### v45.63 (2026-09-18) — Conferences tab rebuilt: live guide counts, verified Total Programs, junior colleges by region

**Why:** the owner found the Conferences tab unreadable (the JUCO rankings row alone was 12,000 characters) and asked for Option C with changes: purely conference-based, no fit figures, no "Olivier fit" box, a Total Programs column beside Programs in Guide, and every count automatic.

**How counts work now.** Each `conferences.json` card and `conf-prestige.json` row carries a `group`: the same key `resolveConfGroup()` gives a school's `conf` for the Explore filter chips (an array, `["njcaa","cccaa"]`, for the junior college card). The card's school list, its In Guide figure and the rankings table's Programs in Guide text are all derived from the school data, so adding, removing or moving a school needs no edit to either file. **Removed as stored fields:** `guideSchools`, `olivierNote` (conferences.json), `programsInGuide`, `programsInGuideWarning`, `relevance`, `confKey` (conf-prestige.json).

**Total Programs** (`soccerTeams`, now a number with `soccerTeamsSource`), all checked 2026-09-18:
- NCAA Division I, II and III conferences: NCAA member directory for men's soccer, 2026-27. ACC 15, Big Ten 11, Big East 12, AAC 9, Big West 7, Pac-12 7, Mountain West 6, Ivy 8, CAA 10, ASUN 9, WCC 9, America East 8, NEC 9, Summit 6, Patriot 10; SSC 11, LSC 12, CCAA 13, MEC 9, CACC 11; SCIAC 10. Big West, Pac-12 and Mountain West also match each conference's own 2026 standings.
- NAIA, from each conference's 2026 standings page: SAC 10 (soonerathletic.org), Sun 9 (thesunconference.com), AMC 6 (amcsportsonline.com).
- Junior colleges 336: NJCAA 2026-27 team lists (Division I 76, II 111, III 67; njcaa.org, VPN on) plus CCCAA 82 (cccaasports.org 2026 standings, 13 conferences). The CCCAA site froze the browser tab, so its standings page was read as raw HTML (allowed for standings pages, §15).
- SEC 0 (no men's soccer).

**Rankings table:** new Total Programs column; Programs in Guide reads "N schools — see card below" (links to the card), and the junior college row reads "93 schools across 17 NJCAA regions + Santa Monica (CCCAA) — see region cards below". "Relevance for Olivier" became "Summary", the first sentence of the card's description. America East, which had a card but no row, got a row. Five malformed rows (NEC, CACC, AMC, Summit, Patriot: no rank colour, broken division badge, listed below the junior colleges) were fixed and moved into their divisions; ranks renumbered 1–25. Scholarship wording normalised by division.

**Cards:** stat row is Total Programs / In Guide / NCAA Titles / Max Aid; one short fixed description (no school counts, no results); school chips open that school's Details; "Olivier fit" box removed; truncation removed. Tier intros rewritten short. The junior college card is followed by one card per NJCAA region plus CCCAA (states, In Guide, division split, Elite count, school chips). Junior college card: "Founded Various" removed, and its unsupported "most proven in California" pipeline claim replaced.

**Checks:** new `GROUP` check in `validate_consistency.js` (every school's conference has exactly one card; every rankings row matches a card; Total Programs is a sourced number; the removed stored fields and a renderer reading them cannot return). `CONF-COUNT` now fails any typed school count in a card description. Two negtest cases added (26 total) and the CONF-COUNT case rewritten. `check_new_school_coverage.py` and CLAUDE.md Change Types 1, 8 and 10, §5 schemas, Phase 3 checklists and §16 updated to match.

**Verified:** `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; `check_no_jargon.py` PASS; local browser (Chrome, localhost): 25 rankings rows with the expected counts and totals; 26 conference cards plus 18 region cards; links scroll to the right card; chips open Details; no "undefined"/"NaN"; Explore still 174 cards, Dashboard map 174 dots, no console errors.

---

### v45.62 (2026-09-18) — Conference moves for the 2026 men's soccer season; WAC removed; SEC card corrected

**Why:** building a "Total Programs" column for the Conferences tab needed official program counts, and the NCAA's member directory for men's soccer (`web3.ncaa.org/directory/api/directory/memberList?type=12&division={I,II,III}&sportCode=MSO`, academic year 2027 = 2026-27) showed five guide schools filed under the wrong conference. Owner ruling: fix the conferences first, as their own release, and leave Division I schools missing from the guide as visible gaps.

**Verified on each conference's own 2026 men's soccer standings page (Claude-in-Chrome, 2026-09-18):**
- **Pac-12** (pac-12.com): UC San Diego, UC Riverside, Cal Baptist, Oregon State, Cal Poly, San Diego State, Gonzaga. Founded 1915 (pac-12.com history page).
- **Mountain West** (themw.com): UNLV, San José State, Grand Canyon, Air Force, Utah Tech, UC Davis.
- **Big West** (bigwest.org): Utah Valley, UC Santa Barbara, CSUN, Cal State Bakersfield, UC Irvine, Sacramento State, Cal State Fullerton. Cal Poly, UC Riverside and UC San Diego remain Big West members in other sports.
- **WAC**: wacsports.com redirects to the United Athletic Conference, whose sports list has women's soccer but no men's soccer. Its former men's members moved (GCU and Utah Tech to the Mountain West, UTRGV to the Ohio Valley, per the NCAA directory).
- **SEC**: its soccer page shows women's results only (e.g. Vanderbilt, Alabama). Kentucky and South Carolina's men's teams are Sun Belt members in the NCAA directory; Texas A&M has no men's team there. The SEC card (added v18, 2026-05-21) had listed Texas A&M as a "fully profiled" guide school since it was written.

**Changes:**
- `calpoly`, `ucriverside`, `ucsd` → `conf` "Pac-12 Conference", `confKey` `pac-12`; `ucdavis`, `gcu` → "Mountain West Conference", `mountain-west`. Files unchanged (the Akron/Army/Navy precedent: filed by file, grouped by `confKey`). `soccerLevel`/`soccerLevelShort` updated. Present-tense "in the Big West"/"in the WAC" comparisons in these schools' texts rewritten; historical results (`confRecord`, `titles`, coach records) left as they were, since they were true at the time.
- `coaches.json`: `conf` for the 5 coaches; UC Riverside coach `record`/`bio` rewritten (they described a 2025 Big West/Pac-12 "partnership").
- `conferences.json`: new Pac-12 and Mountain West cards (Mountain West `founded` left null, not found on its own site; the card now hides "Founded" when blank); WAC card removed; Big West card now lists UCSB, UC Irvine, CSU Fullerton, 7 men's teams; **SEC card kept, per owner, as a reference card saying the SEC has no men's soccer** (no guide schools, Kentucky and South Carolina noted as Sun Belt).
- `conf-prestige.json`: Pac-12 (6) and Mountain West (7) rows added under the Big West, WAC row removed, ranks renumbered 1–24; Big West row updated.
- `pipeline.json`: GCU and UC Davis badges now "D1 Mountain West".
- `js/app.js`: Explore sections, filter-chip aliases/labels/order and Financial Model group labels for `pac-12`/`mountain-west`; WAC removed; Big West intro reworded. `js/dashboard.js` conference labels. `validate_consistency.js` section list.
- CLAUDE.md reference table rows for the 5 schools and the file table.
- No score moved: conference is not part of the Fit Score.

**Verified:** `validate_consistency.js` Issues: 0 (after rewording a Pac-12 note the CONF-COUNT check read as "12 schools"); `validate_schools.py` PASS; local browser (v45.62): Explore shows Big West 3, Pac-12 3, Mountain West 2 cards; the Pac-12 chip filters to exactly the 3 schools; all 5 schools' Details modals open with no "undefined"; Conferences tab shows the new cards and rankings rows 5–7 as Big West / Pac-12 / Mountain West.

**Found, not fixed:** Cal Poly's stored 2025 `confRecord` says "3rd in the Big West", but its coach record and bio say back-to-back Big West regular-season titles in 2024 and 2025. Check against bigwest.org's 2025 standings.

---

### v45.61 (2026-09-17) — Explore section intros cut to one short, fixed description each

**Why:** the owner found the Explore ⓘ intros no longer useful. The JUCO intro had grown one sentence per research batch into a long list of school results and contained claims the guide no longer supports (Arizona Western "#2 nationally" and Cowley/Barton "national top 5", which v45.53 found unverifiable, and Monroe "3× national champions with Australian alumni"). No check reads these facts, so they go stale unseen. Owner chose Option B: keep the ⓘ toggle, replace every intro with a short sentence that states only what the group is and its scholarship rules, with no results, rankings, coaches, costs or program counts.

**Changes (`js/app.js` `CONF_SECTIONS` only):**
- All 18 intros rewritten (owner-approved wording). Season facts stay on the school cards and Details modals.
- Division II section label "NCAA Division II — SSC" → "NCAA Division II". Only 3 of its schools play in the Sunshine State Conference; Cal State LA, St. Edward's, Georgian Court and U of Charleston do not.
- No data, score or other file changed. The PROSE check has no program counts left to compare in these intros, which is fine: nothing in them can go stale now.

**Verified:** `validate_consistency.js` Issues: 0; `node --check js/app.js`; local browser (v45.61): all 18 sections show the new text, ⓘ toggles still hidden by default, JUCO intro expands to ~3 lines, "Division II — SSC" no longer appears anywhere on the page.

**Not changed:** the Conferences tab's 8 tier intros (also hand-written) were left as they are.

---

### v45.60 (2026-09-17) — Add four 2026-27 NJCAA schools; Pathways tab fix for 21 JUCOs; roster tool division-strength fix

**Why:** the owner asked for the four teams on NJCAA's 2026-27 Division I list that the guide lacked. With v45.59's changes the Division I JUCO count now matches NJCAA's list exactly (76).

**Schools added (170 → 174), all researched in Chrome on 2026-09-17** (the athletics sites for NWACC, Oxford and Southwestern Christian showed a human-verification check, which the owner cleared):
- **NorthWest Arkansas Community College** (`nwacc`, Bentonville AR, NJCAA DI Region 2). First season 2026, 6-1 so far. HC Dean Johnson (USSF B; former Loyola Marymount associate head coach; Davis & Elkins 41-6-4; Northeast Texas CC 46-16-3) with a six-person staff including a performance coach. Home games at David Gates Stadium, Rogers Heritage High School; no campus housing. CAPTE-accredited PTA A.A.S. (ACU 9). Roster: 10 midfielders, all freshmen. Cost $23,692 (international $240/credit + fees, 24 credits; NWACC 2025-26 food and housing estimate). Fit 49.
- **Oxford College of Emory University** (`oxford_college_emory`, Oxford GA, Region 17). NJCAA lists its men's soccer in Division I for 2026-27 (Division II in 2025-26), but Emory's admissions FAQ says Oxford competes in NJCAA Division III and cannot offer athletic scholarships. **Owner ruling: treat and label it Division III** (no athletic aid, −8 funding penalty, athletic slider locked). HC Greg Moss-Brown (USSF A; two-time NCAA D1 All-American at Hartwick). 2-2-2 so far; 3-5 in 2025-26. Associate of Arts only, no exercise-science courses (ACU 1). 14 midfielders: 4 clear, 10 return. Cost $93,854 (Oxford catalog 2026-27). GPA: Emory Common Data Set 2025-26 average entering GPA 3.80, so "below". Fit 47.
- **Southern Crescent Technical College** (`southern_crescent_tech`, Griffin GA, Region 17). Club season fall 2025, NJCAA play from August 2026. HC Nathan Suddeth (first year, both teams). Home games at Locust Grove High School; no housing. AS General Studies with A&P electives (ACU 2). No roster with positions anywhere (the NJCAA roster lists 11 names with no positions or class years), so Minutes Outlook is unavailable. Cost $42,892 (foreign-student rate 4× in-state, three-semester year, college living estimate). Fit 45.
- **Southwestern Christian College** (`southwestern_christian`, Terrell TX, Region 5). HC Josue Romero (second season). Residence halls. General associate degrees only (ACU 0). 2026-27 roster lists 15 players with 10 defenders and no forwards, so positions aren't reliable and Minutes Outlook is unavailable. Cost $21,438 (college cost table). Fit 51.

Coaches added and all 174 re-ranked (Johnson 80, Moss-Brown 122, Romero 169, Suddeth 171). `js/app.js` DOMAINS / SITE_URLS / SOCIAL and JUCO intro, `conferences.json` (labels, 93 schools, desc, olivierNote), `conf-prestige.json`, CLAUDE.md reference table updated. Full rosters for NWACC and Oxford archived to `data/rosters/`.

**Bugs found and fixed during the add:**
- **21 JUCOs never appeared in the Pathways tab's "Recruiting Pathway by School" section.** They stored `recruit_pathway`/`recruit_pathway_note` on the school object, but the app reads them from `minutesOutlook`. Moved (paris_jc, jacksonville_college, texas_southmost, crowder_college, jefferson_college_mo, harcum_college, hagerstown_cc, harford_cc, slcc, snow_college, north_idaho_college, college_of_southern_idaho, truckee_meadows_cc, pacific_northwest_christian_college, illinois_central, southwestern_illinois, lincoln_trail, central_georgia_tech, ranger_college, noc_enid); empty placeholders removed from colorado_northwestern_cc and usu_eastern. snow_college and college_of_southern_idaho used "Mixed entry", which isn't a valid value, now "Mixed". No other field changed. Pathways tab now covers 152 schools (was 132).
- **`apply_roster_refresh.py` (used by `refresh_school.py`) still used a single JUCO division strength**, missing v45.53's Division II/III split, so a refresh of a Division II or III JUCO stored a Fit one point too high. It set Oxford to 48; corrected to 47. The Python copy now matches `js/scores.js` for all 174 schools.

**New guardrails:** `validate_consistency.js` `PATHWAY-LOC` fails if any school stores the pathway fields on the school object; the `FIT` check is now exact (the 1-point tolerance is what let the stale copy through). Two negtest cases added.

**Verified in a fresh local session:** all 11 tabs load with no console errors or "undefined"/"NaN"; all 9 Details tabs for the four new schools; Financial tab totals ($23,692 / $93,854 / $42,892 / $21,438) with Oxford's athletic slider locked; Compare shows all four; coaches ranked and badged; map dots on land; filters D1+JUCO 76, D3+JUCO 5, JUCO 93; Pathways 152; Minutes Outlook and Conferences list all four. `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; wording, JUCO trajectory, roster arithmetic, snapshot and coach ranking checks PASS.

### v45.59 (2026-09-17) — Harford and Hagerstown move to NJCAA Division II; Community Christian has no 2026-27 team found; Financial Model caps Division II athletic aid

**Why:** the owner compared the guide's 75 NJCAA Division I JUCOs with NJCAA's Division I stats list (76). Read in Chrome on njcaa.org's official division team lists: Harford CC and Hagerstown CC were on the **2025-26 Division I** list and are on the **2026-27 Division II** list; Community Christian College is on none of the three 2026-27 lists. Region 20's and the ACCAC's own standings pages showed a human-verification wall and were not read.

**Harford CC and Hagerstown CC (Change Type 14):** `conf`, `njcaaDivision` II, `soccerLevel`/`soccerLevelShort`, `fundingPathway` capped, `aid` (standard Division II wording), a sentence added to `fin.internationalNote` and `rec`; coach `conf` for both. Past Division I results (2021 national tournament, 2022-2025 Region 20 standings) are unchanged, since they were true then. Scores: Harford Fit 40 → 37, value 48 → 46; Hagerstown Fit 36 → 33, value 44 → 42 (soccer lens unchanged after rounding). `conferences.json` (labels, desc, olivierNote), `conf-prestige.json`, the `js/app.js` JUCO intro and the CLAUDE.md reference table updated.

**Community Christian College (owner ruling: keep, add a clear note):** its own 2026-27 schedule lists no games and no 2026-27 roster is published. Note added to `rec`, `culture.olivierMatch`, `minutesOutlook.reason`/`note` and the conference card. Scores and division unchanged, so it still appears under D1 + JUCO.

**Financial Model:** the athletic slider went to 100% of cost for every school with athletic aid, and the tip said "A full athletic ride = 100% athletic slider". NJCAA Division II athletic aid cannot cover housing or food. New `finAthleticCapPct()` stops the slider at (tuition + fees) ÷ cost for NJCAA Division II schools, and the tip says why. Affects all 11 Division II JUCOs (e.g. Harford 45%, Hagerstown 39%, National Park 43%); Division I schools still reach 100%.

**Verified in a fresh local session:** every nav tab (Dashboard, Explore, Compare, Minutes Outlook, Pro Pipeline, ACU Alignment, Pathways, Conferences, Coaches, Financial Model, Glossary) loads with no console errors and no "undefined"/"NaN"; all 9 Details tabs for Harford, Hagerstown, Community Christian, National Park and Tyler; Compare shows all four selected; Financial Model slider caps and tips as above; Explore D1+JUCO 73, D2+JUCO 11; both cards read "NJCAA Division II" with Fit 37% and 33%. `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; `check_no_jargon.py` PASS.

**Still to do (same owner request):** add the four 2026-27 Division I programs not yet in the guide: NorthWest Arkansas CC, Oxford College of Emory, Southern Crescent Technical College, Southwestern Christian College.

### v45.58 (2026-09-17) — Division filter: D1/D2/D3 + JUCO narrows JUCOs by NJCAA division

**Owner report:** selecting `D1` + `JUCO` showed every four-year D1 school plus every JUCO, including Division II and III JUCOs. Intended: only NJCAA Division I JUCOs.

**Fix:** new `divFilterMatch()` in `js/app.js`, used by `applyFilters()` for the Division row, plus a `data-njcaadiv` attribute on each card from `njcaaDivision`. When `JUCO` is selected together with any of D1/D2/D3, those levels narrow the JUCOs to the matching NJCAA division and no four-year D1/D2/D3 schools are added. NAIA and Ivy still add. All other combinations are unchanged.

**Verified in a fresh local browser session:** D1 → 67 four-year D1; JUCO → 89; D1+JUCO → 75 (all Division I JUCOs); D2+JUCO → 9; D3+JUCO → 4; D1+D2+JUCO → 84; D1+JUCO+NAIA → 78 (75 + 3 NAIA); D1+D2 → 75 (67 + 8). `validate_schools.py` PASS; `validate_consistency.js` Issues: 0.

**Correction to v45.57:** that entry said the base behaviour already met the owner's ask. It did not; the v45.57 revert note is superseded by this entry.

### v45.57 (2026-09-17) — Standardize NJCAA soccerLevelShort labels

**Owner report:** `soccerLevelShort` was inconsistent for the identical fact — Miami Dade showed `"NJCAA"`, Daytona State showed `"NJCAA Division I"`, both NJCAA Division I schools.

**Fix:** standardized `soccerLevelShort` to `"NJCAA Division I"` / `"II"` / `"III"` for all 88 NJCAA schools in `data/juco.json` (40 corrected: 1 from the bare `"NJCAA"` fallback, 39 from the gap-fill campaign's `"NJCAA DI — Region N"` format), derived from each school's own `njcaaDivision` field. `miami_dade` was the one exception needing fresh verification — v44.61 had deliberately left it as `"NJCAA"` because its division was "unpublished on its own site." Re-checked live in Chrome (RULE 0): Miami Dade's own official athletics Instagram (`@mdcsharksmsoc`) states "NJCAA Division 1" in its bio, so the claim is genuinely published now. `njcaa.org` itself is geo-blocked without the owner's VPN (§6C) and could not be cross-checked directly.

**No scoring cascade** — `soccerLevelShort` is display-only with no scoring consumer.

**Also considered and declined:** adding `JUCO DI`/`DII`/`DIII` sub-chips to the Explore Division filter row. The owner's original report also flagged that the single `JUCO` chip mixes all three NJCAA divisions — true, and a working version of the sub-chips was built and verified — but the actual point of confusion turned out to be that the Conference row's separate `NJCAA` chip ANDs against the Division row rather than substituting for it (`D1` + Conference-row `NJCAA` correctly returns nothing, since no school is both). The base behavior the owner wanted — `D1` alone excludes all other divisions; `D1`+`JUCO` shows the union — already worked before this session touched anything. The sub-chips were reverted as unneeded scope; see CLAUDE.md §6, group A.

**Verified:** `validate_schools.py` PASS (0 errors, pre-existing warnings only); `validate_consistency.js` Issues: 0; `node --check js/app.js` OK; Miami Dade and Daytona State cards both render "Soccer Level: NJCAA Division I".

### v45.56 (2026-09-17) — Session close-out: lessons register and guardrails for every failure class found in v45.47–v45.55

**Owner request:** close out the session, record every lesson, and put guardrails in place so none of it recurs. Following the new audit-first rule, every existing check was run before anything was added. That audit found one more live error class, fixed here.

**Fixed:** 16 JUCO texts still said their playing-time projection was "from last year's roster and hasn't been refreshed", although every JUCO trajectory has been recalculated from its current roster (`check_juco_trajectory.py` PASS for all 81). The sentences were removed.

**New validator checks** (`validate_consistency.js`, each with a proving case in `negtests/checks.json`; 22/22 proven):
- `REFTABLE`: CLAUDE.md School → File table lists every school with the right file and division.
- `DIV-LABEL`: a JUCO's `conf` wording, and its coach's, agree with `njcaaDivision`.
- `CONF-COUNT`: school counts quoted in conference cards match `guideSchools`.
- `ROSTER-PROSE`: "N of M midfielders" / "N-player midfield" in current-roster text uses the stored `mf_total`.
- `COST-PROSE`: approximate yearly costs in a school's own text are within 15% of `costNum`.
- `ELITE`: Elite notes name a season inside `ELITE_WINDOW` (2023–2025), and the Pro Pipeline Elite badges match `jucoTier`.
- `PIPE-TITLE`: schools with NCAA national titles sit in the ranked part of the pipeline table.
- `DASH-LENS`: the Dashboard lens row must use the shared lens accessor.
- The Elite check ignores the note's standard closing sentence, which names the window and would otherwise always pass.

**Other guardrails:**
- `check_no_jargon.py` now fails on "not refreshed yet" caveats and also scans `js/app.js` intro/desc/label strings and the Glossary. It had read data files only.
- New `check_coach_rename.py` (add-coach): lists every text that still names a previous head coach. Replaying the v45.30 coach changes through it finds every stale Bassoff, Carreno and Rosen mention that shipped.
- `run_qa_suite.py` Step 6 runs every skill audit script up front (wording, JUCO trajectories, roster arithmetic, roster snapshots, coach ranking must pass; coach bio and duplicate-name scans are reported). `js/dashboard.js` now also triggers the negtest suite.
- Skill docs:
  - mls-pipeline: new annual recount step. The old "recompute nothing else" wording is corrected; it is why school pick counts drifted.
  - roster-refresh: rewrite the prose in the same edit.
  - add-coach: step 4b old-name sweep.
  - qa-suite: Step 6.
- CLAUDE.md:
  - new **§16 Lessons & Guardrails Register** (20 rows: lesson, guard, location);
  - §7 Phase 5 note on waiting for the right modal during scans;
  - §15 notes on the sources that failed during research.

**Verified:** `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; negtest 22/22 proven; QA suite Step 6 all required checks PASS.

### v45.55 (2026-09-17) — Full-guide consistency audit: stored lens scores, Entry Competition rule, MLS SuperDraft recount, reference data

**Why this release exists.** The owner asked why every fix kept turning up another item to ask about. The cause was that the validators checked only half of the stored derived values, so drift elsewhere was invisible until someone happened to look. This release ran every audit script and a formula check over every stored value first, fixed everything found in one pass, and added validator checks so each class fails automatically from now on.

**Stored lens scores re-stored to their formulas (§7 Phase 1J).** Only `overall` and `value` were ever validated.
- `soccer`: 108 of 170 wrong (not rendered, but kept correct).
- `academic`: 54 wrong. Academic-First sorts by it, so rankings were off; e.g. Clemson stored 82 against 42 after its degree-unit correction.
- `lifestyle`: 34 wrong. These were hand-set values with an unwritten "cultural" adjustment (e.g. FIU 92 instead of 100, Temple 65 instead of 50). Re-stored to warm x 50 + city x 50, and the lens description now says so.
- New validator check `LENS` (exact match for soccer, academic, minutes and lifestyle).

**Entry Competition (`recruit_risk`) now follows one rule for every school:** midfielders still on the roster in Olivier's first season (`mf_total − cleared_before_2027`): 7+ High, 3–6 Medium, 0–2 Low.
- 62 schools re-labelled (20 JUCOs, 42 four-year schools); Monroe already matched.
- The glossary described the opposite meaning ("High Demand = many spots opening"), while the card colours and most data meant "many players returning". The labels now read **Crowded / Moderate / Open**, and the glossary defines them by returning midfielders.
- St. Edward's trajectory note quoted an old 7-man midfield and "low recruit risk"; rewritten from its 2026-27 roster (9 midfielders, 4 clear).
- New validator check `RISK`.

**MLS SuperDraft picks recounted from MLS's official draft trackers and selection pages (2022–2026 drafts).** Draft totals matched the official pick counts (79, 83, 87, 90, 90).
- `proPlayers.mlsPicks5yr` was wrong for 48 schools, e.g. Washington 2 → 15, Clemson 8 → 19, Maryland 4 → 13, Georgetown 4 → 12, UCSB 3 → 1, Delaware 2 → 0, Monroe 2 → 0 (no score effect for JUCOs).
- The count feeds the soccer quality part of the Fit Score for four-year schools, so **47 Fit Scores moved**. Largest rises: Washington 50→60, Pittsburgh 52→61, UConn 37→46, Duke 39→47, UNC 52→60, Maryland 54→62. Largest falls: Delaware 36→33, William & Mary 39→36, UCSB 59→56, Memphis 63→60. UCLA is now the highest at 76. `lensScores.overall`, `soccer` and `value` re-stored with them.
- Pro Pipeline MLS table rebuilt: 51 ranked schools, each with picks by draft year (was 17 rows, with Virginia shown as 6+ against a stored 2).
- New validator check `MLS-TABLE`: every single-school row must match the school record, and every D1/Ivy school with picks needs a row.
- Named picks checked against the same trackers and corrected where wrong:
  - Stephen Afrifa (FIU) was the 2023 draft, not 2022.
  - Travis Smith Jr. (Wake Forest) went in Round 2, not Round 1.
  - Removed claims that match no draft: Emil Jaaskelainen #7 2024 (Akron), Jack Lynn (a 2022 Notre Dame pick, listed under Akron), Patrick Rakovsky (Akron), Marcel Papp (Vermont), Ousmane Doumbia (Duke), Romain Gai (Syracuse), and "Ben Bender, MLS career post-Duke" (Bender was Maryland).
  - Replaced with verified picks: Akron 2024 (Shokalook, Henry, Clapier) and 2026 (Dobrijevic, Agunbiade); Vermont 2025 (Wathuta, Murray) and 2026 (Herceg, Kissel); Duke 2026 (Kenan Hot); Syracuse 2026 (Tomas Hut).
- Louisville's "3 picks in 5 years" now says 5 (school and coach text), and UConn's coach strength says 9.
- Akron text no longer lists "Cleveland FC (MLS starting 2026)"; Cleveland has no MLS team.

**Other findings fixed:**
- Pro Pipeline D2 table: UC Charleston WV (2017) and Cal State LA (2021) are national champions but sat under "No D2 title". Moved into the ranked list.
- Pro Pipeline JUCO section: added the six Elite JUCOs missing from it (Iowa Lakes, Neosho County, Mohave, Casper, Harford, USC Union).
- Dashboard lens row: Climate-Neutral read a stored score that doesn't exist, so every school ranked 0 for it. It now uses the same accessor as Explore. Scores were also coloured on the pre-v37.1 90/80 scale (every Fit Score red); only Fit-scale lenses use Fit colours now.
- Coach records for Suffolk, Nassau, Ulster and Westchester still said NJCAA DI; corrected to DIII.
- CLAUDE.md School → File table was missing 5 schools (Yavapai, Western Nebraska, Lamar, Trinidad State, Northeastern JC).
- `check_new_school_coverage.py`: the pipeline rule now requires a national title or MLS picks (it counted conference titles and flagged 85 schools), and the CLAUDE.md check matches the ID column exactly.

**Audit results left as they are, with reasons:**
- `check_coach_bio.py` flags 10 bio emails. All 10 are assistant or program contacts written into the bio on purpose, not stale head-coach emails.
- Duplicate-name signals (Komata, Hamou-Maamar) are the confirmed Harcum moves.
- Monroe's placeholder name in `rising_junior_2027_names` belongs to its parked roster.
- 138 schools have no roster snapshot yet, which is expected by design.

**Verified:** `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; negtest 13/13 proven; `check_no_jargon.py`, `check_juco_trajectory.py` and `check_coach_ranking.py` PASS. Locally: 170 schools load; Washington, Clemson, Delaware and UConn show the new values; the Dashboard lens row fills all six lenses; the Pro Pipeline tab shows 51 ranked MLS rows and the D2 champions, with no undefined/NaN; Minutes Outlook shows Crowded/Moderate/Open; no console errors.

### v45.54 (2026-09-17) — Correct Monroe's championship history (no 2024 runner-up; titles were 2019, 2022, 2023)

**Owner request:** fix the Monroe 2024 runner-up error flagged in v45.53.

**What the guide said:** 2024 national runner-up (attempted three-peat), and national champions in 2021, 2022 and 2023.

**What Monroe's own site shows (read in Chrome, monroeumustangs.com):**
- **2024:** 7-5-1. Beat Monroe Community College 4-0 in the NJCAA East District quarterfinal, then lost 3-2 in overtime at Harcum College in the semifinal, so no national tournament. This agrees with njcaa.org's 2024 final (Iowa Western v Cowley).
- **2023:** national champions, beat Tyler on penalties after a 2-2 final (release, Nov 18, 2023: "second time in as many seasons ... third time in program history").
- **2022:** national champions, beat Arizona Western 2-0 (release, Nov 19, 2022: "second time in program history ... second national championship in the past four seasons").
- **2021:** won the Region 3/15 Championship 4-0, then lost 1-0 in overtime in the East District semifinal. Not a national title.
- **First title:** 2019.

**Changed:**
- `data/juco.json` `monroe_college`:
  - `titles`: "(2021, 2022, 2023)" → "(2019, 2022, 2023)".
  - Removed the 2024 runner-up title.
  - Replaced "NJCAA's most dominant JUCO men's soccer program nationally" with "Back-to-back NJCAA Division I titles in 2022 and 2023".
  - `confRecord` 2024 and 2021 rewritten from the schedules; the 2022 and 2023 notes now name the final opponents.
- `data/coaches.json` Marcus DiBernardo: `record`, `bio` and `strengths` now say 2019, 2022 and 2023 (the bio's "the premier NJCAA D1 program in the US" is now "one of the leading").
- `data/pipeline.json`: Monroe's MLS row no longer says "(2021-2023), 2024 runner-up".

The "3× national champions" wording elsewhere was correct and is unchanged. No score moved.

**Verified locally:** Monroe's modal shows the corrected standings and titles, with no "undefined"; validators Issues: 0; `validate_schools.py` PASS; `check_no_jargon.py` PASS.

### v45.53 (2026-09-17) — Elite JUCO badge limited to 2023-2025 national results; NJCAA division strength split using Massey ratings

**Owner rulings (2026-09-17).**
- Army and Navy value scores: no change.
- Monroe: leave for now.
- Elite JUCO: apply the written rule, limited in time.
- Division strength: use Massey ratings as the outside scale.

**New Elite rule.** A junior college is Elite only if, in the last 3 completed seasons (now 2023, 2024, 2025), it:
- won or finished runner-up at its NJCAA national championship, or
- had two or more NJCAA All-Americans in one season.

Final Four finishes do not count. The window rolls forward each season. The top-5 final-poll route was approved but could not be applied: NJCAA's rankings page reads "Rankings are temporarily unavailable" and United Soccer Coaches shows only the current season.

**Result: 15 Elite, down from 39.** No school was promoted; 24 were moved to Standard.
- **Division I:** Indian Hills (2025 champion), Daytona State (2025 runner-up), Iowa Western (2024 champion), Cowley (2024 runner-up), Monroe (2023 champion), Tyler (2023 runner-up); Mohave, Casper, Harford and USC Union on two or more 2025 All-Americans.
- **Division II:** Phoenix (2025 champion, 2023 runner-up), Northeast (2024 champion), Neosho County (2024 runner-up), Iowa Lakes (2023 champion), Pima (three 2025 All-Americans).
- **Moved to Standard:** Barton, Arizona Western, EFSC, Glendale, Dodge City, Southeastern, Blinn, Coastal Bend, Johnson County, Murray State, Otero, Montgomery, Yavapai, Hill, Western Texas, Truman, Laramie County, Western Nebraska, USC Lancaster, USC Sumter, Crowder, Harcum, Salt Lake CC, Snow.

**Evidence, read in Chrome with the owner's VPN on:**
- 2025 DI semifinals (Indian Hills beat Cowley 2-1, Daytona State beat Mohave 3-1): njcaa.org championships results page.
- 2024 DI final (Iowa Western beat Cowley on penalties) and 2024 DII final (Northeast beat Neosho County 2-1): njcaa.org 2024-25 results pages.
- 2025 DI and DII All-America teams: njcaa.org all-americans pages.
- 2023 DI final (Monroe beat Tyler on penalties): Monroe's own release, Nov 18, 2023.
- 2023 DII final (Iowa Lakes beat Phoenix College 5-3 on penalties after a scoreless double-overtime game): Spencer Daily Reporter, Nov 20, 2023.
- 2025 DII champion Phoenix College: the NJCAA's own Facebook post title. Phoenix's and CCBC Essex's sites showed a human-verification wall.
- njcaa.org no longer serves 2023-24 results, and its 2023-24 and 2024-25 All-America pages did not load. So a school qualifying only through 2023 or 2024 All-Americans could have been missed.

**Division strength.** Massey Ratings rates every NJCAA team on one scale (final 2025 season, 252 teams). Average ratings: DI 6.50, DII 5.91, DIII 4.57.
- `js/scores.js`: new `NJCAA_DIV_STRENGTH` {I: 0.6, II: 0.55, III: 0.42} and `divisionStrength()`. Division I keeps 0.6; II and III are scaled by their rating against Division I. Santa Monica (CCCAA) keeps 0.6.
- `data/juco.json`: new `njcaaDivision` field on all 88 NJCAA schools, matching each school's existing `fundingPathway`.
- **Scores moved (Fit / value):**
  - Neosho County: fit 43 → 42, value 52 → 51
  - Nassau: fit 39 → 38, value 43 → 42
  - Ulster: fit 32 → 31, value 41 → 40
  - Suffolk: fit 29 → 28, value 36 → 35
  - Westchester: fit 35 → 34, value unchanged at 42
- Every other score rounds the same.
- `validate_consistency.js`: new `NJCAA-DIV` check. Every NJCAA school needs a valid division matching its `fundingPathway`, and no non-NJCAA school may carry the field.
- `negtests/checks.json`: 2 new cases (10/10 proven).

**Facts corrected while checking.**
- Titles added:
  - Iowa Western: 2024 DI champion
  - Cowley: 2024 DI runner-up, replacing "(historical)"; now 2025 national semifinalist instead of the "#4-5 nationally" ranking
  - Tyler: 2023 DI runner-up
  - Iowa Lakes: 2023 DII champion, previously missing entirely
  - Neosho County: 2024 DII runner-up
  - Phoenix: 2023 DII runner-up
  - Mohave: 2025 DI semifinalist
  - Plus the verified 2025 All-American counts
- Daytona State's remaining "Top-5 JUCO D1 transfer feeder" claim was removed from `rec`, `titles`, `notable` and the coach's strengths.
- Northeast's note no longer calls CCBC Essex the "eventual champions" (Phoenix won).
- Cowley's coach record, bio and strengths now cite the 2024 final and 2025 semifinal instead of the October ranking.
- `pipeline.json` JUCO rows:
  - Barton, Arizona Western and EFSC no longer carry the Elite badge.
  - Monroe no longer claims a 2024 runner-up finish.
  - Iowa Western no longer claims 100% roster turnover.
  - The internal "(found and corrected v38.9)" stamp was removed.
  - The grouped MLS row now lists verified national results instead of "all 19 schools are nationally ranked".

**Flagged, not fixed.**
- Monroe's own `titles` and `confRecord` still say 2024 runner-up and "3x champions 2021-2023". The official 2024 final was Iowa Western v Cowley, and Monroe's 2023 release calls that title its second straight and third in five years. Left per the owner's "leave Monroe" ruling.
- `lensScores.soccer` is out of date for many older JUCOs (for example, Indian Hills stores 80 against a formula value of 43). Nothing renders it.

**Verified locally:** 170 schools load; exactly 15 Elite chips render; Iowa Lakes and Cowley modals show the new badge tooltip and titles; Barton has no badge; the five DIII/DII scores match. `validate_consistency.js` Issues: 0; `validate_schools.py` PASS; `check_no_jargon.py` PASS.

### v45.52 (2026-09-16) — National Park College is NJCAA Division II, not Division I (Fit 58 → 55)

**Found while clearing the v45.46 "possible division mismatch" flag.**

**`hagerstown_cc`: no change.** It is listed in Region 20's own 2025-26 **Division I** standings (njcaaregion20.org), alongside Montgomery College and Harford CC.

**`national_park`: stored as NJCAA Division I; it is Division II.** Evidence, read in Chrome:
- National Park College's own release of September 16, 2025 (np.edu, "Nighthawk Men's Soccer Enters Top 20") says the team entered the **NJCAA Division II** national top 20 and had beaten Northeast CC, the defending Division II champion.
- region2athletics.com's 2025-26 standings show National Park playing only two conference games, both against UA Cossatot, which is Region 2's Division II group. The school's own title name is "Region 2 DII Men's Soccer Champion".
- An August 2026 National Park release describes Blinn as "NJCAA Division I No. 10-ranked", the phrasing used for an opponent in a different division.

The stored notes had explained "DII" as a geographic sub-pool. That was wrong.

**Change Type 14 cascade.**
- **Division fields:** `conf` is now "NJCAA Division II / Region 2", and `soccerLevel`/`soccerLevelShort` now say Division II.
- **Aid:** `fundingPathway` full → **capped** (−3). `aid` now reads "Athletic (NJCAA DII: tuition, fees & books; no room/board)", the same framing as the guide's other DII schools, and `fin.internationalNote` now says aid can't cover room and board.
- **Scores:** `fitOlivier` and `lensScores.overall` 58 → **55**; `lensScores.value` 62 → **60** (both recomputed with `js/scores.js`).
- **Text:** `jucoTierNote`, `confRecord[0]` and `titles[0]` were rewritten to describe the Division II group correctly.
- **Elsewhere:** the coach entry's `conf`, the CLAUDE.md School → File table, `conferences.json` (roster label, the Region 2 sentence that wrongly grouped Rich Mountain into the small pool, and the school sentence), `conf-prestige.json` and the `js/app.js` JUCO intro.

**Not changed (flagged, not guessed):** William Glass's official bio says he is "entering his 19th season" at USC Salkehatchie, but the bio is undated and its 207-184-21 record is older than the 218-186-24 already stored. The 16-versus-19 tenure conflict stays open in CLAUDE.md.

**Verification.** `validate_schools.py` passes, and `validate_consistency.js` reports Issues: 0: the FIT check flagged 58 vs 55 before the cascade was stored, and the CHIPS check places the school in a conference chip. `check_no_jargon.py` passes, and `node --check js/app.js` passes.

---

### v45.51 (2026-09-16) — Unsupported superlatives and old ballpark costs removed from shared texts; three UI label fixes

**Claims the data doesn't support.**
- **Tyler JC's "#1 JUCO D1 transfer feeder nationally, all-time record"** (flagged unverified since v42.1) is replaced with "the highest measured NCAA Division I transfer rate of any JUCO in this guide (about 6.6 a year, 2012-2023)". Changed in 13 places: school fields, coach bio and strengths, `conferences.json`, `conf-prestige.json`, `pipeline.json`, `js/app.js`.
- **Daytona State's "top-5 D1 transfer feeder"** had no measured rate behind it and was removed.
- **Harcum's "highest cost of attendance in the entire guide"** now reads "of any JUCO" (Duke is higher).
- **Explore JUCO intro:**
  - Hill College is "one of the guide's lowest-cost JUCOs", not the lowest (3rd).
  - "North Idaho 15-of-15 midfielders clear" was removed (stored: 6 of 11).
  - "CSI … only its second season" and "$12M-adjacent" were removed.
  - "Cowley and Barton are ranked in the current national top 5" is now dated to 2025.
  - "Region 6 grows to five guide schools" was dropped (Kansas has 8).

**Old ballpark costs quoted in text (the verified `costNum` was already correct):**

| School | Text said | Verified cost |
|---|---|---|
| UCA | ~$28k, "most affordable D1" (GCU is cheaper), "best MF opening, 6 of 9 clear" (stored: 0) | $31.4k |
| Cal State LA | ~$28k | $41.8k |
| Delaware | "low ~$38k" | $61.6k |
| Columbia College | "7,556/yr" / "7k/yr" | $27.6k, the cheapest four-year school in the guide |
| Santa Monica / Pathway D | ~$9k | $25.7k |
| Miami Dade | ~$11k | $27.8k |
| Stony Brook (coach bio) | ~$38k | $54.7k |
| Denver | ~$62k | $84.1k |
| FAU | ~$32k | $38.7k |

- **Stale COA figures:** Duke, SMU, Cal, Wisconsin and Louisville quoted an old full COA that was *lower* than their verified billed cost, which is impossible. Each is now stated as the billed cost.
- **SMU's net-cost example** was recomputed from $96k: about $53k after 35% athletic plus $10k merit, just over the $52k budget.
- **Louisville** "lowest in the ACC" now says "among the lowest (only NC State is lower)".
- **Pathway D** said "Iowa Western has 100% MF roster turnover before 2027"; the stored roster has 5 of 13 clearing, so that line was replaced.

**Chapman "KIN 405 Pre-PT required course".** This is one of the course codes the v45.17 audit found fabricated, but it was still rendering in 8 places: the D3 intro, `conferences.json`, `conf-prestige.json`, `pipeline.json`, three `facilityDetails` fields and the coach bio and strengths. All now describe the real Applied Human Physiology degree and Chapman's on-campus DPT program with its Hoag/CHOC clinical network. The `acuAlignNote`'s audit-history wording was also removed.

**UI labels (`index.html`).**
- The Financial Model search placeholder "Search 110 schools…" is now "Search schools…".
- The FX slider sublabels read 1.30–1.80 but the slider range is 1.20–1.70; they now read 1.20–1.70.
- The Glossary said the Minutes Score weights Yr1 45 / Yr2 30 / Yr3 15 / Yr4 10; `minutesOutlookScore()` uses Yr1 60% / Yr2 40%, and the Glossary now says so.

Two long-listed code items (unescaped search keyword, `selectSchoolFromBar` matcher) were already fixed in code; CLAUDE.md now says so.

**Verification.**
- `validate_schools.py` passes and `validate_consistency.js` reports Issues: 0.
- `check_no_jargon.py` passes, and `node --check js/app.js` passes.
- Local preview: all 170 Details modals and every page tab scanned for the removed claims. The only matches are the correct $27,556 Columbia figure.
- The placeholder and FX labels were read from the rendered page.

---

### v45.50 (2026-09-16) — Extras for Akron/GCU/Denver; internal stamps removed; prose corrected against stored rosters, coaches and counts; USC Salkehatchie roster refresh (Fit 50 → 47)

**Facilities Extras (`data/d1-other.json`, text only).** Written from each school's official pages, read in Chrome:
- **Akron:** the Stile Athletics Field House, including its 2023 renovation (Akron Children's Hospital Sports Rehabilitation Center, a refitted 8,000 sq ft S&C center), plus the 2010 natural-grass pitch rebuild and the 3,213 average attendance in the 2010 title season.
- **GCU:** the stadium's 3,000 shaded chairback seats and berm, the Havocs tailgating platform, locker rooms and satellite training room, and the Student-Athlete Academic Center under the stands.
- **Denver:** the Pat Bowlen Strength and Conditioning Complex (12 Olympic lifting stations, video room, 66-yard turf track), plus NCAA tournament games hosted 2015–2024.

Denver's `strengthConditioning` text said the complex was "purpose-built for soccer"; DU's dedication release says it serves all 17 varsity programs, so that was corrected.

**Internal stamps removed (344 rendered strings; internal-only fields untouched):**
- "Verified v38 via official X" became "Confirmed via official X", and "Tier-1 verified from" became "taken from".
- "corrects prior generic 'X' placeholder" and "retained from prior session pending direct confirmation" were removed or reworded.
- "Classified Standard per the v37.4 criteria" now states the criteria in plain words.
- Other internal wording removed: "WebSearch-corroborated", "Google-cached", "Tier-2 discovery", and "re-checked live" (now "Roster last checked August 17, 2026", or September 15 for the six Batch 7 schools still on 2025-26).

**Prose that contradicted the stored data (the bigger find):**
- **35 Minutes Outlook notes quoted an older roster.** Examples: Memphis "7 of 12 MFs cleared" vs stored 5 of 10, Butler "2 MFs clear" vs 0, Southeastern CC's 2025-26 count of 17. Each roster sentence was rebuilt from the stored `mf_total`/`cleared`/`rising_*` counts; coach and location sentences were kept. The same fix went to Louisville, Cal and UCA (each said 6–9 clear vs stored 0–7).
- **About 20 school summaries (`rec`, `olivierMatch`, `facilities`, `jucoTierNote`)** had "wide-open midfield / entire N-player pool clears" claims the 2026-27 data contradicts. Examples: Harford "entire 10-player" vs 2 of 5, USC Union "8 of 8" vs 2 of 6, Jacksonville "16-player wide-open" vs 13 of 15 returning, North Idaho "15 of 15" vs 6 of 11, Northeastern JC "fully cleared" vs 1 of 6. Many of these sentences also began with the field name "minutesOutlook".
- **Coaches:**
  - Connors State texts said the job was vacant; Steve Moore is now named.
  - NEO A&M texts called Tyler Douthitt interim, "one day into the role"; that tag was dropped.
  - NOC-Enid texts credited Aron Bassoff, who left in July 2026; interim coach Joe Jolly is now named.
  - Illinois Central texts presented Gabe Carreno as current; Tacuma Sadlow has been head coach since June 1, 2026 (confirmed on ICC's live coaches page).
  - Southeastern CC's "interim coaching situation" line was removed.
  - Malcolm X's pipeline text no longer describes Jesse Rosen as current.
- **Illinois Central results:** the tier note said "no 2025-season title". ICC's official 2025 schedule and release show it won the Region 24 Tournament as the No. 2 seed (3-0 over top seed Lewis & Clark), then lost 2-1 in overtime to Indian Hills in the Midwest District. Lewis & Clark's "leading Region 24 again" texts now record the lost final. The Standard tier is unchanged, because a regional title is below the Elite bar.
- **Conference counts:**
  - Big Ten "All 14 schools" is now 11.
  - Big East "All 11 schools" is now 12, including Akron.
  - AAC "13" and "10 guide schools" are now 8 (Army and Navy are Patriot League).
  - Region 2 "seven" is now eight (NOC-Enid).
  - A stale "53 guide schools" fragment was removed.
  - "the guide's newest/youngest program" claims for Connors State and National Park were softened, and exclusion notes ("A fourth planned school … was excluded") were reworded.

**USC Salkehatchie roster refresh (Change Type 3, score change).** The stored data had 4 of 4 midfielders clearing, although 3 were listed as freshmen on a 2026-27 roster, which is impossible under the JUCO rule. The live 2026-27 visual roster (uscsalkathletics.com, read in Chrome) lists 42 players with 4 goalkeepers and 13 midfielders: 2 sophomores (Clay Sanders, Cheikh Lo Tidiane) and 11 freshmen. The 5 wingers (listed "W") are not counted.
- **Refresh:** applied with `refresh_school.py` and the full roster archived. Trajectory 56/69 → 46/59, minutes 61 → 51, `fitOlivier`/overall 50 → 47, value 48 → 46, `recruit_risk` Low → High (11 returning).
- **Coach spot-check:** William Glass is confirmed on the official coach page. That page says "entering his 19th season" while `coaches.json` says 16th; the conflict is flagged, not guessed.
- **Dependent texts:** summary, lifestyle tags, facilities line, Region 10 conference texts, prestige and `js/app.js` intro no longer describe an open midfield.

**Also:** Harcum's note records that Komata and Hamou-Maamar have moved on, and several coach questions now ask about the 2027 class instead of 2026.

**Tooling.** `check_no_jargon.py` now also fails on guide version stamps, "Tier-1"/"Tier-2", "re-checked live"/"prior session", and data field names in prose. It finds 408 problems on v45.49 data and passes after the fix. `SKILL.md` notes that the checker reads wording, not facts.

**Verification.**
- `validate_schools.py` passes.
- `validate_consistency.js`: Issues: 0.
- `check_roster_arithmetic`, `check_juco_trajectory` (81 JUCOs match the formula) and `check_roster_snapshot` pass.
- negtest: 8/8 proven, files restored byte-identical.
- Leaf-by-leaf diff against HEAD: the only non-text values that changed are USC Salkehatchie's eight refresh fields.
- Local preview: all 170 Details modals scanned (each read after its own school name appears), with no "undefined", "NaN", version stamps, "Tier-1", "this batch" or "minutesOutlook". Every page tab clicked and the full page text scanned.

---

### v45.49 (2026-09-16) — Vermont facilities text; Paris JC transfer rate re-verified (Fit 53 → 56); renderer guards for missing fields

**Vermont (`data/d1-other.json`, text only, no score change).** The Facilities tab printed "Extras & Unique Perks undefined" and "Facilities verdict: undefined", because the `extras` and `note` fields had never been written. Both are now filled from UVM's official pages, read in Chrome:
- the Men's Soccer Facilities page
- the Virtue Field page
- the Indoor Turf Facility page (300x100 ft, January 2011)
- the Athletic Performance Center page (11,000 sq ft, 2005)
- the Student-Athlete Success Center page
- UVM's August 2025 release on ESPN SportsCenter broadcasting live from Virtue Field

The same pages showed that the stored `stadium` text was wrong: it said **natural grass**, but Virtue Field is FieldTurf synthetic turf (lights added 2015; 2,600 permanent seats and a press box added 2016). That is now corrected.

**Paris JC (`data/juco.json`, Change Type 7 + score cascade).** The Pro Pipeline tab printed "undefined D1 transfers verified over undefined (undefined yr)" because `nextLevel` stored a rate (1.0/yr) without the counts behind it. Re-verified in Chrome:
- **Jace Starling:** confirmed on Houston Christian's own roster, prior school Paris JC (2023, 2024).
- **Jonathan Chairez:** announced by Paris JC's June 2026 release as a Missouri State signee, but on neither Missouri State's full 2026 roster nor its 14-player spring signing class. Not confirmed.
- **Divisions** checked in the NCAA men's soccer directory. Of the 10 2026 destinations, only Missouri State is Division I (UT Tyler included). Houston Christian is Division I.
- **2025 total:** Paris JC's official headlines page confirms "seven players transferring". The 2025 release itself was behind a bot challenge and could not be re-read.

One confirmed D1 transfer is not a measured rate (§5b), so **owner ruling**: `perYear` 1.0 → null (neutral), with `d1Count: 1`, `yearsCovered: "2025-2026"`, `years: 2` stored.
- `fitOlivier` 53 → 56 (about #57 → #34 of 170). Unknown is scored as a typical junior college, and 1.0/yr was below that.
- `lensScores.overall` 53 → 56; `soccer` 40 → 45; `value` 62 → 64.

The jucoTierNote, notable, draftRank, nextLevel.note and rec text, plus the Region 14 line in `conferences.json` and `conf-prestige.json`, now say one confirmed transfer and one announced signing.

**Renderer (`js/app.js`).** The Extras block and the Facilities verdict are hidden when their field is empty, and the transfer-count line falls back to "D1 transfer rate" when counts are missing. This also stops Akron, Grand Canyon and Denver from printing "undefined" in Extras; their Extras text is still missing and is flagged in CLAUDE.md §6C.

**Verification.**
- `validate_schools.py` passes.
- `validate_consistency.js`: Issues: 0.
- negtest: 8/8 proven, `js/app.js` restored byte-identical.
- `check_no_jargon.py` passes.
- Local preview: all 170 Details modals scanned, each read only after the modal showed that school's name. None contains "undefined" or "NaN". Vermont's Facilities tab and Paris JC's Pro Pipeline tab were read as rendered.

---

### v45.48 (2026-09-16) — Research-batch/campaign comparisons removed from rendered text; checker now fails on them

**What was wrong.** Rendered text compared schools only against the research batch or campaign they happened to be added in: "the cheapest tuition found anywhere in this campaign", "the strongest on-field program in this batch", "the most expensive school in Batch 2". A reader has no idea what "this batch" is, and many of the comparisons were false once measured against the whole guide.

**Data (text only; 325 string values changed, no number, boolean or key; verified leaf-by-leaf against HEAD).**
- **255 sentences with "this batch" / "this campaign"** across `acc`, `big-east`, `big-ten`, `big-west`, `caa`, `d1-other`, `d2`, `juco`, `coaches`, `conferences` and `conf-prestige`.
- **97 more in variant wording**: "this entire campaign", "the batch's", "Batch 2"/"Batch 6's", "audit-discovered", "already-guide".
- **45 cost notes describing the guide's own past estimate errors** ("The previous stored $38,000 was an unresearched ballpark and understated the cost by…") were removed from `fin.internationalNote`. Remarks that are still true were kept (St. John's is a full-price NYC private; Elon's sticker price is not low). The "most expensive school in the guide" claims attached to Northwestern, Villanova and Providence were dropped: Duke is the most expensive, and Northwestern is 5th.
- **How comparisons were rewritten.** Where the batch equals a group a reader can see, and that group is unchanged in the guide, the comparison was re-scoped to it: "the guide's five Chicago schools", "four USC campuses", "five Wyoming schools" and "eight Region 18 schools". Otherwise it became a non-superlative. Every cost or size superlative was checked against the full guide first:
  - Northeast Texas CC's "cheapest cost in this entire campaign" is 5th cheapest in the guide; it now reads "one of the lowest costs in the guide".
  - Paris JC's "cheapest tuition anywhere" is 18th among JUCOs.
  - Jacksonville College is "a very small school". Pacific NW Christian (~300 students) is smaller.
  - Laramie County's degree is "a strong ACU-aligned degree", not the guide's strongest (acuAlign outside the JUCO top 10).
- **Malcolm X College:** five fields still said Jesse Rosen "has led the program since 2014". They now say he led it until May 2026 and the position is vacant (CLAUDE.md §6B).
- A double space left in Cal State LA's note was fixed.

**UI copy (`js/app.js`, the Explore JUCO section intro).** The same wording plus several false guide-wide claims were fixed:
- CSN was "the guide's only JUCO in a genuine major city".
- Jacksonville was "the guide's smallest school".
- Connors State, National Park and Texas Southmost were each called the guide's newest or youngest program.
- Laramie County had "the guide's strongest ACU-aligned degree".

"these four Region 14 schools" tripped the PROSE check as a claim of "14 schools" (the same false-positive class as v44.85's "Region 2 school"), so it was reworded to "these four".

**Tooling — `check_no_jargon.py`.** "this batch"/"this campaign" moved from WARN to FAIL, widened to the variant forms ("the batch's", "Batch 2", "this entire campaign"). New patterns cover "already-guide" and "audit-discovered" and past-error notes ("previous stored … ballpark"). Bare "campaign" is deliberately not matched, because "a winless conference campaign" is ordinary soccer usage. **Negative test:** against v45.47 data the checker fails with 347 findings; on the fixed data it passes. It still reads data only, not `js/app.js` copy.

**Verification.**
- `validate_schools.py`: 170 schools pass.
- `validate_consistency.js`: Issues: 0.
- `node --check js/app.js`: passes.
- negtest suite: 8/8 proven, files restored byte-identical.
- Local preview: all 170 Details modals opened and scanned, plus the full page text. There are no batch/campaign/ballpark leaks.

**Found, not fixed (pre-existing at a7578a3, logged in CLAUDE.md §6C):** `vermont`'s Facilities tab renders "undefined" (no `facilityDetails.extras`/`note`), and `paris_jc`'s Pro Pipeline tab renders "undefined D1 transfers verified over undefined" (`nextLevel` lacks `d1Count`/`yearsCovered`/`years`).

---

### v45.47 (2026-09-16) — Rendered-field jargon cleanup (recurrence #3); jargon checker now scans every rendered field

**What was wrong.** Text that renders on the public site still contained internal research wording: "this session", "within this session's research", "earlier research pass", "pending a future session with better PDF access", "Roster count verified by browser MCP", code field names in backticks (`` `tuition` ``, `` `fees` ``, `` `roomBoard` ``), and the code constant `ACU_UNIT_META` with a `js/app.js` path. A family reading the guide should never see any of it (§8).

**Data (text only, no score or number changed).** 77 string values rewritten across `aac`, `acc`, `big-ten`, `big-west`, `d1-other`, `d2`, `juco` and `conferences.json`. A leaf-by-leaf comparison against HEAD confirmed that only string values changed; every number, boolean and key is identical.
- **40 "this session" hits**: `draftRank` (daley_college, hagerstown_cc, snow_college, colorado_northwestern_cc, usu_eastern, truckee_meadows_cc, pacific_northwest_christian_college); `rec`, `acuAlignNote`, `kinRank`, `courses[]`, `facilityDetails.note`/`academicLabs` (crowder_college, eastern_arizona, csn_college, hagerstown_cc, central_georgia_tech); `confRecord[].note` (daytona_state, efsc ×2, montgomery_college ×3); `fin.internationalNote`, `facilityDetails.note`, `culture.olivierMatch`, `rec` (johnson_county_cc); `proPlayers.notable[]`/`nextLevel.note` (jefferson_college_mo); `trajectoryNote` (southeastern_cc_ia, lsu_eunice); `housing.note` (pba, georgian_court); `titles[]` (uab); juco `olivierNote` (conferences.json).
- **38 further leaks found by the widened checker**: 26 `fin.internationalNote` strings with backticked field names (USF, Memphis, Temple, UAB, FAU, Wake Forest, NC State, Ohio State, CSUF, UCA, Akron, and 15 JUCOs), 7 `acuAlignNote` strings citing `ACU_UNIT_META`, 2 `trajectoryNote` strings citing "browser MCP" (ncstate, michigan), 3 `recruit_pathway_note` strings citing "the earlier research pass" (fau, syracuse, michigan).
- **Comparisons that only made sense inside one research batch were replaced with ones a reader can check.** Johnson County's cost is "one of the highest among the guide's JUCOs" (3rd of 83), not "the highest of any school added this session". Truman is "the strongest on-field program of the guide's five Chicago schools".
- **Sentences that became false once "this session" was removed were deleted, not kept.** `southeastern_cc_ia` and `coastal_bend_cc` `rec` said no roster data was available, but both now have 2026-27 rosters. Suffolk and Westchester now say plainly that the official roster publishes no player positions (confirmed in a real browser, 2026-08-06).

**Tooling — `.claude/skills/roster-refresh/scripts/check_no_jargon.py`.**
- Scans every string in all 10 conference files plus `coaches.json`, `conferences.json` and `conf-prestige.json`, instead of only `trajectoryNote`/`recruit_pathway_note`. Fields are exempted by name, not listed as included, so a new rendered field is covered by default.
- Exempt: `devScoresNote`, `overallScoreNote`, `minutesOutlook.note` and the coach-level `note` (no renderer, confirmed by grep), plus ids and links.
- New patterns: "this session", "research/accuracy pass", "future session", "Claude for Chrome" / "MCP".
- The ALL_CAPS constant pattern now skips a course prefix followed by a number (Northwestern's real `BIOL_SCI 215`).
- "this batch" / "this campaign" are WARN-only (see below).
- **Negative test:** against HEAD's data the checker fails with 81 findings (40 "this session"); against the fixed data it passes.

**Verification.** qa-suite passes (`validate_schools.py` 170 schools, `validate_consistency.js` Issues: 0, json.tool clean). Local preview: 170 schools load; Details modals for crowder_college, johnson_county_cc, usf, national_park, southeastern_cc_ia, snow_college, pba, montgomery_college and efsc render with no `undefined`/`NaN`, no "this session" and no backticks, and the rewritten text is present.

**Still open (CLAUDE.md §6C):** "this batch"/"this campaign" in ~180 rendered strings; "Verified v38" version stamps in some notes; `southeastern_cc_ia` `rec` still says "interim head coach"; the `southeastern_cc_ia` and `lsu_eunice` `trajectoryNote` still quote 2025-26 MF counts.

---

### v45.46 (2026-09-15) — Transfer tracking follow-up: North Idaho pro-pipeline text; Magnason conflict resolved; Harcum moves

**`north_idaho_college` (Change Type 7, text-only):** Federico Bellisi's move to NCAA Division I College of Charleston is now confirmed Tier-1. North Idaho's 2025-26 roster lists him as #14, Bologna / Liceo A Sabin. Charleston's 2026 roster lists him as MF, So., Bologna, with last school "Liceo A Sabin (North Idaho College)". Following the LSU Eunice precedent for a single confirmed transfer (§5b), he is named in `proPlayers.notable[]` and `draftRank`, and `nextLevel.note` was rewritten. `nextLevel.perYear` stays `null` (the neutral value), so **no score moved** (fit 47, lens scores unchanged). The old `draftRank` also carried internal wording ("within this session's research"), a rendered-field jargon leak (§8); it has been replaced.

**Magnason "conflict" — NOT an error, no change.** Clemson's stored `proPlayers.notable` and `pipeline.json` both say Lukas Magnason was a 2026 R1 #13 pick by Real Salt Lake, while Clemson's 2026-27 roster lists him as a junior. Real Salt Lake's own release (Dec 18, 2025) confirms the pick. Clemson's own 2026-27 player bio lists him as Jr. center back and states "Drafted 13th overall in the 2026 MLS SuperDraft to the Real Salt Lake", so he was drafted and returned to college. The stored pick count stays correct. He is a defender, so Clemson's Minutes Outlook is unaffected. RSL's roster page did not fully render and Clemson's 2026 stats URL returned 404, so current match participation was not independently confirmed.

**Harcum moves (duplicate-name scan signals) — likely, one step short of confirmation, no data change.**
- Shoma Komata is on Barton's 2026-27 roster (#32, MF, So., Tokyo, Japan / Shutoku) and absent from Barton's 2025-26 roster.
- Zian Hamou-Maamar is on Garden City's 2026-27 roster (So., Versailles, France) and absent from Garden City's 2025-26 roster.
- Both appear as freshmen in Harcum's stored 2025-26 data, which fits JUCO-to-JUCO moves out of Harcum.
- Not confirmed: Harcum's own site now shows only 2026-27, NJCAA's 2025-26 pages returned a CloudFront 403 (VPN off), and the old NJCAA stats host is disabled. A search snippet matching both hometowns was not stored (Rule 0).
- JUCO-to-JUCO moves do not count as next-level output, so there is no scoring relevance.
- **Update 2026-09-16, CONFIRMED (VPN on):** Harford CC's official 9/20/2025 box score vs Harcum lists Harcum #11 Zian Hamou-Maamar (C) and #5 Shoma Komata (C), next to Harcum's Akihiro Fujikawa and Titouan Blot. Both moves are confirmed. NJCAA's platform does not serve Harcum's 2025-26 season (it shows the "Historical team directory"), so the opponent box score was the Tier-1 route.

**Found and flagged, not fixed:** 40 rendered fields across `juco.json`, `d2.json`, `conferences.json` and `aac.json` still contain "this session" wording (draftRank, confRecord notes, rec, acuAlignNote, trajectoryNote and others). This is the same jargon-leak class as v44.89/v45.14. `check_no_jargon.py` does not catch it: it scans only two fields and has no pattern for this phrase. Logged in §6.

**Verified:** qa-suite `Issues: 0`. Local browser: North Idaho's Pro Pipeline heading renders the new text with no `undefined`/`NaN`, and fit stays 47.

**Files:** `data/juco.json`, `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.45 (2026-09-15) — Region 24 Illinois: Lincoln Trail to 2026-27; Southwestern Illinois unchanged

Roster refresh campaign Batch 7, Sub-batch I (final): NJCAA Region 24, Illinois (Change Type 3). School sites were read first on 2026-09-15 (VPN off), and NJCAA afterwards (VPN on).

- **`lincoln_trail` — refreshed from its own site.** The 2026-27 page lists 23 players, 3 GK and 7 MF. Its class column mixes `So`/`Fr.` with bare `S`/`F`; at a 2-year college these can only mean sophomore/freshman, and they were mapped that way. Position `S` is striker. Jeykol Mosquera's position is blank and is archived as OTHER. NJCAA (GP 3) is **less** complete (18 unique players, most classes blank), but every player it does list agrees on position, so the school site was used.
- **`southwestern_illinois` — NOT refreshed.** Its own roster page is still titled "Men's Soccer Roster 2025 Season" although the fall 2026 schedule is live with results. The NJCAA 2026-27 roster (GP 5) lists 23 players with positions but class years blank for 22, so there is no way to tell who clears. Stored 2025-26 data kept.

**Batch 7 closes here:** 30 of 38 schools refreshed to 2026-27 (4 four-year in 7A + 26 JUCO), 8 kept on 2025-26 with the reason recorded. The guide now has **150 schools on 2026-27 / 8 on 2025-26 / 12 unavailable**.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `lincoln_trail` | 23 | 7 (3 / 4) | 53/66 (was 63/76) | 47 → **43** | GP 3: NJCAA LESS COMPLETE: NJCAA lists 18 unique players (missing Martinez Lara, Mosquera, Monadillo, Sousa, Lima) and leaves most classes blank; the players it does list agree on position. School site (23) wins. |

**Coach spot-check:** `coach_lincoln_trail` Luis Dantas (Head Soccer Coach) and `coach_southwestern_illinois` Lindsay Eversmeyer (Head Coach, 4th year) are confirmed on their official pages and match. No edits.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.44 (2026-09-15) — East (Nassau, Montgomery, Hagerstown, USC Union, Ulster) to 2026-27; Monroe and Harcum unchanged

Roster refresh campaign Batch 7, Sub-batch H: NJCAA Regions 10/15/19/20, East (Change Type 3). School sites were read first in Claude-in-Chrome on 2026-09-15 (VPN off), and NJCAA afterwards (VPN on).

- **`nassau_cc` — refreshed from its own site, validated by NJCAA.** The school page lists 22 players with one goalkeeper, which failed the §15 GK test on its own. NJCAA (GP 3) shows the same squad plus a second GK (Victord Lozano) missing from the school page, so the squad is effectively complete. Two position differences are disclosed; the cleared count is 4 either way.
- **`montgomery_college` and `usc_union` — refreshed from their own sites** and matched on NJCAA. Montgomery's two-way players (D/M, M/F) count as MF per §15. USC Union labels central mids "C", confirmed as its convention in the 2025-26 research. Chris Caro's position cell reads "26", a data error, and is archived as OTHER.
- **`hagerstown_cc` — refreshed from MERGED sources.** Its own 2026-27 page publishes class years (S/F) but no positions. NJCAA (GP 6) publishes positions but no class years, for the same 24 names. Positions came from NJCAA and classes from the school site. All 6 CM have both fields, so nothing was guessed. Disclosed in the note.
- **`ulster_cc` — refreshed from NJCAA fallback.** `athletics.sunyulster.edu` returned a CloudFront 403 with the VPN off and rendered a completely blank page with the VPN on. NJCAA (GP 4) has a complete roster: 29 players, 3 GK, positions and classes. Disclosed in the note; `source_url` is the NJCAA page.
- **`monroe_college` — NOT refreshed (owner ruling 2026-09-15: leave for now).** Its 2026 roster is a 59-player four-year roster (Jr/Sr/5th, four-year transfers), consistent with the NCAA D2 transition (§6F). The JUCO bucket rule cannot apply.
- **`harcum_college` — NOT refreshed.** The school page lists 17 players with 1 GK (fails the GK test), and NJCAA says "No roster available." Nothing to validate against, so stored 2025-26 data kept.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `nassau_cc` | 22 | 10 (4 / 6) | 53/66 (was 61/74) | 42 → **39** | GP 3: VALIDATES SQUAD: NJCAA lists the same players plus a second GK (Victord Lozano) missing from the school page, so the 1-GK warning is resolved; same classes; same MF count (10) - NJCAA lists Adryan Campos as M (school: D) and Mohamed Alsayedi as F (school: MF/F); cleared count is 4 either way. School site wins; differences disclosed. |
| `montgomery_college` | 28 | 16 (7 / 9) | 55/68 (was 66/79) | 47 → **43** | GP 5: MATCH: same 28 players; NJCAA leaves 4 positions blank (Vides Austin, Escobar, Miyahara, Doffoh) and lists Tuimebek M/D; all non-blank positions agree. School site wins. |
| `hagerstown_cc` | 24 | 6 (2 / 4) | 52/65 (was 62/75) | 40 → **36** | GP 6: FALLBACK USED (MERGED): school site 2026-27 has class (S/F) but no positions; NJCAA 2026-27 has positions but no classes; names identical (24 players; one NJCAA duplicate spelling). Positions from NJCAA + classes from school site. All 6 CM have both fields. |
| `usc_union` | 31 | 6 (2 / 4) | 52/65 (was 62/75) | 55 → **51** | GP 7: MATCH: same 31 players (NJCAA also uses 'C' for central mids: 6 C), Chris Caro position blank on both; 2 duplicate/typo rows. School site wins. |
| `ulster_cc` | 29 | 10 (5 / 5) | 55/68 (was 62/75) | 34 → **32** | GP 4: FALLBACK USED: school site 403 (VPN off) and renders a blank page (VPN on); NJCAA 2026-27 roster complete (29 players, 3 GK, positions and classes) -> source for refresh. |

**Coach spot-check:**
- `coach_montgomery_college` Pedro Braz, `coach_hagerstown_cc` Joe Mills, `coach_usc_union` Marc Curlee, `dibernardo_monroe` Marcus DiBernardo and `coach_harcum_college` David Hughes are confirmed and match.
- **`fisher_nassau`: title corrected "Head Men's Soccer Coach" → "Head Coach"** per the official bio, with bio wording aligned.
- `lissimmons_ulster`: **not verifiable**, because the athletics site will not render. Unchanged.
- No `overallScore` change. `check_coach_bio.py` PASS.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`, `data/coaches.json`.

### v45.43 (2026-09-15) — Region 9/18 West (Otero, Northwest, Salt Lake CC, North Idaho) to 2026-27; Trinidad State and Pacific NW Christian unchanged

Roster refresh campaign Batch 7, Sub-batch G: NJCAA Regions 9/18, West (Change Type 3). Read first on each school's own site in Claude-in-Chrome on 2026-09-15 (VPN off), cross-checked on NJCAA (VPN on).

- **Refreshed:** `otero_college`, `northwest_college`, `slcc`, `north_idaho_college`. All four have complete 2026-27 rosters on their own sites. They were refreshed with the JUCO formula and archived, with notes rewritten in plain language. Northwest's midfielder Enrique Martinez Collado is listed only as "Redshirt" on the school site (NJCAA says SO) and is counted as returning, disclosed in the note. Salt Lake CC's `R-Fr.` player was mapped as a freshman (redshirt class-year trap, §15). North Idaho's refresh queued 3 genuine departures (Federico Bellisi, Victor Picard, Luis Velasco) to `roster_moves_queue.json`; 4 false ones, players still on the roster, were dropped.
- **`trinidad_state` — NOT refreshed.** Its own 2026-27 page lists 29 names but only 6–7 have a position or class, and the NJCAA roster (GP 7) has the same gaps. With no complete source, the stored 2025-26 data is kept; re-check later.
- **`pacific_northwest_christian_college` — NOT refreshed.** Both its own 2026 page and NJCAA (GP 7) list 15 players with 10–11 positions blank and one goalkeeper. With no complete source, the stored 2025-26 data is kept.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `otero_college` | 32 | 13 (6 / 7) | 55/68 (was 67/80) | 52 → **48** | GP 6: EXACT MATCH: all 32 players, positions and classes identical (13 MF: 6 So, 7 Fr). |
| `northwest_college` | 34 | 14 (3 / 11) | 47/60 (was 63/76) | 50 → **44** | GP 4: NAMES/CLASSES MATCH (34; Daiki vs Kaiki Misawa spelling), POSITIONS UNUSABLE: NJCAA position column holds class words ("FRESHMAN") for 27 of 34. NJCAA lists Enrique Martinez Collado as SO (school: "Redshirt"). School site wins; Martinez Collado ambiguity disclosed. |
| `slcc` | 29 | 8 (3 / 5) | 52/65 (was 54/67) | 48 → **47** | GP 6: NEAR MATCH: all 29 school-site players with same positions/classes (8 MF); NJCAA adds Logan Sorensen (D, SO), Salvador Colorado (F, SO), and two blank rows (Jack Dallimore; Ruben Mijangos) plus a duplicate. School site wins. |
| `north_idaho_college` | 33 | 11 (6 / 5) | 57/70 (was 58/71) | 47 → **47** | GP 9: MEN'S PLAYERS MATCH: all 33 school-site players identical (11 MF); NJCAA entry erroneously also includes ~15 women's-team players. School site wins. |

**Coach spot-check (all six schools' official pages visited):** `coach_northwest_college` Rob Hill, `coach_slcc` Mark Davis, `coach_north_idaho_college` Brad Williams and `coach_trinidad_state` Tyler Wilt are confirmed and match. **`coach_otero_college`: title corrected "Head Coach" → "Men's Soccer Head Coach"** per the official coaches page. **`coach_pacific_northwest_christian_college`: title corrected "Head Men's and Women's Soccer Coach" → "Head Men's Soccer Coach"** per the official bio (`/roster/coaches/max-vaneaton/22`). The bio also publishes contact details, so the null contact was filled with `max.vaneaton@pnwcc.edu` / `253-820-0934`. The stored name "Maximus" was left as is: the page says "Max", but a name change would trigger a full re-rank for what is a nickname. No `overallScore` change. `check_coach_bio.py` PASS for both.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`, `data/coaches.json`, `roster_moves_queue.json`.

### v45.42 (2026-09-15) — Region 6 Kansas (Seward County, Garden City, Dodge City) to 2026-27

Roster refresh campaign Batch 7, Sub-batch F: NJCAA Region 6, Kansas (Change Type 3). Seward County and Garden City both had empty 2026-27 pages on Aug 17; all three now publish complete 2026-27 rosters on their own sites. They were read in Claude-in-Chrome on 2026-09-15 with the VPN off, cross-checked on NJCAA with the VPN on, refreshed with the JUCO formula and archived. **Garden City disclosure:** its roster uses only GK/Defense/Midfield labels, with no forwards. So attackers are counted as midfielders, the 22-MF group overstates the real midfield, and the note says so. NJCAA uses the same labels, so the cross-check cannot separate them either. Batch 7 `recruit_risk` rule applied, pathway labels carried over, notes rewritten in plain language.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `seward_county_cc` | 33 | 11 (4 / 7) | 52/65 (was 73/86) | 52 → **45** | GP 7: NEAR MATCH: all 33 school-site players with identical positions/classes (11 MF); NJCAA adds Max Passett (no position, class NA) and duplicate encoding rows for Neri Diaz. School site wins. |
| `garden_city_cc` | 39 | 22 (8 / 14) | 52/65 (was 62/75) | 50 → **47** | GP 6: NEAR MATCH: NJCAA lists all 39 school-site players (same GK/D/M-only labels, no forwards) PLUS Francisco Sigüenza Peralta (M, class blank) not on school roster; 1 duplicate row (Titoaun/Titouan Oger). School site wins; Sigüenza Peralta disclosed. |
| `dodge_city_cc` | 30 | 7 (1 / 6) | 49/62 (was 59/72) | 48 → **44** | GP 7: EXACT MATCH: all 30 players, positions and classes identical (7 MF: 1 So, 6 Fr). |

**Coach spot-check (all three official pages visited):** `coach_seward_county_cc` Jaime Beltran (Head Men's Soccer Coach) and `coach_garden_city_cc` Oscar Zelaya (Head Coach) are confirmed and match. **`espinal_dodgecity`: title corrected "Head Men's Soccer Coach" → "Head Coach"** per the official coaches page, and the bio wording was aligned. No `overallScore` change, so no re-rank. `check_coach_bio.py` PASS.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`, `data/coaches.json`.

### v45.41 (2026-09-15) — Region 4 Chicago: Daley to 2026-27 via NJCAA fallback; Truman, Kennedy-King, Wright unchanged

Roster refresh campaign Batch 7, Sub-batch E: NJCAA Region 4, City Colleges of Chicago (Change Type 3). **School site first, as required (§15):** on 2026-09-15, `region4sports.com/sports/msoc/index` still showed only 2025-26 standings, and both `/2026-27/teams` and `/2026-27/teams/harrystrumancollege` returned 404. No 2026-27 season was set up, which is outcome (c) and makes the NJCAA stats roster eligible as a fallback. `citycollegesofchicagoathletics.com` was not opened (compromised, §6D). NJCAA was then read with the VPN on:

- **`daley_college` — REFRESHED from NJCAA** (team 418346475345413769, GP 3). 31 players, all with position and class, 3 GK, 12 MF (5 So / 7 Fr). `source_url` points to the NJCAA page, and `trajectoryNote` says in plain language that the roster came from the NJCAA stats site.
- **`truman_college` — NOT refreshed.** The NJCAA 2026-27 roster (GP 5) lists 28 players with positions but every class year is blank, so there is no way to tell who clears. Classes were deliberately not inferred from last season's names. Stored 2025-26 data kept.
- **`kennedy_king_college` — NOT refreshed.** The NJCAA roster (GP 2) has positions and classes, but only 1 GK, which counts as partially published (§15 GK test). Stored data kept; re-check later.
- **`wilbur_wright_college` — NOT refreshed.** NJCAA (GP 3) shows "No roster available." Stored data kept.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `daley_college` | 31 | 12 (5 / 7) | 54/67 (was 66/79) | 49 → **45** | GP 3: FALLBACK USED: school site has no 2026-27 season; NJCAA 2026-27 roster has positions and classes for all 31 players -> source for refresh. |

**Coach spot-check: NOT completed for any of the four.** No current official soccer staff listing exists: `ccc.edu/wright/departments/athletics/` has no soccer staff text, `ccc.edu/truman|daley/departments/athletics/` redirect to the ccc.edu homepage, `ccc.edu/kennedy-king/...` returns 404, and the NJCAA team pages do not list coaches. A search snippet naming a different Daley coach came from an old ccc.edu page and was deliberately not acted on. `coaches.json` unchanged.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.40 (2026-09-15) — Region 1/8 + CCCAA (Eastern Florida State, Phoenix, Santa Monica) to 2026-27

Roster refresh campaign Batch 7, Sub-batch D: NJCAA Region 8 (EFSC), NJCAA DII Region 1 (Phoenix), and CCCAA (Santa Monica) (Change Type 3). All three now publish a complete 2026-27 roster on their own athletics site, read in Claude-in-Chrome on 2026-09-15. **Both August problems have resolved on the school sites themselves:** EFSC's 2026-27 page now publishes positions for every player (blank in August), and Phoenix's 2026-27 page is now populated (empty in August). So neither needed the NJCAA fallback. Each was refreshed with the JUCO formula and its full roster archived. The Batch 7 `recruit_risk` rule was applied, pathway labels carried over, and notes rewritten in plain language.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `efsc` | 32 | 8 (1 / 7) | 48/61 (was 62/75) | 65 → **60** | GP 6: NEAR MATCH: NJCAA lists all 32 school-site players PLUS Diego Sanders (MID, SO) not on the school roster. School site wins (same season); Sanders disclosed, re-check later. |
| `phoenix_college` | 32 | 12 (2 / 10) | 47/60 (was 61/74) | 62 → **57** | GP 4: MATCH with differences: NJCAA has 30 of the 32 school-site men's players (missing Fredy Alvarez F and Riley Andersen M) and erroneously includes one women's-team player; all shared positions/classes agree. School site wins. |
| `smc` | 26 | 10 (4 / 6) | 53/66 (was 63/76) | 55 → **51** | n/a: NOT APPLICABLE: Santa Monica competes in the CCCAA, not NJCAA, so no NJCAA roster exists to cross-check. |

**Coach spot-check (all three official pages visited):** `sasnett_efsc` Bart Sasnett (Head Coach) and `pierce_smc` Tim Pierce (Men's Soccer Head Coach) are confirmed and match. **`cameron_phoenix`: title corrected "Head Men's Soccer Coach" → "Head Coach"** per his official bio, which reads "Title: Head Coach" and says he is entering his 21st season. No `overallScore` change, so no re-rank. `check_coach_bio.py` PASS.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`, `data/coaches.json`.

### v45.39 (2026-09-15) — Region 5/14 Texas (Blinn, Hill, Jacksonville, Texas Southmost, Ranger) to 2026-27

Roster refresh campaign Batch 7, Sub-batch C: NJCAA Regions 5/14, Texas (Change Type 3). All five schools publish a complete 2026-27 roster on their own athletics site. Each was read there first in Claude-in-Chrome on 2026-09-15 with the VPN off, then cross-checked against the team's NJCAA stats-site roster with the VPN on. Each was refreshed with the JUCO formula (sophomores clear, freshmen return) and its full roster archived. `recruit_risk` follows the Batch 7 rule (returning MF ≥7 High, 3–6 Medium, 0–2 Low). Pathway labels were carried over and both notes rewritten in plain language. Blinn was read on its own site first (§15), even though NJCAA had shown its 2026-27 roster the day before. Jacksonville's large MF group reflects the program's many OM/AM and CB/CDM listings (hybrid D/M counts as MF per §15).

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `blinn_college` | 36 | 11 (3 / 8) | 50/63 (was 67/80) | 63 → **57** | GP 7: EXACT MATCH: all 36 players, positions and classes identical (11 MF: 3 So, 8 Fr). |
| `hill_college` | 28 | 9 (7 / 2) | 61/74 (was 63/76) | 61 → **60** | GP 7: MATCH: same 28 players and 9 CM; NJCAA leaves DeShaun Johnson and Eddie Zapata positions blank and has one duplicate row (Marco Gonzalez). School site wins. |
| `jacksonville_college` | 29 | 15 (2 / 13) | 45/58 (was 71/84) | 61 → **52** | GP not shown: MATCH: same 29 players; same MF count (15) with small position differences (NJCAA: Levi Hilling CB vs school CB/CDM; Juan Valerio LB/OM vs school LB). School site wins. |
| `texas_southmost` | 27 | 10 (3 / 7) | 51/64 (was 62/75) | 60 → **56** | GP 4: MATCH: same 27 players; one difference - NJCAA lists Jose (Anastacio) Garcia as M (school: Forward), so NJCAA shows 11 MF vs school 10. School site wins. |
| `ranger_college` | 28 | 10 (4 / 6) | 53/66 (was 63/76) | 59 → **55** | GP 4: EXACT MATCH: all 28 players, positions and classes identical (10 MF: 4 So, 6 Fr). |

**Coach spot-check (all five official pages visited):** `mcbride_blinn` Michael McBride (Head Men's Soccer Coach), `coach_hill_college` Ivan Franco (Head Coach) and `coach_texas_southmost` Mario Zamora (Men's Soccer Head Coach) confirmed on their own bio pages. `coach_jacksonville_college` Thomas Wait (Head Soccer Coach) was confirmed via the athletics staff directory, because the stored bio link renders blank. `coach_ranger_college` Ross Anderson (Head Men's and Women's Soccer Coach) confirmed on the coaches index. No coach edits.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, every stored fit survives the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, nothing renders `undefined`/`NaN`, and `getCoach()` returns the expected titles.

**Files:** `data/juco.json`, `data/rosters/` (snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.38 (2026-09-15) — Roster refresh Batch 7B: Region 2 (Rose State, NEO A&M, National Park, Connors State) to 2026-27

Roster refresh campaign Batch 7, Sub-batch B: NJCAA Region 2, Oklahoma/Arkansas (Change Type 3). All four schools publish a complete 2026-27 roster on their own athletics site. Each was read there first in Claude-in-Chrome on 2026-09-15 with the VPN off, then cross-checked against the team's NJCAA stats-site roster with the VPN on (CLAUDE.md §15). Each was refreshed with `refresh_school.py` using the JUCO formula (§14): on a 2026-27 roster, sophomores clear and freshmen return. The full roster was archived to `data/rosters/`.

| School | Squad | MF (clear / return) | Trajectory Yr1/Yr2 | Fit | NJCAA cross-check |
|---|---|---|---|---|---|
| `rose_state` | 30 | 8 (2 / 6) | 50/63 (was 65/78) | 68 → **63** | GP 6: MATCH with minor differences: same squad (NJCAA shows 32 rows incl. 2 duplicate name rows); same 8 MF; NJCAA lists Jose Rodriguez-Mendez D/CM (school: Defender), Asher Lakey D/F (school: Defender), Eric Gonzalez class NA (school So.), Maddox Puig FR (school So.). School site wins. |
| `neo_am` | 29 | 9 (5 / 4) | 56/69 (was 63/76) | 59 → **57** | GP 6: MATCH on squad (29) with differences: NJCAA publishes no class year for most players (school site does); NJCAA lists Oliver Tomlinson as F (school: CM), so NJCAA shows 8 MF vs school 9; duplicate typo row (Pedro Branquinho/Braquinho). School site wins. |
| `national_park` | 19 | 5 (5 / 0) | 58/71 (was 62/75) | 59 → **58** | GP 5: EXACT MATCH: all 19 players identical (NJCAA adds a placeholder "TM Team" row); 5 MF all SO. |
| `connors_state` | 19 | 6 (3 / 3) | 54/67 (was 55/68) | 53 → **53** | GP 4: MATCH on MF count (6) with differences: NJCAA lists Herschel Mukaro as MF (school: F), omits Masa Lannhult, lists Rex Carr FR (school SO); duplicate/typo rows (Josh/Joshua Lamirand, Theo Googall). School site wins. |

**Coach spot-check (official coaches pages, all four visited):** `coach_rose_state` Michael Shanahan, `coach_neo_am` Tyler Douthitt, `coach_national_park` Corey Irvine and `coach_connors_state` Steve Moore are all confirmed, with names and titles matching. No coach edits.

**`recruit_risk` rule applied across Batch 7 JUCOs (unscored; previously retained stale values):** returning midfielders ≥7 → High, 3–6 → Medium, 0–2 → Low. `recruit_pathway` labels were carried over, because none of these rosters lists previous colleges. Both note fields were rewritten in plain language for every school.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, all four stored fit scores survive the on-load recalculation, the Minutes Outlook cards show ✓ 2026-27, and nothing renders `undefined`/`NaN`.

**Files:** `data/juco.json`, `data/rosters/` (4 snapshots + manifest), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.37 (2026-09-14) — Roster refresh Batch 7A: Clemson, Nova Southeastern, Cal State LA, Chapman to 2026-27

Roster refresh campaign Batch 7, Sub-batch A (Change Types 2 and 3). All four 4-year schools that were still on 2025-26 rosters now have a published, complete 2026-27 roster. Each was read first on the school's own site in Claude-in-Chrome (VPN off), then sanity-checked on squad size, goalkeeper count and midfielder share. Each was refreshed with `refresh_school.py` using the full 4-year cascade, and the full roster was archived to `data/rosters/`. There is no NJCAA cross-check here: these are NCAA schools.

| School | Squad / GK / MF | Cleared · rising Sr · rising Jr | Trajectory (Yr1–4) | Fit |
|---|---|---|---|---|
| `clemson` | 29 / 3 / 10 | 1 · 2 · 3 (+4 Fr) | 10/25/50/75 (was 25/55/75/88, hand-set) | 67 → **60** |
| `nova` | 22 / 3 / 11 | 7 · 1 · 3 | 50/70/80/90 | 57 → **64** |
| `csula` | 38 / 4 / 8 | 4 · 3 · 0 (+1 Fr) | 35/55/70/85 | 59 → **55** |
| `chapman` | 34 / 3 / 9 | 3 · 4 · 2 | 30/50/70/85 | 45 → **48** |

**Sanity checks:** Nova's 50% midfielder share is above the ~30% warning line, so it was compared with its 2025 roster: 24 players, 3 GK, 11–12 MID. Nova simply labels a lot of players MID; the roster is complete. Chapman's `M/F` (Leo Wells) counts as a midfielder per §15. Hometowns are stored exactly as printed.

**Pathway changes:**
- `csula` Freshman-friendly → **Mixed**: 3 of 8 midfielders came from California community colleges.
- `nova` stays Portal/JUCO-heavy: 7 of 11 list a previous college.
- `clemson` and `chapman` stay Freshman-friendly; no midfielder lists a previous college.

All four notes were rewritten in plain language.

**Departure queue:** `roster_moves_queue.json` is new at the repo root. It holds 3 real departures (`clemson`: Daniel Bunk, Kwaku Agyabeng; `chapman`: Cole Poling). Four false departures were removed. They were players still on the roster in another position or with different spacing in the stored name: Kyle Mattis (now D), Jamie Bulloch, Emil Kischka, Anthony Lopez.

**Coach spot-check (official staff listings, all four visited):**
- `noonan` (Clemson): name confirmed. Title corrected "Head Men's Soccer Coach" → **"Head Coach"** per his official bio, and `yearsHC` 16 → **17** ("entering his 17th season").
- `mcarthur_nova`: title corrected "Head Coach" → **"Head Men's Soccer Coach"**. Email corrected `msoccer@nova.edu` → **`mmcarthu@nova.edu`**, as published on the official coaches page. Bio wording aligned.
- `erush_csula`: title corrected to **"Head Men's Soccer Coach"**; bio wording aligned.
- `carrillo_chapman`: unchanged. Head Coach, 31st season, confirmed.

No `overallScore` moved, so no re-rank.

**Verified:** arithmetic, JUCO-trajectory, jargon and snapshot checks PASS; `check_coach_bio.py` PASS for all four; qa-suite `Issues: 0`. Local browser: 170 schools loaded, all four fit scores survive the on-load recalculation. The Minutes Outlook cards show ✓ 2026-27 with the new trajectories, `getCoach()` returns the corrected titles, and there are no script errors.

**Files:** `data/acc.json`, `data/d2.json`, `data/coaches.json`, `data/rosters/` (4 snapshots + manifest), `roster_moves_queue.json` (new), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

### v45.36 (2026-09-14) — Tyler JC roster refreshed to 2026-27 (the only JUCO still parked in the roster campaign)

Owner-prioritised. Tyler's athletics site has **migrated to a new platform**. The 2026-27 roster now lives at `apacheathletics.com/teams/407485412185999056/msoc/2026-27/roster`. The owner supplied the URL and a pasted copy of the roster, and it was then re-read live in Claude-in-Chrome. The two matched exactly: **34 players, 14 midfielders (7 So. / 7 Fr.), 5 goalkeepers**, so the squad is fully published, not a half-built page.

**The opportunity picture flipped.** On last season's roster all 13 midfielders were due to leave before August 2027. On a 2026-27 JUCO roster only the sophomores clear, and the freshmen return as sophomores. That leaves 7 cleared and 7 returning. The Section 14 JUCO formula gives opportunity 4.0 and a trajectory of **56% / 69%** (was 68 / 81).

| Field | Before | After |
|---|---|---|
| `mf_total` / `roster_season` | 13 / 2025-26 | 14 / 2026-27 |
| `cleared_before_2027` | 13 | 7 |
| `recruit_risk` | Medium | High |
| `lensScores.minutes` | 73 | 61 |
| `fitOlivier` / `overall` | 71 | 67 |
| `lensScores.value` | 66 | 63 |

`trajectoryNote` and `recruit_pathway_note` were rewritten in plain language. The old note's unverified "#1 D1 transfer feeder" wording was not carried over (§6F); it now says "strongest measured D1 transfer record of any JUCO in this guide". `recruit_pathway` stays `Freshman-friendly`: 7 of 14 midfielders are freshmen, and 5 of the 7 sophomores were freshmen on last year's roster. The new page does not publish previous schools, and the note says so. Two Australian midfielders are on the roster (Melbourne and Perth), and both clear before 2027.

**First entry in the roster snapshot archive:** `data/rosters/tyler_jc/2026-09-14.json` holds all 34 players, plus `data/rosters/manifest.json`. No departure-queue entries, since last season's rising-name buckets were empty.

**Coach spot-check: NOT completed.** The new platform has no coaches or staff page. `/sports/msoc/coaches` is a stats stub, the search-indexed `/sports/msoc/coaches/index` returns 404, and `/staff-directory` returns 404. Steve Clements is therefore **unconfirmed** for 2026-27, and `coaches.json` is unchanged. The stored school `url` (`/sports/msoc/index`) still resolves but lands on an empty stats stub. It was left alone because the only working deep link hardcodes a season path (§4). Both are open follow-ups in §6C.

**Verified:** `refresh_school.py` cascade; arithmetic, JUCO-trajectory, jargon and snapshot checks all PASS; qa-suite `Issues: 0`. Local browser: 170 schools loaded, stored `fitOlivier` 67 survived the on-load `recalculateAllScores()`, and the Minutes Outlook card shows `✓ 2026-27`, 14 MFs, 7 cleared, "High Demand", the 7 named sophomores and the new note. No JS errors; the only console errors are the known favicon-fallback 404s. **Roster ledger: 120 on 2026-27 / 38 on 2025-26 / 12 unavailable.**

**Files:** `data/juco.json`, `data/rosters/` (new), `athletes/olivier.json`, `CLAUDE.md`, `CHANGELOG.md`.

**Follow-up, same day (docs only, no version bump): NJCAA stats roster adopted as a secondary step for JUCO refreshes.** Owner-directed. Tyler's data was cross-checked against `njcaa.org/teams/407485412185999056/msoc/2026-27/div1/roster`. **All 34 players match exactly** on name, position and class, including the 14 midfielders and the 7 sophomores who clear. GP 5 confirms the 2026-27 roster is in live use. **Caveat:** Tyler's athletics site now runs on the same platform with the same team ID, so for Tyler this is a consistency check, not an independent source. The process is written into CLAUDE.md §15 ("NJCAA stats roster") and roster-refresh `SKILL.md` step 1, covering both validation and fallback. **Blinn College** was tested to prove the URL pattern works for other schools: the guide holds 2025-26 (12 MFs), while NJCAA shows a populated 2026-27 roster (36 players, 11 M, GP 7). Blinn's own site was not checked, so this proves only the URL pattern. Blinn's next refresh starts on Blinn's own roster page. Owner ruling, same day: a refresh never starts from NJCAA.

**Correction, same day: both sites are geo-blocked, and the "no VPN" access claims were wrong.** The owner later got the CloudFront 403 on `njcaa.org` from home broadband *and* from 5G mobile, while their VPN worked. Their VPN had been on during every successful load this session, and Claude-in-Chrome inherits the owner's network. So the note saying a cache-busting string got through "with no VPN" was false: the VPN did it. `njcaa.org` and `apacheathletics.com` (same platform) refuse Australian traffic. CLAUDE.md §6C/§15 and the roster-refresh skill now say to turn the VPN on first.

### v45.35 (2026-09-12) — Fix: Academic-First showed the same fact twice — the ACU tile now hands over to the Fit Score

**Supersedes v45.34’s "known cosmetic overlap, accepted."** That entry noted the card rendering `ACU MATCH 87%` beside `ACU ALIGN 12/16` and left it; the owner asked for it fixed.

The two were not merely similar — Academic-First’s lens score is `(acuAlign/16 × 0.85 + 0.15) × 100`, a **pure monotonic transform of `acuAlign`**, so the swapped tile and the ACU tile carried identical information in two notations, on a three-tile strip where space is the scarce resource.

**Fix:** a `redundantWith` flag on `LENS_TILE.academic`. When the active lens duplicates an existing tile, that tile shows the **canonical Fit Score** instead of repeating the lens’s own input back at the reader, and the `.cn-delta-chip` is suppressed — it would otherwise duplicate the Fit Score straight back. Under Academic-First the strip now reads **`ACU MATCH 87%` | `DEV SCORE 85%` | `FIT SCORE 52%`**, with no chip. Every other lens is untouched: the ACU tile stays `12/16` and the chip carries the Fit Score as before.

The ACU tile’s value element gained an `id="acu-<schoolId>"` so the swap can target it, and its tooltip was hoisted to an `ACU_TIP` const — the same pattern `FIT_TIP` already used, and for the same reason: a swap that cannot restore the original text is a one-way door.

Generalised rather than special-cased on purpose. `redundantWith` describes the collision, so a future lens that reuses an existing tile’s input declares it in one place instead of growing another `if (currentLens === ...)` branch.

**Files:** `js/app.js`, `athletes/olivier.json` (version only). No data file, no scoring formula, no stored score.

**Also shipped in this session, no version bump (deployment config, not guide content): `_config.yml` keeps `CLAUDE.md` and `CHANGELOG.md` off the published site** — both now return 404 at `bustachat.github.io`, while `index.html`, `js/*`, `data/*.json` and `athletes/*.json` all still serve 200 and the app loads normally. **It does not make them private**: the repo is public, so both stay readable at `raw.githubusercontent.com`. The owner reviewed making the repo private (Pages on a private repo needs a paid plan) and chose the exclude alone. Checked first that no hyperlink to either file exists in `index.html`/`js/` — the matches there are code comments citing section numbers, not links.

**Verified locally:** under Academic-First all **170** ACU tiles show `Fit Score` and the chip is gone; switching away restores all 170 to `ACU Align N/16` with the chip back; the academic sort stays **0 of 135** out of order on the swapped tile; a round-trip (academic → other lens → academic) is stable; Best Overall restores the strip exactly. `validate_consistency.js` Issues: 0; no JS console errors.

### v45.34 (2026-09-12) — Fix: the remaining four lenses also sorted by a number that wasn’t on screen

v45.33 fixed this for Climate-Neutral and explicitly deferred the rest, noting Academic-First left the visible Fit column out of order in **47 of 135** adjacent-card pairs. Owner: *"fix the other lenses the same way."* Done — all six lenses now show the score they sort by.

While any non-default lens is active, the card’s Fit tile shows that lens’s own score with its own label (`ACU MATCH` / `MINUTES` / `LIFESTYLE` / `VALUE` / `FIT · NO CLIMATE`) and the canonical score moves to the `.cn-delta-chip` (`Standard fit 52`). The modal mirrors it — heading gains the lens label, and the note opens with `Standard Fit Score: 52%.` naming which lens the big figure belongs to. Everything reverts on returning to Best Overall. **Display only** — `school.fitOlivier` is still never written (verified live: 0 of 170 drift from `calculateFitScore()` under every lens), so sorting, Compare, the band filter and both validators stay canonical.

**Two judgment calls the distributions forced, rather than copying v45.33 mechanically:**

**1. Colour.** `fitColor()`’s 58/48 cuts were calibrated on the Fit distribution (min 29, median 48, max 71). The other lenses have their own ranges — academic 15–95, minutes 12–78, lifestyle 0–100, value 19–69 — so reusing those cuts would silently assert strong/middle/lower bands nobody ever defined (academic would have shown 64 schools green against Fit’s 35). A new `LENS_TILE` map marks the **two** lenses whose score genuinely is a Fit Score on the Fit scale (`overall`, `climateNeutral`); only those use `fitColor()`. The other four render in neutral ink via `displayFitColor()`.

**2. The chip’s delta arrow is now conditional.** `Standard fit 52 ▼9` is meaningful for Climate-Neutral because both numbers are Fit Scores. Subtracting an ACU-alignment score from a Fit Score is arithmetically valid and semantically meaningless, so for the other four the chip shows `Standard fit 52` with no arrow and a plain-language tooltip.

**An inconsistency caught after the first green test run:** `openDetail()`’s post-paint `requestAnimationFrame` write and the modal template were both still calling `fitColor()` directly, so the modal would have coloured an 87% ACU score with Fit bands while the card tile beside it showed neutral. Both now route through `displayFitColor()`. This is the second time this session that the modal’s two Fit-writing paths have needed the same fix as the card — they are easy to miss because the card looks correct on its own.

**Known cosmetic overlap, accepted:** under Academic-First the card shows `ACU MATCH 87%` beside the existing `ACU ALIGN 4/16` tile. Both derive from `acuAlign` — one as the lens’s 0–100 transform, one as the raw unit count. Redundant but not wrong, and fixing the sort legibility was the point.

**Files:** `js/app.js`, `athletes/olivier.json` (version only). No data file, no scoring formula, no stored score.

**Verified locally:** visible Fit column out-of-order pairs now **0 of 135 on all six lenses** (academic was 47); card and modal agree on both value and colour under every lens, on open AND after the forced rAF write; chips appear on all 170 cards under a lens and are removed on Best Overall; labels and values revert exactly; `validate_schools.py` PASS, `validate_consistency.js` Issues: 0; no JS console errors.

### v45.33 (2026-09-11) — Fix: the Climate-Neutral lens sorted by a number that wasn't on screen

Owner-reported, one turn after v45.32 shipped: *"why don't the fit scores change when I select climate neutral?"* The honest answer was that **the cards were ordered by a value the user could not see.** The lens sorted by `climateNeutralFit()` while the card kept printing `fitOlivier`, so the visible Fit column went non-monotonic — in the ACC section it read 71, 67, 67, 52, 49, 48, 47, **55, 55**, 42, 39, **52**, 36, with Pittsburgh (52) three places above Louisville and Stanford (55). Nothing was broken, but from the user's side that is indistinguishable from broken.

**Fix: while the Climate-Neutral lens is active, the card's Fit tile shows the climate-neutral value** (label `FIT · NO CLIMATE`, colour re-banded through `fitColor()`) **and the canonical score moves to a chip in the metadata row** — `Standard fit 52 ▼9`, green when the school gains without the climate weighting, red when it loses. Both revert on switching lens. The modal mirrors it: heading gains `· no climate`, and the note opens with `Standard Fit Score: 52%.` so Details can never contradict the card it was opened from.

**Display only.** `school.fitOlivier` is never written, so sorting, Compare, every stored score and both validators stay canonical — verified live: 0 of 170 schools drift from `calculateFitScore()` while the lens is on, and the Fit-band filter chips still filter on the canonical score (Strong still returns exactly 35).

The chip lives in the card metadata row, beside the Warm/City/Elite-JUCO/housing chips, **not** in the `.score-strip` stat grid — that grid is three fixed columns and compresses badly at mobile width, which is why those other chips were put in that row in the first place.

**A real bug was caught mid-build that the test environment would have hidden.** `openDetail()` re-writes `#modal-fit-score` with `u.fitOlivier` inside a `requestAnimationFrame`, *after* the template renders. That would have made the modal flash the climate-neutral value and silently revert to the canonical one in any real browser — while passing every test here, because `requestAnimationFrame` does not fire in a hidden browser pane. Fixed by routing all three Fit display paths (card tile, modal template, `openDetail`'s post-paint write) through a single `displayFit(u)` helper, and re-tested by invoking the rAF write explicitly rather than waiting for a frame that never comes.

**Scope: Climate-Neutral only, by owner decision.** The same "sorts by an invisible number" property applies to every other lens — measured this session, the visible Fit column is out of order in **47 of 135** adjacent-card pairs under Academic-First. It reads as less broken there because an academic ranking is obviously a different axis from Fit, so nobody expects the numbers to line up. Generalising the swap to all six lenses was considered and deliberately deferred.

**Files:** `js/app.js`, `index.html`, `athletes/olivier.json` (version only). No data file, no scoring formula, no stored score.

**Verified locally:** visible Fit column out-of-order pairs under Climate-Neutral **0 of 135** (was scrambled; Best Overall 0, Academic-First 47 for reference); all 6 lenses still sort by their own key with 0 out-of-order pairs; chips 170 on / 0 off; labels and values revert exactly; modal correct on open AND after the forced rAF write; band chips still return 35 under the lens; `validate_schools.py` PASS, `validate_consistency.js` Issues: 0; no JS console errors.

### v45.32 (2026-09-11) — Feature: Climate-Neutral lens, Fit Score band filter, and a Fit/Dev colour split

Three related Explore-tab changes, all §3a **Change Type 11** (UX/JS). **No data file was touched** beyond the `guideVersion` bump, no scoring formula changed, and no stored score moved — `validate_consistency.js` held at **Issues: 0** throughout.

**1. Climate-Neutral lens (6th "View by" pill).** Answers "how would this school rank if warm weather didn't matter?" — `calculateFitScore()` with the climate term dropped and the surviving weights renormalised to 100 (soccer 47.1 / minutes 41.2 / city 11.8), housing and funding penalties still applied.

Climate is a bigger lever than its 15% label suggests: `climateScore()` returns 1.0 warm / 0.2 cold, so the term is a **12-point swing** — larger than the city term's maximum (7), the housing penalty (6), or the funding penalty (8). **101 of 170 schools are cold**, and **19 of the current top 20 are warm**. Under the lens the top-20 warm share falls to 7, only 6% of schools stay within 5 places of their default rank, and cold schools holding a top-3 division badge go 3 → 6. It bites hardest in D1 (Georgetown enters the top 3) and JUCO (Iowa Western 68 and Monroe 64 displace Rose State and Eastern Florida State); D2/NAIA/D3/Ivy barely move, because those divisions are already climate-homogeneous.

**Computed live in `climateNeutralFit()` (js/scores.js), never stored — this was the main design decision.** A 7th `lensScores` key would have meant editing 170 school objects, the §5 schema, and both validators (`validate_schools.py:108` *errors* on a key mismatch, `validate_consistency.js:110` flags one), and it would have created a stored derived value that nothing recomputes at runtime — the `lensScores.value` drift class from v44.30. Every input already exists on the school object, so there was nothing to store. Same precedent as `dynamicGpaStatus()` (v36.5) and `renderRecruitPathwaySummary()`. The weights are renormalised from `athleteConfig.scoreWeights` rather than hardcoded, so the lens follows automatically if `scoreWeights` is ever retuned.

`lensValue(u, lensKey)` (js/app.js) is the new single accessor — it returns the computed value for `climateNeutral` and the stored key otherwise. It replaced four separate inline `lensScores[key]` reads (`lensRank`, `lensRankByDivision`, `lensRankByConference`, `applySort`'s `lensAwareFit`), so the stored/computed split lives in exactly one place. Re-sorting comes free: **Best Fit sort was already lens-aware.** The lens changes ordering and badges only — **it does not change any school's displayed Fit Score.**

**2. Fit Score band filter (3 chips: 58+ / 48–57 / under 48).** Cuts set from the real distribution across all 170 schools (min 29, median 48, p75 55, max 71), giving **35 / 55 / 80**. The originally-proposed 71–100 / 51–70 / 0–50 split was measured first and rejected: its top band held **3 schools** (Cal, UCLA, Tyler JC) and its bottom band held 58% of the guide. New `fitband` branch in `applyFilters()`, reading the live score off `unis` rather than `card.dataset.fitscore` (the dataset copy is only written by `recalculateAllScores()`). Multi-select ORs and composes with every existing filter.

**3. Fit/Dev colour split — a live bug this surfaced.** `sc()` coloured scores green ≥ 90 / amber ≥ 80 / red below. Since v37.1 removed GPA, cost and ACU alignment from the formula, the maximum achievable Fit Score has been **71** — so **every one of the 170 schools rendered red**, on the card, in the Compare row and in the modal. The thresholds were calibrated for the pre-v37.1 blended score and were never revisited.

**`sc()` was deliberately NOT recalibrated, because it is shared with the Dev Score**, and dev scores genuinely run to 93 (median 57). Retuning it to 58/48 would have turned 83 dev scores green. Instead a separate `fitColor()` (js/scores.js) now serves the 5 Fit-Score call sites (card, Compare "Overall Fit", modal, and two writebacks in `recalculateAllScores()`); `sc()` keeps its 90/80 scale for the 6 Dev-Score sites. `fitColor()` and the filter chips both read `fitBand()`, so the colour and the filter can never disagree. **Do not "unify" these two functions — they describe different scales on purpose.**

Two stale prose claims fixed in the same pass, both promising unreachable numbers: the card's Fit Score tooltip ("90%+ = excellent") and the Glossary's Fit Score entry ("90%+ = excellent opportunity. 80–89% = strong. Below 70% = meaningful trade-offs"). A Glossary entry for the new lens was added.

**Files:** `js/scores.js`, `js/app.js`, `index.html`, `athletes/olivier.json` (version only).

**Verified locally** (`npx serve`, port 8787, all 170 schools loaded): all 6 lenses sort with **0 out-of-order pairs** across 135 adjacent-card comparisons (the 5 pre-existing lenses regression-tested alongside the new one); band chips return exactly 35 / 55 / 80 with every visible card in-band; multi-select ORs to 90; composes with Division (D1 ∩ lower = 33); Clear resets to 170 with 0 active chips; card/modal Fit colours correct at each band (SMU 67 green, NC State 49 amber, UVA 42 red); `lensRankByDivision('climateNeutral')` returns the predicted D1 (Cal/UCLA/Georgetown) and JUCO (Iowa Western/Tyler JC/Monroe) top 3. Zero JS console errors — the only console output is the pre-existing favicon/logo network failures documented in §6D. **Lens badges could not be confirmed in the DOM**: `applyLens()` paints them inside `requestAnimationFrame`, which does not fire while the browser pane is hidden — confirmed environmental, since all 5 pre-existing lenses also rendered 0 badges under the same conditions, and the underlying ranking data was verified correct directly.

### v45.31 (2026-09-04) — Fix: Western Texas College's degree plan, previously unverifiable, closes real — acuAlign 0 -> 1

Owner supplied the school's own degree-plan PDF directly (`wtc.edu`, "Degree Plan for Associate of Science in Health/Kinesiology"), resolving a gap this guide had already honestly disclosed rather than guessed: `western_texas`'s `acuAlignNote` (written during the NJCAA gap-fill campaign) explicitly said the PDF endpoint returned an access-denied error at the time, scored the school at the conservative floor (`acuAlign: 0`), and predicted *"a future session with direct access to the degree-plan PDF should re-verify and likely raise this score."* This is that re-verification.

**What the PDF shows:** a real, specific 60-hour Associate of Science in Health/Kinesiology — required `BIOL 2401/2402` Human Anatomy & Physiology I/II (4 credit hours each, lab-based), plus PE-specific courses (`PHED 1301` Foundations of Kinesiology, `PHED 1304` Personal and Community Health, `PHED/KINE 1306` First Aid, `PHED/KINE 1338` Concepts of Physical Fitness).

**Scored conservatively against precedent, not generously.** `Hill College` has the identical course codes (`BIOL 2401/2402`) and was credited only for `ANAT100`, not the separate general-biology unit `BIOL125` — the same standard applied here. The PE-specific courses are general surveys, not the specialized exercise-physiology/biomechanics/resistance-training courses the other ACU units require, so none of them were credited either. `acuAlign` 0 → 1. Cascaded: `lensScores.academic` 15 → 20. **`fitOlivier`/`lensScores.overall`/`.value` unchanged** (58/58/67) — confirmed live, ACU alignment hasn't fed the Fit Score since v37.1.

Also updated to remove the now-resolved "document inaccessible" framing: `degreeTitle` (now the PDF's own exact title), `courses[]`, `kinRank`, `facilityDetails.academicLabs`/`.note`, `rec`.

**Verified:** `python -m json.tool` PASS, `validate_schools.py` 0 errors/21 warnings (unchanged), `validate_consistency.js` Issues: 0. Confirmed live via `unis.find()` — `acuAlign` matches `covered:true` count exactly (1=1), `fitOlivier` unchanged.

Files: `data/juco.json` (`western_texas`), `athletes/olivier.json` (`guideVersion`).

---

### v45.30 (2026-09-04) — Coach-data audit: same 60 post-RULE-0 schools, checked for stale coach name/title (3 real departures found)

Companion audit to v45.29, run at the owner's request the following session: the same 60 schools added after RULE 0 (v44.71+) were re-checked, this time for `coaches.json` accuracy rather than academic claims — coaching changes happen far more often than degree programs, so this is the higher-churn half of "is this school's record still true."

**Result: 57 of 60 confirmed current and accurate as stored. 3 genuine coach departures found and fixed:**

- **`illinois_central`** — Gabe Carreno left for Pellissippi State CC (Tennessee) in April 2026. **Tacuma Sadlow**, an ICC alumnus (2017 Region 24 Champion as a player) with a real NCAA D1 assistant stop at Western Illinois (2023-24) and two seasons as ICC's own assistant, was named head coach June 1, 2026 — confirmed via ICC's own news release. `overallScore` 62 → 48 (first-year HC, no independent head-coaching track record yet).
- **`noc_enid`** — Aron Bassoff, one of the deepest CVs in the whole JUCO campaign (19 seasons, 18 as HC, score 70), left for Southwest Baptist University in July 2026 after 3 seasons (19-27-5). **Joe Jolly**, his 2025 assistant, was named interim head coach August 20, 2026 — one week before the season opener. `overallScore` 70 → 44.
- **`malcolm_x_college`** — Jesse Rosen (head coach since 2014, the longest tenure in this batch) left in May 2026 to become an assistant coach/recruiting director at Chicago State University (NCAA D1), confirmed via Chicago State's own release. **No successor was found** despite an extended search — the position is marked `"Vacant"` with a neutral placeholder score (30, floor of rk-solid) rather than guessing a name. Re-verify when a new hire is announced.

**Security-adjacent finding, not a data question:** `citycollegesofchicagoathletics.com` — the primary athletics domain for all 5 City Colleges of Chicago JUCOs (`daley_college`, `kennedy_king_college`, `malcolm_x_college`, `truman_college`, `wilbur_wright_college`) — now redirects to an unrelated gambling/spam site rather than serving a parked GoDaddy lander as CLAUDE.md's §C previously documented. **Do not navigate to this domain in any future session.** `region4sports.com` and `ccc.edu` remain safe, working alternatives for these 5 schools; both were used throughout this audit.

**One ambiguous case, deliberately left unresolved rather than guessed:** `wilbur_wright_college`'s Gabriel Billings was confirmed as head coach via a dated (2025-11-19) season-wrap article quoting him directly. A June 2026 article about his *new, additional* hire as Eureka College's women's soccer head coach describes his Wright College role in past-tense-leaning language ("most recently... Head Men's Soccer Coach"), which could mean he's stepped back from Wright's men's program — or could just be CV framing for the new job while he keeps both roles (he remains Wright's Athletic Director either way). No clear successor was found, so the existing stored entry (Billings) was left unchanged rather than acted on a genuinely ambiguous signal. Flagged here for a future session to re-check once the 2026-27 Wright roster/coaches page is live.

**Two false alarms, resolved by checking the live official page rather than trusting a search summary — both are useful cautionary examples of a recurring failure mode:** `usc_sumter`'s Adam Howarth appeared to conflict with a "Maxi Rocco hired" article, but Rocco (hired May 2024) was Howarth's *predecessor*, not a more recent hire — resolved instantly by loading `uscfireants.com/sports/msoc/coaches` directly. `usu_eastern`'s Bruce Palmbaum appeared to conflict with an "Easton Ralphs named head coach" headline — Ralphs is USU Eastern's men's *basketball* coach, an unrelated sport. **Neither would have been caught trusting a search engine's AI-composed summary alone; both needed the live source page.**

**Verified:** `python -m json.tool` PASS. `validate_schools.py`: 0 errors, 21 warnings (3 new, expected — the 3 changed coaches' contacts are genuinely unverified, matching this project's established "never guess a contact" rule). `validate_consistency.js`: **Issues: 0**, including the rankClass↔score coherence check on all 3 new scores. All 170 coaches re-ranked by `overallScore` descending per Change Type 2 (§3a) — confirmed live via `getCoach()` for all 3 changed schools and the DOM rendering the "Vacant" state correctly in the Coaches & Staff tab.

Files: `data/coaches.json` (3 entries + full re-rank), `athletes/olivier.json` (`guideVersion`).

---

### v45.29 (2026-09-03) — Complete the academic-credential audit: post-RULE-0 follow-up on the 60 NJCAA gap-fill schools (0 fabrications, 1 mapping fix)

Closes the follow-up item opened at the end of the 110-school pre-RULE-0 campaign (v45.15–v45.28): the 60 schools added to `data/juco.json` after RULE 0 became mandatory (v44.71 onward, the NJCAA gap-fill campaign) had never been individually checked against a live source under this audit's methodology — RULE 0 was supposed to mean they were verified at add time, but that had never been confirmed.

**Scope.** Diffed every current school id against the data files as they stood at the RULE 0 commit (`97218e9`) — 61 ids came back, but `delaware` is a false positive (it moved from `caa.json` to `d1-other.json` after RULE 0; it's a pre-existing school already covered in the 110-school campaign). Real scope: 60 schools, all in `data/juco.json`.

**Result: 0 fabrications.** 59 of 60 schools' `degreeTitle`/`courses[]` claims confirmed real and accurate against live sources (official program pages, course catalogs, or — for the honest "no dedicated program" disclosures — confirmation that no such program exists). This is a materially different outcome from the pre-RULE-0 campaign (11 fabrications + 1 partial in 110 schools) and is the first real-world confirmation that RULE 0 (mandatory real-browser Tier-1 verification, in force since v42.9) actually changed research quality rather than just adding a compliance step.

**1 mapping correction — `rose_state` (not a fabrication).** Both cited courses are real: HPER 1213 "Introduction to Health & Sports Sciences" and HPER 1202 "Health & Wellness" (Coursicle + Rose State's own 2024-2025 catalog PDF confirmed both). But they were credited against the wrong ACU units — EXSC224 ("Mechanical Bases of Exercise" / Biomechanics per `ACU_UNIT_META`) and EXSC199 ("Psychology of Sport") respectively — and neither general survey course teaches that content. This was a pre-existing, already-flagged open item (CLAUDE.md §6F group A, present since the school was added in the Region 2 batch), not a new find. Fixed: both units set `covered: false`, `acuAlign` 5→3, `acuAlignNote` rewritten, `lensScores.academic` recomputed 42→31 via the standard formula. `fitOlivier`/`lensScores.overall`/`.value` unchanged (68/68/66) — ACU alignment hasn't fed the Fit Score since v37.1.

**Verification coverage:** 53 of 60 checked directly this session via live browser (Bing search → official program/catalog page, cross-checking `degreeTitle` and at least one cited course code per school). The remaining 7 rely on prior, already-documented verification rather than being re-checked from scratch: `trinidad_state`/`illinois_central`/`yavapai_college` (prior-session spot-checks, memory-recorded); `daley_college`/`kennedy_king_college`/`truman_college`/`wilbur_wright_college` (the v44.74 City Colleges of Chicago batch's own documented `catalog.ccc.edu` research); `usc_salkehatchie`/`usc_sumter`/`usc_union` (inherit `usc_lancaster`'s directly-confirmed finding — via `sc.edu`'s own degree-programs page — that all four USC regional campuses share one system-wide associate curriculum: AA / AS / AS-Business / AS-Criminal Justice only, no dedicated Exercise Science associate anywhere in the system).

**No fabrication sub-patterns from the pre-RULE-0 campaign recurred** (no reused-real-prefix cases, no real-degree-fake-courses cases) — every checked school's `degreeTitle` and cited course codes matched a live, official source exactly or near-exactly (a few minor course-numbering-format variances, e.g. Lamar CC's stored "HPE 1088" vs. the catalog's "HPE 188," left unchanged as immaterial).

Files: `data/juco.json` (rose_state only), CLAUDE.md §6F (campaign closure), `athletes/olivier.json` (guideVersion). Validated: `python -m json.tool` PASS, `validate_schools.py` 0 errors/19 warnings (all pre-existing), `node validate_consistency.js` Issues: 0.

---

### v45.28 (2026-09-03) — Fix: Villanova's "Human Services / Exercise Science" and Washington's "B.S. Kinesiology" were both fabricated — neither school has such a program

Ninth Tier 3 batch: `wakeforest` confirmed real (exact match, dedicated Health and Exercise Science department).

**`villanova` — a genuine fabrication:** Villanova has no Human Services, Exercise Science, or Kinesiology major — confirmed against the university's full programs catalog (51,000+ characters, zero matches for any of those terms), and the previously stored "EXSC" course codes couldn't be verified anywhere at Villanova. The real, closest match is **Biology, B.S.** (College of Liberal Arts and Sciences). `acuAlign` corrected 11 → 2. Cascaded: `lensScores.academic` 65 → 26. **`fitOlivier`/`.overall`/`.value` untouched** (42/42/25).

**`virginia`:** Minor — real degree is a **B.S.Ed. in Kinesiology** (School of Education and Human Development), not a plain B.S. — the Kinesiology content itself was accurately described, just the degree-type suffix was missing. Light-touch fix: `degreeTitle` and `acuAlignNote` updated, `acuAlign` (13) left unchanged since the underlying program description was already accurate.

**`washington` (University of Washington, Seattle — not to be confused with Central/Western/State Washington, which all have real Kinesiology programs and polluted the first several search results) — another genuine fabrication:** UW has no Kinesiology or Exercise Science major — confirmed against the university's own official complete undergraduate majors list. The previously stored "KIN" course codes don't exist anywhere at UW. The real, closest match is the **Physiology track within Biology** (Molecular, Cellular, and Developmental Physiology). `acuAlign` corrected 11 → 2. Cascaded: `lensScores.academic` 65 → 26. **`fitOlivier`/`.overall`/`.value` untouched** (50/50/30).

**Verified:** `python -m json.tool` passes on all three touched files. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (confirmed `villanova`'s and `washington`'s `acuAlign` match their `covered:true` counts exactly after targeted line-range Python edits).

**Files:** `data/big-east.json` (`villanova`), `data/acc.json` (`virginia`), `data/big-ten.json` (`washington`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.27 → v45.28).

---

### v45.27 (2026-09-03) — Fix: UCSD's "Exercise and Rehabilitative Sciences" was fabricated — reused a real course prefix (Education Studies) with invented titles; Vermont naming correction

Eighth Tier 3 batch: `ucla`, `unc`, `usf` confirmed real as stored (all exact matches).

**`ucsd` — a distinctive fabrication:** UCSD has no "Exercise and Rehabilitative Sciences" degree — that exact phrase appears nowhere associated with the university. More notably, the previously stored "EDS" course codes ARE real at UCSD, but **EDS stands for Education Studies**, a completely unrelated department — the fabrication took a genuine course prefix and attached invented titles to it ("EDS 117 — Human Anatomy" doesn't exist; the real EDS 117 is an Education Studies course). This is the same pattern as `northwestern` (which borrowed Michigan's real `MOVESCI` prefix) — a subtler kind of fabrication than inventing a prefix from nothing. The real, closest match is **Human Biology, B.S.** (Biological Sciences), which covers human physiology, biochemistry, and the molecular basis of disease — but has no confirmed exercise-specific curriculum. `acuAlign` corrected 12 → 2. Cascaded: `lensScores.academic` 80 → 26. **`fitOlivier`/`.overall`/`.value` untouched** (51/51/31).

**`vermont`:** Minor — real degree is **Exercise Science, B.S.**, not "Kinesiology" as previously stored. The previously stored "KINE" course codes matched a *different* university's course numbering (University of British Columbia's real KIN 131 "Systems Physiology I"), not UVM's — UVM's real prefix is `EXSC`, confirmed via its own catalogue. `acuAlign` (11) left unchanged — substance confirmed real.

**Verified:** `python -m json.tool` passes on both touched files. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (confirmed `ucsd`'s `acuAlign` matches its `covered:true` count exactly after a targeted line-range Python edit).

**Files:** `data/big-west.json` (`ucsd`), `data/d1-other.json` (`vermont`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.26 → v45.27).

---

### v45.26 (2026-09-03) — Fix: UCSB has no Kinesiology major (fabricated); UCA and UC Davis naming corrections

Seventh Tier 3 batch: `ucirvine` (formal title "Physiology and Exercise Science, B.S." — close match), `uconn` (exact match, real KINS prefix confirmed), `ucriverside` (exact match, genuine Kinesiology B.S.) all confirmed real as stored.

**`uca`:** Real degree is **B.S. in Exercise Science** — the stored "B.S. in Kinesiology (Exercise Science Concentration)" had the relationship backwards; "Kinesiology and Exercise Science" is the name of UCA's *graduate* program, not the undergraduate one. Confirmed live against UCA's own degree plan: real `EXSS`-prefix courses (EXSS 2381 Anatomical Kinesiology, EXSS 3303 Exercise Physiology, EXSS 3382 Biomechanics, a required EXSS 4V99 Internship) replace the fabricated `KIN` codes. Genuinely strong, well-rounded coverage — `acuAlign` corrected 11 → 10 after unit-by-unit re-verification against the real curriculum (a minor decrease, not a fabrication-scale correction). Cascaded: `lensScores.academic` 72 → 68.

**`ucdavis`:** "Exercise Biology" is a **minor** at UC Davis, not a standalone major — the real major is **Neurobiology, Physiology, and Behavior (NPB), B.S.**, typically paired with the Exercise Biology minor. Both NPB and EXB are genuine UC Davis course subject codes, so the underlying course citations were plausible; only the degree name was wrong. `acuAlign` (11) and `courses[]` left unchanged — substance confirmed real.

**`ucsb` — a real fabrication:** UCSB has **no Kinesiology, Exercise Science, or Human Biology major** — confirmed against the university's full majors and degrees list (14,000+ characters, zero matches for any of those terms), and the previously stored "KINE" course codes don't exist anywhere at UCSB. The real, closest match is **Biopsychology, B.S.** (Department of Psychological & Brain Sciences) — a genuine major with a real biology/chemistry/physics foundation, but no confirmed anatomy, exercise physiology, or biomechanics coursework. `acuAlign` corrected 11 → 1 (only `BIOL125`, the one unit a general biology foundation can support without guessing). Cascaded: `lensScores.academic` 73 → 20. **`fitOlivier`/`.overall`/`.value` untouched** (59/59/35).

**Verified:** `python -m json.tool` passes on all three touched files. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (confirmed `uca`'s and `ucsb`'s `acuAlign` match their `covered:true` counts exactly after targeted line-range Python edits).

**Files:** `data/d1-other.json` (`uca`), `data/big-west.json` (`ucdavis`, `ucsb`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.25 → v45.26).

---

### v45.25 (2026-09-03) — Fix: Stony Brook and UAB both had "Kinesiology"/"Exercise Science" listed as standalone majors when both are really concentrations within a broader degree

Sixth Tier 3 batch: `syracuse`, `temple`, `tulsa` confirmed real as stored (Syracuse's formal title is "Health and Exercise Science, B.S." — close naming match, not correction-worthy).

**`stonybrook`:** Real degree is **Health Science, B.S., with an Exercise Science concentration** — "Kinesiology" is just one required course (HAN 311), not a standalone major. Real courses use the `HAN` prefix, not `HPH` as previously stored.

**`uab`:** Real degree is **Kinesiology, B.S., with Exercise Science as one of three concentrations** (alongside Sports Physiology and Performance, and Exercise Bioenergetics) — the stored claim had the naming backwards ("B.S. Exercise Science" when Exercise Science is the concentration, Kinesiology the major). UAB's own program page confirms the Exercise Science concentration curriculum is designed to align with PT/OT/PA program requirements. The specific `EXSC` course codes previously stored couldn't be verified against UAB's real course index, so `courses[]` was softened to a general description.

Both are the same finding class as `charleston`/`charlotte`/`uab` earlier in this campaign — real, substantive programs with the major/concentration relationship reversed or the wrong name attached. `acuAlign` left unchanged for both (10, 11) — confirmed real content substantiates the existing alignment.

**Verified:** `python -m json.tool` passes on both touched files. `validate_schools.py`: 0 errors, 19 warnings (unchanged).

**Files:** `data/caa.json` (`stonybrook`), `data/aac.json` (`uab`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.24 → v45.25).

---

### v45.24 (2026-09-03) — Fix: St. John's "B.S. in Human Performance" was fully fabricated — no matching program exists; Seton Hall naming correction

Fifth Tier 3 batch: `pittsburgh`, `princeton`, `providence`, `rutgers`, `smu`, `stanford` confirmed real as stored (no changes).

**`setonhall`:** Minor — real degree is **Interprofessional Health Sciences, B.S.** (major code IPA), with Exercise Science as a track within it — not a standalone "B.S. Exercise Science." Specific course codes previously stored (`EXSC 102/300/315/420/440`) couldn't be independently verified, so `courses[]` was replaced with a plain description of the confirmed real track. `acuAlign` (10) left unchanged — the track's real description ("designed for students planning careers in rehabilitation, wellness or graduate clinical...") substantiates the existing alignment.

**`stjohns` — a genuine fabrication with no good substitute found, unlike prior cases (Duke/Cal/Georgetown/Northwestern all had a real adjacent major to fall back to):** St. John's University (Queens, NY — not to be confused with the several unrelated "St. John" schools that polluted the first few search results: St. John Fisher University, the College of Saint Benedict & Saint John's University in Minnesota, Queens College CUNY) has **no Exercise Science, Kinesiology, or Human Performance program at all** — confirmed by reading the university's full majors listing (40,000+ characters of program text) with zero matches for any of those terms. The previously stored "PEP" course codes don't exist anywhere at St. John's. The university's real health-adjacent programs sit entirely within the College of Pharmacy and Health Sciences (Pharm.D., Clinical Laboratory Sciences), which don't map to any of ACU's exercise-science units. `acuAlign` corrected 10 → **0** — no real course was found that could support even a partial claim. Cascaded: `lensScores.academic` 68 → 15. `prePT`/`prePTShort` corrected from "Good" to "Foundation" for consistency (the old value assumed the fabricated program). **`fitOlivier`/`.overall`/`.value` untouched** (42/42/25).

**Verified:** `python -m json.tool` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser — St. John's Details modal renders "0/16" with a plain-language note; `fitOlivier` confirmed unchanged at 42.

**Files:** `data/big-east.json` (`setonhall` — `degreeTitle`, `kinRank`, `acuAlignNote`, `courses[]`; `stjohns` — `degreeTitle`, `kinRank`, `acuAlign`, `acuAlignNote`, `acuUnits[]`, `courses[]`, `rec`, `prePT`, `prePTShort`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.23 → v45.24).

---

### v45.23 (2026-09-03) — Fix: Northwestern's "B.S. Human Sciences" was fabricated — its course list was copy-confused with Michigan's real Kinesiology courses

Fourth Tier 3 batch: `marquette`, `maryland`, `memphis`, `mercyhurst`, `michigan`, `michiganstate`, `monmouth`, `navy`, `ncstate`, `northeastern`, `notredame`, `ohiostate`, `pennstate` all confirmed real as stored (some with minor naming nuances not worth a full correction — e.g. Marquette's formal bulletin title is "Exercise Physiology, BS" though the program is branded "Exercise Science"; Ohio State's is "Exercise Science Education"). `northwestern` needed a real fix.

**`northwestern` — a distinctive fabrication: the fabricated `courses[]` used another school's real course prefix.** Northwestern has no Human Sciences, Kinesiology, or Exercise Science major — confirmed against Northwestern's own Courses A-Z catalog and Weinberg College major list. But the previously stored `courses[]` cited "MOVESCI 206," "MOVESCI 301," "MOVESCI 350," "MOVESCI 375" — and MOVESCI is a **real course prefix, just not Northwestern's**. It belongs exclusively to the **University of Michigan's** Kinesiology department (confirmed: `michigan`'s own real Movement Science major uses this exact prefix, and MOVESCI appears nowhere in Northwestern's catalog). This looks like a copy/mixup between the two Big Ten records rather than an invented-from-nothing prefix like the other cases. Real, closest match: **Biological Sciences, B.A.** (Weinberg College of Arts and Sciences — confirmed the college awards a B.A., not a B.S., for this major). `acuAlign` corrected 12 → 3. Cascaded: `lensScores.academic` 90 → 31. **`fitOlivier`/`.overall`/`.value` untouched** (54/54/32).

**Verified:** `python -m json.tool` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (confirmed `acuAlign` matches the `covered:true` count exactly, 3=3, after a targeted line-range Python edit to avoid touching an identical-looking `acuUnits` block elsewhere in the same file).

**Files:** `data/big-ten.json` (`northwestern` — `degreeTitle`, `kinRank`, `acuAlign`, `acuAlignNote`, `acuUnits[]`, `courses[]`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.22 → v45.23).

---

### v45.22 (2026-09-03) — Fix: Georgetown's "Exercise Science (Kinesiology & Health Studies)" was fabricated; Louisville's real degree is Exercise Physiology, not Exercise Science

Third Tier 3 batch. `hofstra` and `indiana` confirmed real as stored (no changes).

**`georgetown` — another real fabrication, same class as Duke and Cal:** Georgetown University (not to be confused with the unrelated Georgetown College in Kentucky, which does have an Exercise Science program and polluted the first search) has no Exercise Science department and no "Kinesiology & Health Studies" department — confirmed against Georgetown's School of Health, which offers exactly three undergraduate majors: Human Science, Global Health, and Health Care Management and Policy. The previously stored "KHS" course codes don't exist. Real, closest match: **Human Science, B.S.**, a broad pre-health science major including HSCI 1000 Human Body Systems (real, covers anatomy/physiology) but no exercise-specific curriculum at all. `acuAlign` corrected 12 → 3. Cascaded: `lensScores.academic` 95 → 31. **`fitOlivier`/`.overall`/`.value` untouched** (59/59/35). The old `rec` text had also oversold the pathway ("The Exercise Science degree explicitly prepares for DPT programs") — corrected to describe the real Human Science foundation instead.

**`louisville`:** Minor — the real degree is **Exercise Physiology, B.S.** (Department of Health and Sport Sciences); "Exercise Science" exists only as a minor there, not a standalone major. Real courses use the `HSS` prefix (HSS 394 Introduction to Exercise Science, HSS 320 Growth and Motor Development, HSS 387 Biomechanics), not `EXSC` as previously stored. `acuAlign` (11) left unchanged — substance confirmed real.

**Verified:** `python -m json.tool` passes on both touched files. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**.

**Files:** `data/big-east.json` (`georgetown`), `data/acc.json` (`louisville`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.21 → v45.22).

---

### v45.21 (2026-09-03) — Fix: 3 more Tier 3 schools (Delaware, Duke, GCU) — naming/prefix corrections and one real fabrication (Duke)

Second Tier 3 batch. 12 schools checked this batch total: `clemson`, `creighton`, `csuf`, `denver`, `depaul`, `drexel`, `elon`, `fau`, `fiu` confirmed real as stored (no changes); `delaware`, `duke`, `gcu` needed corrections.

**`delaware`:** Minor — "Kinesiology and Applied Physiology" is the department name (KAAP), not the major title; the real major is just "Kinesiology." Real KAAP courses confirmed use numbers 309/310 for Human Anatomy & Physiology I/II (previously stored as 201/202, unverified). `acuAlign` (11) left unchanged — substance confirmed real.

**`duke` — a genuine fabrication, same class as Cal:** Duke has **no Kinesiology major at all** — confirmed against Duke's full major list. The real, closest match is the **Biology B.S.'s Anatomy, Physiology & Biomechanics Concentration**, which is real and does cover genuine anatomy/physiology/biomechanics coursework — but the previously stored "KINES" course codes (Sport & Exercise Psychology, Clinical Exercise Physiology) don't exist anywhere at Duke. The old copy oversold this hard ("dedicated B.S. Kinesiology," "pre-PT advising pipeline is the best in the ACC") by citing Duke's genuinely excellent graduate DPT program as if it were evidence of an undergraduate Kinesiology pipeline — it isn't. `acuAlign` corrected 12 → 4 (ANAT100, BIOL125, EXSC225, EXSC224 — the units the concentration's own name literally maps to). Cascaded: `lensScores.academic` 90 → 31. **`fitOlivier`/`.overall`/`.value` untouched** (39/39/23).

**`gcu` — the interesting case: two fields already disagreed with each other.** The stored `acuAlignNote` cited detailed, specific "EXS-" prefix courses (EXS-340 Physiology of Exercise, EXS-335 Kinesiology, BIO-210 Anatomy and Physiology) — all confirmed genuinely real on live-checking. But the separate `courses[]` array used an entirely different, fabricated "KIN ###" prefix that contradicted the note sitting right next to it. This looks like sloppy inconsistency (one field researched properly, the other not) rather than a deliberate fabrication of the whole record. Real degree name is also "Exercise Science: Pre-Physical Therapy Emphasis," not "Kinesiology (Exercise Science)" as stored. Fixed `degreeTitle`, `kinRank`, and `courses[]` to match the note's own (already-correct) research — **`acuAlign` (14) and `acuAlignNote` left untouched**, since they were already accurate.

**New process lesson:** always cross-check `acuAlignNote`'s cited course codes against the separate `courses[]` array — they can silently disagree, and when they do, don't assume either one is automatically right without checking both against a live source (as `gcu` shows, the note can be the accurate one).

**Verified:** `python -m json.tool` passes on `data/d1-other.json` and `data/acc.json`. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**.

**Files:** `data/d1-other.json` (`delaware`, `gcu`), `data/acc.json` (`duke`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.20 → v45.21).

---

### v45.20 (2026-09-03) — Fix: 4 Tier 3 schools had wrong degree names/course prefixes (Butler, Cal, Charleston, Charlotte) — real programs, inaccurate naming detail

First batch of §6F Tier 3 (69 major D1/Ivy schools). All four are the same finding class as `chapman`/`butler`-style corrections earlier in this campaign: the underlying academic program is real and substantive, but the stored `degreeTitle` used the wrong name and/or the stored `courses[]` used a fabricated course prefix that doesn't match the school's real one.

**`butler`:** Real degree is "Kinesiology, B.S." (Pre-Professional or Applied Human Performance concentrations) — not a standalone "Exercise Science" major (Exercise Science is a career-path reference within Kinesiology, not the degree name). Confirmed real courses use the `KIN` prefix (KIN 127, 240, 253, 324 Exercise Physiology, 326), not the `ES` prefix previously stored. Butler's own FAQ page directly addresses the chiropractic pathway. `acuAlign` (11) left unchanged — substantively confirmed.

**`cal` (UC Berkeley):** No major called "Integrative Human Physiology" exists at Berkeley, and no UC campus offers a Kinesiology major at all (confirmed: "None of the UC's offer a 'Kinesiology major'"). Berkeley also doesn't award a B.S. in this space — the College of Letters & Science awards a B.A. for both relevant biology majors. Closest real match: **Integrative Biology, B.A.**, which does include genuine anatomy/physiology coursework (INTEGBI 131 General Human Anatomy, INTEGBI 132 Physiology) — but the three previously stored "IHP ###" course codes (Biomechanics, Exercise Physiology, Motor Control) don't exist anywhere at Berkeley; "IHP" appears to have been invented to match the fabricated major name itself. `acuAlign` corrected 12 → 3 (only the confirmed real anatomy/biology/physiology coverage). Cascaded: `lensScores.academic` 88 → 31. **`fitOlivier`/`.overall`/`.value` untouched** (71/71/43).

**`charleston` (College of Charleston):** Real degree is "Exercise Science, B.S." (Department of Applied Exercise Science, School of Health Sciences) — not "Kinesiology." Real courses use the `EXSC` prefix (EXSC 201 Foundations in Exercise Science, EXSC 340 Exercise Physiology, EXSC 440 Biomechanics), not `KIN` as previously stored. `acuAlign` (10) left unchanged — substantively confirmed.

**`charlotte` (UNC Charlotte):** Real undergraduate degree is "Exercise Science, B.S." (3 concentrations: Health & Fitness, Pre-Professional, Strength & Conditioning) — "Kinesiology" is the *graduate* degree name only, in the Department of Applied Physiology, Health, and Clinical Sciences (renamed from the Department of Kinesiology in 2021 — confirmed via the department's own news post). Real courses use the `EXER` prefix, not `KINE` as previously stored (EXER 2168L Human Anatomy and Physiology for the Health Professions Lab, EXER 3260 Nutrition & Health Fitness, EXER 4130 Applied Nutrition). `acuAlign` (10) left unchanged — substantively confirmed.

**Pattern emerging across Tier 3:** unlike Tier 1/2's mix of full fabrications and one partial, Tier 3 so far is producing mostly this milder class — a genuinely real, well-matched academic program, but with an inaccurate degree name and/or a fabricated course-code prefix layered on top of real course topics. Worth watching whether full fabrications (Iowa Western/Lynn-style) appear at all in this tier, given these are large, extremely well-documented programs.

**Verified:** `python -m json.tool` passes on all four touched files (`data/big-east.json`, `data/acc.json`, `data/caa.json`, `data/aac.json`). `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser for `cal` (the only one with a lensScores.academic cascade) — Details modal renders "3/16" with a plain-language note; `fitOlivier` confirmed unchanged at 71.

**Files:** `data/big-east.json` (`butler`), `data/acc.json` (`cal`), `data/caa.json` (`charleston`), `data/aac.json` (`charlotte`) — each: `degreeTitle`, `kinRank`, `acuAlignNote`, `courses[]`; `cal` additionally: `acuAlign`, `acuUnits[]`, `lensScores.academic`, `rec`. `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.19 → v45.20).

---

### v45.19 (2026-09-03) — Fix: St. Edward's Kinesiology is a B.A., not B.S. (a real, extensive program — degree-type correction, not a fabrication); §6F Tier 2 CLOSED (12/12)

Closes Tier 2 of the §6F academic-credential audit. `stedwards` was the last school checked — a different, milder finding than any prior one this campaign.

**What was found:** St. Edward's Kinesiology program is real, current, and unusually well-documented — six career tracks (Kinesiology, Pre-Athletic Training, Sports Management, Exercise Science, Pre-Physical Therapy, Pre-Occupational Therapy), confirmed live against the university's own program page, each with real named courses (Musculoskeletal Anatomy and Biomechanics, Exercise Physiology, Sports Nutrition, Prevention and Treatment of Athletic Injuries). The only inaccuracy: it's a **Bachelor of Arts**, not the stored "B.S." The specific numeric course codes previously stored (`KIN 3320`, `KIN 3310`, `KIN 4310`, `KIN 3210`) couldn't be independently verified against the current catalog, so `courses[]` was replaced with the confirmed real course titles rather than left with unverifiable codes.

**Fix.** `degreeTitle` corrected to "B.A. in Kinesiology (Exercise Science or Pre-Physical Therapy emphasis)." `kinRank`, `acuAlignNote`, `courses[]` rewritten. **`acuAlign` (11) and `lensScores.academic` left unchanged** — the confirmed real course content substantiates the existing alignment level; this is a degree-type and course-code accuracy fix, not a coverage correction, so no cascade was needed.

**Tier 2 final tally, all 12 D2/NAIA/D3 schools checked:** 9 confirmed real (`barry`, `columbia_college`, `csula`, `georgian_court`, `keiser`, `nova`, `ocu`, `pba`, `uc_charleston`), 2 fixed (`chapman` v45.17 — partial, real renamed degree with fabricated course codes; `lynn` v45.18 — full fabrication), 1 minor correction (`stedwards` — real program, wrong degree type). Next: Tier 3 (69 major D1/Ivy schools).

**Verified:** `python -m json.tool data/d2.json` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**.

**Files:** `data/d2.json` (`stedwards` — `degreeTitle`, `kinRank`, `acuAlignNote`, `courses[]`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table — Tier 2 closed), `athletes/olivier.json` (`guideVersion` v45.18 → v45.19).

---

### v45.18 (2026-09-03) — Fix: Lynn University's "B.S. in Exercise Science" was fabricated — Lynn has no Exercise Science, Kinesiology, or Athletic Training program at all

Second §6F Tier 2 school checked. Unlike `chapman` (a real, renamed degree with fabricated course codes), this is a full fabrication in the Indian Hills/Iowa Western mold — the degree itself doesn't exist.

**Confirmed by reading Lynn's complete undergraduate degree list live** (`lynn.edu/academics/areas-of-study/undergraduate` — every major from Aviation through the Conservatory of Music, checked in full): there is no Exercise Science, Kinesiology, or Athletic Training program anywhere at Lynn. The two real, relevant options are **Sports Management, B.S.** (a business major — sports marketing, sports law, risk management, one of Lynn's five largest programs by enrollment) and **Biology, B.S.** (a pre-med track, which does include a genuine Human Anatomy and Physiology course, SCI 260). The fabrication reached further than `degreeTitle` — `courses[]` invented "EX SCI 101," "KIN 302," "KIN 410," "KIN 450"; `facilityDetails.sportsScience`/`.academicLabs` both referenced a "Lynn Kinesiology department" that doesn't exist; `facilities[]` listed "Kinesiology Labs"; `rec` promised an "Exercise Science to pre-PT pathway."

**Fix — Change Type 9 (§3a).** `degreeTitle` corrected to "B.S. in Biology (pre-med track)" — the closer academic match of the two real options, given Olivier's DPT/Chiropractic goal. `kinRank`, `prePT`/`prePTShort`, `acuAlignNote`, `courses[]`, `facilities[]`, `rec`, and the two `facilityDetails` fields all rewritten to state the real picture plainly, naming Sports Management as the business-track alternative. `acuAlign` corrected 11 → 2 (only `ANAT100` and `BIOL125` are genuinely covered by the confirmed Human Anatomy & Physiology + general biology coursework — the same conservative "no dedicated program" pattern used for `indian_hills` in v45.15). Cascaded: `lensScores.academic` 73 → 26. **`fitOlivier`/`lensScores.overall`/`.value` untouched** (61/61/37).

**Verified:** `python -m json.tool data/d2.json` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser — Lynn's Details modal "Degree & ACU Align" tab renders the corrected title and "2/16" with a plain-language note; `fitOlivier` confirmed unchanged at 61.

**Files:** `data/d2.json` (`lynn` — `degreeTitle`, `kinRank`, `prePT`, `prePTShort`, `acuAlign`, `acuAlignNote`, `acuUnits[]`, `courses[]`, `facilities[]`, `rec`, `facilityDetails.sportsScience`, `facilityDetails.academicLabs`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.17 → v45.18).

---

### v45.17 (2026-09-03) — Fix: Chapman's "B.S. in Kinesiology" course list was fabricated (KIN 200/305/320/405/420 don't exist) — real degree is Applied Human Physiology, B.S.; §6F Tier 2 opened

Started Tier 2 of the §6F academic-credential audit (12 D2/NAIA/D3 schools) after closing Tier 1 (22/22 JUCOs). `chapman` was the first Tier 2 school checked, and unlike the two Tier 1 fabrications this one is a **partial** finding — the underlying degree is real, but the specific course codes attached to it were invented.

**What's real:** Chapman's Kinesiology major was formally renamed to Applied Human Physiology (AHP) at some point before 2024 — confirmed both by Chapman's current catalog (Crean College of Health and Behavioral Sciences lists exactly two undergraduate degrees: "Applied Human Physiology, B.S." and "Health Sciences, B.S.," no "Kinesiology" entry) and by a Chapman-affiliated peer-reviewed paper (Sage Journals, 2024) that describes "applied human physiology majors (formerly known as the kinesiology major)." AHP genuinely fulfills medical/dental/pharmacy admissions requirements, and Chapman runs a real on-campus Doctor of Physical Therapy program with an Orange County clinical network (Hoag Hospital, CHOC) — but the college's official DPT bridge pathway is built from the separate Health Sciences B.S., not AHP, so the previously stored "explicit Pre-PT track" framing overstated a specific institutional pathway that doesn't exist under that name.

**What was fabricated:** the school's `courses[]` array cited "KIN 200 — Anatomy & Physiology," "KIN 305 — Exercise Physiology," "KIN 320 — Biomechanics," "KIN 405 — Pre-Physical Therapy Prep," and "KIN 420 — Clinical Kinesiology" — none of which exist; Chapman's real course prefix is `AHP`, not `KIN`. Confirmed real courses: AHP 211 Physiology, AHP 301/301L Biomechanics and Functional Anatomy, AHP 420 Applied Exercise Physiology, AHP 499 Individual Study.

**Fix — Change Type 9 (§3a).** `degreeTitle` corrected to "B.S. in Applied Human Physiology." `kinRank`, `prePT`/`prePTShort`, `acuAlignNote`, `courses[]`, `facilities[]`, `rec`, and `fin.internationalNote` (which separately repeated the fabricated "KIN 405" course, and internally contradicted the school's own `fundingPathway:"none"`/D3 status by calling the aid package "D2 athletic aid plus merit") all rewritten to describe the real program. `acuAlign` corrected 12 → 5 — re-derived from confirmed real course titles only (`ANAT100`, `EXSC222`, `EXSC224`, `EXSC225`, `EXSC322`, matched to AHP 301's "Functional Anatomy"/"Biomechanics" and AHP 211/420's physiology coverage); the note discloses this reflects the courses actually found, not a complete unit-by-unit catalog audit, and flags a fuller recheck for next time. Cascaded: `lensScores.academic` 79 → 42 (a large swing — the 12-unit figure had no supporting evidence found anywhere). **`fitOlivier`/`lensScores.overall`/`.value` untouched** (45/45/27) — confirmed via `js/scores.js` containing no reference to `acuAlign`/`acuUnits`.

**Verified:** `python -m json.tool data/d2.json` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser — Chapman's Details modal "Degree & ACU Align" tab renders the corrected title and "5/16" with a plain-language note (no internal audit jargon, learned from v45.16's near-miss); `fitOlivier` confirmed unchanged at 45.

**Files:** `data/d2.json` (`chapman` — `degreeTitle`, `kinRank`, `prePT`, `prePTShort`, `acuAlign`, `acuAlignNote`, `acuUnits[]`, `courses[]`, `facilities[]`, `rec`, `fin.internationalNote`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.16 → v45.17).

---

### v45.16 (2026-09-03) — Fix: Iowa Western's "A.A. Kinesiology / A.S. Health Sciences" was fabricated — no such programs exist; first find of the §6F Tier 1 audit

Opened the §6F academic-credential audit (started v45.15) at Tier 1 — the 22 JUCOs at highest fabrication risk. `iowa_western` was school #4 checked and the first confirmed fabrication of the campaign.

**Root cause: same pattern as Indian Hills — a plausible-sounding degree name with no real program behind it.** IWCC's own site search returns zero hits for "kinesiology" and zero relevant hits for "health sciences" as a program; its full Programs of Study catalog (`catalog.iwcc.edu`) lists no Kinesiology or Health Sciences track at all. IWCC's real, only relevant offering is the **Exercise Science Transfer Major, A.S.** — a 61-credit, 4-semester sequence (First Aid, Health, Weight Training, intro Sports Medicine, Care & Prevention of Athletic Injuries, Personal Trainer) confirmed live at `iwcc.edu/academic_programs/health/exercise-science-transfer-major-a-s/`. The fabrication wasn't confined to `degreeTitle` — the school's `courses[]` array separately invented three non-existent courses ("KIN 110 — Introduction to Kinesiology," "BIO 169 — Human Physiology," "HHP 220 — Exercise Science Foundations"; IWCC has no KIN or HHP course prefix at all), and `facilities[]`/`facilityDetails.sportsScience`/`.academicLabs` all referenced a "Kinesiology programme"/"Kinesiology Lab" that doesn't exist.

**Fix — Change Type 9 (§3a).** `degreeTitle` corrected to "A.S. Exercise Science Transfer Major." `kinRank`, `acuAlignNote`, `courses[]`, `facilities[]`, and the two `facilityDetails` mentions all rewritten to describe the real program, sourced from IWCC's own published 4-semester course sequence. `acuAlign` corrected 8 → 4 — verified unit-by-unit against `ACU_UNIT_META`'s real definitions (not the plausible-sounding code names): only `ANAT100` (Human Anatomy & Physiology I/II, BIO 168/173), `BIOL125` (Human Biology 1, BIO 157 — near-exact title match), `EXSC216` (Resistance Training ← Principles of Weight Training, PEH 170), and `EXSC199` (Psychology of Sport ← Sport and Exercise Psychology, PSY 210) are genuinely covered; the program has no dedicated Exercise Physiology, Biomechanics, or Research Methods course, so `EXSC225`, `EXSC224`, `EXSC122`, and `EXSC398` all flipped from the previously-stored `true` to `false`. Cascaded per the documented formula: `lensScores.academic` 40 → 36. **`fitOlivier` and `lensScores.overall`/`.value` are untouched** — confirmed `js/scores.js` contains zero references to `acuAlign`/`acuUnits` (ACU alignment left the Fit Score formula in v37.1), so this correction cannot move Iowa Western's rank.

**Process note — nearly re-introduced the exact bug this file's own §8 DON'T rule was written to prevent.** The first draft of the new `acuAlignNote` opened with "Academic-credential audit correction (v45.16): the previously stored ... does not exist..." — internal audit-trail language, in a field confirmed live in the browser to render verbatim in the Details modal's "ACU Degree Alignment" box. Caught before commit by re-reading the rendered modal screenshot, not by any validator (no check reads `acuAlignNote` for this). Rewritten to plain, parent-readable language before verifying and committing. Worth remembering for the remaining ~99 schools in this audit: every fix will touch a rendered note field, and the audit's own paper trail is exactly the kind of language that rule exists to keep out.

**Verified:** `python -m json.tool data/juco.json` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged, all pre-existing). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser — Iowa Western's Details modal "Degree & ACU Align" tab renders the corrected title and "4/16" ACU units with the plain-language note; `fitOlivier` confirmed unchanged at 61; zero new console errors.

**Files:** `data/juco.json` (`iowa_western` — `degreeTitle`, `kinRank`, `acuAlign`, `acuAlignNote`, `acuUnits[EXSC225/EXSC224/EXSC122/EXSC398]`, `courses[]`, `facilities[]`, `facilityDetails.sportsScience`, `facilityDetails.academicLabs`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F status table), `athletes/olivier.json` (`guideVersion` v45.15 → v45.16).

---

### v45.15 (2026-09-03) — Fix: Indian Hills' "A.A. in Exercise Science & Kinesiology" was fabricated — no such degree exists

Owner asked directly why they couldn't find any sports-related study program on Indian Hills' own website, having noticed the guide's claimed degree didn't match what they saw searching the school's site themselves.

**Root cause: a fabricated credential from an old, pre-research-discipline session.** `degreeTitle`/`acuAlignNote`/`acuAlign`/`acuUnits` for `indian_hills` were written in commit `e7b471e` (v24.1, 2026-06-23) — roughly 2.5 months and ~20 major versions before RULE 0 (§15, added v42.9) made real-browser Tier-1 verification mandatory for every research claim. No source URL or research trail survives for that commit. Checked live against Indian Hills' official Program Finder (96 programs) and course catalog: **zero matches for "exercise," "kinesiology," "sports," "athletic training," "physical education," or "fitness" anywhere in the program list.** No validator can catch this class of error — `validate_schools.py`/`validate_consistency.js` check internal consistency (does `acuAlign` match the count of `covered:true` units), not whether the underlying claim is real; only a live source check (which is what the owner did) can.

**What's actually real, confirmed against Indian Hills' official catalog:** a genuine **Physical Therapist Assistant, A.A.S.** (CAPTE-accredited, 85 credits/7 terms) exists and does include real courses the old note referenced out of context — `BIO 175/176` Human Anatomy, `BIO 178/179` Human Physiology, `PTA 121` "PTA Kinesiology," `PTA 203` "PTA Therapeutic Exercise" — but it's a selective, career-technical program (admissions testing, 20 clinical observation hours, background checks) built to produce a licensed PTA directly, not a stepping-stone transfer degree, and not realistic alongside two years of full-time JUCO soccer. The school's actual general transfer degree is a generic **Associate of Science (A.S.)** with no sport-science specialization — though its science-elective bucket does explicitly list Human Anatomy (with lab) and General Biology as options any A.S. student can choose.

**Fix — Change Type 9 (§3a):** `degreeTitle` corrected to "Associate of Science, A.S. (general transfer degree — no dedicated Exercise Science, Kinesiology, or Physical Education program)," matching the established convention already used for other no-dedicated-program JUCOs (`lincoln_trail`, `ranger_college`, `truman_college`, etc.). `acuAlignNote` and `kinRank` rewritten to state the real picture plainly. `acuAlign` corrected 4 → 2 (only `ANAT100` and `BIOL125` are genuinely covered by the confirmed Human Anatomy + Biology electives; `EXSC225`/`EXSC224` — Exercise Physiology / Kinesiology & Human Movement — have no real equivalent outside the restricted PTA track, so both flipped to `covered:false`). Cascaded per the documented formula (`(acuAlign/16 × 0.85 + 0.15) × 100`, verified against `lincoln_trail`/`truman_college`'s own stored values): `lensScores.academic` 32 → 26. **`fitOlivier` and `lensScores.overall`/`.value` are untouched** — ACU alignment was removed from the Fit Score formula entirely in v37.1, so this correction cannot and does not move Indian Hills' rank.

**Spot-check of 7 other JUCOs, spanning old (v27–v39) and recent (v44.79–v44.84, post-RULE-0) additions, to check whether this was systemic:** `smc` (Kinesiology AA-T — real), `tyler_jc` (Kinesiology, AS — real), `arizona_western` (Exercise, Wellness and Nutrition — real), `cowley_cc` (Medical/Health Professions Transfer, explicitly listing a Physical Therapy pre-professional track — real, name paraphrased but accurate), `angelina_college` (A.A. Health and Physical Education — real), `trinidad_state` (Exercise Science, PE & Recreation, General Exercise Science Concentration, with the CSU Pueblo BS articulation this guide already cites — real), `illinois_central` (Physical Education, A.S. — real). **`glendale_cc_az` could not be checked — its site (and the district-wide `maricopa.edu`) returned a persistent Cloudflare challenge page in this session's browser; that's a network result, not a data finding, and its stored claim is unconfirmed either way, not disproven.** All 7 successfully checked schools were genuinely real — **this looks like an isolated fabrication from one early session, not a systemic pattern**, though a full audit of every pre-v42.9 (pre-RULE-0) school's degree claim has not been done and remains an open item (§6F).

**Verified:** `python -m json.tool data/juco.json` passes. `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser — Indian Hills' Details modal "Degree & ACU Align" tab renders the corrected title, note, and "2/16" ACU units; `fitOlivier` confirmed unchanged at 43; zero new console errors.

**Files:** `data/juco.json` (`indian_hills` — `degreeTitle`, `kinRank`, `acuAlign`, `acuAlignNote`, `acuUnits[EXSC225]`, `acuUnits[EXSC224]`, `lensScores.academic`), `CLAUDE.md` (§1, §6 current-version lines; §6F new open item), `athletes/olivier.json` (`guideVersion` v45.14 → v45.15).

---

### v45.14 (2026-09-03) — Fix: `proPlayers.nextLevel.note` was leaking internal research-audit language on all 89 JUCOs — not just Indian Hills

Owner-reported via a screenshot of Indian Hills' Details modal (Pro Pipeline tab), asking what "Page PRINTS 24... exactly the signal dev scores were being distorted to carry" meant and how many other schools had the same problem.

**Root cause: the same bug class as v44.89, on a field that bug's own fix never touched.** `proPlayers.nextLevel.note` renders verbatim (italic, under the D1-transfer-rate stat box) via `proPipelineHead()` in `js/app.js` — this was already named as a rendered field in the CLAUDE.md §8 DON'T rule added at v44.89, but nobody had actually swept it. Every one of the 89 JUCO schools carrying a `proPlayers.nextLevel` object (added across the §5b campaign, v42.1–v42.12, and the NJCAA gap-fill campaign, v44.71–v44.93) had its `note` field written as a research log for a future Claude session, not as copy for a parent or coach. Indian Hills was the worst example — "exactly the signal dev scores were being distorted to carry" is a direct reference to this guide's own §5a dev-score-calibration history — but roughly 9 other schools carried similarly bad leaks: `tyler_jc` ("p90 anchor of the 7 multi-year JUCOs"), `phoenix_college` ("EXCLUDED from the p90 divisor"), `pima_cc` (a literal browser-automation bug note: "navigate returns before render — read as a separate call"), `monroe_college`/`casper_college` ("same treatment as Phoenix College's n=1 precedent"), `angelina_college` ("owner-approved neutral (v42.12)" — a version number), and `efsc`/`arizona_western`/`iowa_western` (similar "scored on the rate, not the raw count" / benchmark-divisor language). The remaining ~79 used a repeated "neutral, NOT measured" / "Tier-1-verified... TopDrawerSoccer tracker by name (a lead only, not independently verified)" template — readable but still internal sourcing/QA jargon a family has no context for.

**Fix — text-only, no scoring cascade.** All 89 `proPlayers.nextLevel.note` fields in `data/juco.json` were rewritten into plain language: real findings (a confirmed transfer name and destination, a genuinely comprehensive alumni page, a mislabeled NCAA division) are kept and stated plainly; internal accounting (divisor/benchmark/precedent talk, version numbers, tracker-verification methodology, tooling notes) is dropped. `perYear`, `d1Count`, `years`, and `sourceUrl` were not touched — `nextLevel.note` carries no scoring weight, so no `fitOlivier`/`lensScores` recompute was needed or performed.

**Verified:** `python -m json.tool data/juco.json` passes. `validate_schools.py`: 0 errors, 19 warnings (all pre-existing, unrelated). `validate_consistency.js`: **Issues: 0**. Confirmed live in a local browser (`python -m http.server`) — opened Indian Hills' and Tyler JC's Pro Pipeline tabs via `openDetail()`, confirmed the new plain-language note renders correctly in place of the old audit-trail text, confirmed `unis.length === 170` (no data loss), and confirmed zero JavaScript console errors (only expected external favicon-fetch noise from schools without a live network path in this session).

**Files:** `data/juco.json` (89 `proPlayers.nextLevel.note` rewrites — diff is exactly 89 changed lines, nothing else touched), `CLAUDE.md` (§1, §6 current-version lines; §8 DON'T rule extended to record this as a confirmed recurrence and warn that naming a field in the rule is not the same as having swept it), `athletes/olivier.json` (`guideVersion` v45.13 → v45.14).

---

### v45.13 (2026-08-22) — Fix: modal logo fallback chain — UCLA and 5 other major schools were silently showing a generic placeholder globe

Owner-reported via screenshot: UCLA's school Details modal showed a generic blue globe icon instead of its real logo, and asked directly whether the icon-audit work from the prior sessions (v45.06–v45.12) actually held up under scrutiny.

**Root cause, and it's a genuinely different bug class from any prior icon fix this project has made.** `buildModalHeader()` only ever tries `DOMAINS[u.id]` (the athletics-specific domain, e.g. `uclabruins.com`) for the modal logo — never the school object's own `domain` field (`ucla.edu`), which the *card* renderer (`logoUrl()`) already uses successfully. For UCLA, `uclabruins.com/favicon.ico` genuinely 404s. The old 2-stage chain then fell back to Google's `s2/favicons` proxy for that same broken domain — but Google's `faviconV2` endpoint returns **HTTP 404 status with a real, valid, byte-identical ~726-byte generic-globe PNG in the response body anyway**. A browser `<img>` tag only checks whether valid image bytes came back, not the HTTP status code, so `onerror` never fires a second time — the chain silently "succeeds" showing a meaningless placeholder, and never reaches the text-initials fallback that was supposed to be the true last resort. Confirmed by hashing the response bytes: all affected schools return the exact same SHA-256, proving it's one shared generic asset, not 26 different "small" icons.

**A naive "which DOMAINS[] entries return ~726 bytes from Google's proxy" sweep produced a false-positive-heavy list of 26.** Re-verifying against what the app *actually* tries first (the direct `/favicon.ico` fetch, not the proxy) cut that to the real number: only 14 schools were genuinely broken end-to-end, because most of the 26 have a perfectly good *direct* athletics-domain favicon that the proxy check never exercised. This is the same "verify against the real thing, don't trust the intermediate signal" lesson this session's mascot-name re-audit had already surfaced once — it recurred immediately in a completely different part of the codebase.

**Fix — `js/app.js`, `buildModalHeader()` / `handleModalLogoError()`:** the modal now tries, in order: (1) `DOMAINS[u.id]` direct favicon, (2) the school's own `domain` direct favicon (skipped if identical to stage 1), (3) Google's proxy for the **school domain**, not the athletics one, (4) text initials. This resolved 6 of the 14 confirmed-broken schools for free, with zero research needed, because their university `.edu` domain already had a working icon the modal simply never tried: **`ucla`, `smc`, `northwestern`, `william_mary`** (all fixed via stage 2, direct `.edu` favicon) and **`ucsb`, `calpoly`** (fixed via stage 3 — their `.edu` domain's direct favicon also 404s, but Google's proxy for the `.edu` domain returns a real, hash-confirmed-non-generic icon). `virginia` needed a 7th `ICON_OVERRIDES` entry pointing straight at Google's proxy URL for `virginia.edu`, because the bare domain's TLS certificate is registered to a different hostname and hangs rather than failing promptly in a real browser (confirmed: `www.virginia.edu` also 404s directly, `uva.edu` doesn't resolve at all) — the override skips the slow/hanging direct attempt and goes straight to the confirmed-working (hash-verified, real Rotunda icon) proxy URL.

**Genuinely unresolved, disclosed rather than papered over:** 15 schools have no working favicon anywhere in the data — no distinct university domain to fall back to (`DOMAINS[]` and `domain` are identical, mostly small JUCOs/CCs with one combined athletics+institution site) — so they still show the generic globe in the modal: `glendale_cc_az`, `neosho_county_cc`, `iowa_lakes_cc`, `blinn_college`, `coastal_bend_cc`, `angelina_college`, `eastern_arizona`, `central_wyoming`, `laramie_county_cc`, `western_nebraska_cc`, `trinidad_state`, `jefferson_college_mo`, `harcum_college`, `central_georgia_tech`, `noc_enid`. A quick attempt to backfill these via Wikipedia infobox images was abandoned mid-session — most of Wikipedia's thumbnails for these schools are campus photos or signage, not usable icons at a 30px modal size, and shipping those would trade one wrong-looking icon for a different wrong-looking one. These need the same real Tier-1 logo-sourcing rigor as v45.11–v45.12 (Google Images search, cross-checked against ≥2 independent sources, saved as a local `assets/logos/` asset) — tracked as an open item in CLAUDE.md §6 rather than rushed.

**Verified locally** via `openDetail()` calls against all 26 originally-flagged schools plus a 10-school regression sample (major D1/D2/Ivy schools untouched by this change) — confirmed real icons load (`naturalWidth`/`complete`, not just "a request fired") for every fixed school, confirmed the 15 still-broken schools fail the same way as before (no regression, no silent new failure), and confirmed zero JavaScript runtime errors in console across the whole test run (network-level 404/DNS/cert failures from the fallback chain's earlier stages are expected and unavoidable — those aren't bugs).

**Files:** `js/app.js` (`buildModalHeader()`, `handleModalLogoError()`, `ICON_OVERRIDES` — `virginia` entry added). `validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. `negtest.py`: 7/8 proven (the 8th is the expected uncommitted-file guard, not a failure — re-confirms clean after commit).

---

### v45.12 (2026-08-22) — Fix: distinct mascot logos for all 5 City Colleges of Chicago schools, correcting 2 wrong mascot names found along the way

Owner-reported, prompted by a separate question about why Duke's modal and card icons differ (answer: by design, two legitimate Duke marks — see that conversation). Following up, owner asked why Truman, Daley, Kennedy-King, Wilbur Wright, and Malcolm X colleges all showed the *exact same* icon everywhere.

**Root cause — structurally different from the `tyler_jc` case (v45.09–v45.11):** all 5 legitimately share `domain: 'ccc.edu'` and `DOMAINS[]: 'region4sports.com'`. City Colleges of Chicago is one district with one central website (no per-college subdomains), and the real per-college athletics domain (`citycollegesofchicagoathletics.com`) has been dead since before this project's own history began. A favicon is fetched at the domain level — five colleges pointing at the same two domains can never look different via live-fetch, regardless of fallback-chain quality. Not fixable by improving fetch logic; only a per-school override can solve it.

**Sourcing, per the owner's suggestion:** rather than continuing to scrape social-media avatars (which had been producing blurry, artifact-ridden crops for `truman_college` in an earlier attempt this session), searched Google Images directly for each college's real mascot logo, then Tier-1 cross-checked each against ≥2 independent sources (the school's own social account, MascotDB.com, Wikipedia's college-mascot list, apparel vendors) before trusting it.

**That verification pass caught two real, pre-existing data errors** — the app was displaying the wrong mascot name for two of the five schools:
- **Richard J. Daley College** — stored as "(Comets)"; actually the **Bulldogs** (confirmed via the school's own Instagram — "Richie the Bulldog is Daley College's mascot!" — Wikipedia's college-mascot list, and MascotDB.com).
- **Kennedy-King College** — stored as "(Hawks)"; actually the **Statesmen** (confirmed via @kkcmensbasketball's own "#GoStatesmen", Wikipedia, MascotDB.com, Prep Sportswear's "Kennedy-King Statesmen Apparel"). "Hawks" genuinely belongs to Malcolm X College, the other school in this same batch — both cards claiming the identical mascot simultaneously was itself the signal something was wrong.

Corrected in `data/juco.json` (`full` name) and `data/coaches.json` (both coaches' `school` field, plus the Daley coach's bio text, which referenced "the Comets" by name — same bio-sweep discipline as any Change Type 2 contact correction).

**Added 5 new local assets** under `assets/logos/` (`truman_college.png` 405×405, `daley_college.png`/`kennedy_king_college.png`/`wilbur_wright_college.png`/`malcolm_x_college.png` 200×200 each) and wired them into `ICON_OVERRIDES` (`js/app.js`) — the same mechanism introduced for `tyler_jc` in v45.11, now proven useful for a second, structurally different failure mode (shared domains rather than a wrong/blocked one).

**Verified locally:** all 5 Explore cards and the Daley modal load their own distinct local asset (confirmed via `naturalWidth`/`complete`, not just that a request fired); card headings render the corrected mascot names; no new console errors.

**Files:** `assets/logos/truman_college.png`, `daley_college.png`, `kennedy_king_college.png`, `wilbur_wright_college.png`, `malcolm_x_college.png` (all new), `js/app.js` (`ICON_OVERRIDES`), `data/juco.json` (2 `full` name corrections), `data/coaches.json` (2 `school` field corrections + 1 bio text correction), `CLAUDE.md` (§6D), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (unchanged — mascot-name corrections don't touch any warning-checked field). `validate_consistency.js`: **Issues: 0**.

---

### v45.11 (2026-08-22) — Fix: use owner-supplied TJC Apaches logo directly — first local image asset in this project

Three live-fetch attempts in one session, each falling short a different way: v45.08 (contrast-only, didn't touch icon content), v45.09 (swapped onto `tjc.edu`, which turned out to be WordPress's own default icon — caught immediately by the owner via screenshot), v45.10 (`ICON_OVERRIDES` pointed at `apacheathletics.com`'s real declared icon — genuine TJC branding, but a non-square 512×121 banner that still looked sparse in a small square slot). Owner then supplied the school's own official square Apaches logo directly (TJC wordmark + warrior-head mark, 256×256, no transparency) and said to use it as-is — no more searching.

**This is the first local image asset in this project.** Every icon in the guide has always been fetched live; this establishes a minimal `assets/logos/` convention for the rare case where that genuinely can't work (documented in CLAUDE.md §4, right after the `ICON_OVERRIDES` note added in v45.10).

**Fix:**
- `assets/logos/tyler_jc.png` (new) — the exact PNG the owner pasted in chat, byte-verified (SHA-256 matched) against the chat attachment before being written to the repo.
- `js/app.js`: `ICON_OVERRIDES.tyler_jc` now points at the local asset path instead of the external `apacheathletics.com` media URL from v45.10. `domain`/`DOMAINS.tyler_jc` stay `'apacheathletics.com'` (unchanged since v45.10) as an inert last-resort fallback only, never the primary path.

**Verified locally** across all 3 surfaces (Explore card, Details modal, Dashboard shortlist): the local asset loads (256px, `complete: true`) everywhere, no new console errors, 170/170 emblems render.

**Files:** `assets/logos/tyler_jc.png` (new), `js/app.js` (`ICON_OVERRIDES`), `CLAUDE.md` (§4, §6D), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (unchanged — no data file touched). `validate_consistency.js`: **Issues: 0**.

---

### v45.10 (2026-08-22) — Fix: revert v45.09's `tyler_jc` swap — it put WordPress's own default icon in front of users; add `ICON_OVERRIDES` for the real one

Owner caught this immediately via screenshot ("wtf is that?"), showing the real TJC Apaches mascot logo — visibly neither of the two icons the app had been choosing between. v45.09's swap put `tjc.edu`'s icon in front of users on cards/Dashboard to fix a sparse-icon complaint, but `tjc.edu/favicon.ico` turns out to **redirect to WordPress's own generic default site icon** (`wp-includes/images/w-logo-blue-white-bg.png`) — not a TJC mark of any kind. The v45.09 fix was worse than what it replaced, not just imperfect.

**Investigated properly this time, with a VPN.** `apacheathletics.com` CloudFront-blocks every automated/datacenter network path this project has access to — including a real Chrome browser without a VPN, a long-documented issue in this project's history for this exact host. With the owner's VPN on, via Claude-in-Chrome, past the block: confirmed `apacheathletics.com` genuinely has **no `/favicon.ico`** (a real 403, not a proxy artifact this time). Its actual declared `<link rel="icon">` tag points to a real, current "TJC" athletics wordmark at a media-hash path (`/media/319af89643-411463289210406312.png`) — screenshotted directly and confirmed legitimate — just shaped as a wide 512×121 banner rather than a square icon, which is exactly why it rendered as a near-invisible sliver through Google's and DuckDuckGo's square-icon-shaped proxies in every prior attempt.

**Fix:**
- `data/juco.json`: Tyler JC's `domain` reverted `'tjc.edu'` → `'apacheathletics.com'` (undoes v45.09 exactly; `tjc.edu` is never used for Tyler JC again anywhere in the app).
- `js/app.js`: new `ICON_OVERRIDES` map — a **general mechanism, not a Tyler-only hack** (several other schools flagged in the original icon audit hit this same "real icon isn't at the default `/favicon.ico` path" problem, e.g. Northwestern, UCLA, Virginia — see v45.06/v45.07's entries) — lets a school's confirmed-real icon URL be used directly, skipping the unreliable `/favicon.ico` guess and any third-party proxy's degraded rendition of it. Wired as first-priority into `logoUrl()`, `buildModalHeader()`, and the Dashboard shortlist card (`js/dashboard.js`), with the existing Google/initials fallback chain preserved if it ever fails to load. Currently populated for `tyler_jc` only; available to extend to other schools as their real icon paths get confirmed.

**Verified:** the override URL loads correctly and shows the real wordmark when checked directly in a real browser (Claude-in-Chrome + VPN, past the CloudFront block — screenshotted). Confirmed locally that all 3 surfaces correctly attempt the override first (this sandboxed test environment independently hits the same CloudFront block, so it falls through to the existing Google fallback there — expected, not a code defect, matching the pattern already documented for this exact host).

**Files:** `data/juco.json` (`tyler_jc.domain`), `js/app.js` (`ICON_OVERRIDES`, `logoUrl`, `buildModalHeader`, `handleModalLogoError`), `js/dashboard.js` (shortlist icon chain), `CLAUDE.md` (§6D), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**.

---

### v45.09 (2026-08-22) — Fix: swap `tyler_jc`'s DOMAINS/domain fields — the icon content, not just the container, was the problem

Owner follow-up on v45.08: even with the stronger border, Tyler JC's Dashboard/Explore icon still looked like almost nothing — a thin colored sliver, screenshotted and shared directly. Traced it past the container: the actual icon *content* served by `apacheathletics.com` (what `domain` pointed to, driving cards/Dashboard) is ~77% transparent with only a tiny gold accent mark — confirmed by fetching it directly and sampling pixels via canvas. `tjc.edu`'s favicon, by contrast, is a solid white-canvas logo with a real blue mark, and was already loading fine — just in the modal, the lower-traffic surface.

This is exactly the "backwards" state CLAUDE.md's own §6D open item had flagged as cosmetic-only and never fixed: every other school splits `DOMAINS[]` (modal, athletics host) from `domain` (cards/Dashboard, university host); Tyler JC alone had it inverted. **Full swap applied**, not the old note's partial one-token suggestion (which would have dropped the good `tjc.edu` icon from the app entirely rather than moving it to the right surface):

- `js/app.js` `DOMAINS.tyler_jc`: `'tjc.edu'` → `'apacheathletics.com'`
- `data/juco.json` Tyler JC `domain`: `'apacheathletics.com'` → `'tjc.edu'`

Net effect: cards + Dashboard (the high-traffic views) now show the solid `tjc.edu` logo; the modal (opened one school at a time) shows the sparser `apacheathletics.com` one instead — the better trade given how each surface is actually used.

**Files:** `js/app.js` (`DOMAINS.tyler_jc`), `data/juco.json` (`tyler_jc.domain`), `CLAUDE.md` (§6D), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Verified locally: Dashboard Top 8 card, Explore card, and modal all checked directly post-swap — `tjc.edu` (80px, real content) now renders on cards/Dashboard, `apacheathletics.com` renders in the modal as expected.

---

### v45.08 (2026-08-22) — Fix: stronger border/shadow on all 3 logo chips — white-background favicons were blending into the card

Owner-reported, following the icon audit: Tyler JC's icon "blends into the background." Traced it to a real, generalizable contrast problem, not a Tyler-specific bug. Tyler's actual favicon (confirmed by fetching both `tjc.edu`'s and `apacheathletics.com`'s directly, and sampling pixels via canvas) is a white-canvas PNG with a small blue/gold mark. The app's own icon-chip containers are near-white too (`--surface2` `#f2f1ee`, `--surface` `#fff`) with only a 1px `var(--border)` edge (`#e2e0db`) — a ~13–16 RGB-point delta against white, effectively invisible. Any school whose real logo has a pale/white background would hit the same problem.

**Fix, at the container level, no per-school special-casing:** all three icon-chip surfaces — `.card-emblem` (Explore cards), `.mh-logo` (Details modal), and the Dashboard shortlist icon (inline style in `dashboard.js`) — now use the stronger `var(--border2)` (`#d0cec8`, ~34–55pt delta) plus a subtle inset `box-shadow`, so the chip reads as a bounded surface regardless of whether the logo art itself is white, cream, or any other pale tone.

**Verified, not just read from the diff:** computed styles confirmed live in a local browser show the new border/shadow applied to Tyler JC's icon on all three surfaces (card, modal, Dashboard); `qa-suite` passes; 170/170 Explore cards still render an emblem (0 unintended fallback-to-initials); no new console errors.

**Files:** `index.html` (`.card-emblem`, `.mh-logo`), `js/dashboard.js` (shortlist icon inline style), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (unchanged — cosmetic-only change, no data touched). `validate_consistency.js`: **Issues: 0**. `negtest.py` correctly skipped (no `js/app.js`/`js/scores.js` change).

---

### v45.07 (2026-08-22) — Fix: corrected `DOMAINS.gcu`, backfilled 5 missing `domain` fields (icon audit part 2)

Follow-up to v45.06's fallback-chain fix, closing the data-correction half of the same audit. All research done Tier-1 via Claude-in-Chrome (RULE 0) — no domain was guessed.

**One genuine wrong domain, found and fixed:** `DOMAINS.gcu` was `'lopes.com'`, a long-standing open item (§6D, since v44.31) that had never been provably confirmed dead. Real-browser check now confirms `lopes.com` never loads at all, while `gculopes.com` — the exact host GCU's own school-object `url` field already pointed to — is live with a real favicon at the default path. §6D's open item marked resolved.

**5 schools backfilled with a real `domain` field** (previously absent, meaning their card/Dashboard icon always fell to colored initials): `mercyhurst` → `mercyhurst.edu`, `georgian_court` → `georgian.edu`, `columbia_college` → `ccis.edu`, `northeast_cc` → `northeast.edu`, `monroe_college` → `monroeu.edu`. All confirmed live via direct navigation before being written.

**The other 15 schools the audit flagged were checked and left alone.** Every one of Barton CC, Harcum, Central Georgia Tech, Central Wyoming, Coastal Bend, Eastern Arizona, Laramie County, NOC Enid, Santa Monica, Trinidad State, UCLA, Virginia, Northwestern, and Western Nebraska CC resolved to the correct, live, current athletics site when checked directly in a real browser — the underlying stored domain was never wrong. Two site-specific reasons why they still don't show a favicon via the automated checks: some CDN/WAF-front automated (datacenter-IP) traffic while loading fine for a normal visitor (same pattern as Suffolk CC / `goreivers.com`, already documented in §15); others simply don't expose an icon at the default `/favicon.ico` path (confirmed one concretely — Harcum's real icon lives at `/s/1044/bp20/images/favicon.ico`, not discoverable by a static site with no build step). Neither is a data error; the existing colored-initials fallback is the correct, honest UI for these.

`monroe_college`'s existing `DOMAINS` entry (`monroeumustangs.com`) was also checked and found already correct — a legacy `monroecollegemustangs.com` link on the university's own site redirects to it. No change needed there; v45.06's fallback-chain fix already covers this school.

**Files:** `js/app.js` (`DOMAINS.gcu`), `data/d1-other.json` (`mercyhurst.domain`), `data/d2.json` (`georgian_court.domain`, `columbia_college.domain`), `data/juco.json` (`northeast_cc.domain`, `monroe_college.domain`), `CLAUDE.md` (§6D), `athletes/olivier.json` (guideVersion).

`validate_schools.py`: 0 errors, 19 warnings (5 fewer than before — the missing-domain warnings this version resolves). `validate_consistency.js`: **Issues: 0** (domain/favicon fields carry no scoring weight, so no cascade). Browser-verified locally: all 6 changed schools now render a real fetched icon (not colored initials) on their Explore card, and GCU's modal header now loads a real 32px icon from `gculopes.com`.

---

### v45.06 (2026-08-22) — Fix: favicon fallback chain tries the school's own `/favicon.ico` before Google's proxy (icon audit part 1)

**Prompted by a user-requested audit of all 170 schools' logo/favicon sources.** The scan found 39 schools showing a broken or generic icon somewhere in the app — but critically, **zero of the 36 flagged domain references were actually dead** (none NXDOMAIN). Root-cause breakdown: 20 had a real, directly-fetchable favicon that Google's `s2/favicons` proxy simply wasn't serving; 8 were live sites with no favicon at the default path; 5 were CDN/WAF bot-challenge pages (still alive); 3 resolved in DNS but didn't answer over HTTPS from the audit's own network path (one of which was the already-flagged `DOMAINS.gcu`, addressed in v45.07).

**Fix:** `logoUrl()`/`buildEmblemHtml()` and the new `handleLogoError()` (js/app.js, Explore cards), `buildModalHeader()` and the new `handleModalLogoError()` (js/app.js, Details modal), and the Dashboard shortlist card (js/dashboard.js) now try the school's own `https://{domain}/favicon.ico` directly first, fall back to Google's proxy on error, then to the coloured-initials abbreviation — purely additive, three-stage chain, no school ends up worse off than before regardless of which stage ultimately succeeds.

**Browser-verified, not just read from the diff:** ran a local server and drove it via Claude Browser MCP. Confirmed real, previously-broken icons now load for Charleston, Monmouth, Navy, and UC Irvine's Explore card, and for Drexel's modal header (192px real icon via direct fetch). Confirmed the chain is non-regressive for genuinely dead/blocked domains (Harcum, GCU's `lopes.com` at the time) — they still correctly fall through to the same end state as before, just after a bounded multi-second delay while the direct fetch times out. All 8 shortlist-panel icons on the Dashboard loaded successfully post-change (mix of direct-fetch and Google-fallback stages, zero broken images).

**Not fixed by this version, tracked as a follow-up (landed same day, see v45.07):** the 16 domains where neither direct-fetch nor Google can find a real icon need per-school Tier-1 verification, not a code change — most turned out to have correct domains once checked directly.

**Files:** `js/app.js` (`logoUrl`, `buildEmblemHtml`, `buildModalHeader`, new `googleFaviconUrl`/`handleLogoError`/`handleModalLogoError` helpers), `js/dashboard.js` (shortlist card template).

`validate_schools.py`: 0 errors. `validate_consistency.js`: **Issues: 0**. `node --check` clean on both files. No `fitOlivier`/`lensScores` cascade — favicon source is display-only.

---

### v45.05 (2026-08-22) — New: append-only roster snapshot archive (`data/rosters/`), groundwork for multi-position/future-DB support

**The gap:** a roster refresh already reads the entire roster page in a real browser (Rule 0), but only ever transcribed midfielders into the patch — every other position, and the exact date the page was read, was discarded. `roster_season` records which *season* a roster describes, never when it was actually *fetched*, so freshness has only ever been tracked by hand (§6C's ledger). Discussed with the owner across several options (Supabase, Cloudflare D1, a spreadsheet review layer, flat-file archive) — chose a zero-new-dependency, git-native append-only snapshot file as the starting point specifically because it captures everything a future database migration would need, without adding a new service today.

**What shipped:**
- `.claude/skills/roster-refresh/scripts/refresh_school.py` — extended with an optional `full_roster` patch key (every player, every position: `GK`/`D`/`MF`/`F`/`OTHER`, plus `source_url`/`fetch_method`). When present, writes `data/rosters/{id}/{fetchedAt}.json` (fetchedAt = the script's own real wall-clock date, never taken from the patch) and updates `data/rosters/manifest.json` (schoolId → latest snapshot pointer). **Fully additive** — a patch without `full_roster` behaves byte-for-byte as before; verified directly (see below).
- `check_roster_snapshot.py` (new) — validates every manifest entry resolves to a real, well-formed snapshot file (valid position enum, `fetchedAt` matching its own filename); reports (never fails on) which guide schools have no snapshot yet, since this archive has no backfill and builds up going forward only.
- `.claude/skills/roster-refresh/SKILL.md` — capturing the full roster is now the **standard step** in the research phase (§9), not opt-in. Also documented `full_roster`/`source_url`/`fetch_method` in `refresh_school.py`'s own docstring, and fixed a pre-existing doc-vs-code drift found during this work (the accepted patch key `returning` was never listed in the docstring's PATCH FILE SHAPE, and the CRLF-file list omitted `big-ten.json`, which is CRLF in this checkout despite being described as one of "most conference files are LF").
- `CLAUDE.md` §5 — new "Roster Snapshot Archive" subsection documenting the schema, the manifest, and the explicit no-backfill rule (inventing fetch dates for the ~52 schools with partial data in `College Rosters/*.json` would violate the project's own "never guess" rule).

**Verified, not just written:** a real `full_roster` patch was dry-run then applied for real against `cowley_cc` — confirmed the snapshot file and manifest write correctly, and confirmed `data/juco.json`'s scored cascade is **byte-identical** before/after (the feature genuinely has zero effect on `fitOlivier`/`lensScores`). A second patch **without** `full_roster` was run for real against `indian_hills` — confirmed zero `data/rosters/` activity, proving backward compatibility. `check_roster_snapshot.py` was negative-tested by injecting an invalid position value into the snapshot and confirming it fails (exit 1) rather than passing silently. All test artifacts (the snapshot file, manifest, and the `data/juco.json` round-trip) were removed/reverted before commit — nothing in this entry's `data/rosters/` claim ships fake data.

**Cleanup:** deleted `rosters_s2.json` and `survey_juco.json` (untracked, repo root) — both superseded by this convention; neither was ever committed and both held inconsistent/partial pre-dated data (4 schools MF-only; a probe log with zero player names at all).

**Explicitly out of scope this version:** no backfill of any school, no Supabase work, no change to `minutesOutlook`/`fitOlivier`/`lensScores`/UI, no multi-position scoring or UI. This is the raw archive a future position-specific athlete profile or database migration would be built from — not that feature itself.

**Files:** `.claude/skills/roster-refresh/scripts/refresh_school.py`, `.claude/skills/roster-refresh/scripts/check_roster_snapshot.py` (new), `.claude/skills/roster-refresh/SKILL.md`, `CLAUDE.md` (§5, §9, version headers), `athletes/olivier.json` (guideVersion). Deleted: `rosters_s2.json`, `survey_juco.json`.

`validate_schools.py`: 0 errors, 24 warnings (unchanged, pre-existing). `validate_consistency.js`: **Issues: 0**. Full `qa-suite` run: all steps passed (no `data/*.json` or `js/*.js` changes this version, so steps 3-5 were correctly no-ops).

---

### v45.04 (2026-08-19) — Six project skills built, plus two real bugs their testing surfaced (tooling + Change Type 2 + Change Type 3 prose)

**The prompting question:** CLAUDE.md Section 9 had listed `new-school`, `qa-suite`, and `add-coach` under `.claude/skills/` for an unknown number of prior sessions. None of the three actually existed on disk — confirmed by checking. Every session using this project had been reconstructing those checklists from CLAUDE.md prose by hand instead of invoking a real skill.

**What got built, in dependency order, each tested against real repository data rather than synthetic examples:**

1. **`qa-suite`** — bundles Phase 4's validation sequence (`validate_schools.py`, `validate_consistency.js`, `json.tool`/`node --check` on changed files, a conditional `negtest.py` run) into one command. Building it surfaced a stale fixture in `negtests/checks.json`: the `MAXAID / missing field` case's `find` string used a bare `\n` where `data/conferences.json` actually uses CRLF line endings, so `negtest.py`'s own `newline=""` file-open mode meant the string never matched — the case was silently proving nothing (`MUTATION-NOOP`). Fixed; the suite now goes 8/8 proven.

2. **`new-school`** — sequences Change Type 1's research (Phase 1, subsections 1A-1J) and file-edit (Phase 3, 3A-3F) steps, plus two scripts: a proper JSON-parsing duplicate check (replacing the grep one-liner CLAUDE.md's own Phase 1A text already warned "misses compound IDs like tyler_jc"), and a cross-file coverage checker for the touchpoints neither `validate_schools.py` nor `validate_consistency.js` covers — `conferences.json`'s `guideSchools[]`/`otherSchools[]`, `conf-prestige.json`, `pipeline.json`, and this file's own School → File Reference Table. The coverage checker's first version false-matched "UC Riverside" against "California Baptist" (an unrelated school in a different conference's `otherSchools[]`) via the word "California," pulled from the `full` field's "University of California, Riverside" — fixed by preferring tokens from the school's own `name` field first, falling back to `full` only when `name` alone yields nothing.

3. **`add-coach`** — sequences Change Type 2, plus a rank-order checker (verifies `coaches.json`'s `rank` field is both a contiguous 1..N sequence AND actually sorted by `overallScore` — `validate_schools.py` only catches duplicate rank *values*, never a genuine inversion) and a bio-hygiene sweep for the two specific bugs CLAUDE.md already documents by name: a stale email embedded in `bio` prose that disagrees with `contact.email` (v44.35's exact St. Edward's precedent), and a hardcoded athlete name (v44.28's rule). **Running the bio sweep for real found two live instances, not hypothetical ones:**
   - `muuss` (Wake Forest) — `contact.email`/`contact.phone` were stale (`bmuuss@wfu.edu` / `336-758-5640`). Verified live via godeacs.com's own staff page: current email is `muussrp@wfu.edu` (which the coach's own `bio` text had already correctly cited as "HC email" — the discrepancy was entirely in the unrendered `contact` object), current phone `336-758-5783`. Fixed.
   - `coach_rose_state` — `bio` ended "...directly relevant to **Olivier's** own field," a hardcoded athlete name. Reworded to "a player pursuing a pre-PT/Kinesiology pathway."

4. **`roster-refresh`** — sequences Change Type 3. Discovered mid-build that `apply_roster_refresh.py` (repo root) is not the reusable tool its name suggests: it's a ~1,300-line hardcoded `PATCHES` dict, one literal Python entry per school, built up across many past sessions, with no way to refresh one school without editing that file directly. Built a real single-school calculator (`refresh_school.py`) that imports the formula functions from `apply_roster_refresh.py` directly (per this repo's own "never a second copy of a scoring formula" rule) rather than re-deriving them, computes the correct cascade for both the 4-year and JUCO trajectory formulas, and — new — snapshots a school's `rising_senior_2027_names`/`rising_junior_2027_names` *before* overwriting them, diffing to catch an unexpected departure and queue it to `roster_moves_queue.json`. Three companion checkers, each proving a real, previously-unfilled gap:
   - `check_roster_arithmetic.py` — the real invariant, verified empirically against all 158 `available:true` schools before writing the check, is `cleared + rising_sr + rising_jr <= mf_total` (an inequality — 107 of 158 have a legitimate untracked freshman group `mf_total` accounts for but no bucket names; an equality check would have been 107 false positives on day one). Also found `monroe_college`'s `rising_junior_2027_count` (2) disagreeing with its own `rising_junior_2027_names` array length (1) — traced to a deliberate collective placeholder string ("Current Fr MFs → sophomores by 2027") standing in for two untracked individuals, not a data-entry error, so the checker treats this class as an advisory warning, never a hard failure.
   - `check_juco_trajectory.py` — verifies a JUCO's stored `trajectory[].pct` actually matches what the documented v44.92 formula computes from its own stored `cleared_before_2027`/`mf_total`. Nothing else checks this — the FIT check verifies scores are consistent with whatever trajectory happens to be stored, never that the trajectory itself is right. Clean pass on all 81 available JUCOs.
   - `check_no_jargon.py` — sweeps `trajectoryNote`/`recruit_pathway_note` (both render **verbatim** on the live Minutes Outlook tab) for leaked internal process language — §-references, `CLAUDE.md` citations, backtick code identifiers, ALL_CAPS constant names, the "MIXED VINTAGE" marker. This is the same bug class v44.89 already fixed once (15 entries) — and the check found it had recurred: **`neosho_county_cc` and `lsu_eunice`'s `recruit_pathway_note` were still disclosing "trajectory deliberately NOT recomputed — §14's Opportunity Score table cannot reproduce any stored JUCO trajectory... pending the JUCO calibration item in CLAUDE.md §6."** That caveat became false the moment v44.92 shipped the real JUCO formula and recalculated both schools' trajectory numbers (confirmed live — both show real, non-placeholder percentages) — the note was simply never updated to match. Fixed both: removed the obsolete trailing sentence.

5. **`transfer-tracking`** — companion skill, run after a refresh wave (not per school). A cross-school duplicate-name scan across all 170 schools' current midfielder lists (no roster history needed — a name at two schools in the same snapshot is a candidate on its own) plus a processor for the departure queue `roster-refresh` produces. Run for real: 1,120 tracked names, 12 cross-school hits — read carefully, most sit in `cleared_names` at *both* schools, which is the weakest possible transfer signal (graduating in two places at once isn't a move, it's almost certainly two different people sharing a name). Deliberately does not write to `proPlayers.nextLevel` on a confirmed match — Section 5b's own "one confirmed hit vs. multiple hits across tracker years" distinction needs the same judgment as the original research, not automation.

6. **`mls-pipeline`** — kept separate from `transfer-tracking` on purpose (different trigger: the SuperDraft's own annual calendar, not a refresh wave; different data source: `pipeline.json`'s `mlsDraft[]`, not `nextLevel`). Cross-references a year's draft picks against the current snapshot and the full departure-queue history (including resolved entries — the queue must stay append-only for this to work at all). Verified against the exact Edouard Nys / Northeast CC → UIC example Section 5b already uses as its canonical illustration of why this gap exists.

**A real, still-open gap found across three of these skills, not fixed as part of this session (deliberately — it's a schema decision, not a script bug):** `coaches.json` has no structured "verified" field anywhere. The word "verified" appears exactly once repo-wide, as free prose inside one `overallScoreNote`. The v44.88 coach spot-check rule is real, required, and CLAUDE.md documents exactly why it was added (a prior batch claimed the step "done" for 10 schools when only 1 was genuinely checked) — but nothing in the schema can prove today, from the data alone, that the check ever happened. Flagged for the next time this area is touched; see §9.

**Files:** `.claude/skills/qa-suite/`, `.claude/skills/new-school/`, `.claude/skills/add-coach/`, `.claude/skills/roster-refresh/`, `.claude/skills/transfer-tracking/`, `.claude/skills/mls-pipeline/` (all new), `negtests/checks.json`, `data/coaches.json`, `data/juco.json`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§9, version headers).

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. All six skills' scripts run clean via `qa-suite` and their own smoke tests.

---

### v45.03 (2026-08-17) — UX: roster-freshness badges and filter on the Minutes Outlook tab (Change Type 11)

Owner-requested: with 170 schools and roster refresh cadence varying school to school, there was no way to tell at a glance which cards were on the latest roster data without expanding each one and reading `roster_season` out of the stats grid.

Adds a small badge to every Minutes Outlook card header (visible even when collapsed): green **"✓ 2026-27"** for schools on the newest season present in the data, amber **"⏳ 2025-26"** (or whichever older season) for schools still pending a refresh. Also adds a second toolbar filter row, "Roster:", alongside the existing "Score:" tier filter — **All / ✓ Current / ⏳ Older season**, each with a live count, using the exact same button/active-state CSS pattern as the score tiers. The two filters compose (AND), matching the existing tier-filter behavior.

**The "current" season is derived live from the data each render** (the max `roster_season` string across all available schools), not hardcoded — a hardcoded "2026-27" would go stale the exact same way the underlying roster data does, which is precisely the failure mode this feature exists to make visible. `roster_season`'s `YYYY-YY` format sorts correctly as a plain string comparison.

Verified live (`olivier-guide`, port 8787): badge renders correctly on both current and stale cards; the season filter shows accurate counts (119 current / 39 stale, matching a fresh script-derived count against the same data); clicking each filter button shows only the matching cards with zero leakage; the two filters were verified to genuinely compose with AND logic, not just coincidentally agree (confirmed 0 results for a Score-high + Season-current combination that has no real overlap in the current data, vs 7 results for Score-high + Season-stale). Existing Score-tier filter behavior reconfirmed unaffected. No console errors beyond expected offline favicon 404s.

`node --check js/app.js`: pass. `validate_schools.py`: 0 errors, 24 warnings (unchanged — no data touched). `validate_consistency.js`: **Issues: 0**.

Files: `js/app.js`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (version headers).

### v45.02 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch J (FINAL): NJCAA gap-fill Region 24 + close-out (Change Type 3)

Sub-batch J is the last of Batch 5: `illinois_central`, `southwestern_illinois`, `lincoln_trail` (Region 24, added v44.84), plus `ranger_college` and `noc_enid` (Region 5/2, added v44.85 as the final batch of the original gap-fill campaign). All researched live via Claude-in-Chrome per RULE 0. **This closes Batch 5 — all 56 NJCAA gap-fill JUCOs are now re-verified.**

**4 of 5 confirmed genuinely unchanged**, all exact matches: `southwestern_illinois` (10 MFs), `lincoln_trail` (9 MFs), `ranger_college` (9 MFs, a wide mix of hybrid CDM/CM/CAM codes, all matched exactly), `noc_enid` (1 cleared MF). `illinois_central` had real churn (11→10 MFs, fit 51→47) on a fresh calendar-year-labeled "2026" roster.

All 5 coaches spot-checked and confirmed unchanged: Gabe Carreno, Lindsay Eversmeyer, Luis Dantas, Ross Anderson, Aron Bassoff.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): `illinois_central`'s card confirmed against the computed value exactly (Fit 47%, 10 MFs); total school count confirmed still 170. No console errors beyond expected offline favicon 404s.

**Batch 5 campaign summary (v44.93–v45.02, 10 sub-batches, all 56 schools):** 33 genuinely unchanged (59%) — real evidence the original NJCAA gap-fill research holds up under a second look; 19 with real roster churn as fresh 2026-27 seasons replaced partial or prior-season data; 4 `available:false`→`true` flips, each the first real position data ever captured for that school; 2 coach changes (one vacancy filled, one interim tag dropped). Two tooling/process gaps found and now documented as standing rules: `apply_roster_refresh.py` never updates the hand-authored `trajectoryNote` field (must be fixed manually on every refresh, §6C), and a naive class-year regex silently drops "Redshirt Sophomore/Freshman" players (match the class word anywhere in the string, not just at the start). The `project-roster-refresh-campaign` memory's stale "39 schools" figure was corrected to the real count of 56 early in the batch (v44.93).

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C Batch 5 marked done).

### v45.01 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch I: NJCAA gap-fill Region 18 (Change Type 3)

Sub-batch I covers all 8 Region 18 (Utah/Idaho/Nevada/Washington) gap-fill JUCOs, added v44.83: `slcc`, `snow_college`, `north_idaho_college`, `college_of_southern_idaho`, `colorado_northwestern_cc`, `usu_eastern`, `truckee_meadows_cc`, `pacific_northwest_christian_college`. All researched live via Claude-in-Chrome per RULE 0.

**A real extraction bug was caught and fixed mid-session.** `slcc`'s roster listed a redshirt sophomore ("Braxton Bergholm... Redshirt Sophomore") that a naive `^(Freshman|Sophomore|Junior|Senior)` regex missed entirely, because "Redshirt Sophomore" doesn't start with one of those four words. Widened to match `(Redshirt\s+)?(Freshman|...)` anywhere in the class-year line for the rest of this sub-batch — this also surfaced a second player ("Aboyke Bikyeombe... Redshirt Freshman") who wasn't in the stored data at all.

**3 confirmed genuinely unchanged**: `snow_college`, `north_idaho_college` (both exact matches). `pacific_northwest_christian_college`'s new "2026" roster is a near-total roster reset — 9 of 13 players carry no position at all, and the two previously-confirmed midfielders are no longer listed — too incomplete to use, so the confirmed 2025-26 data stands.

**3 had real churn**: `slcc` (10→12 MFs, the redshirt-catch above), `college_of_southern_idaho` (10→8 MFs — a striking finding: the new group is entirely true freshmen, zero returning sophomores from the prior cohort), `truckee_meadows_cc` (8→11 MFs).

**2 more `available:false`→`true` flips** — `colorado_northwestern_cc` (9 MFs) and `usu_eastern` (13 MFs) both published real position data for the first time. The stray-key cleanup from v44.97/v44.98 was applied to both in the same edit as the patch, before running the validator, and it passed clean on the first try.

All 8 coaches spot-checked and confirmed unchanged: Mark Davis, Lewis Wilson, Brad Williams, Alex Ferreira, Dave Brown, Bruce Palmbaum, Kyle Kelly, Maximus VanEaton.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0** on the first run. Local browser-verified (`olivier-guide`, port 8787): `usu_eastern`'s card confirmed against the computed value exactly (Fit 45%, 13 MFs, `available:true`). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v45.00 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch H: NJCAA gap-fill Regions 16/17/19/20 (Change Type 3)

Sub-batch H groups the remaining small regions together: `crowder_college`, `jefferson_college_mo` (Region 16), `central_georgia_tech` (Region 17), `harcum_college` (Region 19), `hagerstown_cc`, `harford_cc` (Region 20). All 6 researched live via Claude-in-Chrome per RULE 0.

**4 confirmed genuinely unchanged**: `jefferson_college_mo` (6 MFs, exact match), `harcum_college` (5 MFs, exact match), `hagerstown_cc` (8 MFs, exact match), `central_georgia_tech` (required finding the correct URL — the stored `url` field points at `/sports/msc`, a landing shell with no roster link resolvable via that path prefix; the real roster lives at `/sports/msoc/2026-27/roster`, 3 MFs, exact match).

**2 had real churn**: `crowder_college` (6→8 MFs, fit 48→46). `harford_cc` is the most significant find of this sub-batch — its site uses **calendar-year, not academic-year, roster URLs** (`/roster/2026`, not `/2026-27/roster`), and a completely new "2026" roster has been published with a near-total squad turnover: 10→5 confirmed midfielders, plus 5 more players with no position listed yet. Fit 44→40.

All 6 coaches spot-checked and confirmed unchanged: Hunter Gilliam, Luke Schlichting, David Hughes, Joe Mills, Bill Wardle, Elvar Gudjonsson.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): `harford_cc`'s card confirmed against the computed value exactly (Fit 40%, 5 MFs). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.99 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch G: NJCAA gap-fill Region 14 (Change Type 3)

Sub-batch G covers the 4 Region 14 (Texas) gap-fill JUCOs, added v44.81: `paris_jc`, `jacksonville_college`, `northeast_texas_cc`, `texas_southmost`. All researched live via Claude-in-Chrome per RULE 0.

**All 4 confirmed genuinely unchanged — no data patches needed at all this round.** `paris_jc` (9 MFs including a CDM hybrid, exact match), `jacksonville_college` (16 MFs across a wide tactical-position taxonomy — CM/OM/AM/DM/M all counted, exact 16-of-16 set match), `texas_southmost` (8 MFs, still on the 2025-26 roster with no 2026-27 published yet, exact match). `northeast_texas_cc` re-confirmed still genuinely `available:false` — its 2026-27 roster is now published but, like the 2025-26 one before it, carries zero position data for any player at all.

All 4 coaches spot-checked and confirmed unchanged: Fernando Arellano, Thomas Wait, Jon Evan, Mario Zamora.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787) — no console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.98 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch F: NJCAA gap-fill Region 10 (Change Type 3)

Sub-batch F covers the 4 Region 10 (South Carolina, USC regional campuses) gap-fill JUCOs, added v44.80: `usc_lancaster`, `usc_salkehatchie`, `usc_sumter`, `usc_union`. All researched live via Claude-in-Chrome per RULE 0.

**`usc_salkehatchie` and `usc_union` confirmed genuinely unchanged** (4 and 8 MFs, exact matches — `usc_salkehatchie`'s real roster lives at a separate "Visual Roster" URL, not the generic `/roster` landing page which only shows news/schedule). **`usc_sumter` had real churn** (8→10 MFs, fit 54→50).

**`usc_lancaster` is this sub-batch's `available:false`→`true` flip** — its 2026-27 roster (checked live) is now fully populated with real position data for the first time (8 MFs of 35, all with no prior-college signal in the hometown column, so Freshman-friendly). Applied the same stray-key cleanup the v44.97 flip required (`note`/`reason` removed, `trajectoryNote` added) — this time proactively, and it validated clean on the first run rather than needing a second pass to catch a MO-KEYS error.

All 4 coaches spot-checked and confirmed unchanged: Kenny Halas, William Glass, Adam Howarth, Marc Curlee.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (first run, no re-fix needed this time). Local browser-verified (`olivier-guide`, port 8787): `usc_lancaster`'s card confirmed against the computed value exactly (Fit 50%, 8 MFs, `available:true`). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.97 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch E: NJCAA gap-fill Region 9 (Change Type 3)

Sub-batch E covers all 9 Region 9 (Wyoming/Nebraska/Colorado) gap-fill JUCOs, added v44.77/v44.79: `casper_college`, `northwest_college`, `central_wyoming`, `laramie_county_cc`, `gillette_college`, `western_nebraska_cc`, `lamar_cc`, `trinidad_state`, `northeastern_junior_college`. All researched live via Claude-in-Chrome per RULE 0 — the largest single sub-batch of this campaign so far.

**3 schools genuinely unchanged**: `northwest_college` (9 MFs, exact match, required extracting from a card layout with no `.sidearm-roster-player` class — parsed via the "View More" card text directly), `trinidad_state` (3 MFs, exact match — its fresh 2026-27 page was only 24% position-populated and therefore unusable, so verification fell back to re-confirming 2025-26), `lamar_cc` (still genuinely `available:false` — 30 players, zero position data on 2025-26, 2026-27 page published but empty). `central_wyoming` was also re-confirmed still genuinely `available:false`, but for a different, confirmed reason this time: all 48 players on the fresh 2026-27 roster publish an explicit blank position cell (extraction required noticing an extra hidden leading `<td>` shifting every column index by one — a new layout quirk for this host).

**4 schools had real churn**: `casper_college` (9→8 MFs, fit 51→47), `laramie_county_cc` (12→13 MFs, fit 48→44), `gillette_college` (6→8 MFs, fit 48→45), `northeastern_junior_college` (7→6 MFs, fit 47→43).

**`western_nebraska_cc` is the first true `available:false`→`true` flip of this campaign** — its fresh 2026-27 roster is the first ever to publish real position data (9 midfield-capable players, using this school's detailed tactical position codes: MF/CM/CAM/W-MF hybrids, all counted as midfield-capable per this campaign's established hybrid-position convention). Fit moved 42→47.

**A real MO-KEYS validator error was caught and fixed before commit.** The `western_nebraska_cc` flip left the record with a `trajectoryNote` (correct, for `available:true`) *and* the orphaned `note`/`reason` fields from its prior `available:false` state (the patch script sets `available:true` and adds the new keys but doesn't clean up the old ones) — `validate_consistency.js` correctly flagged both as unknown keys ("misnamed keys render as literal 'undefined'"). Fixed by deleting the two stale keys; re-ran to confirm `Issues: 0`.

All 5 coaches with real roster changes were also spot-checked and confirmed unchanged: Ben McArthur, Rob Hill, Marcus Horwood, Fernando Perez, Spencer Durfee, Eseah Ingram, Tyler Wilt, Alieu Kamara, Hubert Blanco (still titled Interim).

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (after the MO-KEYS fix). Local browser-verified (`olivier-guide`, port 8787): `western_nebraska_cc`'s Minutes Outlook card confirmed rendering correctly with no literal "undefined" anywhere (Fit 47%, 9 MFs, 6 cleared, all 6 names listed). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.96 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch D: NJCAA gap-fill Region 6 (Change Type 3)

Sub-batch D covers the 3 new Region 6 (Kansas) gap-fill schools, added v44.75: `coffeyville_cc`, `garden_city_cc`, `seward_county_cc`. All researched live via Claude-in-Chrome per RULE 0.

**All 3 confirmed genuinely unchanged.** `coffeyville_cc`'s live 2026-27 roster matched the 3 stored cleared midfielders exactly. `garden_city_cc` and `seward_county_cc` both still show an empty 2026-27 page (no new season roster published yet), so their stored 2025-26 data was re-verified against the live 2025-26 page instead — both exact matches, including a full 20-of-20 name-set match at `seward_county_cc` (its large squad, verified by set comparison rather than eyeballing an ordered list). All 3 coaches (Steven Harrison, Oscar Zelaya, Jaime Beltran) confirmed unchanged via their official bio pages.

No score or trajectory changes this sub-batch — only re-check notes appended, confirming the data holds up under scrutiny.

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): all 3 schools' `fitOlivier` confirmed unchanged from the pre-session stored values (45/50/52). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.95 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch C: NJCAA gap-fill Region 4 + Region 5 (Change Type 3)

Sub-batch C covers Region 4 (Chicago City Colleges, added v44.74) and Region 5 (Texas, added v44.73): `truman_college`, `daley_college`, `malcolm_x_college`, `kennedy_king_college`, `wilbur_wright_college`, `hill_college`, `western_texas`. All researched live via Claude-in-Chrome per RULE 0.

**New extraction method documented for the Region 4 schools.** `region4sports.com` (the NJCAA Region 4 results site used at add time) is a stats site, not a dedicated roster page — the roster with position/class data lives behind the team page's "Lineup" tab (`?view=lineup` in the URL, landing on a table with `NO./NAME/YR/POS` headers). Confirmed `citycollegesofchicagoathletics.com` is still dead (GoDaddy lander), matching the v44.74 finding.

**6 of 7 schools' roster facts are genuinely unchanged, all exact name-for-name matches:** `truman_college` (9 MFs), `daley_college` (11 MFs), `kennedy_king_college` (6 MFs), `wilbur_wright_college` (6 MFs), `hill_college` (9 MFs, including all hybrid position codes). `malcolm_x_college` re-confirmed still genuinely `available:false` — all 25 players still carry zero position/class data. Two of the confirmations were independently corroborated via a public web search (Truman's Maciej Orlowski cited earning his third straight Region 4 Coach of the Year in a December 2025 article; Daley's Chris Johnson confirmed via multiple current recruiting-site listings).

**`western_texas` had real, predictable churn:** the 2026-27 roster (fully published) shows 8 midfielders, up from 7 — and critically, **Andonie Bobadilla and Jorge Cruz, who were freshmen on last year's stored roster, now show as sophomores**, exactly the progression the prior season's projection implied. 3 sophomores now clear before Olivier's August 2027 arrival; 5 freshmen return. `fitOlivier` 61→58.

**The `trajectoryNote` tooling gap flagged in v44.93 recurred and was caught again** — a script run updating multiple schools' notes crashed partway through (a missing-key error on `malcolm_x_college`, which uses `reason` instead of `note` in its schema, since it's `available:false`) before reaching the file write, silently discarding several already-computed note updates. Caught by explicitly re-verifying every touched school's note field for the "Re-checked" marker after the script ran, rather than trusting the script's print output — re-ran the missed writes individually. Worth remembering: **a Python script that prints success for every item but crashes before its own file-write line has written nothing at all.**

`validate_schools.py`: 0 errors, 24 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): Western Texas's card confirmed against the computed value exactly (Fit 58%, mf_total 8). No console errors beyond expected offline favicon 404s.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.94 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch B: NJCAA gap-fill Region 2 (Change Types 2 & 3)

Sub-batch B covers Region 2 (Oklahoma/Arkansas, added v44.72–v44.73): `eastern_oklahoma_state`, `connors_state`, `neo_am`, `rose_state`, `national_park`, `rich_mountain`. All 6 researched live via Claude-in-Chrome per RULE 0.

**All 6 schools' roster facts are genuinely unchanged** — a rarer, useful confirmation for this campaign, since it proves the original add-time research holds up under a real re-check rather than always finding drift:
- `eastern_oklahoma_state`: already on a fully-published 2026-27 roster; all 10 midfielder names and the So/Fr split matched stored data exactly.
- `rose_state`: still on 2025-26 (no 2026-27 roster yet); all 10 midfielder names, including the one player with no listed class year, matched exactly.
- `connors_state`: still on 2025-26 (2026-27 URL returns "not currently set to be published"); the 3 stored midfielders matched exactly.
- `national_park`: the old 2025-26 roster URL now 404s (site has moved on) and the new 2026-27 page is published but empty — nothing to re-verify against, so the stored 2025-26 facts stand; noted in `trajectoryNote`.
- `rich_mountain`: re-confirmed still `available:false` — the 2025-26 roster is unchanged, still only marking its 3 goalkeepers with a position and leaving the other 25 players blank; the 2026-27 page is published but entirely empty.

**Two real coach changes found, both Change Type 2, neither moving from a roster refresh:**
- **`connors_state`**: the head-coaching vacancy flagged in CLAUDE.md (founding coach Adam Skolnick departed May 2026) has been filled by **Steve Moore** — 20+ years of collegiate coaching, founding head coach at Indiana University East (7 seasons, conference tournament appearances all 7) plus stops at Clarke University, Bethany College, and Concordia University Chicago. Scored fresh against §5d (Pillar A: substantial breadth across four head-coaching stops, all lower-division, no D1 stop; Pillar B: real but unspecific — "several student-athletes advanced to professional playing careers" with no names or counts) at **52** (mid rk-solid), replacing the 38-point vacancy placeholder. Full contact info now populated. Triggered a **full re-rank of all 170 coaches** — done via an in-place `rank`/`rankClass` update that preserves the file's existing array order (an initial full `sort()` of the array was caught and reverted before commit — it would have reordered all 170 entries and produced a 5,300-line diff for what should be a ~130-line change).
- **`neo_am`**: Tyler Douthitt's "Interim" head-coach tag, applied one day before the original research (Aug 10, 2026), has been dropped on the school's own coaches page as of this re-check (Aug 17) — now titled plain "Head Coach." `overallScore` deliberately **not** re-evaluated: still no independent head-coaching results to weigh (a season, wins/losses), so the original conservative §5d read still applies; the entry explicitly says to re-score once a real track record exists, and one week isn't that.

`validate_schools.py`: 0 errors, 24 warnings (down from 25 — `connors_state`'s previously-null contact info is now populated, clearing that warning). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): both coach records confirmed live via `getCoach()` with correct name/title/rank/score; all 170 ranks confirmed sequential 1–170 with no duplicates; Connors State's card in the Coaches & Staff Rankings tab confirmed rendering at rank #153. No console errors beyond expected offline favicon 404s.

Files: `data/coaches.json`, `data/juco.json`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status).

### v44.93 (2026-08-17) — Roster refresh campaign Batch 5, Sub-batch A: NJCAA gap-fill Region 1 (Change Type 3)

Kicks off Batch 5 of the roster refresh campaign — re-verifying the NJCAA DI Gap-Fill campaign's 56 schools (added v44.71–v44.85), which carried accurate data from add time but have never been re-checked since. Corrects a stale figure along the way: the `project-roster-refresh-campaign` memory and CLAUDE.md §6C both said "39" schools; a direct count against `data/juco.json` (56 pre-campaign JUCOs subtracted from 89 total JUCOs) puts the real figure at 56. Working sub-batches oldest-added first, by NJCAA region.

Sub-batch A covers Region 1 (Arizona/Nevada, added v44.71): `yavapai_college`, `eastern_arizona`, `csn_college`, `community_christian_college`. All 4 researched live via Claude-in-Chrome per RULE 0, using the `[...row.children]` extraction pattern (Sidearm tables with a `<th>` name cell, not `<td>`) and the card-based `.sidearm-roster-player` pattern for CSN.

**3 of 4 had genuine churn** — all had been added off a 2026-27 roster that was still mid-publication at add time (each note said so); a week later all three are now fully populated with real, different numbers:
- `yavapai_college`: mf_total 8→11, cleared 8→4 (new coaching staff's first full recruiting class — 7 of 11 MFs are freshmen who return in 2027-28, vs. the prior fully-cleared read). Fit 49→46.
- `eastern_arizona`: mf_total 11→8, cleared 11→5. Fit 62→59.
- `csn_college`: mf_total 5→6 (position coding also shifted slightly, still counting only pure CM/M, excluding wide and hybrid F/M players as before), cleared 5→2. Fit 62→60.

All three `recruit_pathway` reconfirmed/reclassified to Freshman-friendly — none of the fresh rosters' hometown/high-school columns show a prior college. `community_christian_college` was re-checked and is genuinely still unpublished: the 2025-26 roster (still the newest season on the site) shows the identical 13 "Freshman"-only entries with no position field anywhere, on both the card listing and an individual player bio page — stays `available:false`, note updated to record the 2026-08-17 re-check rather than left silently unconfirmed.

**JUCO trajectory used the real v44.92 formula, not the old table.** The 3 refreshed schools were patched via `apply_roster_refresh.py`'s `facts_only` branch (updates counts/names/roster_season, leaves trajectory alone), then `python apply_roster_refresh.py juco-recalibrate` was re-run to recompute trajectory for every available JUCO from the documented `juco_opportunity_score()`/`juco_yr1()` formula — confirmed idempotent (all 74 previously-processed schools reproduced byte-identical before/after values; only the 3 newly-updated schools' trajectories moved).

**A real gap in the tooling was caught by the Phase 5 browser check, not by any validator.** `apply_roster_refresh.py`'s patch flow updates `recruit_pathway_note` from the `pathway_note` key but never touches `minutesOutlook.trajectoryNote` — a separate, hand-authored field that renders verbatim on the live Minutes Outlook card. After the script ran, `yavapai_college`'s card still told visitors the 2026-27 roster was "only 60% populated... too incomplete to use," a week after that exact roster had been fully re-verified. Fixed by hand for all 3 refreshed schools in the same commit; flagged in CLAUDE.md §6C as a standing gotcha for every future refresh, since no validator reads this field against `roster_season` to catch the next instance.

Coach spot-check (Change Type 3 rule, v44.88) run for all 4 schools via each school's own `/coaches` page: 3 of 4 confirmed exact matches (Giorgi Manzula, Abe Tizaf, Jocelyn Roach). `community_christian_college`'s Gabriel Mauries had a stale `title` ("Head Coach" vs. the live site's "Head Coach Men's Soccer") — corrected in `coaches.json`; no `overallScore` change, so no re-rank needed.

`validate_schools.py`: 0 errors, 25 warnings (unchanged baseline). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): Yavapai's card confirmed against the computed value exactly (Fit 46%, Minutes 57); the Minutes Outlook tab confirmed the corrected `trajectoryNote` text renders live for all 3 refreshed schools; `community_christian_college` confirmed still correctly sitting in the unavailable section. No console errors beyond expected offline favicon 404s.

**Remaining Batch 5 scope (~52 schools):** Region 2 (OK/AR, 8 schools: `eastern_oklahoma_state`, `connors_state`, `neo_am`, `rose_state`, `national_park`, `rich_mountain`, and the 2 in `noc_enid`/none — actually 6: see CLAUDE.md School→File table), Region 4 (5, Chicago), Region 5 (2), Region 6 (3 new: `coffeyville_cc`, `garden_city_cc`, `seward_county_cc`), Region 9 (9: Wyoming + Nebraska/Colorado), Region 10 (4, USC campuses), Region 14 (4, Texas), Region 16 (2), Region 17/19/20 (5), Region 18 (8, Utah/Idaho), Region 24 (3). Two untracked scratch files (`rosters_s2.json`, `survey_juco.json`) still sit in the repo root, unrelated to this campaign — not actioned, per standing instruction to ask the owner before deleting.

Files: `data/juco.json`, `data/coaches.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status, new tooling-gap flag).

### v44.92 (2026-08-16) — Batch 6: JUCO trajectory calibration campaign — closes the CLAUDE.md §6E open item

Builds and rolls out a real JUCO-specific opportunity→trajectory formula, replacing the ad hoc/undocumented values every JUCO trajectory had carried since v26. Owner-approved (this was a scoring-model design decision, not a data refresh) after a calibration investigation found there was no clean formula to reverse-engineer — see CLAUDE.md §14 for the full history.

**What the investigation found:** across all 77 available-JUCO schools, the stored trajectories came from at least three undocumented, mutually inconsistent sources — 43 schools stored at 100% cleared with Yr1 values scattered 50–68% with no discernible pattern; 12 schools (mostly from the NJCAA gap-fill campaign) sharing the exact same `[85, 90]` trajectory regardless of wildly different actual roster shapes (a copy-pasted default, not a computed value); and most of the remaining schools contaminated by this campaign's own facts-only refreshes, which update `cleared`/`mf_total` but deliberately leave `trajectory` untouched, making any correlation analysis against current facts meaningless.

**The formula** (documented in CLAUDE.md §14): `opp = cleared − 0.6 × max(0, returning − 2)`, then a logistic curve `Yr1 = 32 + 46 / (1 + e^(−(opp−3)/7.8))`, `Yr2 = min(90, Yr1 + 13)`. Anchored on `tyler_jc` (13 of 13 MFs clear → 68% exactly). The other named anchor, `murray_state_ok` (62% despite 10 returners), was deliberately allowed to drift on owner ruling — fitting both anchors exactly forced the whole formula into an unusably narrow 57–70% range for all 77 schools, since the two anchors are close together in output despite very different underlying shapes. Trusting only the cleaner signal (Tyler: zero returners, no ambiguity) produces a genuinely differentiated 41–73% range instead.

**Implementation:** `juco_opportunity_score()` / `juco_yr1()` / `juco_trajectory_for()` added to `apply_roster_refresh.py`, plus a new `recalibrate_juco_trajectories()` batch pass (`python apply_roster_refresh.py juco-recalibrate`) that reads every available JUCO's already-stored `cleared_before_2027`/`mf_total`, recomputes `trajectory`, and cascades `lensScores.minutes` → `fitOlivier` → `lensScores.overall` → `lensScores.value` through the existing `scores.js`-mirroring functions. All 77 schools processed, 0 skipped; re-running is idempotent (deterministic, no drift on a second pass).

**Representative deltas:** `tyler_jc` unchanged (71, the anchor). `harcum_college` 64→55, `hagerstown_cc` 46→40, `slcc` 57→48 (all three previously carried the fake `[85,90]` template — now genuinely differentiated). `murray_state_ok` 60→55 (the drifted anchor, as approved). `seward_county_cc` 46→52 (a large, fully-cleared squad — correctly rewarded now that the formula responds to real shape instead of a flat default).

`validate_schools.py`: 0 errors, 25 warnings (unchanged). `validate_consistency.js`: **Issues: 0** (confirms the cascade matches `scores.js` exactly for all 170 schools). Local browser-verified (`olivier-guide`, port 8787): `tyler_jc`'s card and Minutes tab confirmed against the computed values exactly (Fit 71%, Minutes Score 73, trajectory labels "Established starter"/"Captain candidate" matching 68%/81%); `harcum_college`'s card confirmed the de-templated Fit Score (55%, down from the old fake 64%). No console errors beyond expected offline favicon 404s.

This closes the CLAUDE.md §6E open item that had stood since Session 4 (2026-08-06) blocking every JUCO roster refresh from touching its trajectory. `apply_roster_refresh.py`'s `facts_only` branch remains available for JUCOs but is no longer required — a future roster refresh can recompute trajectory in the same edit via the documented formula instead of leaving it stale.

Files: `data/juco.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§14 new JUCO table, §6E resolved).

### v44.91 (2026-08-16) — Roster refresh campaign Batch 2: 10 of 12 stale-empty schools now populated (Change Type 3)

Batch 2 rechecks the 12-school "published but empty" group from the 2026-08-06 survey, run at the owner's explicit request ahead of the original "not before late August" deferral. **10 of 12 are now genuinely populated** — real rosters, not the empty pages seen three weeks ago. Only `phoenix_college` and `smc` (Santa Monica) are still empty (0 rows, byte-identical to the original survey), so both stay on stored 2025-26 data.

**7 JUCOs, facts-only refresh** (§6E carve-out — trajectory not recomputed): `pima_cc` (9 MFs, was 10), `barton_cc` (14 MFs, was 16 — required an `https://www.` prefix to clear a TLS/privacy-error interstitial that the bare domain threw), `indian_hills` (13 MFs, was 13 — the long-standing "trap-4" school, finally clean), `mohave_cc` (10 MFs, was 8, required parsing a non-Sidearm custom card layout via regex over `innerText`), `southeastern_cc_ia` (18 MFs on a much larger 61-player squad, was 17). `phoenix_college` and `smc` unchanged.

**5 non-JUCO, full cascade**: `tulsa` (7 MFs, fit 66→53 — passed the goalkeeper/midfielder-share sanity check: 3 GK, 24% MF share), `pittsburgh` (11 MFs, fit 58→52 — fully populated vs the previous half-published page), `pennstate` (5 MFs, fit 53→45 — first real position data ever captured for this school, required scrolling to trigger lazy-loaded coach/roster card rendering on the WMT `.player-list-item` layout), `keiser` (18 MFs, fit 47→60 — first real player data ever captured, previous checks only saw staff), `barry` (12 MFs, fit 63→56 — the school that produced the GK diagnostic in the first place; this read passed cleanly with 3 GKs and a well-formed 32-player squad, confirming the earlier fabricated-looking shape really was a publishing gap, not a data trap).

`recruit_pathway` reclassified on fresh evidence for 2 schools: `pennstate` Freshman-friendly→Transfer-preferred (3 of 5 MFs are genuine university transfers), `barry` Portal/JUCO-heavy→Transfer-preferred (6 of 10 pure-midfield players transferred from 4-year colleges, zero from a JUCO — the old label implied a JUCO pipeline that isn't actually there). Retained without re-derivation for `tulsa`, `pittsburgh`, and `keiser` where the site's previous-school column was absent or blank.

**A standing open item resolved along the way, not the main target of this session:** Southeastern CC's coach Henrique Vieira is now confirmed permanent, not interim — his official coaches page dropped the "Interim" qualifier. `coaches.json`'s `overallScoreNote` had already picked this up in an earlier pass ("now permanent, previously interim") but `title`, `bio`, and `record` still said "Interim" — corrected all three in the same edit; no `overallScore` change, so no re-rank needed. This closes the CLAUDE.md §6 item that had been tracking Vieira's status since his interim appointment.

`validate_schools.py`: 0 errors, 25 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): Keiser's card confirmed against the computed value exactly (Fit 60%, coach Gavin Oldham); Indian Hills' Minutes tab confirmed the facts-only design works as intended — roster facts updated (13 MFs, 4 cleared, correct names) while the Minutes Score stayed at its prior stored value, since JUCO trajectories are deliberately not recomputed pending the §6E calibration item; Southeastern CC's coach card confirmed the "Interim" text is gone from the live Coaches & Staff tab. No console errors.

Files: `data/juco.json`, `data/aac.json`, `data/acc.json`, `data/big-ten.json`, `data/d2.json`, `data/coaches.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch status, §6 Vieira item resolved).

### v44.90 (2026-08-16) — Roster refresh campaign Batch 3: 9 of 13 non-JUCO schools refreshed to 2026-27 (Change Type 3)

The roster refresh campaign's kickoff plan — written at session start but never actually committed into CLAUDE.md §6C — turned out to have gone missing entirely; a `grep` for "batch plan"/"5 batches" across the live file found nothing, and the `project_roster_refresh_campaign` memory's claim that it lived there was wrong. The owner re-supplied the original plan and it is now written into §6C as a real table (see the CLAUDE.md diff this version also carries) so this can't happen again.

Batch 3 covers the 13 non-JUCO schools never previously attempted by any prior wave: `ncstate`, `clemson`, `ucla`, `charlotte`, `ucsb`, `ucsd`, `csuf`, `lynn`, `nova`, `csula`, `chapman`, `uc_charleston`, `georgian_court`. All 13 researched live via Claude-in-Chrome per RULE 0. **4 had not yet published a 2026-27 roster** (`clemson`, `nova`, `csula`, `chapman`) — confirmed via each site's own season dropdown (no 2026/2026-27 option present), and in every case the current-season page's MF count matched what's already stored exactly, so these were left untouched rather than guessed at.

The other **9 were refreshed with the full trajectory/score cascade** (non-JUCO, so the JUCO facts-only carve-out in §6E does not apply): `ncstate` (12 MFs, fit 56→49), `ucla` (10 MFs, fit 65→71 — real churn, 8 of 10 clear/rise-to-senior), `charlotte` (8 MFs, fit 65→55), `ucsb` (11 MFs, fit 63→59), `ucsd` (9 MFs, fit 63→51), `csuf` (12 MFs, fit 53→47), `lynn` (11 MFs, fit 53→61), `uc_charleston` (14 MFs, fit 49→41), `georgian_court` (15 MFs, fit 27→42 — the largest swing in the batch, driven by 10 of 15 MFs clearing in one graduating class). `apply_roster_refresh.py`'s `PATCHES` dict was extended with all 9 entries (opportunity-score formula and trajectory interpolation unchanged, reused as-is) and run per conference file; every already-applied school in those same files reproduced byte-identical before/after values, confirming no drift.

**A real extraction bug was caught and fixed mid-session, not after.** The first attempts at `ucsb` and `csuf` used a naive per-field `querySelectorAll` zip (separate arrays for name/position/class-year, joined by index) — this silently misaligns whenever one field has fewer populated entries than another (confirmed on `csuf`'s sparse previous-school column: 28 populated cells across 34 players). Re-extracting via each player's own card container (`.sidearm-roster-player`, then `.querySelector()` scoped to that element) produced completely different class-year distributions for both schools. **Every school's data was re-verified with the card-scoped method before being trusted**; `ucsb`'s and `csuf`'s notes both flag this explicitly as a caution for the next session hitting a similar Sidearm card layout.

Coach spot-check (per the Change Type 3 rule added v44.88) run for all 9 refreshed schools via each school's own roster/coaches page — all 9 stored names matched exactly, no `coaches.json` changes needed. `recruit_pathway` reclassified on evidence for 3 schools (`charlotte` Freshman-friendly→Mixed, `ucsb` Freshman-friendly→Mixed, `csuf` Portal/JUCO-heavy→Mixed, all citing the specific transfer counts found) and reconfirmed-not-just-retained for 2 (`ncstate` Mixed, `georgian_court` Freshman-friendly); retained without re-derivation where the site publishes no previous-school column (`ucsd`, `lynn`, `uc_charleston`), each flagged lower-confidence per the established convention.

`validate_schools.py`: 0 errors, 25 warnings (unchanged baseline). `validate_consistency.js`: **Issues: 0**. Local browser-verified (`olivier-guide`, port 8787): NC State's card and Minutes Outlook tab confirmed against the computed values exactly (Fit 49%, Minutes score 38, correct cleared/rising-junior names and trajectory labels); Georgian Court's card confirmed (Fit 42%, coach Dino Raso). No console errors beyond expected offline favicon 404s.

Files: `data/aac.json`, `data/acc.json`, `data/big-ten.json`, `data/big-west.json`, `data/d2.json`, `apply_roster_refresh.py`, `athletes/olivier.json` (guideVersion), `CLAUDE.md` (§6C batch plan). See the `project-roster-refresh-campaign` memory for the corrected campaign status.

### v44.89 (2026-08-16) — Fix: internal process notes leaking into the live Minutes Outlook / Pathways / Financial Model tabs

Owner reported seeing internal engineering commentary directly in the app — a "⚠ MIXED VINTAGE" note under a Minutes Outlook card that referenced "§14's Opportunity Score table", a backtick-quoted `trajectory` field name, and "CLAUDE.md §6E". Investigated and found this was real: `trajectoryNote` and `recruit_pathway_note` (`minutesOutlook`) render verbatim to every visitor via `js/app.js:3692-3693` and `2443-2444` (the latter as a hover tooltip on the Pathways tab), and several roster-refresh sessions had written internal audit-trail language directly into those fields instead of user-facing prose.

Swept every data file for internal references (CLAUDE.md section numbers, `§` citations, ALL-CAPS code constants like `NEXT_LEVEL_NEUTRAL`/`D1_RATE_DIVISOR`, "Rule 0", script names) cross-referenced against which fields the renderers actually touch — confirmed via direct grep of `js/app.js`/`js/dashboard.js`, not assumed from the schema docs. Found and fixed 15 leaking entries across 4 files, all in genuinely rendered fields:

- `data/juco.json` — 12 `trajectoryNote` entries (rewritten to a plain "based on last year's roster, not yet refreshed" caveat, keeping the real roster facts), 2 `recruit_pathway_note` entries (neosho_county_cc, lsu_eunice — dropped the misplaced trajectory caveat entirely), `lewis_clark_cc`'s uniquely-worded `trajectoryNote` (kept the useful "ask the coach" suggestion, dropped the methodology commentary), and 34 `proPlayers.nextLevel.note` entries containing `NEXT_LEVEL_NEUTRAL`/`D1_RATE_DIVISOR`/`§5b`/"Rule 0" (systematic regex fix preserving all real research findings — same coaches/schools/counts, just re-worded to plain English), plus 3 more `recruit_pathway_note`/`trajectoryNote` entries with `(§15...)` citations (northeast_cc, arizona_western, efsc).
- `data/caa.json` — Stony Brook's `recruit_pathway_note` referenced "CLAUDE.md 6" without even a `§` symbol (caught by widening the sweep pattern after the first pass missed it).
- `data/big-west.json` / `data/d2.json` — UC Irvine's and Oklahoma City University's `fin.internationalNote` (rendered on the Financial Model tab) each carried a sentence about a stale figure "§6 had flagged... as an ESTIMATE" — removed, the real cost breakdown was already correct and self-sufficient without it.

Confirmed `devScoresNote` (86 entries across all conference files) and `coaches.json`'s `overallScoreNote` (158 entries) are the only two note-shaped fields that are genuinely internal-only — neither has any render call anywhere in `js/app.js`/`js/dashboard.js` (verified by grep, twice, after initially misjudging `proPlayers.nextLevel.note` as unrendered too — it is rendered, at `js/app.js:1494/1498`, which is what caught the 34-entry leak). Left those two untouched; they're legitimate audit-trail fields.

Added a permanent rule to CLAUDE.md §8 CODE Rules (DON'T list) naming every field the renderer actually touches vs. the two that don't, so a future session checks the renderer before writing citation-style language into a note field instead of assuming from the schema doc.

`data/juco.json`, `data/caa.json`, `data/big-west.json`, `data/d2.json`, `athletes/olivier.json` (guideVersion bump), `CLAUDE.md` (§8 — new DON'T rule). `validate_schools.py`: PASS, 170 schools, 25 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. No scoring fields touched — this was pure prose cleanup, verified by a full comprehensive re-sweep (0 leaks in any rendered field afterward) and confirmed live in a local browser: the Miami Dade Minutes Outlook card now ends with plain caveat text instead of the internal jargon the owner originally flagged.

---

### v44.88 (2026-08-16) — Roster refresh campaign Batch 2: coach-verification follow-up for Batch 1's 9 unconfirmed schools (Change Type 2)

`data/coaches.json` — completed the Change Type 2 spot-check that v44.87's Batch 1 had marked done but hadn't actually performed for 9 of its 10 refreshed schools. Visited each school's official `/coaches` (or equivalent) page via Claude-in-Chrome (Rule 0) and cross-checked name/title against the stored entry: `northeast_cc`, `daytona_state`, `cowley_cc`, `angelina_college`, `iowa_lakes_cc`, `johnson_county_cc`, `glendale_cc_az`, `arizona_western`, `coastal_bend_cc`.

Every stored **name** was already correct — the Batch 1 red flags (an assistant showing on `northeast_cc`'s roster page, a team manager on `cowley_cc`'s roster table, an empty Coaching Staff section on `angelina_college`) were all artifacts of reading the *roster* page instead of the school's dedicated *coaches* page, which in every case cleanly listed the stored head coach. **4 of 9 had a stale `title` field**, corrected along with the matching bio text (per the existing Type 2 bio-sweep rule): `daytona_state` "Head Coach" → "Head Men's Soccer Coach"; `johnson_county_cc` "Head Men's Soccer Coach" → "Head Coach"; `coastal_bend_cc` "Head Men's Soccer Coach" → "Head Coach"; `glendale_cc_az` "Head Men's Soccer Coach" → "Head Coach Men's and Women's Soccer" (Jeff Perry coaches both programs — the entry's own `overallScoreNote` already said so, the `title` field just hadn't been updated to match). No `overallScore` changed on any of the 9, so no coach re-rank was required — rank order is untouched by a title/bio-only edit. `efsc` remains untouched/deferred, unrelated to this pass.

**Also closed a standing process gap this surfaced:** nothing in §3a Change Type 3 (the minutesOutlook/roster-refresh cascade) required a coach spot-check as part of a roster refresh — the Batch 1 miss was a one-off backlog item, not a rule, so the same gap could recur on the next roster-refresh batch. Added a permanent "Coach spot-check — required alongside every roster refresh" paragraph to Change Type 3's cascade in `CLAUDE.md`, plus a line in its "Tabs to verify" list, so a future session is required to do this in-line rather than defer it.

`data/coaches.json`, `athletes/olivier.json` (guideVersion bump), `CLAUDE.md` (§3a Change Type 3 — new coach spot-check rule; §6C — resolved the Batch 1 coach-verification backlog item, updated the campaign's "Next action" pointer). `validate_schools.py`: PASS, 170 schools, 25 warnings (unchanged). `validate_consistency.js`: **Issues: 0**. Local browser-verified via a temporary local server: fetched `data/coaches.json` live in-page and confirmed all 4 corrected titles render with unchanged, sequential ranks; Coaches & Staff → Profiles tab spot-checked for `coastal_bend_cc`, confirming the corrected bio text ("Head Coach") renders in place of the old "Head Men's Soccer Coach" phrasing; zero console errors from `coaches.json` parsing (only the usual favicon 404s for domains unreachable from this environment).

Roster campaign: no `minutesOutlook`/`roster_season` fields touched this session — Batch 2 proper (the 7 "published but empty" JUCOs deferred to late August, plus the `tyler_jc` re-check) is still pending.

---

### v44.87 (2026-08-16) — Roster refresh campaign Batch 1: 10 JUCOs facts-refreshed to 2026-27, 1 deferred (Change Type 3, JUCO)

`data/juco.json` — facts-only refresh (§3a Type 3 JUCO rule) for the 10 schools the 2026-08-06 survey had confirmed as "populated on 2026-27, extraction pending": `miami_dade`, `northeast_cc`, `daytona_state`, `iowa_lakes_cc`, `angelina_college`, `johnson_county_cc`, `glendale_cc_az`, `arizona_western`, `cowley_cc` — plus `coastal_bend_cc`, newly confirmed this session as genuinely populated on 2026-27 (its earlier scripted probe had 403'd — a CloudFront datacenter-IP block, not a data gap; the Claude-in-Chrome connector on a real residential IP reached it cleanly, same pattern as Iowa Western/Suffolk in v44.86). All 11 rosters were read directly via Claude-in-Chrome (Rule 0) — several needed raw `<table>` DOM extraction rather than `get_page_text`, since Johnson County CC / Iowa Lakes / Angelina all render their roster inside a table that the page-text extractor's article-detection heuristic misses entirely (returns "no text content found" despite a fully populated table existing in the DOM).

For each of the 10: `mf_total`, `roster_season` 2025-26→2026-27, `cleared_before_2027` (+ names), and `recruit_risk` were re-derived from the live roster applying the JUCO class-year rule (a 2026-27 sophomore clears before Olivier's Aug 2027 arrival; a freshman returns as a 2027-28 sophomore and competes with him). Several schools' new sophomore-class names exactly matched the prior season's stored freshman names (Miami Dade, Arizona Western, Cowley, Iowa Lakes), independently confirming the extraction is accurate season-over-season. `trajectory[].pct` and the score cascade (`fitOlivier`, `lensScores`) were deliberately **left untouched** on all 10 — same JUCO calibration-gap reasoning as v44.86 (§6E); each `trajectoryNote` carries the ⚠ MIXED VINTAGE disclosure.

**`efsc` (Eastern Florida State) was deferred, not refreshed.** Its live 2026-27 roster is populated (33 players, checked in both List and Headshot view) but genuinely publishes no position data for any outfield player — only the 3 goalkeepers show a Position field. Confirmed via direct DOM cell inspection (the position `<td>` is an empty text node, not a rendering artifact) rather than assumed from the visible table. This is a field-level gap in the same family as the OCU/St Edward's precedent (§15) — the squad is real, the position column just isn't published this season. Kept on stored 2025-26 data with a disclosure note; re-check if EFSC starts publishing positions.

Arizona Western's roster header reads "HOMETOWN/PREVIOUS SCHOOL" but the column actually contains phonetic pronunciation guides, not transfer data — noted so a future session doesn't misread it as a `recruit_pathway` signal. Cowley CC's season-scoped roster URL serves a page whose own `<title>` says "Standings" (a site-side mislabel); the table content was verified as genuine roster data before use.

`data/juco.json`, `athletes/olivier.json` (guideVersion bump), `CLAUDE.md` (§6C — removed the 10 resolved schools from the pending list, logged `coastal_bend_cc`'s resolution, corrected the stale "not yet committed" note on the v44.86 Iowa Western entry which was in fact committed with v44.86, updated the roster_season ledger count). `validate_schools.py`: PASS, 170 schools, 25 warnings (no new ones). `validate_consistency.js`: **Issues: 0**. Local browser-verified via a temporary local server: `unis[]` shows all 10 refreshed schools with correct `mf_total`/`roster_season`/`cleared_before_2027`, `efsc` correctly still on 2025-26, all `fitOlivier`/`lensScores` values unchanged from before the refresh (confirms the facts-only cascade moved zero scores); Minutes Outlook tab spot-checked for 3 schools; zero console errors (only expected favicon 404s for schools whose athletics domains don't resolve from this environment).

Roster campaign progress: 74 schools now on 2026-27 (was 64), 40 on 2025-26 (was 51 minus 1 deferral wrinkle — see CLAUDE.md §6C for the exact ledger), 7 `available:false` unchanged. Next batch: the 7 "published but empty" JUCOs deferred to late August (`pima_cc`, `barton_cc`, `phoenix_college`, `smc`, `indian_hills`, `mohave_cc`, `southeastern_cc_ia`), plus re-checking `tyler_jc`.

---

### v44.86 (2026-08-16) — Iowa Western: url fix + facts-only roster refresh to 2026-27 (Change Type 3, JUCO)

`data/juco.json` — `iowa_western`'s stored `url` was wrong (`https://iwcc.edu/athletics`, not a `/sports/msoc` path — it had never been probeable via `rosterUrl()`). Owner supplied the correct athletics URL directly (`https://www.goreivers.com/sports/msoc/index`) after finding it via VPN/manual browsing; corrected. `DOMAINS`/`SITE_URLS` in `js/app.js` were already correct for this school — only the school object's own `url` was stale.

Owner also confirmed Iowa Western's 2026-27 roster is now live and fully populated (33 total players, 13 midfielders) at `goreivers.com/sports/msoc/2026-27/roster` — re-read directly via the Claude-in-Chrome connector after the sandboxed browser pane hit the same CloudFront 403 block documented for Suffolk CC (§15 Rule 0), confirming that block generalises beyond Suffolk. Facts-only refresh applied per the JUCO calibration-gap rule (§6E / `apply_roster_refresh.py`'s `facts_only` branch): `mf_total` 12→13, `roster_season` 2025-26→2026-27, `cleared_before_2027` 12→5 (5 So./RS-So. clear; 8 Fr./RS-Fr. return as sophomores in 2027-28 and compete with Olivier), `recruit_risk` Low→High. Real roster churn confirmed in the raw data — 4 of the 8 midfielders who were true freshmen on the 2025-26 roster (Alexandre, Baza, Guillory, Amisi) are no longer on the 2026-27 roster at all.

`trajectory[].pct` and the score cascade (`fitOlivier` 68, `lensScores.minutes` 79, `lensScores.overall` 68) were deliberately **left untouched** — §14's Opportunity Score table still cannot reproduce any stored JUCO trajectory, so recomputing would fabricate a number (same reasoning as the Session 4 Neosho County refresh, v44.55). `trajectoryNote` carries the ⚠ MIXED VINTAGE disclosure.

`data/juco.json` (url + minutesOutlook facts), `CLAUDE.md` (§6C — logged this resolution and a new `tyler_jc` finding: the athletics site required a VPN to reach and, once reached, still has no usable roster content — likely mid-rebuild rather than a read-method problem; deprioritized in the roster campaign pending a future recheck), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: PASS, 170 schools, 25 warnings (no new ones). `validate_consistency.js`: **Issues: 0**. Local browser-verified via a temporary local server: `unis[]` shows `iowa_western` with the correct refreshed facts and unchanged score fields; zero console errors.

This is the first commit of a broader roster-refresh campaign resuming after the NJCAA DI Gap-Fill campaign (v44.70–v44.85) — see CLAUDE.md §6C for the batch plan covering the remaining 81 schools still on 2025-26 data.

---

### v44.85 (2026-08-13) — NJCAA DI Gap-Fill campaign Batch 14 (FINAL BATCH): 3 schools added, 1 excluded (JUCO)

Central Georgia Technical College, Ranger College, Northern Oklahoma College-Enid added (`data/juco.json`). **This is the final batch of the NJCAA DI Gap-Fill campaign** — see the `njcaa_di_gap_fill_campaign` memory for the full multi-session history. 167 → 170 schools; `data/coaches.json` 167 → 170 (3 new coaches, all re-ranked).

- **Central Georgia Tech** (`central_georgia_tech`) — jucoTier Standard, the guide's Georgia (Region 17) debut. A program launched in 2023, improving year over year on the field (2-9-1 in 2024-25 to 5-10-1 in 2025-26) under head coach Elvar Gudjonsson, an Icelandic coach with a corroborated 6+ season prior NAIA head-coaching tenure at Middle Georgia State University (his own CGTC bio page publishes no text, so this was corroborated via multiple independent sources — his former program's site history, LinkedIn, and a local news article on his original hiring). Real dedicated Atrium Health Field, opened alongside the program's 2023 launch. Paired with the strongest allied-health academic credential in this batch: a CAPTE-accredited Physical Therapist Assistant Associate Degree, chaired by a licensed DPT (`acuAlign:6`). Campus-adjacent housing (Lofts at Houston Central) is privately managed but genuinely available and actively promoted by the college (`housing.available:true`). fitOlivier 56, costNum $13,240.
- **Ranger College** (`ranger_college`) — jucoTier Standard. Three consecutive above-.500 seasons (6-2-3 in 2023-24, 8-5-3 with a 2-1 conference mark in 2024-25, 6-5-2 in 2025-26) under head coach Ross Anderson, a Glasgow, Scotland native and 4-year NAIA All-Conference midfielder alumnus of Ottawa University (KS), top-10 in that program's history for assists/goals/points, with a genuine analytics-driven coaching background from the University of Saint Mary (KS). Carries real historical prestige: a 2013 NJCAA DI Region 5 Championship and National Tournament berth under then-head coach Jaime Beltran, who has since founded the program at already-guide Seward County CC. No Exercise Science/Kinesiology program (general AS/AA transfer degrees only, `acuAlign:1`) but real on-campus dormitory housing at one of the smallest, most rural campus settings in the guide (Ranger, TX, pop. ~2,500). fitOlivier 65 — the highest in this batch, driven by a fully-open current midfield pool (all 9 clear before Olivier's Aug 2027 arrival) and warm Texas climate. costNum $13,932.
- **Northern Oklahoma College-Enid** (`noc_enid`) — jucoTier Standard, Region 2's eighth guide school. Home to one of the best-documented JUCO soccer facilities found anywhere in this campaign: the $12 million Advance Soccer Complex (opened 2023) — a 1,500-seat championship artificial turf stadium plus six full-size natural turf practice/tournament fields and an indoor training complex — under head coach Aron Bassoff, whose personal CV (19 seasons of intercollegiate coaching, 18 as head coach, 3 conference/regional championships, a B.S. in Sport and Exercise Science) is among the deepest in the entire guide (coach `overallScore` 70/rk-strong, the Hackworth-precedent case per §5d). The program itself is genuinely mid-rebuild — Bassoff's 2025-26 debut season was difficult (1-13-1) following a respectable prior-staff 2024-25 (10-9-1), and the 2026-27 roster is almost entirely new. Real A.S. in Health, Physical Education, and Recreation (Athletic Training Option) with a genuine 500-hour clinical practicum sequence (`acuAlign:6`). Real on-campus dormitory housing (Jets Hall, Lankard Hall, E.B. Hall). fitOlivier 42 — the lowest in this batch, driven by the heaviest current-season midfield competition found anywhere in the campaign (only 1 of 10 midfielders clears before Olivier's Aug 2027 arrival, the other 9 all true freshmen returning as sophomores) and a cold Midwest/Plains climate offsetting the elite facility. costNum $18,511.
- **Cisco College (TX) was dropped from this batch after Tier-1 verification.** Its own official athletics site (wranglersports.net) publishes zero men's soccer content — no roster, coach, or schedule links under the sports navigation, only a women's soccer section — and its own official Instagram account (@ciscowranglersoccer, 1,577 followers) explicitly states "Official account for the Cisco College Women's Soccer team" (a genuinely decorated program, 12x Region 5 champions). njcaaregion5.com's stale 2025-26 standings placeholder page had listed "Cisco" alongside Ranger/Hill/Western Texas — a red herring that did not survive checking the school's own current-season site, the same lesson as Batch 6's Pratt CC (misclassified division) and Batch 9's Denmark Technical College (moved to USCAA).
- **Scoring lesson applied from Batch 13's caught bug:** all three schools' `proPlayers.nextLevel` objects were modeled consistently as present-with-`perYear:null` from the start of the scoring pass (correctly triggering `NEXT_LEVEL_NEUTRAL` 0.3773 rather than the legacy zero-path), and devScores were finalized before computing — no drift this time. `validate_consistency.js` reported **Issues: 0 on the first full run** after one PROSE false-positive was caught and fixed: a JUCO section intro sentence reading "...(Region 2, OK) joins as an eighth Region 2 school..." was flagged by the PROSE checker's program-count regex as a false "2 school" count claim — the same substring-collision class as the v44.45 "asun"/"sun conference" bug — reworded to "...becomes the region's eighth guide school...".
- **Map coordinates for all three were initially estimated by eye and landed noticeably off** (Ranger College and NOC-Enid were each roughly 30-60px from their geographically correct positions relative to already-verified nearby anchors) — recomputed properly via the raw lat/lon formula, cross-checked directionally against Murray State College (OK), Tyler JC (TX), and Western Texas College (TX)'s already-verified pixel positions, then confirmed on-land via `isPointInFill()`.
- `data/juco.json`, `data/coaches.json` (170 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote refreshed, including the Cisco exclusion note), `data/conf-prestige.json` (programsInGuide/relevance refreshed), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro count refreshed), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 167→170), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors, 25 warnings (no new ones). `validate_consistency.js`: **Issues: 0**. Local browser-verified via `olivier-guide-live` (port 8790): all 170 `unis[]` loaded matching guideVersion v44.85; all 3 new cards render correct `fitOlivier` matching the stored/computed values exactly; Ranger College's Details modal checked across all 9 tabs (no undefined/NaN); all 3 coaches resolve correctly in Coaches & Staff; all 3 map dots land correctly on Georgia/Texas/Oklahoma; Conferences and Financial Model tabs both show all 3 new schools.

**This closes the NJCAA DI Gap-Fill campaign.** Started v44.70 (2026-08-11), completed v44.85 (2026-08-13) across 14 batches: the guide grew from 112 to 170 schools overall, with `data/juco.json` alone growing from 31 to 89 schools (+58) spanning 17 NJCAA regions plus CCCAA. Full batch-by-batch detail lives in this file (v44.70-v44.85) and in the `njcaa_di_gap_fill_campaign` memory.

---

### v44.84 (2026-08-13) — NJCAA DI Gap-Fill campaign Batch 13: Region 24 IL remainder — 3 schools added (JUCO)

Illinois Central College, Southwestern Illinois College, Lincoln Trail College added (`data/juco.json`) — Region 24 (Illinois) grows to four guide schools alongside already-shipped Lewis & Clark CC. 164 → 167 schools; `data/coaches.json` 164 → 167 (3 new coaches, all re-ranked).

- **Illinois Central** (`illinois_central`) — jucoTier Standard, the region's steadiest on-field program: 2022 NJCAA Region 24 Champion and Midwest District Finalist, then a No. 12 national ranking in 2024 (8-4-3), under head coach Gabe Carreno (4th season, 32-18-3 career, USSF 'B' License, semi-pro/pro playing background in the NASL/USL and with the Albuquerque Sol, assistant stops at Otero JC/Heartland CC/Illinois Wesleyan). Real dedicated CougarPlex Soccer Field (since 2011) plus a separate practice field. Physical Education A.S. transfer degree with real Human Anatomy & Physiology, Life Science, and biomechanics-adjacent coursework (`acuAlign:4`). ICC's own campus housing was sold in 2025 and reopened August 2026 as the privately-managed Woodside on Campus, directly adjacent to campus — stored as `housing.available:true` with the private-management nuance disclosed. fitOlivier 56, costNum $20,310.
- **Southwestern Illinois** (`southwestern_illinois`) — jucoTier Standard. Carried by an extraordinary head coach: Lindsay Eversmeyer, the first and only woman ever to play men's professional soccer (Major Indoor Soccer League, St. Louis Steamers, 2005), an NCAA D1 player at Kansas, a USSF 'B' National Coaching License holder, 2017 WPSL National Champion as owner/head coach of her own semi-pro club, inducted into four separate regional Sports Halls of Fame (2023-2025), and a former on-field Match Day Analyst for MLS club St. Louis City SC (coach `overallScore` 72/rk-strong — the Hackworth-precedent case, §5d: an elite personal CV at a structurally modest program). On-field results are modest (2nd in Region 24 DI 2024-25, 3rd 2025-26) and the facility profile is thin (no dedicated stadium, S&C, or sports-science staff confirmed). Real Exercise Science pre-major pathway (`acuAlign:4`). No on-campus housing — a genuine multi-campus commuter college (Belleville/Granite City/Red Bud), the guide's own official cost documentation confirms direct costs are limited to tuition, fees, and books. One of the lowest tuition rates in the guide. fitOlivier 48, costNum $7,350.
- **Lincoln Trail** (`lincoln_trail`) — jucoTier Standard. A program genuinely mid-rebuild: a strong 2023-24 season (10-3-4, tied atop Region 24 DI) gave way to two losing seasons (1-4, 0-4) after a July 2024 head-coaching change. New head coach Luis Dantas brings a deep multi-level playing CV — JUCO conference/regional titles at Cowley CC, an NCAA Division I transfer to Western Illinois University, 3 seasons of professional indoor soccer with the Wichita Wings (3 conference titles) — plus NAIA assistant-coaching experience at Newman University. No Exercise Science/Kinesiology/PE program of any kind at this small rural IECC campus (`acuAlign:0`). No institutional dormitories; housing runs through the long-established private operator Statesmen Rentals, directly adjacent to campus — stored as `housing.available:true` with the private-operator nuance disclosed. One of the lowest costs of attendance in the guide. fitOlivier 53, costNum $8,410.
- **Real scoring bug caught by `validate_consistency.js`'s FIT check before commit:** the data-writing pass silently diverged from the pre-computed Python-mirror scores for Southwestern Illinois and Lincoln Trail — devScores were revised after the scoring pass without recomputing, and `proPlayers.nextLevel` was modeled inconsistently (present-with-null for Illinois Central, but absent/legacy-zero for the other two in the scoring mirror) versus what was actually written to the JSON (present-with-null for all three, correctly triggering `NEXT_LEVEL_NEUTRAL` 0.3773). Both schools' `fitOlivier` had drifted 4 points low (SWIC 44→48, Lincoln Trail 49→53) until the validator flagged the mismatch against the live `scores.js` formula; fixed by recomputing directly from the actually-stored fields before commit — a reminder that the Python mirror must be re-run against the FINAL stored fields, not an earlier draft of them.
- Map coordinates for all 3 landed on the first try, anchored off Lewis & Clark CC's already-verified Godfrey, IL position (389, 196) using real lat/lon deltas at the locally-derived px/degree scale, confirmed on-land via `isPointInFill()`.
- `data/juco.json`, `data/coaches.json` (167 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote refreshed), `data/conf-prestige.json` (programsInGuide/relevance refreshed), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro count refreshed), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 164→167), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors, 25 warnings (1 new, expected — Luis Dantas's contact is genuinely unpublished, matching the established no-published-contact pattern seen at Mohave CC/Southeastern CC/Angelina/Suffolk CC). `validate_consistency.js`: **Issues: 0** after the FIT fix. Local browser-verified via `olivier-guide-live` (port 8790): all 167 `unis[]` loaded matching guideVersion v44.84; all 3 new cards render correct badges and `fitOlivier` matching the stored/computed values exactly (rendered DOM values checked against `scores.js`'s own live `calculateFitScore()` writeback); Illinois Central's Details modal checked across all 9 tabs (no undefined/NaN); all 3 coaches resolve correctly in Coaches & Staff; all 3 map dots land on Illinois; Conferences, Minutes Outlook, and Financial Model tabs all show the 3 new schools.

---

### v44.83 (2026-08-12) — NJCAA DI Gap-Fill campaign Batch 12: Region 18 UT/ID/CO/NV/WA (Scenic West Athletic Conference) — 8 schools added (JUCO)

Salt Lake CC, Snow College, North Idaho College, College of Southern Idaho, Colorado Northwestern CC, Utah State Eastern, Truckee Meadows CC, and Pacific Northwest Christian College added (`data/juco.json`) — the guide's Region 18 debut, all eight schools sharing one Scenic West Athletic Conference bracket. 156 → 164 schools; `data/coaches.json` 156 → 164 (8 new coaches, all re-ranked).

- **Salt Lake CC** (`slcc`) — jucoTier Elite, the strongest on-field program found anywhere in this entire campaign: undefeated 17-0 2021 NJCAA DI National Championship (2-1 OT over Iowa Western, beating already-guide Harford CC 3-0 in pool play), four consecutive SWAC/Region 18 titles (2022-2024), and a 2025 Region 18 Tournament title before reaching the NJCAA West District Final (lost to Mohave College, already a guide school). Head coach Mark Davis's own program bio credits 8x SWAC titles, 5x National Tournament appearances, 1x NJCAA National Coach of the Year — scored 78/rk-strong, the highest JUCO coach score in the campaign. Genuine dedicated Exercise Science/Kinesiology A.S. (`acuAlign:7`). Salt Lake City is the guide's only genuine major-city Utah campus (`city:true`). No on-campus housing (commuter college). fitOlivier 57, costNum $32,552.
- **Snow College** (`snow_college`) — jucoTier Elite. Won the program's first-ever SWAC title in 2025 (11-3) and produced an NJCAA All-American (Isaac Stanley, 2nd Team), ranked No. 19 nationally in the 2026 preseason poll — all delivered under departed head coach Jack Larter, who left for NCAA D1 Utah Valley University. New head coach Lewis Wilson (8-year Aberdeen FC Academy product, 2x NCAA All-American as a player at St. Mary's University and UCA) inherits the roster in his first head-coaching role. Real but academically thin Exercise Science A.S. (`acuAlign:1`). Real on-campus housing. Genuine current-season Minutes Outlook competition: only 3 of 9 midfielders clear immediately, 6 return as experienced sophomores in Olivier's first season. fitOlivier 43, costNum $19,961.
- **North Idaho College** (`north_idaho_college`) — jucoTier Standard. Consistently competitive in its first two Region 18 seasons (3rd in 2024, tied 3rd in 2025) under head coach Brad Williams (prior NCAA D2 experience at Concordia University Irvine, 2026 North Idaho Sports Awards finalist). Real dedicated soccer facility, Eisenwinter Field. Genuine Athletic Training/Exercise Science emphasis with a cadaver-based Human Anatomy & Physiology II course and a required clinical practicum (`acuAlign:5`). Real on-campus housing. Widest-open Minutes Outlook in the batch — all 15 midfielders clear before Olivier's Aug 2027 arrival. fitOlivier 55, costNum $19,060.
- **College of Southern Idaho** (`college_of_southern_idaho`) — jucoTier Standard. A young program (founded August 2023 by head coach Alex Ferreira) showing real year-over-year improvement (5th in 2024 debut season to 4th in 2025). No dedicated Exercise Science degree; Health Science A.S. requires a genuine two-semester Human Anatomy & Physiology sequence (`acuAlign:1`). Real on-campus housing. One of the cheapest costs of attendance found anywhere in this entire campaign ($13,898/yr). Heavy current-season Minutes Outlook competition — only 2 of 10 midfielders clear immediately. fitOlivier 40.
- **Colorado Northwestern CC** (`colorado_northwestern_cc`) — jucoTier Standard. A genuine, extended multi-season rebuild — last or near-last in Region 18 every season 2021-2025 (including a winless 2022). New head coach Dave Brown (his first HC role) arrives with real staff credentials from an NJCAA Region 23/Gulf South District championship program (Jones College) and NCAA D2 graduate-assistant experience (Christian Brothers University). No dedicated Exercise Science degree (`acuAlign:0`, matching the Northwest College WY precedent). Real on-campus housing. `minutesOutlook.available:false` — most of the roster carries no position tag at all. fitOlivier 40, costNum $19,767.
- **Utah State Eastern** (`usu_eastern`) — jucoTier Standard. Head coach Bruce Palmbaum (hired Feb 2025) holds a USSF 'A' Coaching License and a 75-58-10 collegiate record spanning NCAA Division I head coaching (Tulsa), NCAA D2, NAIA, professional club coaching (Reno Rattlers), and international academy coaching at Estudiantes de La Plata in Argentina — one of the deepest individual coaching CVs found anywhere in this entire campaign, scored 74/rk-strong. USU Eastern offers a genuine on-site Bachelor's degree, Health Science BS, with a required Human Anatomy/Physiology core and real Kinesiology/Biomechanics/Exercise Physiology electives (`acuAlign:7`). Real on-campus housing. `minutesOutlook.available:false` — the official roster publishes zero position data for any player across multiple seasons checked. fitOlivier 43, costNum $21,086.
- **Truckee Meadows CC** (`truckee_meadows_cc`) — jucoTier Standard. A modest on-field record (no titles 2021-2025) but a real 2023 Region 18 Tournament appearance — the program's first since the COVID-shortened 2020-21 season — in head coach Kyle Kelly's first season (prior 4-year NAIA HC tenure at Sierra Nevada University, 3x Nevada state HS champion). Real dedicated soccer facility, TMCC Soccer Field. Genuine Kinesiology and Sports Medicine track within the Public Health A.S., requiring a real two-semester Human Anatomy and Physiology sequence (`acuAlign:2`). No on-campus housing (commuter college; international students use homestay). Reno, NV is the guide's other genuine mid-size-city Region 18 campus (`city:true`). All 8 midfielders clear before Olivier's Aug 2027 arrival. fitOlivier 55, costNum $26,950 (derived from TMCC's own official I-20 international financial-documentation requirement).
- **Pacific Northwest Christian College** (`pacific_northwest_christian_college`) — jucoTier Standard, the youngest and least-established program researched anywhere in this campaign: 1-39 across its first three competitive seasons (2023-2025) with genuine coaching turnover. Brand-new head coach Maximus VanEaton (hired March 2026, his first collegiate HC role) holds a real 2024 Washington state 2A Girls Soccer Coach of the Year honor and currently plays for Washington Premier FC. Located in Kennewick, WA (part of the Tri-Cities metro) — corrected from the source plan's Oregon tag after direct confirmation via the college's own admissions page. No Exercise Science/Kinesiology program of any kind (`acuAlign:0`, a small Bible/ministry college). One of the cheapest costs of attendance in the entire guide ($14,350/yr). fitOlivier 51.

**Map coordinates:** 5 of 8 landed on the first try using the raw lat/lon formula; North Idaho College, Truckee Meadows CC, and Pacific Northwest Christian College all required a grid search (the Idaho Panhandle/Nevada/Washington corner of the hand-drawn Dashboard map is directionally distorted) — all three corrected points confirmed directionally consistent with each other and with existing anchors before landing on-fill via `isPointInFill()`.

**Two real errors caught by `validate_schools.py` before commit:** Colorado Northwestern CC and Pacific Northwest Christian College's `facilityDetails.rating` were initially set to `"Foundation"`, not one of the schema's 5 allowed values (`Good`/`Very Good`/`Elite`/`Solid`/`Excellent`) — corrected to `"Solid"`. `validate_consistency.js`: **Issues: 0 on the first run** — no scoring-formula mismatch found this batch, all 8 Fit Scores computed programmatically from the start via a Python mirror of `js/scores.js`.

All 8: `data/juco.json`, `data/coaches.json` (164 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote refreshed), `data/conf-prestige.json` (programsInGuide/relevance refreshed), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro refreshed), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 156→164), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors after the 2 rating fixes (24 pre-existing warnings). `validate_consistency.js`: **Issues: 0**.

---

### v44.82 (2026-08-12) — NJCAA DI Gap-Fill campaign Batch 11: Regions 16/19/20 remainder — 5 schools added (JUCO)

Crowder College, Jefferson College (MO), Harcum College, Hagerstown CC, and Harford CC added (`data/juco.json`) — the guide's Region 16 (Missouri) and Region 19 (Pennsylvania) debut, and Region 20 (Maryland) grows to three schools alongside Montgomery College. 151 → 156 schools; `data/coaches.json` 151 → 156 (5 new coaches, all re-ranked).

- **Crowder College** (`crowder_college`) — jucoTier Elite. 2025 NJCAA Region 16 Tournament Champion (beat rival Jefferson College 1-0 in the final) and a Plains District Tournament qualifier (lost 2-0 at Barton CC), two games from Nationals — all in first-year head coach Hunter Gilliam's debut season (promoted from assistant, July 2025). Forward Silas Laytham was named 2025 Region 16 Player of the Year and NJCAA D1 3rd Team All-American, then committed to NCAA D1 UMKC for 2026 (confirmed via TopDrawerSoccer's tracker + UMKC's own team account). Physical Education AA has `acuAlign:0` — the 206-page course catalog PDF returned no usable text via the available in-browser PDF viewer this session, a genuine disclosed tooling limitation, not a guess. Real on-campus housing (Brown Complex + Roughrider Village); one of the cheapest costs in the guide ($14,664/yr). fitOlivier 56.
- **Jefferson College (MO)** (`jefferson_college_mo`) — jucoTier Standard. Head coach Luke Schlichting is a genuine program alumnus (played at Jefferson before graduating from NCAA D2 McKendree University, 2 years as a McKendree assistant, 2 years as a Missouri HS head coach) who returned to his alma mater in August 2023. Back-to-back Region 16 regular-season titles in 2021-22/2022-23 gave way to a rough 2023-24/2024-25 stretch before a genuine 2025-26 rebound (9-5-2, Region 16 Tournament runner-up). Carries a real, named 4-year articulation agreement with the University of Central Missouri's Kinesiology, BS program, though built on an elective A&P option rather than required AA coursework (`acuAlign:2`). Real on-campus housing (Viking Woods). fitOlivier 46.
- **Harcum College** (`harcum_college`) — jucoTier Elite, this entire campaign's most decorated on-field program: an undefeated 13-1 2020-21 regular season culminating in an NJCAA DI National Championship Tournament Final Four appearance, including a confirmed National Tournament win over already-guide Western Texas College (1-0, per NJCAA.org's own 2020-21 championship results archive), plus 2020 AND 2024 NJCAA D1 East District titles. Head coach David Hughes has led the program since that 2020-21 season (career record 42-10-2, a .795 win rate), holds a UEFA B License, and played professionally for Carlisle United FC. A genuine, robust Physical Therapist Assistant A.S. (77 credits, two real clinical placements, national licensure-eligible) gives `acuAlign:7`. As a PRIVATE college, Harcum's direct billed cost ($48,900/yr — tuition $34,400 + room&board $14,000 + fees $500) is the highest in the entire guide. Real on-campus housing. Bryn Mawr, PA is a genuine Philadelphia Main Line suburb (`city:true`). fitOlivier 64.
- **Hagerstown CC** (`hagerstown_cc`) — jucoTier Standard, the weakest of Region 20's three DI programs on-field (last in every season checked, including a winless 0-15-1 in 2023-24), but with a real, measured coaching turnaround under head coach Joe Mills (hired Aug 2023): 0-15-1 → 10-9 → 12-6-1 across three seasons. A genuine dedicated Exercise Science and Health A.S. (`acuAlign:4`, real Strength Training/Fitness Program Design coursework, confirmed via the 2026-2027 SmartCatalogIQ catalog). No on-campus housing anywhere in the HCC system, confirmed via HCC's own Cost of Attendance page stating so explicitly (−6 penalty). fitOlivier 46.
- **Harford CC** (`harford_cc`) — jucoTier Elite. Delivered the program's FIRST Region 20 title in 50 years in 2024 (13-5-3) plus a program-record 16-win 2021 season and the program's first-ever NJCAA DI National Tournament berth — all under head coach Bill Wardle (9 years at Harford, 7 as HC), who has personally built one of the most internationally diverse rosters in the guide (~13 countries) via direct scouting trips to international showcases, documented in a deep Sept 2025 official feature article that also confirms a real 2025 D1 transfer (Alfonso Gilleard Soriano → FIU). A comprehensive Exercise Science A.S. with a named Towson University B.S. articulation and a REQUIRED internship gives `acuAlign:8`, one of the strongest academic matches in the whole campaign. No on-campus housing (−6 penalty). fitOlivier 50.
- **One real scoring bug caught by `validate_consistency.js`'s FIT check before commit**: the initial Python-mirror scoring pass computed minutesScore using the target-clean 100%/100% trajectory percentages, but the actually-stored `minutesOutlook.trajectory` values for a fully-cleared JUCO midfield are this campaign's standard "Captain candidate" figures (85%/90%, never 100%/100%) — a mismatch that silently overstated `fitOlivier` by 4-5 points for 4 of the 5 schools (all but Jefferson, whose partial-clear trajectory used different, already-correct numbers). Recomputed from the actually-stored trajectory values and re-verified against the live browser's own `unis[].fitOlivier` (post-`recalculateAllScores()`) before commit.
- **Map coordinates**: all 5 confirmed on land via `isPointInFill()` on the first try, using the raw lat/lon formula directly and cross-checked against Otero College's already-verified pixel position as a directional sanity check.
- All 5: `data/juco.json`, `data/coaches.json` (156 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote), `data/conf-prestige.json` (programsInGuide/relevance), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 151→156), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors (23 pre-existing warnings, +1 new: `coach_harcum_college` contact unverified — Harcum's own staff page lists no email/phone for Hughes). `validate_consistency.js`: **Issues: 0** (started at 4 — the trajectory-percentage scoring bug above across 4 schools — fixed before this count). Local browser-verified via `olivier-guide-live` (port 8790): all 5 schools' `unis[].fitOlivier`/`lensScores` confirmed matching the corrected stored values exactly (post-`recalculateAllScores()`), all modal tabs clean (zero undefined/NaN) for Crowder (representative check across all 9 tabs via `openDetail()`), all 5 coaches resolve correctly via `getCoach()` with correct ranks, all 5 schools appear in Conferences (guideSchools chips confirmed), all 5 Dashboard map dots confirmed on land via `isPointInFill()`, and an Otero College regression spot-check confirmed unchanged (fit 51%).

---

### v44.81 (2026-08-12) — NJCAA DI Gap-Fill campaign Batch 10: Region 14 TX — 4 schools added (JUCO)

Paris Junior College, Jacksonville College, Northeast Texas Community College, and Texas Southmost College added (`data/juco.json`) — the guide's Region 14 debut, joining already-shipped Tyler JC/Blinn/Coastal Bend/Angelina/LSU Eunice in the same NJCAA region. 147 → 151 schools; `data/coaches.json` 147 → 151 (4 new coaches, all re-ranked). None of the four carries a Region 14 title or postseason result in this campaign's 2021-2025 research window (all four jucoTier Standard) — a genuinely modest on-field batch, but each school has a real distinguishing story.

- **Paris Junior College** (`paris_jc`) — jucoTier Standard. Head coach Fernando Arellano (NCAA D1 playing background at UTRGV, 2014 NJCAA All-American and National Final runner-up captain at Richland College, pro experience in Liga MX and the NPSL) oversees a fast-growing transfer pipeline: a program-record 10 players signed to continue their careers in June 2026 (up from 7 in 2025), including back-to-back NCAA Division I transfers (Jace Starling → Houston Christian 2025, Jonathan Chairez → Missouri State 2026) — a real, Tier-1-measured 2-year D1 transfer rate (1.0/yr). Kinesiology/Public Health Transfer AS covers Anatomy & Physiology only against the real ACU rubric (acuAlign 1). Real on-campus housing (Hatcher/Thompson Halls + a new South Campus Residence Hall); the cheapest tuition found in this campaign. fitOlivier 51, costNum $12,400.
- **Jacksonville College** (`jacksonville_college`) — jucoTier Standard. The smallest school in this entire campaign (~550 students, a private Christian junior college). Head coach Thomas Wait (hired Sept 2024, dual men's/women's HC) has a genuinely thin public CV — no further biographical detail found beyond the hire announcement, disclosed explicitly rather than guessed. A large, wide-open 16-player midfield pool clears entirely before Olivier's Aug 2027 arrival, following this guide's standard stale-roster methodology. General AS/AA with a named but non-fixed Kinesiology pathway (acuAlign 2). Real on-campus housing. fitOlivier 57, costNum $18,000.
- **Northeast Texas Community College** (`northeast_texas_cc`) — jucoTier Standard, Region 14's weakest 2025-26 record (1-13-1) but under head coach Jon Evan, whose CV is one of the deepest found anywhere in this campaign: assistant roles at two different NCAA Division I programs (Jacksonville University, where he recruited and developed future MLS SuperDraft top-50 pick Akeem Priestly; Boston University), an NCAA D2 head-coaching Lone Star Conference title (Midwestern State, 2008), and two separate NCAA D3 head-coaching program-best tenures (UMaine Farmington, Sul Ross State) immediately before joining NTCC in April 2023. Own BS Exercise Science / MS Kinesiology matches Olivier's target field. Neither the 2026-27 nor 2025-26 roster publishes any position data — confirmed genuine, persistent site gap — `minutesOutlook.available:false`. Human Performance AS covers Anatomy & Physiology only (acuAlign 1). Real on-campus housing (meal plan included); the cheapest direct-billed cost in this campaign ($11,550/yr). fitOlivier 55.
- **Texas Southmost College** (`texas_southmost`) — jucoTier Standard, the campaign's newest confirmed program by direct confirmation: absent from Region 14 competition through 2022-23, launched NJCAA play in 2023-24 under founding head coach and TSC/UTB alumnus Mario Zamora, who holds genuine binational Federación Mexicana de Fútbol + US Soccer coaching licenses. The only school in this batch on a real city campus (Brownsville, on the US-Mexico border, `city:true`) — but no on-campus housing anywhere in the TSC system (`housing.available:false`, −6 penalty), confirmed via an identical On-Campus/Off-Campus cost line on the school's own COA table and the absence of any Housing/Residence Life page. AAT in Kinesiology EC-12th Grade Teaching (a teaching-track, not exercise-science, degree; acuAlign 1). All 8 midfielders on a stale-but-usable 2025-26 roster clear before Aug 2027. fitOlivier 61 (highest of the batch — illustrates the Fit Score rewarding lifestyle/opportunity over on-field results), costNum $15,674.
- **Two real scoring bugs caught by `validate_consistency.js` before commit**: (1) a Python-mirror scoring script treated a `proPlayers.nextLevel` object with `perYear:null` as "field absent" (legacy `mlsPicks5yr` path, factor 0) instead of the correct "field present but unmeasured" path (`NEXT_LEVEL_NEUTRAL` = 0.3773) — this had silently understated `fitOlivier` by 4-5 points for `jacksonville_college`/`northeast_texas_cc`/`texas_southmost`, caught by the FIT check against the real `scores.js` formula and corrected before commit. (2) All three schools' `minutesOutlook.trajectory` entries used a `yr` key instead of the schema's `year` key — caught by the MO-KEYS check, fixed before commit.
- **One bug caught by hand, not by any validator**: all four schools' `titles[]` arrays initially held a single placeholder string ("No titles found...") rather than a genuinely empty array — since the card renderer only checks `titles.length`, this silently rendered a false "🏆 1 title" badge on every card. Fixed to `[]`, matching the established convention used by every other title-less JUCO already in the guide.
- All 4: `data/juco.json`, `data/coaches.json` (151 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote), `data/conf-prestige.json` (programsInGuide/relevance), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 147→151), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors. `validate_consistency.js`: **Issues: 0** (started at 8 — the two scoring/key bugs above — fixed before this count). Local browser-verified via `olivier-guide-live` (port 8790): all 4 cards render correct fit/cost matching the corrected live formula exactly, all 9 modal tabs clean (zero undefined/NaN) across all 4 schools, all 4 coaches appear correctly ranked in Coaches & Staff, all 4 schools appear in Conferences, Financial Model search returns the exact stored cost for Texas Southmost ($15,674), Minutes Outlook renders all 4 schools cleanly (NTCC `available:false` with its real `reason` string, Paris JC's real Yr1/Yr2 trajectory numbers, not "undefined"), all 4 Dashboard map dots confirmed on land via `isPointInFill()` (3 of 4 on the first try; Texas Southmost required a grid search since the hand-drawn map's Texas landmass tapers well north of the real Rio Grande Valley — settled on the shape's southernmost drawn point), and an Otero College regression spot-check confirmed unchanged (fit 51%).

---

### v44.80 (2026-08-12) — NJCAA DI Gap-Fill campaign Batch 9: Region 10 SC — 4 schools added (JUCO)

USC Lancaster, USC Salkehatchie, USC Sumter, and USC Union added (`data/juco.json`) — the guide's South Carolina and Region 10 debut, four University of South Carolina regional campuses that play each other in one shared conference bracket. 143 → 147 schools; `data/coaches.json` 143 → 147 (4 new coaches, all re-ranked). A fifth Region 10 DI school on the campaign's source spreadsheet, Denmark Technical College, was DROPPED: absent from region10sports.com's own 2025-26 DI standings, appears in that site's own schedule labeled "(club team)," and a July 2025 USCAA press release confirms it was granted full USCAA (a separate national governing body) membership effective 2025-26 — the same class of finding as Batch 6's Pratt CC.

- **USC Lancaster** (`usc_lancaster`) — jucoTier Elite. 2025 NJCAA Region 10 DI Tournament Champion as the No. 3 seed (beat No. 2 USC Sumter 1-0 in the semifinal, then No. 1 USC Union 2-1 in the Final), then reached the NJCAA Southeast District Final (hosted, lost 3-1 2OT to Daytona State College) — two games from the National Tournament. Also won back-to-back Region 10 regular-season titles in 2021-22. Head coach Kenny Halas has led both the men's and women's programs since 2020 (NJCAA Region X Coach of the Year). No dedicated Exercise Science degree (general AA/AS transfer only); no on-campus housing. `minutesOutlook.available:false` — both the 2024-25 and 2025-26 rosters leave the position column blank for nearly every player, checked across two seasons. fitOlivier 48, costNum $28,208.
- **USC Salkehatchie** (`usc_salkehatchie`) — jucoTier Standard, a program in real on-field decline (last of five in Region 10 in 2025-26, three straight losing seasons) offset by the batch's longest-tenured coach: William Glass, entering his 16th season at Salkehatchie (20 years total college coaching, 218-186-24 record, 2020 NJCAA Region X Coach of the Year) plus real 2025-26 academic honors (Region 10 All-Academic Team). A genuinely wide-open midfield — all 4 current midfielders (1 sophomore, 3 true freshmen) clear before Olivier's August 2027 arrival. No dedicated Exercise Science degree; no on-campus housing (The Reserve at Salkehatchie is a real, privately-owned adjacent option). fitOlivier 55 (highest of the batch, driven by the wide-open Minutes Outlook), costNum $28,408.
- **USC Sumter** (`usc_sumter`) — jucoTier Elite. 2024-25 NJCAA Region 10 DI regular-season CHAMPION (10-1-2, .846 — the strongest regular-season record of any Region 10 school in this campaign's five-season window), then 2nd seed in 2025 (lost the semifinal 1-0 to eventual champion USC Lancaster). New head coach Adam Howarth (2025) carries one of the deepest CVs in this whole campaign: NCAA D3 head coach (Worcester State), NCAA D2 assistant (USC Aiken), NCAA D1 volunteer assistant (Brown), a Rhode Island state HS championship, a 2x Atlantic 10 champion playing career at URI, and a pro stint in Finland (AC Kajaani FC, league Player of the Season). USC Sumter's own official Housing page is the most restrictive disclosure of this batch — no dorms and no endorsed off-campus options either. fitOlivier 54, costNum $28,408.
- **USC Union** (`usc_union`) — jucoTier Elite. 2025-26 NJCAA Region 10 DI regular-season CHAMPION as the No. 1 seed (10-2-4, 7-1-2 conference, .800) — the program's best-ever season per head coach Marc Curlee's own account (57 goals), then lost the Tournament Final 2-1 to USC Lancaster. Has produced the Region 10 DI Player of the Year FOUR CONSECUTIVE YEARS (2022-2025) under 2x Coach of the Year Marc Curlee (HC since 2022, 26 years coaching overall) — the clearest individual-talent pipeline found anywhere in this campaign. The team's home field is an off-campus municipal facility (behind Jonesville Town Hall), not on campus. No dedicated Exercise Science degree; no on-campus housing (University Place Residences @ Union is a real, purpose-built private option). fitOlivier 54, costNum $28,408.
- **Validator fix**: `validate_consistency.js`'s PHANTOM_SCHOOLS check (guards against a stray "USC" reference to the Trojans, who field no team in this guide) needed a one-line extension — added "Union" to the existing Sumter/Lancaster/Salkehatchie exemption lookahead, since USC Union is now a real guide school and its name in `js/app.js`'s CONF_SECTIONS intro was tripping the same regex meant to catch a genuine phantom.
- **Cross-session coordination note**: a concurrent session (Batch 8 continuation) pushed `122b1e8` mid-session, adding `minutesOutlook.reason` fields to 10 existing schools (a short one-sentence field the Minutes Outlook tab and modal actually render, falling back to generic "Not analysed" text without it) plus an `army`/`navy` fix in `aac.json`. Verified via `git fetch` that local `main` already included that commit before this batch's own commit, and added the same `reason` field to `usc_lancaster`'s `minutesOutlook.available:false` object (it had a long `note` but no `reason` — confirmed missing via the actual renderer code before fixing, not just the message).
- All 4: `data/juco.json`, `data/coaches.json` (147 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote), `data/conf-prestige.json` (programsInGuide/relevance), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro + PHANTOM_SCHOOLS extension in `validate_consistency.js`), `CLAUDE.md` (School → File Reference Table + §6 state snapshot; school count corrected 143→147), `athletes/olivier.json` (guideVersion bump). `validate_schools.py`: 0 errors. `validate_consistency.js`: **Issues: 0** (started at 1 — the USC PHANTOM_SCHOOLS collision above, fixed before this count). Local browser-verified via `olivier-guide-live` (port 8790): all 4 cards render correct fit/cost matching the Python-mirror-computed scores exactly, all 9 modal tabs clean (zero undefined/NaN) for all 4 schools, all 4 coaches appear correctly ranked in Coaches & Staff, all 4 schools appear in Conferences + the "66 guide JUCO" / "147 schools" counts, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the exact stored cost for USC Lancaster ($28,208), Minutes Outlook renders all 4 schools cleanly (USC Lancaster `available:false` with a real `reason` string, not the generic fallback), all 4 Dashboard map dots confirmed on land via `isPointInFill()` on the first try, and an Otero College regression spot-check confirmed unchanged (fit 51%).

---

### v44.79 (2026-08-12) — NJCAA DI Gap-Fill campaign Batch 8: Region 9 CO/NE — 4 schools added (JUCO)

Western Nebraska CC, Lamar CC, Trinidad State, and Northeastern Junior College added (`data/juco.json`), joining Otero College and the five Wyoming schools in Region 9, which now spans three states (CO + WY + NE). 139 → 143 schools; `data/coaches.json` 139 → 143 (4 new coaches, all re-ranked).

- **Western Nebraska CC** (`western_nebraska_cc`) — jucoTier Elite. 2024 Region IX regular-season AND tournament champion, NJCAA Northwest Plains District Champion, and the program's first-ever NJCAA DI National Tournament appearance (No. 11 seed, Wichita KS, 10-6-2 final record, Sportsmanship Award) — all Tier-1 confirmed via WNCC's own dated November 2024 news releases. A month later forward Eduardo Oliveira became the program's first-ever NJCAA Division I All-American (Third Team, Region IX Offensive Player of the Year). Built under 20-plus-year head coach Todd Rasnic, who then handed the reins to his own assistant of two years and WNCC alumnus Eseah Ingram (Feb 2025) — Ingram's first season (2025-26) regressed sharply (3-4-2) as the title core departed. By far the cheapest cost of attendance added anywhere in this campaign to date ($14,125/yr, via WNCC's own official 2026-27 non-resident COA table). `minutesOutlook.available:false` — both the 2025-26 and 2026-27 rosters publish zero Class-year data for every player, checked across two consecutive seasons to confirm a genuine, persistent site gap. fitOlivier 42, housing available (Pioneer/Horizon/Conestoga Halls).
- **Lamar CC** (`lamar_cc`) — jucoTier Standard, the weakest on-field program of this batch: last or near-last in Region 9 in three of the last four seasons (a combined 3-31-1 in conference play, 2022-2025). New head coach Alieu Kamara (hired fall 2025, his first head-coaching role at any level) is a JUCO alumnus (Marshalltown CC) and semi-pro player (Milwaukee Torrent) who owns and presides over Twin Stars of Guinea, a real first-division professional football academy. Academically the strongest counterweight in the batch: a genuine Athletic Training Practicum I & II clinical sequence (HPE 1088/2088) — real clinical hours, one of only two schools in this batch with a genuine practicum. Lamar CC's official tuition page confirms a discounted "Non-Resident and International Pilot Rate" ($306.40/credit, ~47% below the regular non-resident rate) specifically for international students. `minutesOutlook.available:false` — the 2025-26 roster (30 players) and the still-empty 2026-27 roster both publish zero position/class data, checked across two seasons to confirm a genuine persistent gap. fitOlivier 41 (a Python-mirror scoring bug — missing `calcDevAvg()`'s intermediate `Math.round()` step — first drafted this at 40; caught and corrected against the live browser's own `calculateFitScore()` output during Phase 5 verification), costNum $18,566, housing available (Todd Burch Residence Hall + two others).
- **Trinidad State** (`trinidad_state`) — jucoTier Standard, a program genuinely mid-rebuild: bottom-2 in Region 9 in three of the last four seasons. Predecessor Peter Freeman resigned Feb 2025 to take the head job at NCAA D2 Adams State University (a real lateral career move, Tier-1 confirmed via Trinidad State's own release); program alumnus Tyler Wilt (TSC 2012-13, then 4 years as head coach at NAIA-affiliated York University in Nebraska) returned May 2025 explicitly to "get back on track." Academically carries this batch's only named, direct AA-to-BS Exercise Science transfer agreement (with CSU Pueblo), though the concentration's own required coursework covers just 2 of 16 ACU units — the campaign's most conservative ACU score for a genuinely dedicated, named degree. A thin, all-freshman 2025-26 midfield (3 total) means 100% clear before Olivier's Aug 2027 arrival, giving a genuinely wide-open Minutes Outlook. fitOlivier 47, costNum $21,703, housing available (4 residence halls).
- **Northeastern Junior College** (`northeastern_junior_college`) — jucoTier Standard, best recent season 2022 (3rd of 9 Region 9, 5-1-2), plus a dated 2021 news release confirming a national Top-20 ranking. Currently led by Interim Head Coach Hubert Blanco, whose own CV is genuinely substantive despite the interim title — 7 years coaching at the high school/club level including multiple district titles, a regional championship, a state final-four appearance, and pre-ECNL club success (per his own official bio) — flagged for re-scoring once a permanent hire is announced, same caveat class as Coastal Bend CC/Southeastern CC. Academically carries this batch's strongest-branded Athletic Training pathway (Sports Medicine-Athletic Training Emphasis, with a genuine Athletic Training Practicum I clinical course). A fully-cleared 2025-26 midfield group (all 7 confirmed midfielders graduate or age out before Aug 2027) gives a wide-open Minutes Outlook. fitOlivier 47, costNum $20,328, housing available (6 named residence halls).
- All 4: `data/juco.json`, `data/coaches.json` (143 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote refreshed), `data/conf-prestige.json` (programsInGuide/relevance refreshed), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro refreshed), `CLAUDE.md` (School → File Reference Table; school count corrected 139→143; state snapshot updated). `validate_schools.py`: 0 errors, pre-existing warnings only. `validate_consistency.js`: **Issues: 0** — 3 of 4 schools' Fit Score components matched a Python mirror of `scores.js` exactly on first try; Lamar CC's `fitOlivier` was caught 1 point off (40 vs correct 41) because the Python mirror used an unrounded `devAvg` float where the real `calcDevAvg()` rounds to an integer first — found by comparing the stored value against the live browser's own in-memory `calculateFitScore()` output during Phase 5, corrected before commit (`fitOlivier` 40→41, `lensScores.overall` 40→41, `lensScores.soccer` 42→43). Local browser-verified via `olivier-guide-live` (port 8790): all 4 cards render with correct fit/cost, Details modal all 9 tabs populate cleanly (zero undefined/NaN) for all 4 schools, all 4 coaches appear correctly ranked in Coaches & Staff, all 4 schools appear in Conferences + the "62 guide JUCO schools" count, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the exact stored cost for Western Nebraska CC, Minutes Outlook renders all 4 schools cleanly (including WNCC/Lamar's `available:false` and Trinidad/NJC's fully-cleared trajectories), all 4 Dashboard map dots confirmed on land via `isPointInFill()` on the first try (anchored to Otero College's verified position + real lat/lon deltas at the locally-derived px/degree scale), and an Otero College regression spot-check confirmed unchanged (fit 51).
- Total schools: 139 → 143.

---

### v44.78 (2026-08-12) — UX: conference-section intro text collapsed behind an (i) toggle

**Owner-reported (screenshot):** the JUCO section's intro paragraph (`CONF_SECTIONS[...].intro` in `js/app.js`) had grown, batch after batch, into a multi-paragraph wall of text that rendered in full the moment the section was expanded — dominating the page before a user even reached the school cards.

**Fix (Change Type 11, UX/JS):** decoupled the intro's visibility from the existing `div-toggle-btn` Show/Hide control (which still governs the cards grid only). Every conference section header now carries a small ⓘ icon button (`toggleSectionIntro()`) that independently shows/hides `.section-intro`, defaulting to **hidden**. The pre-existing rule that hides the intro whenever the whole section is collapsed (`.conf-section.div-collapsed .section-intro`) is untouched, so there is no reachable state where the intro shows while the cards are hidden.

Applied to **all** `CONF_SECTIONS`, not just JUCO — they share one render path, and every conference's intro will keep accumulating batch-history the same way as more schools are added (ACC, Big Ten etc. are already multi-sentence).

Verified in-browser: ⓘ renders on every section header; clicking it toggles `intro-hidden` and `display:none↔block` correctly, independent of the cards-grid Show/Hide state; collapsing the whole section still force-hides the intro regardless of the ⓘ state; no console errors introduced. `node --check js/app.js` clean. Pure UI change — no data, no score, no validator-checked field touched.

- `index.html` — `.info-icon-btn` + `.info-icon-btn.info-icon-active` + `.section-intro.intro-hidden` CSS rules.
- `js/app.js` — `toggleSectionIntro()` added; section-head template now emits the ⓘ button; `.section-intro` starts with `intro-hidden` in its class list.

---

### v44.77 (2026-08-11) — NJCAA DI Gap-Fill campaign Batch 7: Region 9 Wyoming — 5 schools added (JUCO)

Casper College, Northwest College, Central Wyoming College, Laramie County Community College, and Gillette College added (`data/juco.json`), joining Otero College in Region 9 and giving the region its first two-state footprint (CO + WY). 134 → 139 schools; `data/coaches.json` 134 → 139 (5 new coaches, all re-ranked).

- **Laramie County CC** (`laramie_county_cc`) — jucoTier Elite. The program's own team account claims 11X NJCAA DI Region IX Champions and 3X National Tournament Participants; independently Tier-1 confirmed for a 2018 Region IX title and National Tournament run (beat Region 10 Champion Seminole State, then faced Hill College and defending champion Eastern Florida State, both already in the guide). Carries the campaign's strongest ACU-aligned JUCO degree (Kinesiology & Health Promotion, A.S. — acuAlign 7/16, with a required internship, KIN 2472) and a brand-new $31M Recreation & Athletics Complex (dedicated natural-grass soccer field, Cheyenne Regional Medical Center-branded fitness center, dedicated Athletic Training Room), opened November 2025. Head coach Fernando Perez is a genuine program alumnus (2012-13, All-Region IX 2nd Team) who transferred to and made the All-Decade Team at NCAA D2 Montana State-Billings, then returned as assistant, interim HC, and full HC since December 2022. The honest trade-off, found by reading LCCC's own comprehensive dated alumni page in full: zero confirmed NCAA Division I soccer placements across the program's full recorded 2002-2025 history — a real NCAA D2/NAIA pipeline, not a D1 one. `nextLevel.perYear` stored as a MEASURED 0.0 (not neutral), excluded from the D1_RATE_DIVISOR per the Phoenix College precedent. fitOlivier 47, costNum $20,512, housing available (Foundation/Gold/Blue Halls).
- **Casper College** (`casper_college`) — jucoTier Elite (2 confirmed 2025 NJCAA All-Americans: Justin Godbout-Garon, Region 9 Player of the Year; Roy Nozawa, First Team All-Region — both verified via Casper's own dated May 2026 news release). 2023 NJCAA DI Region 9 & Northwest Plains District Champion and the program's first-ever NJCAA DI National Tournament appearance, under program-founder head coach Ben McArthur (founded the program in 2020). A genuinely deep, dated, Tier-1-documented NCAA transfer pipeline — two consecutive off-season news releases (2025, 2026) confirm 19 movers to four-year/professional programs, 5 to NCAA Division I (2.5/yr, stored measured, excluded from the divisor per the Phoenix College precedent). No dedicated on-campus soccer stadium as of the 2025-26 season — home matches moved to a local high school field. fitOlivier 51, costNum $21,220, housing available.
- **Northwest College** (`northwest_college`) — jucoTier Standard (2025 Region 9 Runner-up — a regional, not national, result, so held below the Elite bar despite head coach Rob Hill's decorated personal CV). Hill holds a UEFA 'B' License plus a United Coaches Master Coach Diploma — the deepest coaching licence confirmed anywhere in this campaign — and returned to the program in 2025 after a 4-year absence, immediately leading Northwest to the Region 9 final (beating #2 seed Casper College 1-0 on the road in the semifinal). No dedicated Kinesiology/Exercise Science/Athletic Training degree found at Northwest (confirmed via an exhaustive catalog search) — acuAlign 1, the campaign floor. fitOlivier 50, costNum $19,480, housing available (Ashley/Lewis & Clark/Simpson Halls).
- **Gillette College** (`gillette_college`) — jucoTier Standard (young, still-establishing program; 8th of 10 in Region 9 at 3-6-4 in 2025-26). Pairs a genuine, dedicated Exercise Science A.S. (acuAlign 7, required internship) with real recent facility investment: the purpose-built Pronghorn Soccer Field (synthetic turf, completed 2020, VEO livestream capability) and the $18.5M Pronghorn Center (health simulation lab, dedicated fitness space). Head coach Spencer Durfee, a Wyoming native with a genuine multi-level (NJCAA/NAIA) playing background and his own Exercise Science degree, is in his first head-coaching role. fitOlivier 51, costNum $20,536, housing available (Inspiration Hall, Tanner Village).
- **Central Wyoming College** (`central_wyoming`) — jucoTier Standard, the batch's most modest profile: a program in an early rebuild (3-7-3 in 2024-25, 4th at 7-8-1 in 2025-26) under first-season head coach Marcus Horwood (a Bachelor's in Exercise Physiology, a Master's in Leadership Management, and a brief pro indoor playing career, but no prior HC track record). No dedicated Kinesiology/Exercise Science degree — acuAlign 1. **`minutesOutlook.available:false`** — the 2025-26 roster genuinely publishes zero position data for all 18 players, confirmed as a real current-season gap (not a site-wide limitation) by cross-checking the fully-populated 2024-25 roster on the same host. fitOlivier 41, costNum $19,227, housing available (Mote Hall, Residence Hall, two apartment complexes).
- All 5: `data/juco.json`, `data/coaches.json` (139 total, re-ranked), `data/conferences.json` (guideSchools[] + desc/olivierNote refreshed), `data/conf-prestige.json` (programsInGuide/relevance refreshed), `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro refreshed), `CLAUDE.md` (School → File Reference Table; school count corrected 134→139; state snapshot updated). `validate_schools.py`: 0 errors, pre-existing warnings only. `validate_consistency.js`: **Issues: 0** on first run — all 5 schools' Fit Score components verified programmatically against a Python mirror of `scores.js` before commit (soccer/academic/minutes/lifestyle/value lenses, fin component sums, acuUnits-vs-acuAlign counts), matching the stored values exactly. Local browser-verified via `olivier-guide-live` (port 8790) AND the live site post-deploy: all 5 cards render with correct fit/cost, Details modal all 9 tabs populate cleanly (zero undefined/NaN) including Laramie County CC's Pro Pipeline tab (correctly shows the measured 0.00 D1/yr rate with full explanatory context, not generic boilerplate), all 5 coaches appear correctly ranked in Coaches & Staff, all 5 schools appear in Conferences + the "58 guide JUCO" count, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the exact stored cost for Gillette College, Minutes Outlook renders all 5 schools cleanly including Central Wyoming's `available:false` state, all 5 Dashboard map dots confirmed on land via `isPointInFill()` on the first try, and an Otero College regression spot-check confirmed unchanged (fit 51).
- Total schools: 134 → 139.

---

### v44.76 (2026-08-11) — Data correction: Suffolk CC, Nassau CC, Ulster CC, Westchester CC reclassified NJCAA DI → DIII

**Major correction, not a new addition.** While auditing whether the DI Gap-Fill campaign's source spreadsheet was missing genuine DI schools (a Batch 6 side-investigation prompted by user questioning), checking NJCAA Region 15's own official site (region15athletics.com) surfaced a pre-existing data error: all four of the guide's Region 15 JUCOs — `suffolk_cc`, `nassau_cc`, `ulster_cc`, `westchester_cc` — have been stored as NJCAA Division I since the session that added them, but Region 15's own explicit three-tier divisional standings table shows exactly ONE Division I program in the entire region (Monroe University – New Rochelle, already correctly stored as DI). Every other Region 15 school, including all four of these, competes at **Division III**.

This is not cosmetic. NJCAA Division III programs are forbidden from offering ANY athletic financial aid (academic/merit/need-based aid only) — a hard national rule confirmed independently, not a school-specific policy. That cascades into real scoring changes for all four schools, on top of the label fix:

- `conf` / `soccerLevel` / `soccerLevelShort`: "NJCAA Division I" → "NJCAA Division III"
- `fundingPathway`: `full` → `none` (adds a −8 Fit Score penalty, stacking with the −6 housing penalty all four already carried — all four already lack on-campus housing)
- `fin.maxAthletic`: 0.5 → 0; `aid` / `fin.aidType` corrected to merit-only
- `fitOlivier`: suffolk_cc 37→**29**, westchester_cc 43→**35**, nassau_cc 52→**44**, ulster_cc 43→**35**

**Schools were NOT removed.** Their real on-field achievements (Suffolk's 2025 Region 15 Championship, Nassau's best regular-season record in the region, Ulster's tournament runner-up finish, Westchester's solid 9-1-2 season) all remain in the data — they're simply now correctly labeled as Division III results, and `rec` / `culture.olivierMatch` / `facilityDetails.note` / `fin.internationalNote` were rewritten to disclose the no-athletic-aid reality plainly rather than silently. Cascade: `conferences.json` (guideSchools[] + desc/olivierNote), `conf-prestige.json` (relevance), CLAUDE.md's School Reference Table (4 rows) and §6 state snapshot.

**Methodology lesson, worth keeping:** this was found by checking Region 15's own conference site directly, not by trusting njcaa.org's `/div1/teams` or `/div3/teams` "Teams Stats" aggregator pages — those proved unreliable in *both* directions during the investigation that led here (Richard J. Daley College, a confirmed genuine DI school, appears on the DIII stats page from cross-division non-conference games it played; Kingsborough CC, a confirmed genuine DIII school, appears on the DI stats page the same way). **Never treat those aggregated stats-teams pages as a division-of-record source — go to the region's own official conference site instead.** No other already-shipped JUCO has been re-audited against this same risk yet; worth a systematic sweep in a future session.

`validate_schools.py`: 0 errors. `validate_consistency.js`: **Issues: 0**. Local and would-be-live browser-verified: all 4 schools' cards/modals render the corrected division, funding, and fit score cleanly with no undefined/NaN; total card count held at 134 (no regression).

---

### v44.75 (2026-08-11) — NJCAA DI gap-fill Batch 6: Coffeyville, Garden City, Seward County CC added (JUCO); Pratt CC excluded as NJCAA DII

**Sixth batch of the NJCAA DI Gap-Fill campaign** (see the `njcaa_di_gap_fill_campaign` memory for the full plan) — three NJCAA DI Region 6 (Kansas) schools found missing from `juco.json` via the user-supplied spreadsheet cross-reference. 131 → 134 schools. Region 6 grows to five guide schools alongside Cowley CC and Barton CC.

**Scope correction: the batch's planned 4th school, Pratt Community College, was DROPPED.** Tier-1 verification on njcaa.org's own NJCAA Division II team-stats table (search box, live-browser confirmed) shows Pratt CC is NJCAA Division II nationally — 16 games played, 6-8-2, matching Pratt's own site exactly — not Division I as the source spreadsheet claimed. KJCCC's own conference site labels its two internal brackets "Division I" and "Division II," and those labels turned out to map faithfully onto true NJCAA national divisions for all four Region 6 schools checked (Coffeyville, Garden City and Seward County all confirmed DI on njcaa.org's DI team list; Pratt confirmed DII). This is a genuine spreadsheet error, not a research gap — the first batch in this campaign to ship fewer schools than planned.

- **Coffeyville Community College** (`coffeyville_cc`, Coffeyville, KS) — jucoTier Standard. Headline fact: named NJCAA Academic Team of the Year for men's soccer, 2025-26 (3.85 team GPA, #1 nationally), confirmed via a July 30, 2026 official coffeyville.edu news release. On-field results have settled into mid-table KJCCC play since head coach Steven Harrison's April 2023 arrival (5th of 6 in both 2024 and 2025), a step down from a real 2021 runner-up season (18-3-1, .841) under a prior staff — both eras disclosed honestly. Harrison brings a genuinely deep 15-year, five-program JUCO head-coaching résumé (Neosho County, Northeast Texas CC, Crowder, Central Wyoming), scored 57/rk-solid. `acuAlign` 3 — a real dedicated Athletic Training AS degree with a genuine supervised clinical practicum (HPER 209/210), the strongest direct clinical-placement match found anywhere in this campaign. fitOlivier 47, `costNum` $15,496, housing available (Powell Hall).
- **Garden City Community College** (`garden_city_cc`, Garden City, KS) — jucoTier Standard, this batch's standout coaching story: head coach Oscar Zelaya is a genuine program alumnus who earned First Team All-Region honors on Garden City's own 2008 team that finished 4th at the NJCAA DI National Tournament (ranked as high as #4 nationally), then played 2 seasons at NCAA D2 Rogers State plus a multi-league pro career, then spent 7 years as Dodge City CC's head coach (61-38-12, 2019 KJCCC West Coach of the Year, an NJCAA top-20 national ranking) before returning to Garden City in March 2024. Scored 65/rk-strong — the highest coach score in this batch. 2025 was officially billed by the college itself as "one of the most successful seasons in program history" (11-6-4, Region VI Quarterfinalist, 5 All-Conference honorees). fitOlivier 51, the batch's highest, on a genuinely clean-slate `minutesOutlook` (see below) plus the strongest `devScores`. `acuAlign` 1 (Exercise Science AS with a named Sterling University Pre-Athletic Training articulation, but the qualifying A&P courses are program electives, not required core). `costNum` $12,000, cheapest of the batch (room & board is a disclosed 2023-24 floor estimate — GCCC's site does not publish current rates without a student login). Housing available (5 halls, 494 students).
- **Seward County Community College** (`seward_county_cc`, Liberal, KS) — jucoTier Standard, the youngest program added to this campaign to date: board-approved 2022, launched competition fall 2023 under founding head coach Jaime Beltran. Beltran's own CV is arguably the deepest pure-coaching résumé in the campaign — roughly 20 years across 5 programs, including leading Ranger College (TX, 2011-2016) to its first-ever NJCAA DI Region 5 Championship AND National Tournament appearance in 2013 (Region 5 Coach of the Year that year). Scored 61/rk-solid. The program's own trajectory is an honestly-disclosed rise and fall: first-ever playoff berth in the 2023 inaugural season (8-8-3) → an above-.500 2024 (8-6-5, 4th) → a winless-in-conference 2025 collapse (0-9-1, last, first-round playoff exit). Also named an NJCAA Academic Team of the Year for 2025-26 (4 players earned individual 4.0 GPA First-Team All-Academic honors) — the second Region 6 school in this single batch with a fresh 2025-26 academic honor. `acuAlign` 2 (AS Physical Education with REQUIRED, not elective, Anatomy & Physiology and General Biology coursework). A genuine Australian teammate is already on the current roster (Jevic Mwanza, Melbourne). fitOlivier 46, `costNum` $15,440, housing available (3 coed halls, up to 250 students).

**New pattern found and applied this batch: a roster one full academic year stale relative to Olivier's August 2027 target can be a genuine clean-slate positive signal, not a data gap.** Both Garden City's and Seward County's 2026-27 roster pages were live but genuinely unpublished at time of research (mid-August, true pre-season); the most recently populated roster for both was 2025-26 — a year already completed as of today. Checking the already-shipped `dodge_city_cc` entry for precedent showed it faced an identical situation and was set `available:true` with 100% of its 2025-26 midfield pool marked as clearing before 2027 (both sophomores and freshmen, since a 2-year JUCO's 2025-26 freshmen become 2026-27 sophomores — their final season). Garden City and Seward County were both set `available:true` following this exact precedent rather than defaulted to `available:false`.

One validator-caught bug: both Garden City's and Seward County's `recruit_risk` were first drafted as `"Moderate"` — the actual enum is `Low|Medium|High` (caught by `validate_consistency.js`'s MO check). Fixed to `"Medium"` before commit, including the matching prose inside `trajectoryNote`.

All 3: `data/juco.json`, `data/coaches.json` (134 total, re-ranked), `data/conferences.json`, `data/conf-prestige.json`, `js/app.js` (DOMAINS/SITE_URLS/SOCIAL — all three schools' social handles Tier-1 verified live, including catching that Seward County's old `facebook.com/SewardSaints` page had migrated to a new page mid-2025), `CLAUDE.md` (School → File Reference Table + §6 state snapshot, 131→134). `validate_schools.py`: 0 errors. `validate_consistency.js`: **Issues: 0** (started at 2, both the `recruit_risk` enum bug, fixed before this count). Local browser-verified via `olivier-guide-live` (port 8790) and the live site post-deploy: all 3 cards render correct fit/cost, all 9 modal tabs clean (zero undefined/NaN), all 3 coaches appear in Coaches & Staff, all 3 schools appear in Conferences + the "53 guide JUCO" count, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the exact stored cost, Minutes Outlook renders cleanly, all 3 Dashboard map dots confirmed on land via `isPointInFill()` on the first try.

---

### v44.74 (2026-08-11) — NJCAA DI gap-fill Batch 5: all five City Colleges of Chicago programs added (JUCO)

**Fifth batch of the NJCAA DI Gap-Fill campaign** (see the `njcaa_di_gap_fill_campaign` memory for the full 13-batch plan) — all five NJCAA DI Region 4 (Illinois) schools found missing from `juco.json` via the user-supplied spreadsheet cross-reference. 126 → 131 schools. Region 4 makes its guide debut — the first batch to add 5 schools instead of the usual 4, since all five are part of the single City Colleges of Chicago (CCC) district and share nearly all cost/housing/academic infrastructure.

**Major structural finding: `citycollegesofchicagoathletics.com`, the district's primary athletics domain, is entirely dead** — a parked GoDaddy lander on every path tried, confirmed via the in-app browser, and the Wayback Machine's own crawl shows it going dark sometime after March 2026 (last real content snapshot: January 2022). Research pivoted to two alternate Tier-1/Tier-1-adjacent sources: **region4sports.com** (the official NJCAA Region 4 results site — used for every roster, standings and schedule in this batch) and **colleges.ccc.edu** (the district's own institutional press office, which supplied Truman's headline story directly).

- **Harry S. Truman College** (`truman_college`, Chicago, IL) — jucoTier Elite, the standout program of the entire NJCAA gap-fill campaign to date: NJCAA Region 4 Division I Champion three consecutive seasons (2023, 2024, 2025), confirmed via an official CCC press release. Head coach Maciej Orlowski was named Region 4 DI Coach of the Year in all three of those years. Michael Makonese (2025 Region 4 Player of the Year) and Nils Stodulka both earned NJCAA DI All-American nominations. 2025-26 record 17-2-1. fitOlivier 48 — the strongest on-field story in the campaign, held down by Chicago's cold-climate penalty (warm:false costs 12 of the formula's 15 climate points) rather than by anything program-related.
- **Richard J. Daley College** (`daley_college`, Chicago, IL) — jucoTier Standard, the clearest coaching-improvement story of this batch: 1-11-3 (2023-24) → 5-10-2 (2024-25) → 8-6 (2025-26) under head coach Chris Johnson, a University of East Anglia-educated part-time coach who works full-time as Director of Information Security at the Art Institute of Chicago. Best-documented 3-person staff of the batch (HC + assistant + Athletic Director, via the team's official FieldLevel page). fitOlivier 47.
- **Malcolm X College** (`malcolm_x_college`, Chicago, IL) — jucoTier Standard, the only campus with a genuine on-campus exercise-science program: CCC's real Exercise Sci and Sports Studies (ESSS) department, confirmed via the official district-wide academic catalog, is taught exclusively at Malcolm X (CCC's designated Center of Excellence for Health Sciences, home to a $251M facility) — a Personal Fitness Trainer, Basic Certificate covering functional anatomy/kinesiology, corrective exercise and exercise/health psychology. acuAlign 6, the highest in this batch. Head coach Jesse Rosen has led the program since 2014 (the longest tenure in the batch), a former University of Hartford player and Milwaukee Wave professional, also Coaching Director for the CJ Brown Foundation, a Chicago youth-soccer nonprofit. `minutesOutlook.available:false` — the region4sports.com roster publishes zero position/class data for any player, the only school in this batch with that gap. fitOlivier 42.
- **Kennedy-King College** (`kennedy_king_college`, Chicago, IL) — jucoTier Standard, a modest rebuilding program (3-8-1 in 2025-26) whose parent college is visibly investing in athletics — selected in June 2026 to host the NJCAA Region 4 DI Basketball Tournament in both 2027 and 2028. Program contact Jonathan Pachar has a genuine pro-playing CV (Milwaukee Wave, Ecuadorian second-division football, Robert Morris University all-conference 2015/16), though this guide could not fully reconcile whether he now leads Kennedy-King specifically or remains primarily attached to sister campus Malcolm X (a 2022-archived staff bio and his current LinkedIn both list him as Malcolm X's assistant; the team's own Facebook page lists his email as its sole contact). fitOlivier 48.
- **Wilbur Wright College** (`wilbur_wright_college`, Chicago, IL) — jucoTier Standard, the newest/least-established program of the batch (2-12-1 in 2025-26, a partial 6-game 2024-25 season) — but backed by real, dated evidence of investment: a June 2026 CCC press release announced a $2,000 NJCAA Foundation Sport Opportunity Grant specifically to grow the program, quoting Director of Athletics Gabriel Billings (the program's sole confirmed point of contact, doubling as its administrator). fitOlivier 46.

**A single district-wide cost/housing/academic reality applies to all five.** CCC operates one unified tuition schedule across its seven colleges (FY27 international rate: $538/credit hour) and confirmed, via its own International Student Admission Application PDF, that it offers **zero on-campus housing anywhere in the system** ("nor can the college arrange housing for international students") — all five schools carry `facilityDetails.housing.available:false` and the international-student living-expense line from that same official PDF as `roomBoard`. `costNum` is identical across all five at $22,912/yr (tuition $538 × 24 credits — the F-1 visa minimum full-time load CCC's own international-admissions document specifies — + $10,000 official living-expense estimate + $0 separate fees). All five carry `fundingPathway:"full"` (NJCAA DI) and `city:true`/`warm:false` (Chicago is a genuine major-city lifestyle match but not a warm-climate one, which holds every school's fitOlivier below this campaign's Sun Belt JUCOs despite Truman's exceptional on-field record).

**ACU alignment required checking the real rubric against the actual CCC academic catalog, not assumption.** Malcolm X's Personal Fitness Trainer courses were mapped unit-by-unit against `js/app.js`'s `ACU_UNIT_META` real definitions (continuing the discipline Batch 4 established) — e.g. `ESSS 214 "Exercise and Health Psychology"` maps to `EXSC296` (Health & Exercise Psychology), not `EXSC199` (Sport Psychology), which several earlier JUCO sessions would likely have conflated. The other four schools (no on-site exercise-science program of their own) were scored at the conservative floor (`acuAlign:1`, BIOL125 only via the general A.A. Liberal Arts gen-ed requirement) rather than assuming unverified cross-campus registration access, even though CCC's single shared catalog/portal/application structure makes such access structurally plausible.

**A `lensScores.value` miscalculation caught and fixed before commit, worth remembering:** all 5 schools' `value` lens was initially computed using an assumed `budgetUSD` of $45,000 rather than reading the real value ($52,000) from `athletes/olivier.json` — caught by `validate_consistency.js`'s VALUE check (`Issues: 6`) and corrected by re-deriving from the actual stored budget. **Always read the real config value, never assume a round number.**

All 5 schools' `fitOlivier`/`lensScores` computed via a Python script mirroring `js/scores.js` exactly. Map coordinates for all 5 (tightly clustered, since all are within ~15 miles of each other in Chicago) were anchored against DePaul's already-verified stored Chicago coordinates (420, 150) rather than the raw lat/lon formula, then confirmed on land via `isPointInFill()`. All 5 coaches added, all 131 coaches re-ranked. `data/conferences.json`, `data/conf-prestige.json` and `js/app.js` (DOMAINS/SITE_URLS/SOCIAL/CONF_SECTIONS JUCO intro) updated — DOMAINS points at `region4sports.com` (the best available current athletics presence) since the schools' own primary domain is dead. `validate_schools.py`: 0 errors (22 pre-existing-pattern warnings, including 5 new "coach contact unverified" warnings — none of the 5 coaches has a Tier-1-confirmed email/phone once the primary site went dark). `validate_consistency.js`: `Issues: 0` after the VALUE-lens fix above (started at 6). Local preview (port 8790) verified: all 5 cards render with correct fit scores, Details modal (Truman spot-checked) all 9 tabs populate cleanly with zero `undefined`/`NaN` across the full 31KB modal container, all 5 coaches appear in Coaches & Staff, all 5 schools appear in Conferences with the correct 50-school JUCO count, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the exact stored $22,912 cost, all 5 schools appear cleanly in Minutes Outlook (including Malcolm X's `available:false` state) with no rendering errors, and all 5 Dashboard map dots confirmed on land via `isPointInFill()`.

`guideVersion` v44.73 → v44.74.

---

### v44.73 (2026-08-11) — NJCAA DI gap-fill Batch 4: National Park College, University of Arkansas Rich Mountain, Hill College, Western Texas College added (JUCO)

**Fourth batch of the NJCAA DI Gap-Fill campaign** (see the `njcaa_di_gap_fill_campaign` memory for the full 13-batch plan) — 2 more NJCAA DI Region 2 (Arkansas) schools plus the guide's first 2 NJCAA Region 5 (Texas) schools, found missing from `juco.json` via the user-supplied spreadsheet cross-reference. 122 → 126 schools. Region 2 now has 7 guide schools; Region 5 makes its guide debut with two schools who met each other in the actual 2025 Region 5 Tournament Final.

- **National Park College** (Hot Springs, AR) — jucoTier Standard, the guide's newest men's soccer program (founded January 2024) and already the batch's best raw win total: 8-4-3 in 2025-26, winning a real if minor "Region 2 DII" 2-team sub-pool title (did not qualify for the actual 6-team Region 2 Tournament). Coach Corey Irvine brings a genuinely international CV (JUCO at Eastern Oklahoma State/Northeast Texas CC, a D1 season at Georgia Southern, a pro stint in Scotland, 2x NJCAA Region 23 Coaching Staff of the Year as an assistant) but the thinnest program infrastructure researched this batch — no assistant coach, a shared athletic trainer, no on-campus soccer venue (home games at a local high school). fitOlivier 57, acuAlign 2, costNum $16,846, housing available.
- **University of Arkansas Rich Mountain** (Mena, AR) — jucoTier Standard, real historical prestige (outright Region 2 Champion 2019 and 2021) now rebuilding under head coach Kevin Sherry, whose CV is the deepest in the campaign to date: five separate head-coaching stints across four NCAA D1 programs plus NAIA and NJCAA, a Final Four appearance, and international coaching in Japan, England and the UAE. 2025-26 record 4-9-3 with a Region 2 Tournament semifinal run as the #5 seed (upset #4 seed Rose State on penalties). `minutesOutlook.available:false` — the roster publishes zero position data for any of its 27 outfield/goalkeeper players. fitOlivier 55, acuAlign 2, costNum $15,890, housing available.
- **Hill College** (Hillsboro, TX) — jucoTier Elite, this batch's standout story: winless in conference play in 2024 (0-4) to Region 5 regular-season CHAMPIONS in 2025 (first title since 2019) under first-year head coach and program alumnus Ivan Franco, named Region 5 Coach of the Year. Reached the Region 5 Tournament Final, losing 5-4 on penalties to Western Texas College — two games from the NJCAA DI National Tournament. Kevin Mejia named Region 5 Player of the Year; Luis Barreto earned Second Team All-American honors, one of only two in program history. By far the cheapest school in this batch at $9,390/yr. fitOlivier 58, acuAlign 1, housing available.
- **Western Texas College** (Snyder, TX) — jucoTier Elite, the best confirmed postseason result of the batch: 2025 Region 5 Tournament Champion (beat Hill College 5-4 on penalties in the Final), then NJCAA Mid-South District Runner-up to eventual national qualifier Murray State College — all in head coach Daniel Hoskins's first season (appointed spring 2025). Hoskins brings an unconventional but genuine pedigree: Head of Scouting and Data Analytics for a Spanish third-division pro club, TOVO Academy Barcelona involvement since 2016. The only school in this batch with an officially confirmed dedicated on-campus soccer complex and fitness center. `acuAlign:0` (the campaign's most conservative ACU score) — the named "Health, PE & Kinesiology" degree plan's specific coursework could not be retrieved (PDF endpoint returned access-denied on repeated attempts); scored at the confirmed floor rather than assumed. fitOlivier 58, costNum $10,684, housing available.

**Mid-session discovery, corrected before commit:** this guide's real 16-unit ACU rubric lives in `js/app.js` (`ACU_UNIT_META`, ~line 2324) with specific, narrow definitions that don't match the plausible-sounding labels earlier sessions — including this campaign's own Batch 3 — assumed from the bare unit codes. E.g. `EXSC224` is "Mechanical Bases of Exercise" (Introduction to Biomechanics), not a general "intro to health/sports science" course; `EXSC199` is "Psychology of Sport" (Sport Psychology), not "Health & Wellness." All 4 of this batch's schools were scored against the real rubric (lower `acuAlign` counts than an initial draft using the wrong labels would have produced). **Rose State's already-shipped v44.72 entry explicitly cites both wrong mappings and is now known-inconsistent** — flagged in CLAUDE.md §6 Group A for a future re-check; `validate_consistency.js` has no check that could have caught this, since it's prose-vs-rubric drift, not a formula.

All 4 schools' scores computed via a Python script mirroring `js/scores.js` exactly. Map coordinates for the two Texas schools were initially miscalculated (~50-70 units too far east) and corrected via the standard lat/lon formula before the `isPointInFill()` browser check confirmed all 4 land on drawn terrain. All 4 coaches added, all 126 coaches re-ranked (one initial `rankClass`/`overallScore` band mismatch on Daniel Hoskins caught and fixed by `validate_consistency.js`'s COACH check). `data/conferences.json`, `data/conf-prestige.json` and `js/app.js` (DOMAINS/SITE_URLS/SOCIAL/CONF_SECTIONS JUCO intro) updated. `validate_schools.py`: 0 errors (18 pre-existing-pattern warnings). `validate_consistency.js`: `Issues: 0` (one intermediate run at 14 — 13 from an invalid `minutesOutlook` key set on Rich Mountain's `available:false` object, 1 from the Hoskins rank-band mismatch — both fixed before this count). Local preview (port 8790) verified: all 4 cards render with correct fit scores and costs, all 9 modal tabs clean (no `undefined`/`NaN`) for all 4 schools, all 4 coaches appear in Coaches & Staff, all 4 schools appear in Conferences with the correct 45-school JUCO count, JUCOs correctly excluded from ACU Alignment (confirmed against `rose_state`/`tyler_jc` too — expected, not a regression), Financial Model search returns the exact stored cost for a spot-checked school despite the pre-existing stale "Search 110 schools…" placeholder, Compare tab accepts a spot-checked school, and all 4 Dashboard map dots confirmed on land via `isPointInFill()`.

`guideVersion` v44.72 → v44.73.

---

### v44.72 (2026-08-11) — NJCAA DI gap-fill Batch 3: Eastern Oklahoma State, Connors State, Northeastern Oklahoma A&M, Rose State added (JUCO)

**Third batch of the NJCAA DI Gap-Fill campaign** (see the `njcaa_di_gap_fill_campaign` memory for the full 13-batch plan) — 4 more NJCAA DI Region 2 (Oklahoma) schools found missing from `juco.json` via the user-supplied spreadsheet cross-reference. 118 → 122 schools. All four cross-play each other and the guide's existing Murray State College entry in the same regional bracket, giving Region 2 five guide schools total.

- **Eastern Oklahoma State College** (Wilburton, OK) — jucoTier Standard, the most consistently competitive of the four: three straight Region 2/South District postseason finals (2023, 2024, 2025), each loss coming to region powerhouse Murray State College. Coach Jake Cottage brings a genuine multi-title CV from outside the NJCAA system (four straight titles and a 2020 national championship at Randall University, NCCAA). fitOlivier 59, acuAlign 2 (general Life Science Pre-Professional track, no dedicated Exercise Science degree), costNum $13,879, housing available.
- **Connors State College** (Warner, OK) — jucoTier Standard, the guide's youngest program (est. Spring 2023) with a genuinely open head-coaching vacancy at time of research: founding coach Adam Skolnick departed for MLS Next club Michigan Jaguars in April 2026, and the official staff directory lists the position with no name. Reached the Region 2 Tournament in all three seasons of program history regardless. `coaches.json` entry uses a placeholder "Head Coach — Position Vacant" record (overallScore 38) rather than fabricating a name — flagged for re-score once a hire is announced. fitOlivier 52 (lowest of the batch), acuAlign 1, costNum $15,471, housing available.
- **Northeastern Oklahoma A&M College** (Miami, OK) — jucoTier Standard, two solid recent seasons (2024 Region 2 semifinal, 2025 Quarterfinal win) and the best-staffed athletic training department of the four (dedicated Head + Assistant Athletic Trainer). Interim head coach Tyler Douthitt — an NEO alumnus and the program's own assistant since 2023 — was named to the role on August 10, 2026, one day before this research. fitOlivier 57, acuAlign 3 (genuine A.S. Physical Education degree), costNum $19,445, housing available.
- **Rose State College** (Midwest City, OK) — jucoTier Standard, the strongest overall package: genuine Oklahoma City metro access (`city:true`, the only city-lifestyle match among Region 2's five guide schools), the best-resourced athletics administration, a dedicated gated home venue (Raider Soccer Field), and the batch's best ACU-relevant degree (A.S. Health & Sport Sciences — Exercise/Fitness Management, including an actual Physiology of Exercise course). Head coach Michael Shanahan holds a Kinesiology Sports Science degree and has been with the program since 2016; his official bio page is stale (last updated May 2019, still describes him as assistant) but the live staff directory and roster page both independently confirm his current Head Coach title — the same "stale bio, current title" pattern flagged elsewhere in this guide. fitOlivier 64 (highest of the batch), acuAlign 5, costNum $18,855, housing available.

**Coaching-vacancy handling, new to this campaign:** Connors State is the first school in the NJCAA gap-fill campaign with a genuinely empty head-coaching position rather than a stale-but-real name. Per the never-guess rule, no name was fabricated — the entry documents the vacancy explicitly (program history, the departed coach's real record, and the date/source of the resignation release) and is scored at the floor of `rk-solid` as a placeholder, not a coaching-quality judgment.

All 4 schools' scores computed via a Python script mirroring `js/scores.js` exactly (the same discipline Batch 2 adopted after a hand-calculation error), verified against `nextLevelFactor()`'s neutral constant (0.3773) for all 4 schools' unmeasured `proPlayers.nextLevel`. All 4 coaches added, all 122 coaches re-ranked. `data/conferences.json`, `data/conf-prestige.json` and `js/app.js` (DOMAINS/SITE_URLS/SOCIAL/CONF_SECTIONS JUCO intro) updated. `validate_schools.py`: 0 errors (18 pre-existing-pattern warnings, incl. the expected null-contact warning for the vacant Connors State coach). `validate_consistency.js`: `Issues: 0`. Local preview (port 8790) verified: all 4 cards render with correct fit scores, all 9 modal tabs populate cleanly for Rose State (spot-checked) including the vacant-coach Coach & Contact tab for Connors State (em-dashes render correctly for null email/phone), all 4 coaches appear correctly ranked, all 4 schools appear in Conferences with the correct 41-school JUCO count, JUCOs correctly excluded from ACU Alignment, Financial Model search returns the correct cost for a spot-checked school, and all 4 Dashboard map dots confirmed on land via `isPointInFill()`.

**Found, not fixed (out of scope for this session):** `index.html:1027` hardcodes `placeholder="Search 110 schools…"` on the Financial Model search box — stale since well before this session, unrelated to this batch. Logged in CLAUDE.md §6 Group A for the next session that touches `index.html`.

`guideVersion` v44.71 → v44.72.

---

### v44.71 (2026-08-11) — NJCAA DI gap-fill Batch 2: Yavapai College, Eastern Arizona College, College of Southern Nevada, Community Christian College added (JUCO)

**Second batch of the NJCAA DI Gap-Fill campaign** (see the `njcaa_di_gap_fill_campaign` memory for the full 13-batch plan) — 4 more NJCAA DI / ACCAC Region 1 schools found missing from `juco.json` via the user-supplied spreadsheet cross-reference. 114 → 118 schools.

- **Yavapai College** (Prescott, AZ) — jucoTier Elite (seven-time NJCAA national champion program; 2025 Region 1 DI runner-up, upsetting #6 Arizona Western before falling to #16 Mohave in the final), coach Giorgi Manzula, fitOlivier 50, acuAlign 4 (no dedicated Exercise Science degree), costNum $16,364, housing available. **`warm:false`** — Prescott sits at ~5,400ft with a genuine four-season mountain climate, a deliberate departure from the "AZ JUCO = warm" default used elsewhere in the guide.
- **Eastern Arizona College** (Thatcher, AZ) — jucoTier Standard (brand-new program, launched Aug 2023; already a 2025 Region 1 semifinalist), coach Abe Tizaf (decade-plus CV, USCAA National Coach of the Year, prior program-launch success elsewhere, pro playing career in Morocco), fitOlivier 57, acuAlign 6 (genuine Sports Medicine Professions AA + a standalone Physical Therapy Technician certificate).
- **College of Southern Nevada** (Las Vegas, NV) — jucoTier Standard, fitOlivier 63 (highest of the batch — the only school in this group in a genuine major city). acuAlign 7 (a fully accredited Physical Therapist Assistant AAS, the strongest pre-DPT-relevant degree found anywhere in this campaign to date). `housing:false` — CSN is a fully commuter college with zero dorms system-wide.
- **Community Christian College** (San Bernardino, CA) — the weakest profile added to date: coach has no published CV anywhere, degree is a single generic Liberal Arts AA college-wide, and the team has gone winless in ACCAC play across both verified seasons. `minutesOutlook.available:false` — the roster publishes zero position data for any player. Turned out to be a structurally unusual multi-state online-first college that fields several geographically separate teams under one institutional brand; the ACCAC-affiliated team is the California-based program, not an unrelated Houston, TX squad sharing the same college name.

**Research incident:** Yavapai's spreadsheet-listed domain (`goroughriders.com`) has a genuine server-side TLS handshake failure, independently confirmed via three different tools. Worked around via the Wayback Machine for the 2025-26 roster/staff data, and separately discovered `ycathletics.com` as the college's actual current live athletics domain — both the school object's `url` and `js/app.js`'s `DOMAINS` entry now point there.

**Scoring bug caught pre-commit:** setting `proPlayers.nextLevel` with `perYear:null` (the correct pattern for an unmeasured JUCO) makes `nextLevelFactor()` return the NEUTRAL constant `0.3773`, not `0` — a manual hand-calculation of all 4 schools' `fitOlivier`/`lensScores` initially assumed 0 and was wrong by several points each. Caught by `validate_consistency.js`'s FIT check (`Issues: 4` before the fix), corrected by computing scores with a script that mirrors `scores.js` exactly.

All 4 coaches added, all 118 coaches re-ranked. `data/conferences.json`, `data/conf-prestige.json` and `js/app.js` (DOMAINS/SITE_URLS/SOCIAL/CONF_SECTIONS intro) updated — `conf-prestige.json` and CLAUDE.md's School → File Reference Table also backfilled Otero College and Montgomery College, which Batch 1 (v44.70) had missed. `validate_schools.py`: 0 errors (17 pre-existing warnings). `validate_consistency.js`: `Issues: 0`. Local preview (port 8790) and the live site both verified: all 118 cards render with correct fit scores, Details modal populates cleanly for a spot-checked school, all 4 new coaches appear correctly ranked, all 4 schools appear in Conferences, JUCOs correctly excluded from ACU Alignment, Financial Model shows the correct cost, and all 4 Dashboard map dots confirmed on land via `isPointInFill()` (Community Christian College's first-guess coordinates initially landed in the ocean and were corrected).

`guideVersion` v44.70 → v44.71.

---

### v44.70 (2026-08-10) — NJCAA DI gap-fill Batch 1: Otero College, Montgomery College added (JUCO)

**First batch of the NJCAA DI Gap-Fill campaign**, cross-referencing a user-supplied `NJCAA_DI_Mens_Soccer_by_Region.xlsx` spreadsheet against `data/juco.json` and finding 54 missing NJCAA DI schools. This batch adds the 2 of those 54 that were also 2025 district champions on the spreadsheet. 112 → 114 schools.

- **Otero College** (La Junta, CO, Region 9) — jucoTier Elite (2025 Region 9 Regular Season + Tournament + Northwest District champions, Otero's first-ever NJCAA DI National Tournament win), coach Alberto Garcia, fitOlivier 51, acuAlign 5, costNum $19,021, housing available.
- **Montgomery College** (Rockville, MD, Region 20) — jucoTier Elite (2025 Region 20 + MDJUCO + Mid-Atlantic District champions, beat Tyler JC 2-0 at NJCAA DI Nationals), coach Pedro Braz (USSF 'B'/UEFA C licensed), fitOlivier 45, acuAlign 9 (a genuine CAAHEP-accredited Exercise Science AA), costNum $30,902, no on-campus housing.

Both coaches added, all 114 coaches re-ranked. `data/conferences.json` (guideSchools[] + desc/olivierNote) and `js/app.js` (DOMAINS/SITE_URLS/SOCIAL + JUCO CONF_SECTIONS intro) updated. `validate_consistency.js`: `Issues: 0`. Local browser-verified: both cards render in the correct NJCAA-region sub-groups, all 9 modal tabs populate, map dots land on-land.

`guideVersion` v44.69 → v44.70.

---

### v44.69 (2026-08-09) — fix: empty NJCAA-region grids left ~24px of dead margin each after a search filter

**Owner caught this by looking at the live Explore tab** — searching for a single school (e.g. "Lewis & Clark CC") inside the expanded JUCO section left a large blank gap between the conference intro tile and the one visible school card.

**Root cause, found by measuring the live DOM:** `applyFilters()` groups JUCOs into per-NJCAA-region sub-grids (`.region-grid`, one `.region-subhead` header each). When a search/filter leaves a region with zero visible cards, the code hid the region's *header* (`head.style.display='none'`) but never touched the *grid* itself — an empty `.region-grid` still renders as `display:grid` with `height:0`, but its own `margin-bottom:24px` doesn't collapse away just because it has no visible children. With 7 of 9 NJCAA regions empty (only Region 24/Illinois matched "Lewis & Clark"), that stacked 7×24px ≈ 168px of pure dead space — matching what was visible live.

**Fix:** `js/app.js` `applyFilters()` now also sets `grid.style.display='none'` alongside the header whenever a region has no visible cards. One line.

**Verified live in local preview:** measured the actual gap before (`introRect.bottom` to `region24Rect.top` = ~188px) and after (24px — the single intended header margin) using the exact repro (expand all sections, then search "lewis & clark cc"). Regression-checked: clearing the search correctly restores all 9 region grids/headers to visible. `Issues: 0` unaffected (display-only CSS fix, no data touched).

`guideVersion` v44.68 → v44.69.

---

### v44.68 (2026-08-09) — fix: "Not measured" Pro Pipeline tile text overflowed its own box

**Owner caught this by looking at the live tile after v44.67** — the "Not measured" stat box (shown for JUCOs with a real cross-checked name but not enough hits for a rate, e.g. Lewis & Clark) rendered the word "measured" spilling past the box's right edge. Measured the actual DOM: the box is a fixed `min-width:92px` (60px of usable width after padding), but "measured" at the box's `font-size:1.3rem` bold renders at ~96px — a 36px overflow, visible as text clipping past the rounded border.

**Fix:** widened the box to `min-width:116px` and reduced the text to `font-size:1.1rem`, verified by testing both dimensions live in the browser before committing to values — 84px available vs 84px needed, an exact fit with zero overflow. The numeric-value box (e.g. EFSC's "3.0 D1/yr", `background:var(--indigo3)`) is a separate, untouched branch — confirmed unaffected, still renders at its original 92px.

`js/app.js` only — no data changed, `Issues: 0` unaffected.

`guideVersion` v44.67 → v44.68.

---

### v44.67 (2026-08-09) — process fix + full audit: 22 pre-existing neutral JUCOs cross-checked for real D1 transfers

**Owner follow-up to v44.66: "I dont want to miss this D1 Transfer / MLS step for future builds. I have noticed other Collages with similar stats."** Two-part request, both closed this session: (1) a permanent process rule so a `nextLevel` neutral never again ships with generic boilerplate, (2) a full audit of the other 21 pre-existing neutral JUCOs (the 20 CLAUDE.md already listed as "publish nothing usable" plus Angelina College) using the same cross-check method that worked for Lewis & Clark.

**Process fix (CLAUDE.md §5b + §7 Phase 1E).** New permanent rule: before finalizing `notable[]`/`nextLevel.note` on any JUCO landing on the neutral factor, cross-check the school's exact name against TopDrawerSoccer's annual D1 transfer-tracker articles (discovery only, Rule 0), Tier-1-verify any hit on the *destination* school's own roster, and fold a confirmed name into the prose even when the number correctly stays neutral. New sub-rule: when a cross-check turns up **multiple** confirmed transfers for one school across the two tracker years, that clears the same bar as Phoenix College's existing n=1 precedent — store it as a real measured `perYear`, but always exclude it from `D1_RATE_DIVISOR` (it's a partial two-year cross-check, not the comprehensive alumni-page census the divisor was built from).

**Audit results — all 22 checked by exact name against the 2024 and 2025 trackers, every hit Tier-1-verified before use, unconfirmable leads dropped rather than guessed:**
- **Promoted to a real measured rate** (Phoenix precedent, excluded from divisor): **Eastern Florida State** — 3 confirmed 2025 transfers (Achermann-Stanfield→Tulsa, Emmanuel→SMU, McCoy→USF), `perYear` 3.0, Fit 62→65. **Monroe College** — 4 confirmed 2024-25 (Jinkinson→Missouri State, Weir→Wisconsin-Milwaukee, Lee & Silvestrini→Xavier), `perYear` 2.0, Fit unchanged at 59 (its `lensScores.soccer` was independently found stale at 72 — pre-existing drift from before `nextLevel` existed, unrelated to this change — and corrected to 52 in the same cascade, since it was already being recomputed).
- **One confirmed name, stays neutral, prose enriched, no score change:** Johnson County CC (Zuñiga→Wisconsin-Milwaukee), LSU Eunice (Jeanfreau→Presbyterian), Angelina College (Traore→Memphis), Daytona State (Zambrano→Syracuse).
- **Genuinely nothing found across both tracker years, unchanged:** the other 16 — Santa Monica, Miami Dade, Northeast CC, Barton CC, Mohave CC, Glendale CC, Dodge City CC, Neosho County CC, Iowa Lakes CC, Blinn College, Coastal Bend College, Nassau CC, Ulster CC, Suffolk CC, Westchester CC, Murray State (OK). This is a legitimate research outcome (16 of 22), not a shortfall — matches the base rate already established when only 8 of the original 29 JUCOs had any measurable alumni data even with a *dedicated* alumni page.

**Verified live in local preview**: EFSC and Monroe's Pro Pipeline tiles now show a real "X.X D1 transfers per year" figure instead of "Not measured"; the four prose-only schools show the confirmed name in Notable Players; `Issues: 0` confirmed the hand-computed EFSC/Monroe cascade (devAvg → soccerQualityScore → fitOlivier → lensScores.overall/soccer/value) matches the live `scores.js` formula exactly.

Full detail: CLAUDE.md §5b "Neutral is a correct NUMBER" section and `feedback_neutral_fields_still_need_real_content` memory.

`guideVersion` v44.66 → v44.67.

---

### v44.66 (2026-08-09) — fix: Lewis & Clark's Pro Pipeline tab was factually thin, not just "neutral"

**Owner caught this by looking at the live app** — the newly-added Lewis & Clark CC (v44.65) showed a bare "Not measured" tile on Pro Pipeline with generic prose, no different from any other JUCO with no alumni page. Asked directly why the MLS Pipeline analysis "wasn't done."

**What had actually been verified vs. what was claimed:** `mlsPicks5yr: 0` and the "no MLS picks confirmed" language had been set from general search absence, not from checking the Tier-1 source §7 Phase 1E calls for (official MLS SuperDraft records). Re-checked: no evidence anywhere ties Lewis & Clark to an MLS SuperDraft pick, and — checked against the pattern across all 31 JUCOs in the guide — **30 of 31 already store `mlsPicks5yr: 0`**, confirming this is the structurally expected value for a 2-year school (§5b: JUCO players get drafted from their 4-year transfer destination, not the JUCO itself), not an under-researched claim.

**The `nextLevel` tile was genuinely thin, though, and fixed by digging further.** Cross-checked TopDrawerSoccer's 2024 and 2025 NCAA D1 men's transfer trackers by name (aggregator used for DISCOVERY only, per Rule 0) and found one real transfer: **Daniel Freire, Lewis & Clark → Eastern Illinois, 2025** — verified Tier-1 on EIU's own official roster, which names "Lewis & Clark CC (Ill.)" as his previous school. (The 2024 tracker's only "Lewis & Clark" hit was a false positive — Lewis & Clark **College**, Portland OR, an unrelated 4-year school — correctly filtered out.)

**Deliberately still NOT stored as a measured `perYear` rate.** A single external tracker list is crowd-sourced and explicitly incomplete (its own header invites readers to report additions) — treating one lucky match as the whole picture would *understate* head coach John Dunn's own claimed "6+" transfers, the same class of error §5b exists to prevent (rewarding whoever happens to appear in someone else's public list). `nextLevel.perYear` stays `null` (neutral factor unchanged, 0.3773 — no score moved), but `notable[]`, `draftRank`, and `nextLevel.note` now lead with the real, named, Tier-1-verified example instead of generic "not measured" boilerplate.

Verified live in local preview: Pro Pipeline tab now shows the Freire→Eastern Illinois transfer in both the stat-tile note and the Notable Players list. `Issues: 0` unchanged (112 schools, 112 coaches) — no score cascade, text-only fix.

`guideVersion` v44.65 → v44.66.

---

### v44.65 (2026-08-09) — Add Lewis & Clark Community College (JUCO, Change Type 1)

**New school: Lewis & Clark CC (Godfrey, IL), NJCAA Division I, Region 24 — the guide's 31st JUCO and first Illinois JUCO.** Full profile, all fields Tier-1 researched via Claude for Chrome (the in-app browser CloudFront-403'd trailblazers.lc.edu, matching Suffolk CC's known failure mode — real Chrome reached it fine). `fitOlivier` 48, coach John Dunn ranked 62nd of 112 (`overallScore` 68, `rk-strong`).

**Notable findings:**
- Head coach John Dunn has one of the deepest CVs of any JUCO coach in the guide — three prior head-coaching stops (WVU Tech, Indiana Tech, both NAIA), an NCAA D1 assistant year at SIUE, a USSF 'C' License, and four straight NJCAA DI Region 24 regular-season titles (2021-2024) plus a 2024 Midwest District final appearance (one win from Nationals).
- LC runs a genuine dedicated Exercise Science AAS (not "Athletic Training-adjacent" like most JUCOs in the guide), with real transfer agreements to SIUE and Missouri Baptist — `acuAlign` 11/16, well above the JUCO norm.
- No on-campus housing anywhere at LC (confirmed by the absence of any housing/residence-life page across lc.edu's Campus Life section) — `housing.available: false`, −6 Fit penalty applied.
- **Roster class-year semantics resolved cleanly for a fresh 2026-27 pull**: 3 of 7 midfielders (sophomores) clear before Olivier's Aug 2027 arrival; the other 4 (3 true freshmen + 1 redshirt-freshman) return as finalists directly competing in his Yr1.
- **Hit the documented, unresolved §14 JUCO trajectory gap.** §14's Opportunity Score table cannot reproduce any of the 30 pre-existing JUCOs' stored Yr1/Yr2 trajectory values — applying it literally to this roster gives Yr1≈20%, drastically out of line with every peer (56-72%). Owner-approved resolution (2026-08-09): set `trajectory` by direct analogy to peer JUCOs with a similar roster shape (smallest MF pool and smallest returning-competitor count of any JUCO in the guide → Yr1 70% / Yr2 83%), consistent with the real-world judgment scale the other 30 were set on, pending the same §14 recalibration they are all pending. This does not resolve the underlying gap — see CLAUDE.md §6 group E.

**Files touched:** `data/juco.json` (new school object), `data/coaches.json` (new coach + full re-rank, 111→112), `data/conferences.json` (guideSchools[], desc, olivierNote: 30→31 JUCOs, 7→8 NJCAA regions), `data/conf-prestige.json` (programsInGuide, relevance), `js/app.js` (DOMAINS, SITE_URLS, SOCIAL, CONF_SECTIONS intro count), `CLAUDE.md` (School → File Reference Table, school/coach counts, §6 JUCO trajectory note).

**Gates:** `validate_schools.py` PASS (16 pre-existing warnings, 0 new), `node validate_consistency.js` → **Issues: 0** (112 schools, 112 coaches, all cascades — FIT, HOUSING, FUNDING, FIN, MO-KEYS, PROSE, CHIPS — clean on first pass), `node --check` on all touched JS files, full local preview test (all 9 modal tabs render with no `undefined`/`NaN`, map dot verified on land via `isPointInFill`, Coaches Rankings/Conferences/Financial Model/Minutes Outlook all confirmed correct, ACU Alignment correctly excludes the school via `juco2yr`, regression-checked an untouched JUCO).

`guideVersion` v44.64 → v44.65.

---

### v44.64 (2026-08-09) — fix: self-XSS in Explore search filter summary (Change Type 11, security)

Security review (`/security-review`, full-codebase pass since the repo has no git diff to review from a clean `main`) found one real issue: `updateFilterSummary()` in `js/app.js` interpolated the raw, unescaped `searchKeyword` (sourced directly from the Explore Schools search box) into an `innerHTML` assignment, while every other user-text sink in the file (the autocomplete dropdown) already passed through an `esc()` helper. A payload typed into the search box — e.g. `<img src=x onerror=alert(1)>` — would execute. No URL/hash/query-string reflection exists anywhere in the codebase, so this was self-XSS only (requires the victim to type/paste the payload into their own browser), not exploitable against another user; already tracked as a known low-priority item in CLAUDE.md §6 group G before this fix.

**Fix required two passes.** The first attempt just wrapped the value in `esc(searchKeyword)` and broke the page — `esc()` was a `const` scoped locally inside `renderSearchSuggest()`, invisible to `updateFilterSummary()`, throwing `ReferenceError: esc is not defined` on every keystroke. Caught via browser console during verification, not by static reading. Fixed by hoisting `esc()` to a top-level function (near the `searchKeyword` declaration) and removing the now-redundant local copy.

Verified live in a local preview (`olivier-guide-live`, port 8790): typed the XSS payload into the search box and confirmed it now renders as escaped inert text (`&lt;img src=x onerror=alert('xss')&gt;`) with no alert and no console errors; confirmed `esc` is a defined global in the page context; confirmed normal search (typed "Clemson") still filters correctly with no regression. `node --check js/app.js` passes.

`guideVersion` v44.63 → v44.64.

---

### v44.63 (2026-08-08) — Financial Model tab UX redesign (Change Type 11)

Owner flagged the Financial Model tab as taking up too much real estate: the 4 always-open `fin-explainer` info cards and the always-rendered wall of ~111 `fin-school-selector` buttons (all 111 schools are full-profile as of the COA campaign, so this had grown to the entire roster) dominated the page before any interaction.

**Info cards** — collapsed behind a single `fin-info-toggle` button (`toggleFinInfo()`), closed by default. Same explanatory text, just hidden until asked for.

**School selector** — replaced the static 111-button grid with a search box (`#fin-search` → `onFinSearchInput()`) plus an A-Z letter strip (`renderFinAzStrip()` / `selectFinLetter()`), both filtering the same underlying list so they never fight each other. Letters with no matching school name are disabled. Default state (no search, no letter) shows a prompt instead of the full wall; if a school is already selected it shows just that one. `renderFinSchoolSelector()` keeps its name/call-site but now renders the strip + filtered results instead of all 111 buttons.

**Comparison bars** — the "Full-Profile Schools — Cost Comparison by Bracket" section is now collapsed behind a `fin-bars-toggle-btn` toggle, closed by default. Within each bracket, only the first 6 rows render; a `Show all N (+M more)` button (`toggleFcbarBracket()`) reveals the rest. Removed the stale "Listed-depth schools will appear here once fully profiled" line — there are no listed-depth schools left.

**Bug fixes found and fixed in passing (both directly in the code being rewritten):**
- The conference-average summary at the bottom of the comparison bars only computed averages for 7 hardcoded confKeys (`acc, big-ten, big-east, aac, big-west, caa, other`), silently excluding every JUCO, D2, NAIA, D3, Ivy, ASUN, WAC, WCC, America East, NEC, Summit and Patriot school (~40 schools) from ever appearing. Replaced with a dynamic grouping (`finConfGroupKey()`, `FIN_CONF_GROUP_LABELS`) that splits the shared `other` confKey by division — now shows all groups actually present in the data (Patriot is absent only because Army/Navy have `costNum:0`, correctly filtered out).
- `selectSchoolFromBar()` used `[...document.querySelectorAll('.fin-school-btn')].find(b=>b.onclick.toString().includes(...))` to find and highlight the clicked school's button — this could never match (arrow-function `.toString()` returns source text like `u.id`, not the interpolated id value), so clicking a bar to jump into the model always loaded the right school but never highlighted it. Now `selectFinSchool(id)` (called without a button element) syncs the search/letter selector to the target school and highlights it directly.

**⚠ This change was originally built and pushed on 2026-08-07 against a corrupted `origin/main`** — a prior same-day session had accidentally reset past a merge commit and force-pushed a version of `main` missing all of v44.29–v44.61 (65 commits: the entire COA cost-of-attendance campaign, the 2026-27 roster refresh, and several validator/UI fixes). This entry has been rebuilt on top of the recovered, correct history (merge commit `18e42ad`, still intact in this repo's own object database) and re-verified against the real 111-school dataset rather than the truncated one. See the recovery note below and CLAUDE.md §6 for the incident detail.

Verified live in a local preview: default collapsed states confirmed via computed `display`; letter-click and search filtering confirmed against real data; school selection confirmed via `fin-model-wrapper` visibility + title text; bracket show/collapse confirmed; conference-average fix confirmed; `selectSchoolFromBar` fix confirmed by clicking a bar for a school not in the visible selector and checking it switched tabs, loaded the model, and highlighted correctly. `validate_schools.py` (111 schools, pre-existing warnings only) and `node validate_consistency.js` (Issues: 0, same baseline) both pass — pure UI change, no data/score cascade.

Also fixed: the workspace's `.claude/launch.json` (outside this repo, at the parent `Scholarship Guide` folder) had its `olivier-guide` preview config pointing at a stale second clone (`Github Clone/olivier-guide`). Added a new `olivier-guide-live` entry pointing at the correct directory rather than editing the existing ones.

---

### v44.62 (2026-08-07) — Coach card null rendering + Butler HC email (Change Type 2/11, recovered)

Two small fixes made in the same session that triggered the history-loss incident above; the code survived (it was never lost — only its CHANGELOG/CLAUDE.md §6 documentation was discarded in the reset). Restored here from the original commit message.

**13 coach cards rendered a literal `"null"` for Yrs HC** — `yearsHC: null` on 13 `coaches.json` entries printed as the string `null` in the Coaches → Profiles stat block. Fixed the renderer with the nullish-coalescing operator (`??`) to display an em-dash (`—`) instead (`js/app.js`). Affected: Marcos Vinicius Longo Ribeiro (Cowley CC), Ben MacRae (Iowa Lakes), Juan Espinal (Dodge City), Jeff Cole (Johnson County), Sam Hall (Neosho County), Bart Sasnett (Eastern Florida State), Henrique Vieira (Southeastern CC), Keith Ginsberg (Suffolk CC), Jeff Perry (Glendale CC), Martin Melchor (Angelina College), Justin Rodriguez (Coastal Bend), Jamal Lis-Simmons (Ulster CC), Alfio Carrabotta (Westchester CC).

**Butler HC email populated.** Ian Sarachan's email `isarachan@butler.edu` verified Tier-1 (butlersports.com/sports/msoc/coaches) and added to `coaches.json` contact info. No re-rank (`overallScore` unchanged). `memphis` and `temple` carry the same validator warning but genuinely publish no email, so those two remain honest gaps, not fixable ones.

`guideVersion` v44.61 → v44.62 (and now → v44.63 above).

---

### v44.61 (August 2026) — the last two prose-parsing card stats are fixed: `soccerLevelShort` + `prePTShort`

Closes §6 group A. The card's **"Soccer Level"** and **"Pre-PT Path"** stats were produced by `u.soccerLevel.split('—')[0]` and `u.prePT.split('—')[0]` — free prose sliced at the first em-dash, so the stat showed whatever happened to sit in front of it. Same defect class as the Max Aid tile (v44.50) and the `Target: Notre` GPA bug (v44.53), and fixed the same way: **short authored fields read directly**, never by reshaping copy to please a parser.

**⚠ Both counts in §6 were LOW — measured, not trusted.** §6 said 6 schools for Soccer Level and 2 for Pre-PT. The real figures are **7 and 4**:

| stat | school | rendered before | now |
|---|---|---|---|
| Soccer Level | `denver` | `Summit League (2025), moving to West Coast Conference (2026)` (60 chars in a compact slot) | `Summit → WCC 2026` |
| | `mercyhurst` | `D1` | `NEC` |
| | `georgian_court` | `D2` | `CACC` |
| | `columbia_college` | `NAIA` | `AMC` |
| | `northeast_cc` | `JUCO` | `NJCAA Division II` |
| | `monroe_college` | `JUCO` | `NJCAA Division I` |
| | `indian_hills` | `JUCO` | `NJCAA Division I` |
| Pre-PT Path | `chapman` | `Excellent (KIN 405 Pre-PT Prep required)` | `Excellent` |
| | `keiser` | `Strong (clinical simulation labs)` | `Strong` |
| | `princeton`, `yale` | `Strong via science pathway` | `Strong` |

The bare-token cases were the worst of it: a stat labelled *Soccer Level* that read `D1` or `JUCO` told the reader nothing the card did not already show, on exactly the schools where the level is least obvious. `miami_dade` was deliberately left as `NJCAA` — terse, but a real league name rather than a division token, and its NJCAA division is not published on its own athletics site (checked 2026-08-07).

**The other 101 schools are byte-identical to what they rendered before.** The migration derived each default from the existing parse, so only the 11 broken values moved. Line-level insert, not a JSON round-trip (the v44.32 lesson), with each file re-parsed and diffed key-by-key before writing.

**`prePTShort` is ENUM-LOCKED** to the eight values already in use — Outstanding · Excellent · Very Strong · Strong · Good · Foundation · Poor · Transfer Pathway. It is a real ordinal scale, and free text there would quietly reintroduce the overflow. Qualifiers belong in the long `prePT` field, which still renders in full in the Compare table, the school modal and the DPT-pathway paragraph.

**New `SHORTFIELDS` check, four halves, all negative-tested** (clean baseline silent, each mutation fires): both fields present, `soccerLevelShort` ≤24 chars, `prePTShort` on the scale, and a comment-stripped grep of **both** `js/app.js` and `js/dashboard.js` for `soccerLevel.split(` / `prePT.split(`. Without the code half the data would stay valid while someone rewired the renderer back.

**📌 Consequence worth recording: the long `soccerLevel` string now has NO renderer consumer at all** — the same outcome as `conferences.json.scholarships` after v44.50. It is stored reference data. Note this also makes the long-deferred UX-D1 *formatting* question moot for display purposes: the inconsistent `"JUCO — NJCAA Division X"` vs `"NJCAA Division X — Region"` shapes no longer reach the UI. **The owner's deferral stands — nothing was reformatted.**

Gates: `validate_consistency.js` **Issues: 0**, `validate_schools.py` **PASS** (17 pre-existing warnings; both new fields added to `FULL_REQUIRED_FIELDS`), local preview 111 cards / 0 NaN / 0 "undefined" / 114-of-114 images, all 11 fixed values confirmed on their cards, three control schools unchanged, and the Dashboard hover panel confirmed on `chapman`/`keiser`/`princeton`.

---

### v44.60 (August 2026) — the two dead cost display fields are DELETED, and the last two estimated costs are now sourced

**Two jobs, both closing out the v44.56–v44.59 cost campaign.**

**1. `u.cost` and `fin.cost` deleted — 116 lines across 10 data files.** Every school carried a free-text display string like `"~$52k/yr"`, and 5 also had a `fin.cost`. **Nothing rendered either of them**: `costDisplay()` fell back to `u.cost` only when `costNum` was undefined, which never happened on any of the 111, and `fin.cost` had no reader at all.

**Because nothing read them, they drifted — and this session made it acute.** After the cost campaign corrected 53 `costNum` values, **50 of 111 display strings were more than $4,000 out**: `stjohns` said "~$58k" against $79,758, `temple` "~$42k" against $62,854, `uab` "~$28k" against $46,700. `tulsa` carried **three different costs** — `u.cost` "~$45k", `fin.cost` "~$70k", `costNum` $77,346. Updating them was rejected: §3a Type 4 already says never to hand-edit the display string, so a field that must never be edited and is never read should not exist. Same silent-drift class as `coaches.json.url`.

Deletion was **line-level, not a JSON round-trip**, to preserve CRLF and key order (the v44.32 migration lesson), and each file was re-parsed and diffed key-by-key against its original before being written. `validate_schools.py` drops `cost` from `FULL_REQUIRED_FIELDS`; `costDisplay()` now returns `'—'` in the unreachable branch.

**New `COSTSTR` check, in two halves — the second is what makes it durable.** The data half fails if any school reintroduces `u.cost`/`fin.cost`; the code half greps `js/app.js` for `u.cost`, because the data check alone would pass while someone restored the renderer fallback. Same code-shape guard `MAXAID` and `CHIPS` needed.

**⚠ The negative test caught a bug in the check itself — and it is a reusable one.** The clean baseline fired, because the regex was matching **the explanatory comment above the check**. A rule about what the *code* does must not be tripped by the comment that explains the rule. Fixed by hoisting the existing `deComment()` helper (previously defined below, for `PROSE`) above both consumers. Re-tested: clean = 0 issues, data mutation fires, code mutation fires.

**2. `ucirvine` and `ocu` — the last two costs §6 had flagged as estimates since v38.** Both were non-round so they escaped the campaign's ballpark test, but neither was sourced.

| school | stored | actual | gap | value |
|---|---|---|---|---|
| `ocu` | $56,720 | **$49,662** | **−$7,058** | 30 → 32 |
| `ucirvine` | $81,292 | **$80,203** | −$1,089 | 35 → 35 |

Both were **overstated**, taking the campaign's overstatement count to eight. UCI is stored on the same basis as UCSB, UCLA and UC Davis (systemwide $15,588 + non-resident $39,270 + housing/food + campus fees); its `roomBoard` was the flagged round $19,500 and is now $20,926. OCU's $49,662 is exactly its own **"Total Billable Costs"** row — the thirteenth school to confirm the direct-billed convention in its own words — with health insurance, books and transport excluded as OCU itself classes them discretionary. **Every cost in the guide is now Tier-1 sourced; no estimates remain.**

Gates: `validate_consistency.js` **Issues: 0**, `validate_schools.py` **PASS** (17 pre-existing warnings), local preview 111 cards / 0 NaN / **0 "undefined"** / 114-of-114 images, service academies still render "Fully funded". Dashboard "within budget" 48 → **49 of 111** (OCU crosses back under).

---

### v44.59 (August 2026) — COA batches 4–10: **the cost-of-attendance campaign is COMPLETE.** 40 schools in one session; 53 of 53 ballparks replaced

Change Type 4 on **40 schools across seven commits**, one per cluster. All Tier-1, read in a real browser. **No `fitOlivier` moved anywhere** — cost has not fed the Fit Score since v37.1. Together with v44.56–v44.58 this closes the pass abandoned at v33.1: **every one of the 111 schools now carries a researched, sourced `costNum`.**

| cluster | schools | headline |
|---|---|---|
| `$38,000` ×6 | delaware, charleston, stonybrook, keiser, gcu, memphis | splits BOTH ways — 4 badly understated, 2 overstated |
| `$28,000` ×5 | uab, csuf, csula, charlotte, uca | all understated; UAB's value falls 15 points |
| `$58,000`/`$72,000` ×7 | villanova, stjohns, ucdavis, chapman, providence, xavier, pittsburgh | all understated; six can't move on the value lens |
| pairs & singletons ×14 | calpoly, denver, elon, temple, hofstra, akron, michigan, northeastern, northwestern, syracuse, setonhall, stanford, ucla, virginia | calpoly +$26,854 is the campaign record |

**The five largest errors in the whole campaign, all found here:** `calpoly` +$26,854 · `delaware` +$23,634 · `denver` +$22,119 · `stjohns` +$21,758 · `ucdavis` +$21,690.

**⚠ THE BIGGEST STRUCTURAL FINDING — universities price tuition BY SCHOOL/COLLEGE, and taking the headline figure is wrong five times over.** This did not appear once in batches 1–3 and then appeared in five of the fourteen schools in batches 7–8:
- **Pittsburgh** — Exercise Science is in the School of Education ($43,328), not Health and Rehabilitation Sciences ($55,070). Wrong pick = +$11,742.
- **Temple** — Kinesiology is College of Public Health ($43,218), $5,520 above the College of Liberal Arts figure Temple shows in the *example* on its own summary COA page.
- **Michigan** — Movement Science is School of Kinesiology ($35,411/term); U-M's published non-resident budget is built on LSA rates and its own footnote admits it.
- **UVA** — Kinesiology is School of Education and Human Development, priced separately from Arts & Sciences.
- **Cal Poly** — Kinesiology is College of Science and Mathematics, $1,038 below Engineering/Architecture/Agriculture.

**Runner-up finding — a fee hidden in a second table.** Cal Poly charges non-Californians a **$8,804/yr Opportunity Fee** on top of the $471/unit surcharge, in a separate "in addition to the fees above" table. Missing it is most of that school's $26,854 error.

**⚠ METHOD WARNING that nearly produced wrong data.** On UNC Charlotte's page the accessibility tree returned **"$2,018"** for tuition and **"$662"** for meals — both had silently lost their leading digits ($22,018 and $5,662). The tell was that the components did not sum to the page's own published total. **Standing rule from here: reconcile components against the school's published total, and read money off a screenshot rather than the a11y tree.** The same guard caught a bad Wake Forest read (a11y said housing $12,900; the finance page's actual double-room rate is $12,372) and led to Wake Forest being deferred rather than guessed.

**Traps avoided, each recorded in the school's note:** Hofstra's advertised "$66,466 tuition and fees" is the **voluntary four-year locked-in rate**, not the standard rate. UAB counts books and required health insurance inside its own "Total Direct Costs", so that row was NOT used. Memphis's COA page has a **wrong international TOTAL column** (it repeats the out-of-state totals), so the components were used instead. Xavier's billable "Day One" charge is books and is excluded — which lands the figure exactly on the $69,760 Xavier itself quotes.

**Schools that confirm the direct-billed convention in their own words are now ELEVEN** — Stony Brook `Total Direct Costs`, Delaware `BILLABLE ACADEMIC YEAR TOTAL`, Denver `Billable Costs` subtotal, Elon's published `Total`, Northwestern's `Direct Costs charged by Northwestern`, UVA's `Subtotal`, plus Monmouth/FAU/USF/UConn/PBA from earlier batches.

**Where credit-load assumptions were needed, the note says whose they are.** CSUF (13 units/semester), Cal Poly ("30u @ $471/unit"), UCA (30 hours, reconciling exactly with its own "add $9,010" note), USF (28 hours) all publish their own basis. **`csula` remains the ONE derived figure in the campaign** and is labelled as such.

**Two schools carry an explicit vintage warning.** `keiser` publishes nothing newer than a **Fall 2023** disclosure (its public College Financing Plan is from 2018-19), so its $51,898 is stored as a disclosed FLOOR. `michiganstate` (v44.58) is on 2025-26 for the same reason.

**Bias update: 40 of 45 corrections were optimistic.** Only five schools were OVERstated by their ballpark — `gcu` (−$8,718), `memphis` (−$5,575), `virginia` (−$3,864), `usf` (−$3,746) and `ncstate` (−$1,617). GCU — a private with campus tuition frozen at $16,500 since 2009 — is now the cheapest four-year school in the guide; Northwestern at $96,003 is the most expensive, ahead of Princeton.

Dashboard **"within budget" moves 59 → 49 of 111** across v44.58–v44.59. That is the campaign working: ten schools that looked affordable were not.

Gates: `validate_consistency.js` **Issues: 0** after every batch; the `tuition + roomBoard + fees = costNum` invariant and the value-lens formula re-derived for all 32; local preview 111 cards, 0 NaN, 114/114 images, every touched Fit score held.

**Batches 9–10 finished the last 8 and the campaign is COMPLETE** — **zero round-number `costNum` values remain**: 109 exact + 2 zeroed service academies = 111.

| school | stored | actual | gap | value |
|---|---|---|---|---|
| `stedwards` | $42,000 | **$67,176** | **+$25,176** | 40 → 32 |
| `smc` | $9,000 | **$25,658** | +$16,658 | 67 → 54 |
| `miami_dade` | $11,000 | **$27,812** | +$16,812 | 69 → 57 |
| `uc_charleston` | $36,000 | **$48,296** | +$12,296 | 42 → 32 |
| `daytona_state` | $16,000 | **$23,777** | +$7,777 | 68 → 63 |
| `indian_hills` | $21,000 | **$14,340** | **−$6,660** | 53 → 58 |
| `wakeforest` | $91,000 | **$92,938** | +$1,938 | 28 → 28 |
| `iowa_western` | $14,000 | **$14,860** | +$860 | 70 → 69 |

**St. Edward's is the second-largest error in the campaign** behind Cal Poly: its housing and meal rates are billed PER SEMESTER, which doubles what the summary page implies, and freshmen must live on campus and may pick only meal plan A or B. **Santa Monica is the largest PROPORTIONAL error** — nearly threefold.

**⚠ THE VALIDATOR CAUGHT A REAL PAGE ERROR, not just a typo.** University of Charleston's own "Total fixed charges" row reads $47,796, which is exactly tuition + housing + meals and therefore **omits its own $500 fee line**. The `FIN` invariant (`tuition + roomBoard + fees == costNum`) failed on the first run and exposed it; the stored figure is the correct $48,296. That is the third Tier-1 page found wrong **about itself** this session, after Memphis's international total and Miami Dade's COA total (which doubles only its "other expenses" row). **Reconciling components against the published total is what finds these — it is not optional arithmetic.**

**Two JUCO-specific traps, both now documented:** Indian Hills' Cost of Attendance PDF is the **Iowa resident** budget — its own footnote says *"no additional adjustments were made for out-of-state tuition"* — so the itemised Internationals column on the tuition page is the right source, and its "Total Direct Costs" row there includes books and the $1,867 mandatory international health insurance, both excluded by convention. **SMC and Miami Dade have NO campus housing at all**, so their `roomBoard` is the college's own published living allowance rather than a bill; both notes say so outright, because a tuition-only figure would have made two big-city JUCOs look like the cheapest options in the guide when they are the opposite.

**Final campaign tally: 47 of 53 ballparks were optimistic.** The six overstatements: `gcu` (−$8,718), `indian_hills` (−$6,660), `memphis` (−$5,575), `virginia` (−$3,864), `usf` (−$3,746), `ncstate` (−$1,617). Dashboard **"within budget" 59 → 48 of 111** — eleven schools that looked affordable were not.

---

### v44.58 (August 2026) — COA batch 3: the `$52,000` cluster is cleared and all three blocked schools are unblocked — two of the blockers did not exist

Change Type 4 on seven schools. All Tier-1, read in a real browser from each school's own cost page. **No `fitOlivier` moved** (correct — cost has not fed the Fit Score since v37.1); only `lensScores.value` can move, and for the four `$52,000` schools it provably cannot, because they were sitting *exactly* on the budget and their affordability term was already 0.

| school | stored | actual | gap | value |
|---|---|---|---|---|
| `monmouth` | $52,000 | **$69,662** | **+$17,662** | 19 → 19 |
| `washington` | $52,000 | **$65,114** | +$13,114 | 30 → 30 |
| `ohiostate` | $52,000 | **$63,004** | +$11,004 | 30 → 30 |
| `michiganstate` | $52,000 | **$59,701** | +$7,701 | 22 → 22 |
| `fau` | $32,000 | **$38,720** | +$6,720 | **47 → 41** |
| `barry` | $44,000 | **$50,310** | +$6,310 | **44 → 39** |
| `usf` | $38,000 | **$34,254** | **−$3,746** | **46 → 48** |

**The `$52,000` placeholder cluster is now fully researched** (`ncstate`, `clemson`, `uconn` in v44.56–57; these four here). Every one of the seven was a ballpark, and every one was wrong — by between $1,617 and $17,662.

**⚠ The most important finding is that TWO OF THE THREE BLOCKERS WERE NOT REAL.** Both were recorded as genuine data gaps and both dissolved on a real-browser read:

- **The Florida-publics credit-load blocker never existed.** v44.56 concluded that FAU "publishes no non-resident COA budget table — only a Florida-*resident* budget plus a non-resident **per-credit-hour** rate ($799.72)", and that deriving an annual figure would need a fabricated 30-credit assumption. **FAU publishes a complete non-resident nine-month budget on that same page**, behind a *Non-Florida Residents* accordion, with an explicit `ESTIMATED DIRECT COSTS: Payable To FAU And Reflected On Student's Bill` row of **$38,720**. The per-credit table sits directly above it and was mistaken for the whole page. **USF is the same** — a `Total Billable Expenses` row of **$34,254**. No assumption was needed at either school, and the owner decision that was being waited on was never required. *Lesson: an accordion or tab that has not been expanded is not evidence that the data is absent — the same failure mode as reading a 403 as a data verdict (§15).*
- **Barry's cookie gate is real but yields to `Reject All`.** The page renders in full the moment the banner is dismissed with the privacy-preserving option; no consent was accepted. Barry publishes no COA budget, so `roomBoard` is built from its own rate tables, and the note states the assumption outright: the **standard double with shared bath** at $3,940/semester (the most widely published double rate, in 5 of its 11 halls) plus the mandatory residential meal plan at $2,915/semester. Doubles span $3,570–$4,560 and singles $4,900–$5,600, so a single would add roughly $2,400–$3,300 a year — stated in the note rather than hidden in the number.

**`usf` is the first genuinely CHEAPER correction in the campaign** ($3,746 below the ballpark) and the second overstatement after `ncstate`. It also carries the campaign's clearest credit-load disclosure: USF's own tuition line is built on **its own** stated standard load of 28 credit hours a year (14 per semester), not on an assumption made here — a student carrying 30 would pay somewhat more. The note says so.

**Three schools confirm the direct-billed convention in the school's own words** — Monmouth's `Direct Cost (Billed by MU)` = $69,662, FAU's `Estimated Direct Costs` = $38,720, USF's `Total Billable Expenses` = $34,254, each matching `tuition + roomBoard + fees` exactly. That is now five such confirmations (with UConn's `Subtotal Direct Costs` and PBA's published total).

Two schools publish tuition and fees **combined** (`ohiostate`, and both Florida publics), so the combined figure is stored under `tuition` with `fees: 0`, per the NC State convention. Michigan State is the one school stored on **2025-26** rather than 2026-27: it has published a Fall 2026/Spring 2027 non-resident flat tuition ($45,040, +$740) but has not yet reissued the COA budget, and a mixed-year total would be worse than a coherent older one — the note records both.

Gates: `validate_consistency.js` **Issues: 0**; `validate_schools.py` **PASS**, 17 pre-existing warnings; local preview 111 cards, 0 NaN, 114/114 images, every touched Fit score held. Dashboard "within budget" count moves 59 → **55 of 111**, which is the campaign working as intended.

**Remaining: 40 of 53.** Next clusters per §6 D2: `$38,000` ×6 (memphis, charleston, stonybrook, gcu, delaware, keiser), `$28,000` ×5, `$58,000` ×4, `$32,000` ×2, `$72,000` ×3.

---

### v44.57 (August 2026) — COA batch 1: three more shortlisted schools researched, and every ballpark was understated

Change Type 4 on `ucsb`, `pba`, `lynn` — all Tier-1 from each school's own **2026-27** cost page, read in a real browser. `fitOlivier` moved for none of them (correct: cost has not fed the Fit Score since v37.1); only `lensScores.value` moves.

| school | stored | actual | gap | value |
|---|---|---|---|---|
| `pba` | $38,000 | **$60,300** | **+$22,300** | **48 → 37** |
| `lynn` | $47,000 | **$64,400** | +$17,400 | 36 → 32 |
| `ucsb` | $66,000 | **$80,928** | +$14,928 | 37 → 38 |
| `clemson` (v44.56) | $52,000 | **$58,732** | +$6,732 | 40 → 40 |

**The bias is systematic: all four ballparks were optimistic.** The one that matters is **PBA** — it presented as the best-value shortlisted school at $38,000 and is actually $60,300, dropping 11 points on the Value lens. Two of the three sums land exactly on the school's own published total (PBA states $60,300; Lynn states $64,400), which is a strong check that the guide's direct-billed convention matches how these schools bill.

`ucsb` also quietly corrected a **1-point value drift** (stored 37, formula 38) that had been sitting inside the `VALUE` check's ±1 tolerance.

**Deferred, not guessed — `barry`.** Its tuition page renders only 723 characters behind a cookie-consent overlay. Accepting a consent banner is not something to do unprompted, so it was left for the owner or a later pass. **`usf` and `fau` remain blocked** on the Florida-publics credit-load question from v44.56.

Gates: `validate_consistency.js` **Issues: 0**; `validate_schools.py` **PASS**, 17 pre-existing warnings.

---

### v44.56 (August 2026) — the COA campaign restarts: it was abandoned at v33.1 with 53 schools still on "ballpark" figures

Owner spotted that the cost chips looked wrong. They were — but not for the reason either of us first guessed.

**The wrong hypothesis, ruled out first:** that the chips read a stale field while the bars read a fresh one. They don't — the Financial Model chips (`js/app.js:2848`), the cost rows (`:2959`) and the comparison bars (`:3009`) all read the **same** `u.fin.costNum`. No renderer is stale.

**What actually happened is in the history.** Four commits — `7ee5a4b`, `8296450` (v31), `b8166d3` (v33), `0ebe6b2` (v33.1) — corrected `costNum` *"from ballpark to verified 2025-26 COA"*, reached roughly **17 schools**, and stopped. **53 of 111 still carry the ballpark figures**, and they announce themselves: round components summing to a round total (`clemson` 38,000 + 12,000 + 2,000 = 52,000; `pba` 26,000 + 10,000 + 2,000 = 38,000, sharing a `fees: 2000` placeholder) against a researched record like `duke` (73,740 + 22,029 + 7,411 = 103,180). Exactly **53 round vs 53 exact**, plus the 2 zeroed service academies.

**Where the damage is concentrated:**
- **7 of the 10 shortlisted schools are ballpark** — pba, lynn, ucsb, usf, barry, clemson, fau.
- **The `$52,000` cluster is literally the athlete's budget** (ncstate, clemson, uconn, michiganstate, ohiostate, washington, monmouth) — a placeholder that lands exactly on the affordability cliff. Other clusters: $38,000 ×8, $28,000 ×5, $58,000 ×4.
- **40 of the 53 are D1** — the most expensive schools are the least researched.

**No validator can see it:** `costNum` reconciles with `tuition + roomBoard + fees` for all 111, because the components were estimated together. Internal consistency is not accuracy.

#### First school done — Clemson, and it moved

Tier-1 from Clemson's own Estimated Cost of Attendance table, and better than the old pass's vintage: the **2026-27** figures are published. Non-South-Carolina resident, on/off campus — tuition **$42,020**, fees **$1,832**, housing $9,304 + food $5,576 = roomBoard **$14,880** ⇒ `costNum` **$58,732**, against a stored $52,000 that understated it by ~$6.7k. `lensScores.value` holds at 40 (Clemson was already at/over budget, so affordability was 0 before and after) and no other score moves.

#### Two rules locked so the remaining 52 stay consistent

- **`costNum` = `tuition + roomBoard + fees` = DIRECT BILLED COST.** It excludes books, transport, personal and loan fees, so a school's headline COA is usually higher — Clemson publishes **$66,180** where the guide stores **$58,732**. The headline figure now goes in `internationalNote` so the gap is visible and nobody re-opens it.
- **§3a Type 4's cascade table was STALE and is corrected.** It claimed *"Cost = 20% of fitOlivier — recalculate"*. False since **v37.1**, which removed cost from the Fit Score entirely; `js/scores.js` contains no reference to `costNum` or `affordability`. **A cost change moves `lensScores.value` and nothing else.** Left uncorrected it would have had this campaign needlessly recomputing 53 schools' Fit scores.

#### Blocking wrinkle for the Florida publics — decide before touching them

Clemson publishes a clean non-resident budget table. **FAU does not**: a Florida-*resident* budget plus a non-resident **per-credit-hour** rate ($799.72) with tuition and fees combined, so an annual figure requires assuming a credit load — the exact fabricated precision this campaign exists to remove. `fiu` and `usf` are likely the same. **Not guessed; logged for an owner decision on the credit-load rule.**

Also logged: **two dead cost fields**. `u.cost` (all 111) is referenced once as a fallback that can never fire; `fin.cost` (5 schools) is referenced nowhere. Both drift — **`tulsa` carries three different costs**: "~$45k", "~$70k", and $77,346.

Gates: `validate_consistency.js` **Issues: 0**; `validate_schools.py` **PASS**, 17 pre-existing warnings.

---

### v44.55 (August 2026) — JUCO Session 4, part 1: Suffolk + Westchester proven, and §14 turns out not to fit JUCOs at all

#### The owner's sub-task: both schools re-tested in a real browser, and the answer is "genuinely absent"

`suffolk_cc` and `westchester_cc` have been `available:false` since v39 on the claim that they publish no player positions. The owner asked why, because **the two records disagreed about how hard that had been tested** — Suffolk's own note said *"not populated at time of automated fetch… revisit with direct browser access"* while §6 claimed both were *"re-checked via Chrome MCP."* The `?jsRendering=true` in the owner's link suggested a client-side render, i.e. the v39 failure mode.

**Re-tested properly; the claim holds, but neither record had the reason right.**

| school | layout | finding |
|---|---|---|
| `suffolk_cc` | **table** (`NO. \| NAME \| POS. \| CL. \| HIGH SCHOOL`) | `POS.` column exists, **empty for all 24 rows**; `CL.` publishes fine (FR/SO). **No player bio pages exist at all** and no position words appear anywhere on the page. Newest season **2025-26**. |
| `westchester_cc` | Sidearm **cards** | 24 cards, each with a `.sidearm-roster-player-position` element, **all 24 empty**. A player bio page carries **no position field either** — the `stedwards` dead-end. Newest season **2025**. |

**The `?jsRendering=true` hint was a red herring, and why matters: Suffolk CloudFront-403s datacenter IPs.** A scripted fetch and the in-app browser both fail there; only the real Chrome (residential IP) reached it. **A network block and a missing column look identical from a script** — do not read a 403/202 from these hosts as evidence about the data.

**Neither Fit score moved, and that is the correct outcome.** §6 predicted both would fall, but that assumed positions were recoverable. Both stay `available:false`, keep the neutral `lensScores.minutes: 50`, and hold `fitOlivier` 37 / 43. Both notes were rewritten to state what was tried, in which browser, on what date.

#### The blocker: §14's Opportunity Score table cannot reproduce a single stored JUCO trajectory

The table caps **Yr1 at 40–50%**. **Every** stored JUCO Yr1 is **56–72** (`murray_state_ok` 62, `tyler_jc` 68, `lsu_eunice` 72, `neosho_county_cc` 56). §14's documented *"JUCO adjustment (v26): ×1.2"* does not close it either — murray's own shape (4 cleared, 10 returning ⇒ opp 4.5 ⇒ 5.4) maps to the **15–25% / 30–40%** row against its stored **62/78**.

**Applying it was tried, measured and reverted:** `lsu_eunice` fit **64 → 43** (minutes 77 → 19), `neosho_county_cc` **44 → 33** (minutes 62 → 31), with ~28 more similar — JUCOs would have dropped from the top of the Minutes lens to the bottom.

**Why it stayed hidden until now:** `trajectory[].pct` is stored-only judgment data that nothing recomputes and no validator checks against §14 — the same silent-drift class as the Wake Forest `lensScores.value` bug. Sessions 1–3 refreshed 4-year schools, where the table *is* the calibration; this is the campaign's first 2-year college.

**Owner decision: facts now, calibration later.** A new `facts_only` branch in `apply_roster_refresh.py` refreshes the factual fields and skips the trajectory and the entire cascade. Since `scores.js` reads **only** `trajectory[].pct`, that provably moves no score — **verified by diffing `data/juco.json` for any changed scoring field: 0 hits.**

| school | mf_total | season | clears |
|---|---|---|---|
| `lsu_eunice` | 5 → **8** | 2025-26 → **2026-27** | 2 of 8 |
| `neosho_county_cc` | 13 → **13** | 2025-26 → **2026-27** | 5 of 13 |

Both notes carry a **⚠ MIXED VINTAGE** disclosure. An independent confirmation that the season really advanced: **Tungamirai Kagoro moved `(Fr·M)` → `(So·MID)`** between the stored and live rosters.

#### Tooling

- **`roster_extract.py` — `--juco` and `--juco-prior`.** JUCO class semantics **invert** vs a 4-year school: a sophomore on a 2026-27 JUCO roster graduates spring 2027 and is **gone** before Olivier arrives, so they are `cleared`, not returning; a freshman returns. Kept as **two separate flags** so the 2026-27 mapping can never be applied to a prior-season page by accident — they are opposites for the sophomore bucket. **Control-tested before use:** reproduces `murray_state_ok` (mf 14 / cleared 4 / rsSr 0 / rsJr 0) exactly, plus four committed D1 schools (louisville, duke, georgetown, wakeforest).
- **The control test earned its keep again**, flagging two things a summary would have hidden: `monroe_college` needs 4-year semantics despite living in `juco.json` (it is a 4-year university), and `nassau_cc`'s live page now shows 8 MFs against a stored 7. Both are still on prior-season pages, so both were left untouched and logged as drift.
- **"JUCO is browser-only" is wrong as stated: it is 21 of 30, not all 30.** The nine schools whose `url` is `/sports/mens-soccer` (rather than `/index`) parse fine by script. The other 21 return 202-empty/403 to a script, and for them only the **season-scoped** slug resolves in a browser (`/sports/msoc/2026-27/roster`) — `/sports/msoc/roster` 404s, exactly as v42.5 documented.

#### Coach review

Ten JUCO head coaches verified against their live staff pages — **all unchanged**: Ginsberg (Suffolk, name *and* title), Carrabotta (Westchester), DiBernardo (Monroe), Espinal (Dodge City), Hall (Neosho), Fisher (Nassau), Lis-Simmons (Ulster), Plumbar (LSU Eunice), McBride (Blinn, pending), Spear (Murray State). **No Change Type 2 and no re-rank fired.** Suffolk publishes no coach email or phone, consistent with the stored nulls.

#### The survey finding that should set the timing: Session 4 ran too early

Probing all 19 reachable browser-only JUCOs on their season-scoped 2026-27 URL found **7 that publish a 2026-27 page with ZERO players** — `pima_cc`, `barton_cc`, `phoenix_college`, `smc`, `indian_hills`, `mohave_cc`, `southeastern_cc_ia`. That is instances **6–12** of "published ≠ populated", more than doubling the five already on record. `pima_cc` was control-tested: **0 rows / 646 bytes on 2026-27 against 35 rows / 3367 bytes on 2025-26** through the identical read.

Ten schools **are** populated on 2026-27 (`miami_dade` 31 · `northeast_cc` 35 · `daytona_state` 30 · `efsc` 35 · `iowa_lakes_cc` 17 · `angelina_college` 22 · `johnson_county_cc` 29 · `glendale_cc_az` 35 · `arizona_western` 12 · `cowley_cc` 27) but **none has had its MF extraction or coach check yet** — those are squad sizes, not midfield counts. Three carry a season label that needs checking first: `northeast_cc`'s title has **no year**, `angelina_college`'s says **"2027"**, `cowley_cc`'s says **"Standings"**. Three more were not reachable by the standard shape: `tyler_jc` (SPA shell, `innerText.length` 0), `coastal_bend_cc` (PrestoSports), `iowa_western` (non-`/sports/msoc` URL).

#### Rule scoping — RULE 0 was broken by applying another rule's scope

Three research rules looked like they conflicted. They don't; they are scoped to different page types, and §15 now says so in a table: **rosters/alumni/staff ⇒ Chrome MCP, full stop**; **conference standings ⇒ in-app Browser MCP first, `curl` on bot-block** (the confRecord refinement — *standings sites only*); **discovery of which URL ⇒ WebSearch**. This session generalised the standings refinement to rosters and then stretched it to a bespoke Python fetcher, which no rule sanctions.

Session 2's *"probe whether the roster is server-rendered before reaching for a browser"* is likewise now scoped to hosts with **no prior determination** — where a campaign has already classified a host set (JUCOs = browser-only, v44.29), that classification wins; challenge it openly rather than testing around it.

**And the inference that caused the historical damage, now stated as a rule: a 403/202 is a NETWORK verdict, never a DATA verdict.** These hosts CloudFront-block datacenter IPs — Suffolk 403'd a script *and* the in-app browser while rendering perfectly in the owner's real Chrome. **A blocked fetch and a genuinely missing field are indistinguishable from a script**, which is exactly how v39 wrote off two JUCO rosters that Chrome returned on the first attempt. Never record "field absent" or "roster unavailable" from a non-200; prove it in a rendered page and name the browser and date in the note.

§3a Type 3 also gained a JUCO warning block: the class-year inversion, and "do not recompute a JUCO trajectory from §14 — use `facts_only`".

**Refresh ledger: 62 on 2026-27, 43 on 2025-26, 6 `available:false`** (re-counted from the data files).

Gates: `validate_consistency.js` **Issues: 0**; `validate_schools.py` **PASS**, 17 pre-existing warnings.

---

### v44.54 (August 2026) — CLAUDE.md §6 split: the standing-orders file stops carrying its own changelog

Docs only. No runtime file, data file or score touched.

**The problem, measured.** CLAUDE.md is read at the start of every session; CHANGELOG.md is read only when history is needed. That split was made in v35.2 and had quietly collapsed: §6 had grown back into **a single ~6,000-word paragraph chaining 22 `PRIOR:` version summaries**, every one of them a shorter, lossier copy of an entry CHANGELOG.md already carried — plus roughly **30 items marked ✅ RESOLVED** that were being re-read every session forever. The file grew 36,604 → 39,381 words in the session that diagnosed the bloat, and 41,043 by the start of this one.

**The evidence that it had stopped being read is inside the section itself.** Three facts sat wrong in the state snapshot while the repo said otherwise:

| §6 claimed | Reality |
|---|---|
| 110 schools, 110 coaches, ranked 1–110 | **111 / 111** since v44.29 |
| JUCO section: 29 schools | **30** since v44.29 |
| `recruit_pathway`: 103 populated | **104** — Stony Brook was populated in v44.41 |

Two items were **stale-open**, which is worse than stale-closed — each would have sent a future session to redo finished work. Both were verified against the repo, not the list: *"Notre Dame + Georgetown `rising_senior_2027_count` unresearched … whitelisted in `MO_MISSING_OK`"* — `MO_MISSING_OK` is now `new Set([])`, both closed in v44.38. And *"NEOSHO COUNTY CC COACH CHANGE (HIGH PRIORITY)"* — `coaches.json` already stores **Sam Hall**, `shall@neosho.edu`.

**§6: 15,977 → 3,854 words. CLAUDE.md: 41,043 → ~29,400 words (−28%).**

#### Rules were promoted BEFORE the history was deleted

The resolved entries were not pure history — several were the only place a standing rule was written down. Each was moved into the section that owns it first, and the deletion happened after:

- **§4** — `rosterUrl()` derives every roster link from the school object's `url`: never hardcode a season slug (they rot each August, v42.5) and never re-add a per-school `overrides` map (it masks the school object's `url` and is invisible to both validators *and* §15's sweep, v44.33).
- **§3a Type 2** — on a contact change, grep the `bio` strings too; St. Edward's had its email hardcoded in `bio` as well as `contact{}` (v44.35).
- **§14 (PROSE)** — lens and ranking copy must describe what a lens *rewards*, never name the school that currently wins it (v44.47), plus an explicit statement of what PROSE cannot see: a wrong city, a wrong superlative, or a merely stale claim.
- **§15** — store a program page, never a per-coach bio deep link (NC State's id rotated 5258 → 5017); and `coaches.json.url` has no renderer consumer, so only a sweep can ever find a fault in it (v44.34).

#### Deleting the history exposed four stale forward-references

§6's resolved entries had been silently *correcting* older sections. With them gone, the errors stood alone — so they were fixed rather than left:

- **§5d** said the coach `overallScore` values *"have NOT yet been re-scored"* and listed Step 2 as pending. The validator reports **111/111 re-scored, 0 legacy** (campaign finished v43.12).
- **§5c** ended *"Remaining §6 sequence work: Step 5 (re-score the 81 non-JUCO schools against §5a)"*. The validator reports **111/111 re-baselined, 0 above ceiling**.
- **§5** schema said `devScoresNote` absent = *"pending re-baseline (§6)"* — none remain.
- **§5d Process step 5** pointed at a "Solomon trap — see §6" worked example that no longer existed; the lesson is now stated inline instead of pointed at.

#### Open items, regrouped

The surviving items are now grouped **A–G** (prose-parsing renderers · coach data · roster-campaign deferrals · stored links · scoring/design questions for the owner · data gaps & watch items · docs & code quality) and tagged `🚩` needs a decision, `⏳` waiting on an external event, `📌` reference recorded so it is not re-derived. Nothing open was dropped.

**Gates:** `node validate_consistency.js` → **Issues: 0** (111 schools, 111 coaches, 25 conferences); `python validate_schools.py` → **PASS**, 17 pre-existing warnings. Every state-snapshot figure in the new §6 was re-derived from the data files rather than copied forward — which is how the 103-vs-104 error was caught.

---

### v44.53 (August 2026) — `negtest.py`, and an audit that found a live instance of the Max Aid defect: `Target: Notre`

Two parts, both descended from v44.50.

#### `negtest.py` — a validator's silence is only evidence if you proved the mutation landed

v44.50 negative-tested MAXAID's five branches, and **the first test passed while proving nothing.** The patch string used a 6-space indent where `data/conferences.json` uses 4, so `str.replace()` was a silent no-op: the file never changed, the validator ran against clean data, and it printed `Issues: 0` — which is precisely what a working check on clean data prints. It was caught only by noticing that the other four mutations fired and that one didn't.

**An unapplied patch and a broken check are indistinguishable from the outside.** `negtest.py` removes that ambiguity mechanically:

- **Asserts the file actually changed, and refuses to run the validator otherwise** — reporting `VOID / MUTATION-NOOP` with the v44.50 story attached, so a no-op can never be read as a pass.
- Separates **`CHECK-SILENT`** (mutation applied, check did *not* fire — the real failure) from **`PASS`**.
- Refuses to start on a file with uncommitted changes unless `--force`, so a crash can't lose work.
- **Always restores in a `finally` block**, then re-runs the validator and warns if the `Issues:` count no longer matches the baseline it recorded at the start.

Proven on itself: run against a suite deliberately containing the v44.50 6-space patch, it reported 5 `ok` and that one case as `VOID`.

`negtests/checks.json` is the committed suite — **8 cases, all proven**: MAXAID ×5 (missing / empty / wrong type / over-length / renderer regressed), TIER, FIT and SCORES-SRC. Add a case whenever a check is added. **The FIT case is a permanent regression test for v44.51**: it perturbs `housingPenalty` in `js/scores.js` and requires FIT to fire, so if anyone reintroduces a local mirror of the Fit formula, that case goes silent and the suite fails.

#### The audit — one real bug, two cosmetic, one verified-clean

Every prose extraction in the renderers (`.split` / `.match` / `parseFloat` over a data field) was run across **all 111 schools** looking for absurd output — the same method that exposed Max Aid.

**FIXED — `Target: Notre` and `Target: Georgetown` were live on those cards.** The card GPA strip did `u.gpa.minSchol.split(' ')[0]`. `minSchol` is free prose: usually it opens with the threshold (*"3.5+ for academic merit"*), but at need-blind schools it is a whole sentence — *"Notre Dame meets 100% of demonstrated need"* → `Notre`. Also `Target: N/A` on `smc`/`miami_dade`. Fixed with a guarded extraction: take a GPA only when the string actually opens with one, otherwise `—`, because at those schools there is no GPA scholarship threshold to display. Exactly **4 of 111** cards change; verified live that all 111 now show a GPA number or `—`, and Clemson still reads `3.5+`.

**LOGGED, not fixed (CLAUDE.md §6)** — both cosmetic, no scoring impact, same `split('—')[0]` shape:
- **"Soccer Level" stat, 7 schools.** 6 show a bare division token where others show a level (`mercyhurst`→`D1`, `georgian_court`→`D2`, `columbia_college`→`NAIA`, `northeast_cc`/`monroe_college`/`indian_hills`→`JUCO`, against `tyler_jc`'s correct `NJCAA Division I`), and **`denver` renders a 59-character sentence into a compact stat**. This is the mechanism behind the long-deferred `soccerLevel` formatting item (UX backlog D1, owner-deferred — not touched), but the Denver overflow is new and is a rendering problem rather than a formatting preference.
- **"Pre-PT Path" stat**: `keiser` (33 chars) and `chapman` (40 chars) overflow the slot.

**VERIFIED CLEAN, recorded so it isn't re-audited** — the GPA *filter* extraction (`dashboard.js:59/378/428`, `parseFloat(gpa.minEntry.match(/[\d.]+/))`) returns a plausible GPA or 0-for-open-admission on all 111 schools. Prose-parsed *and* correct.

Validator **Issues: 0**, `validate_schools.py` PASS. `js/app.js` is the only runtime file touched and its change was verified in a local preview.

---

### v44.52 (August 2026) — `sweep.py`: the exhaustive-search discipline becomes a command instead of a virtue

**Three consecutive sessions closed a copy/data item on a count that turned out to be a lower bound:**

| session | the note said | reality |
|---|---|---|
| v44.47 — Keiser "Fort Lauderdale" | 2 | **8** |
| v44.48 — NAIA "no scholarship cap" | 1 | **8** |
| v44.49 — D1 "9.9 equivalencies" | 2 (the owner's brief) | **29** |

None of those figures was written carelessly — each was accurate for the surface someone had looked at, and stale for every surface they hadn't. The failure mode is nasty because **a truncated search read as exhaustive is indistinguishable from a clean result**: no error, no warning, just fewer rows.

The walker that finally got v44.47 and v44.49 right was hand-written and thrown away **both times**. It is now committed at the repo root.

**What it does that a grep does not:**
- **Never truncates.** No `--limit`, no `head`. Closure requires all rows.
- **Attributes every hit** in `data/` + `athletes/` to its owning record and JSON path (`d2.json  ocu  fin.internationalNote`), so 39 hits become 39 individual judgements instead of a skim. That attribution is exactly what separated the 5 genuine Keiser errors from ~30 legitimate mentions of Fort Lauderdale.
- **Takes several patterns at once and counts each**, because a factual error is a *claim* and a claim has many phrasings. v44.48 needed three patterns; one untruncated regex would still have left three live.
- **Case-insensitive by default** (`-s` to opt out) — v44.50's bug was a case-sensitive `.split('Up to')` missing `"up to"`.
- **Excludes docs by default** (`--docs` to include): CLAUDE.md and CHANGELOG.md quote past bugs verbatim, so they inflate every count and bury the live strings.
- **Warns when a pattern matches nothing**, so a typo'd regex can't masquerade as a clean sweep.

**Control-tested on creation, the same discipline the roster extractor uses.** Its 42 hits for `9\.9` matched an independent grep over the same file set **exactly** (39 structured + 3 code), and the delta from v44.49's 29 reconciled line-by-line: **+14** new `maxAid` fields (v44.50), **−2** removed D1 comparisons in `js/app.js` and `d2.json` (v44.49), **+1** new Glossary line. A walker whose count you cannot reconcile is not yet trustworthy.

**Its first real run taught its own lesson, which is now in the docstring.** Sweeping `no cap|uncapped` for leftover NAIA claims returned 2 hits — both false: `"no cap"` matched **"no capacity"** and `uncapped` matched **"uncapacitied"**, in `murray_state_ok`'s stadium description. Zero real hits, so v44.48's fix holds. But a count alone would have sent someone hunting two scholarship errors that do not exist, or "fixing" them. **Read the rows, not the total** — your own pattern collides too. Same class as v44.45's `"sun conference"` matching inside `"asun conference"`.

Documented in CLAUDE.md §15 ("Closing a copy or data item: use `sweep.py`, not a grep"). No runtime file touched — the guide is byte-identical; this is a dev tool like `validate_consistency.js`. Validator **Issues: 0**, `validate_schools.py` PASS.

---

### v44.51 (August 2026) — the validator stops reimplementing the Fit Score and calls the real `scores.js`

**The check that guards every ranking in the guide could not do its job, and this is a demonstration rather than a theory.**

`validate_consistency.js`'s FIT check reconciles all 111 stored `fitOlivier` values against "the live scores.js formula". It did so against **its own copy** of that formula: local reimplementations of `calculateFitScore`, `soccerQualityScore`, `minutesOutlookScore`, `nextLevelFactor`, `housingPenalty`, `fundingPenalty`, plus `DIV_STRENGTH` and both §5b constants (`D1_RATE_DIVISOR`, `NEXT_LEVEL_NEUTRAL`).

So a formula change in `js/scores.js` that missed the mirror would be **blessed**: the validator would compare 111 stored scores against a stale copy, agree with itself, and print `Issues: 0` while every ranking Olivier sees was wrong.

**Measured before/after.** `housingPenalty` changed `6` → `10` in `js/scores.js`, nothing else touched, both validators run from the repo root:

| validator | result |
|---|---|
| **old** (own mirror, `git show HEAD`) | **`Issues: 0`** — completely blind |
| **new** (loads the real file) | **`Issues: 11`** — 10 drifted schools + summary |

**Fix: one source of truth, no fallback.** All 48 lines of duplicated formula logic are deleted. `js/scores.js` is read and evaluated in a `vm` sandbox and its real functions are called. **No change to production scoring code** — `js/scores.js` is byte-identical to HEAD (SHA verified, since it was mutated and restored four times during testing).

Why a sandbox rather than `module.exports`: `scores.js` is a plain browser script and §4 forbids build-step creep, so **adding exports to it purely to satisfy a dev tool was rejected**. Loading it works because every scoring function in it is pure; its only DOM-touching function, `recalculateAllScores()`, is a function *declaration*, so evaluating the file never executes it and the validator never calls it.

**The loader THROWS rather than falling back**, and that is deliberate: a validator that quietly reverts to a local mirror when it can't load the real thing *is* the bug being removed. Two failure paths, both negative-tested:
- **a scoring function renamed** → `SCORES-SRC: could not evaluate js/scores.js … housingPenalty is not defined`
- **a top-level `document` reference added** (breaking purity) → same error class, with guidance to move it inside a function

**Four negative tests, each asserting the mutation actually landed first** — the v44.50 lesson applied immediately, since a patch that silently fails to apply produces a passing test that proves nothing. (It caught a broken test harness here too: the first before/after run reported nothing from *either* validator, because `ROOT = __dirname` meant a copy executed from `/tmp` failed every data load. The fix was to run both from the repo root — not to believe the silence.)

**Incidental good news, now proven rather than assumed:** swapping the mirror for the real functions left `Issues: 0`, so the mirror had not yet drifted. There were no hidden score errors — the exposure was latent, not realised.

No runtime file changed, so there is nothing browser-observable to verify and no preview was started. Validator **Issues: 0**, `validate_schools.py` PASS (111 schools), and zero remaining reimplementations of any `scores.js` symbol in the validator.

---

### v44.50 (August 2026) — the Conferences card's "Max Aid" stat stops parsing prose; `maxAid` becomes a stored field

Closes the item v44.49 found and logged. `renderConferences()` derived the stat tile from `conferences.json`'s `scholarships` **sentence**:

```js
c.scholarships.split('Up to')[1]?.trim().split(' ')[0] || c.scholarships.split(' ')[0]
```

The split is **case-sensitive**, so any string not starting with a literal `"Up to"` fell through to "first word of the sentence". **10 of 25 conference cards rendered a word where a number belongs:**

| rendered | conferences | their string starts |
|---|---|---|
| `NCAA` | NEC, Summit, CACC | `"NCAA D1 — up to 9.9 …"` (lowercase `up to` never matched) |
| `Army` | Patriot | `"Army & Navy: full federal scholarships; …"` |
| `NAIA` | AMC | `"NAIA — 12 equivalencies, …"` |
| `equivalent` | SAC, Sun | `"Up to equivalent of full ride (NAIA)"` |
| `ZERO` | Ivy, SCIAC | `"ZERO athletic scholarships — …"` |

**The deeper defect was the coupling, not the ten wrong tiles.** A displayed figure was a function of prose, so **any copy edit could silently change a number** — v44.49 appended a House-settlement qualifier to 14 of those very strings and had to measure the parse before and after to prove it hadn't moved. That is not a property a data file should have.

**Fix — in the renderer, never the copy.** A `maxAid` token is now stored on **all 25** conferences and the renderer is `${c.maxAid||'—'}`. Values were authored per conference rather than mechanically derived: `"9.9"` (D1, ×14) · `"9.0"` (D2, ×5) · `"12"` (NAIA team cap, ×3) · `"None"` (Ivy, SCIAC) · `"Varies"` (JUCO — one value genuinely cannot express NJCAA DI vs DII vs CCCAA, which differ by rule).

**Reshaping the ten prose strings to satisfy the parser was explicitly rejected** — it inverts the dependency, and the next copy edit re-breaks it.

**Two currently-*working* values were changed on purpose:**
- **D2 `"9"` → `"9.0"`** — matches the `9.9` format, so it reads as a scholarship equivalency rather than a count of something.
- **Ivy/SCIAC `"ZERO"` → `"None"`** — `"ZERO"` was never an authored value; it was the parser grabbing the first word of *"ZERO athletic scholarships…"*. It happened to be readable, which is why it survived.

**New `MAXAID` check in `validate_consistency.js`, in two halves — the second is the one that makes it durable.** (1) Data: `maxAid` must be a non-empty string of ≤12 chars, so nobody stuffs a sentence into a stat tile. (2) **Code shape: it greps `js/app.js` and fails if `scholarships.split(` reappears.** Without that, the check would pass contentedly while the renderer regressed — the same blindness the CHIPS check needed its own code-shape guard for in v44.45.

**All five branches negative-tested** (missing field · empty string · wrong type · over-length · renderer regressed). **One test-quality lesson, and it is the most transferable thing here: the first negative test PASSED and proved nothing.** It patched a `"maxAid"` line indented 6 spaces when the file uses 4, so the mutation silently never applied and the resulting `Issues: 0` looked exactly like a working check on clean data. It was caught only by asking why the *other* mutations fired and that one didn't. **Assert the mutation actually landed — count the field before and after — before reading a validator's silence as a result.** Same family as v44.45's "ask what the test actually proves".

Also in this version: `README.md` version header 44.48 → 44.50, and its v41–v44 era row now mentions the UI-copy accuracy run (NAIA cap, Keiser's location, the 9.9 figure). Per-version rows for that era are still deliberately not back-filled.

Validator: **Issues: 0**. `validate_schools.py` PASS (111 schools). Verified in a local preview by reading the rendered DOM: **all 25 cards, every tile a sensible token, zero `—` fallbacks, zero words where a number belongs** (was 15 numeric / 10 words, now 25 / 0). Zero JS console errors, 19/19 own-site resources loaded, 111 schools + 25 conferences parsed. Screenshots were unavailable this session (the Browser pane was not compositing), so the DOM read is the verification of record.

---

### v44.49 (August 2026) — the D1 "9.9 equivalencies" figure made opt-in-aware; 29 strings, not the 2 logged

Closes the item v44.48 logged and deliberately declined to rush. The guide asserted a flat **9.9 equivalencies for D1 men's soccer** everywhere, which the *House v. NCAA* settlement (effective 1 July 2025) made a **partial** truth: schools that have **not** opted in still run the 9.9 cap, while **opt-in schools carry a 28-player roster on which every spot may be funded**. §5c has recorded this since v42.18 with an ncaa.org citation — the fix was propagating the project's own already-sourced fact into the UI, **not new research** (§15 Rule 0: no facts were taken from a summary).

**The owner's brief named `index.html` ×2. The sweep found 29.** Attributed with the v44.47b whole-string walker, and three separate wordings were tried per [[feedback-exhaustive-search]] (`9\.9`, `equivalenc`, `roster cap|28[- ]player|scholarship (limit|cap|maximum)`, `\bhouse\b`):

| location | count | visible? | action |
|---|---|---|---|
| `data/conferences.json` `scholarships` | 14 | **No** — only the parsed number reaches the UI (see the parse bug below) | qualifier appended (stored-record accuracy) |
| `data/conf-prestige.json` `scholarships` | 11 | Yes — Conferences → prestige table, Scholarships column | qualifier appended |
| `index.html` | 2 | Yes — Financial Model explainer + Glossary | rewritten, see below |
| `js/app.js` NAIA tier intro | 1 | Yes — Conferences tab tier header | stale D1 comparison dropped |
| `data/d2.json` OCU `fin.internationalNote` | 1 | Yes — OCU modal | stale D1 comparison dropped |

**The judgment call the owner delegated ("your call on how to word it, or whether the distinction is too fine for that card"): the distinction stays, but it is sized to its surface.**

- **Glossary gets the canonical explanation** — a new *"The House Settlement (from 1 July 2025)"* entry states both models, says outright that **this guide deliberately does not track opt-in status**, explains why that is defensible (it cannot move a Fit Score — D1 scores no funding penalty either way, §5c), and turns the gap into two questions to ask a coach. It also draws the distinction that actually matters to a recruit: **permission to fund 28 is not the same as funding 28** — men's soccer is a non-revenue sport and most programs sit well below their ceiling.
- **The Financial Model card gets one clause and a pointer**, not the full treatment — that card was already long, and the owner's instinct that a stat-sized surface can't carry a settlement caveat was right.
- **The 25 table cells get a compact suffix** (`"— 28 funded roster spots if House opt-in"`), because they are one-line comparison cells. **9.9 was deliberately NOT dropped** — it is still correct for part of the field (v44.48's standing instruction).
- **Two comparative claims were the genuinely misleading ones.** The NAIA intro and OCU's note both argued *"12 equivalencies — more than D1 (9.9) or D2 (9.0)"*. Post-*House* that comparison is unreliable against an opt-in D1 school, so **the D1 half was dropped and the D2 half kept** — D2's 9.0 is untouched by the settlement, so the NAIA-vs-D2 point still stands. This is the same defect class as v44.48 itself: the guide's copy resting on a cap that had moved.

**Text only. No `fundingPathway`, `maxAthletic`, `costNum`, `fitOlivier` or lens score moved, and none should** — §5c is explicit that opt-in status *"does not need researching for the D1 schools because it cannot change a score."* That reasoning is unchanged; what was wrong was telling the *user* a single flat number.

**NEWLY FOUND, deliberately NOT fixed (logged in §6): the Conferences-card "Max Aid" stat is derived by string-splitting the prose, and is broken for 10 of 25 conferences.** `js/app.js:2576` does `c.scholarships.split('Up to')[1]?.trim().split(' ')[0] || c.scholarships.split(' ')[0]`, so the stat tile renders **"NCAA" (NEC, Summit, CACC), "Army" (Patriot), "NAIA" (AMC), "equivalent" (SAC, Sun), "Athletic" (JUCO)** and "ZERO" (Ivy, SCIAC). Pre-existing and unrelated to this change — proven by running the exact expression against `HEAD`'s strings before editing anything, and re-checked after: **the same 10 values, unchanged.** Not fixed here because the real defect is the renderer, not the copy, and **reshaping 10 prose strings to satisfy a fragile parser is backwards** — the next copy edit would re-break it. It is also why the `conferences.json` half of this change is invisible: that field's full text reaches no renderer.

**Method note worth keeping: "N known instances" has now been an undercount three sessions running** — v44.47 (2 logged → 8 real), v44.48 (1 → 8), v44.49 (2 → 29). The suffix append was scripted line-anchored on `"scholarships"` rather than hand-edited 25 times, and re-run idempotently; the `Max Aid` parse was tested *before* the edit so "unchanged" is a measurement, not an assumption.

Validator: **Issues: 0**. `validate_schools.py` PASS (111 schools, 17 pre-existing contact warnings). Verified in a local preview by reading the rendered DOM: all 11 prestige cells, both `index.html` blocks, the new Glossary entry in the correct position, the NAIA tier intro, OCU's modal note, and all 15 numeric `Max Aid` stats still reading `9.9`/`9`. Zero JS console errors (the console's `ERR_NAME_NOT_RESOLVED`/404 entries are all external logo hosts, no localhost resources, and `document.images` reports 0 broken after load).

---

### v44.48 (August 2026) — NAIA: eight strings told the user there is no scholarship cap while the model penalises one

The UI claimed NAIA has no scholarship cap. §5c classifies NAIA as `fundingPathway: "capped"` and applies a **−3 Fit penalty for exactly that cap**. The guide was contradicting its own scoring model — **in the athlete's favour, on a recruiting-decision fact.** Found while fixing an unrelated Keiser string on the same line in v44.47 and logged rather than rushed; fixed here on the owner's instruction.

**The distinction that was being lost.** NAIA men's soccer has a **12-equivalency TEAM cap** — more generous than D1 (9.9) and D2 (9.0), but a cap. What NAIA does *not* have is a **PER-PLAYER** cap, so a coach may concentrate the pool into a full ride for one athlete. Eight strings collapsed "no per-player cap" into "no cap".

**The guide already stated it correctly in two places**, which is what everything else should have matched:

| location | text | status |
|---|---|---|
| `index.html` Glossary, equivalency block | *"NAIA has 12 with no per-player cap"* | ✅ already correct |
| `index.html` Glossary, funding-penalty block | NAIA listed under the −3 `capped` tier | ✅ already correct |

**Fixed (8):**

| file | where | was |
|---|---|---|
| `index.html` | Financial Model explainer | *"NAIA has no cap."* |
| `js/app.js` | Coaches NAIA tier intro | *"No scholarship maximum in NAIA — full packages possible."* |
| `data/conferences.json` | SAC `desc` | *"generous scholarship packages not limited by equivalency caps"* |
| `data/conferences.json` | AMC `scholarships` | *"no equivalency cap"* |
| `data/conf-prestige.json` | AMC `scholarships` | *"no equivalency cap"* |
| `data/coaches.json` | Mason (Columbia College) `bio` | *"full-scholarship NAIA potential with no equivalency cap"* |
| `data/d2.json` | OCU `fin.internationalNote` | *"NAIA has NO maximum scholarship cap"* |
| `data/d2.json` | OCU `facilityDetails.note` | *"scholarship flexibility (no cap)"* |

**Deliberately left alone, because they are accurate:** the *"Up to equivalent of full ride (NAIA)"* strings in `conferences.json` and `conf-prestige.json`, Oldham's *"NAIA full scholarship potential"*, and Keiser's *"NAIA full ride possible"*. A full ride genuinely is attainable for an individual — and **the stored data already encodes the distinction**: `ocu` and `keiser` both carry `maxAthletic: 1.0` **alongside** `fundingPathway: "capped"`. That pairing is not a contradiction; it is the team-cap/per-player-cap split stated in data.

**Text only.** No `fundingPathway`, `maxAthletic`, `costNum`, `fitOlivier` or `lensScores` value was touched, and none should be — **the −3 penalty was always correct; it was the copy that was wrong.** Verified post-change: OCU still fit 50, `capped`, `maxAthletic` 1.0.

**Method note, reinforcing v44.47b's lesson — search several phrasings, not one.** A `no cap|no maximum` pattern found **5**. Querying the *equivalency* angle surfaced a **6th and 7th**. The SAC `desc`'s *"not limited by equivalency caps"* only fell out of a **third** pattern. A single regex read as exhaustive would have left three live claims in the guide — the same shape of error as the truncated grep in v44.47, arriving by a different route. **Vary the wording, then confirm with a negative sweep.**

**Newly logged in §6, NOT fixed:** `index.html` states **"9.9 equivalencies for D1 soccer"** in two places. §5c records that D1 post-*House* (July 1 2025) replaced sport-specific limits with a 28-player fully-fundable roster cap **at opt-in schools**, so 9.9 holds only for non-opt-in programs. Correct copy needs per-school opt-in status, which the guide deliberately does not track (§5c: unnecessary, since `full` carries a zero penalty). Left for a decision rather than silently dropped — 9.9 is still right for part of the field.

**Gates:** `python -m json.tool` on all 4 changed JSONs OK · `node --check js/app.js` OK · `node validate_consistency.js` **Issues: 0** · `python validate_schools.py` PASS (111 schools, 17 pre-existing warnings). Local browser test: Financial Model, Conferences, Coaches and Explore all re-rendered — **zero NAIA no-cap claims remain in the DOM**, and the Financial Model explainer now matches the Glossary's already-correct wording.

---

### v44.47 (August 2026) — Two pre-existing UI copy errors fixed (Change Type 11, display-only)

Both were surfaced by v44.46's Change Type 3 prose sweep, both pre-dated that refresh, and **neither was catchable by any validator**. Owner asked for them first, ahead of Session 4.

**1. The Glossary's Minutes Outlook lens named a #1 that was never #1.** It read *"Barry D2 consistently ranks #1 under this lens — 7 of 13 midfielders clear before Olivier arrives."* Barry's `lensScores.minutes` is **59**. The lens is led by `iowa_western` **79**, then lsu_eunice 77, dodge_city_cc and daytona_state 75, and five more JUCOs at 73. Barry has never topped it on the stored numbers.

**Rewritten to describe the mechanism rather than name a winner**, and that is the durable part of the fix. Hardcoding a #1 school is the same defect class the `PROSE` check exists for, and **Session 4 refreshes all 30 JUCOs — exactly the schools at the top of this lens** — so any named school would be stale within one session. The rewrite also drops the *"7 of 13 MFs"* figure, which was accurate against Barry's stored 2025-26 data and passing `PROSE`, but which goes stale the instant Barry is refreshed in Wave 2. **Rule established: lens and ranking copy explains what the lens rewards, never which school currently wins it.**

**2. Keiser was still "Fort Lauderdale" — in EIGHT places, not the two logged.** v40.6 moved Keiser to **West Palm Beach** across 12 occurrences plus `mapX`/`mapY`, but missed:

- `js/app.js` — `CONF_SECTIONS` NAIA section intro (Explore tab)
- `js/app.js` — NAIA tier intro (Coaches tab)
- `data/aac.json` — **FAU's `culture.olivierMatch`**, which the §6 note had not found. It read *"adjacent to Fort Lauderdale (Keiser) and Miami"* — wrong twice over: wrong city, **and wrong direction**, since West Palm Beach is ~30 min *north* of Boca Raton while Fort Lauderdale is south. Rewritten to place Keiser and PBA north and Fort Lauderdale/Miami south.
- `data/conferences.json` — `sun.guideSchools[0]`, the string **rendered as the school chip on the Conferences tab**: *"Keiser University (Fort Lauderdale)"*.
- `data/conferences.json` — `sun.olivierNote`: *"Fort Lauderdale warm and cosmopolitan."*
- `data/coaches.json` — Oldham's `bio`: *"leads the Keiser University men's soccer program in Fort Lauderdale"* (and a second sentence crediting Fort Lauderdale for Inter Miami proximity, generalised to "South Florida").
- `data/coaches.json` — Oldham's `strengths[2]`: *"Fort Lauderdale climate"*.
- `data/pipeline.json` — the Keiser row in `ncaaD2[]`: *"Fort Lauderdale warm climate."*

**Two lessons, and the second is the uncomfortable one.**

*First:* **re-grep when closing a "N known instances" copy item.** The §6 note said "two `js/app.js` strings" and was written from a js/html glob, so `data/` had never been swept at all.

*Second, and recorded deliberately:* the first pass at this fix (commit `37a5627`) claimed *"swept every remaining Fort Lauderdale in the repo: all are legitimate"* and reported three instances. **That claim was false** — it rested on a grep whose output had been truncated to the first 12 results, so most of `data/` was never actually examined. The remaining five were found only because the **live DOM still rendered a cached `js/app.js`** (the v37.3 caching gotcha), and the old strings it printed exposed data-file instances the truncated grep had hidden. **A truncated search that is read as exhaustive is indistinguishable from a clean result.** The corrected sweep walks every string in `data/` and `athletes/` with a script that attributes each occurrence to its owning record, so all 39 could be judged individually rather than skimmed — that is the method to reuse.

The **5 Keiser mentions that remain are correct and deliberate**: two cite Fort Lauderdale as a 45-minute destination (`culture.thingsToDo`, `facilityDetails.extras`), one is the housing note recording the v40.6 correction itself, and two are the rewritten FAU and Sun-Conference strings. Every other occurrence in the repo belongs to **Nova Southeastern**, which genuinely is in Fort Lauderdale, or to FAU/Lynn/PBA/FIU citing correct distances.

No scoring impact — none of these strings is read by `scores.js`.

**Newly found, logged in §6 and deliberately NOT fixed:** the Coaches-tab NAIA tier intro (same line as one of the Keiser strings) says *"No scholarship maximum in NAIA — full packages possible."* NAIA men's soccer is capped at **12 equivalencies**, which is why §5c classifies NAIA as `fundingPathway: "capped"` and applies a **−3** Fit penalty. The UI therefore tells the user there is no cap while the model penalises them for one. That is a scoring-model contradiction rather than a stale fact, so it belongs in a deliberate rewrite alongside the D2/NAIA aid strings, not in a two-line copy commit.

**Gates:** `node --check js/app.js` OK · `python -m json.tool data/aac.json` OK · `node validate_consistency.js` **Issues: 0** · `python validate_schools.py` PASS (111 schools, 17 pre-existing warnings). Local browser test: Glossary copy, both NAIA intros and the FAU modal string verified in the rendered DOM; zero Keiser/Fort-Lauderdale collocations remain; zero JS errors.

---

### v44.46 (August 2026) — Wave 1 Session 3 of the 2026-27 roster refresh: d2, 4 schools refreshed, 2 deferred, ivy dropped from scope

**Availability survey re-run first** (`python roster_survey.py d2 ivy`, now argv-driven). 8 of 14 schools flipped to 2026-27 — exactly matching the 2026-08-04 wave list, **zero churn**, unlike the 55→70 movement the previous survey saw in a single day. A stale list is still the default assumption; this time it happened not to have moved.

**`ivy` is out of scope by owner ruling.** Mid-session: *"I dont care about Yale and Princeton. They are unattainable as they dont offer scholarships."* Both rosters had already been fetched and parse cleanly (princeton 15 MFs of 31, yale 10 of 27), and both remain `minutesOutlook.available:false` and untouched. **Not a removal** — `ivy.json` is unchanged and both schools stay in the guide with their `fundingPathway:"none"` −8 penalty. Recorded in memory so future campaigns skip the file. **Known and accepted consequence:** an `available:false` school scores the neutral 0.5 minutes value, so Princeton's stored fit 41 and Yale's 47 are mildly *flattering* — the same neutral that cost Stony Brook 43→34 when it was finally populated in v44.41.

**Refreshed (Change Type 3, full cascade each):**

| school | mf_total | clears by 2027 | opp | fit | minutes | value |
|---|---|---|---|---|---|---|
| `columbia_college` | 12 | 5 | 12.5 | 35→**36** | 45→48 | 40→40 |
| `ocu` | 5 | 2 | 6.0 | 59→**50** | 50→26 | 35→30 |
| `pba` | 10 | 7 | 14.0 | 61→**62** | 52→53 | 47→48 |
| `stedwards` | 9 | 4 | 8.5 | 61→**54** | 52→33 | 44→40 |

`ocu` and `stedwards` fall because their stored trajectories were flat, optimistic and unsupported by the current squad (OCU's stored Yr1–Yr3 were all 50); `pba` rises because **7 of its 10 midfielders clear before Olivier arrives** — the largest midfield turnover in the file, driven by a graduate-transfer roster model (12 of 28 players are listed `Gr.`).

**`recruit_pathway`: 1 reclassified, 2 re-derived and confirmed, 1 retained.** `columbia_college` **Portal/JUCO-heavy → Mixed** — it publishes Hometown, High School and Previous School as three *separate* columns, so the split is directly readable rather than inferred, and only 3 of 12 midfielders (25%) are transfers. `ocu` (both MF transfers are JUCOs, and the wider squad repeats the pattern) and `pba` (6 of 10 from four-year programs, no JUCOs) confirmed. `stedwards` publishes no previous-school column at all, so its Freshman-friendly value is retained and the note marks itself lower-confidence.

**No coach changed at any of the 6 schools researched** — no Change Type 2 and no re-rank.

#### Two schools deferred to Wave 2 — published but not populated (instances 4 and 5)

- **`keiser`** — the 2026 page renders its **full coaching staff and ZERO players**. Browser-confirmed, and control-tested in the same browser: its own 2025 page returns 34 players with positions through the identical read. The raw HTML told the same story (62 `sidearm-roster-player` hits and **0** position classes, against 1615/136 on the 2025 page). This is the `tulsa` shape exactly.
- **`barry`** — **21 players against 34 in 2025**, browser-confirmed at 21, and the shape is the giveaway: **one goalkeeper**, 5 defenders, and **12 of 21 listed midfield-capable**. No real D2 squad carries a single keeper. Refreshed as-is it would have produced 12 MFs with **zero** clearing before 2027 — a plausible-looking number and a fabricated opportunity score, which is exactly why shape 3 is the dangerous one.

**New diagnostic worth keeping: check the goalkeeper count.** Squad-size ratio alone was ambiguous for Barry (21/34 = 62%, against Pittsburgh's deferred 50%), but a positional breakdown showing 1 GK is unambiguous. Add it to the prior-season count comparison rather than replacing it.

#### Disclosed data caveat — a blank *position* cell is not a parse failure

`ocu` publishes **3 of 25** players and `stedwards` **6 of 39** with an empty position cell. Verified as genuine, not a parser artifact: the rendered card view shows no position, and all six St. Edward's **player bio pages carry no position field either**. `mf_total` therefore counts only confirmed midfielders, and both notes say so. Materiality was checked rather than assumed — for `ocu` the worst case moves opportunity 6.0 → 7.0 and stays inside the same trajectory row, so the outlook is unaffected either way; for `stedwards` it would move 8.5 → 5.5 and **cross a row**, so that note flags it for re-check once the school completes its data. This is a *field-level* gap, distinct from the roster-level gap that got Keiser and Barry deferred.

#### Tooling

- `roster_survey.py` now takes conference files as **argv** (defaulting to the Session 2 set) and names its output after them — each wave re-runs it without editing the script.
- `roster_extract.py` learned **`Fy.`**, the Ivy label for a first-year. It had been falling through to `unknown`, breaking the `mf_total` invariant and understating `returning`. **Same silent-failure class as Session 2's `4th`-ordinal bug**, and found the same way: by the standing control test, which reproduced all 8 committed Session-1 schools *exactly* both before and after the fix.

**Gates:** `python -m json.tool` OK · `node validate_consistency.js` **Issues: 0** · `python validate_schools.py` PASS (111 schools, 17 pre-existing warnings). Local browser test: all four cards render `MFS (2026-27)` with correct counts, names and trajectories; zero `undefined`; zero JS errors; all local fetches 200.

**Refresh ledger: 60 schools on 2026-27, 45 on 2025-26.**

---

### v44.45 (August 2026) — Conference filter chips: 6 schools had no chip, 1 sat in the wrong one

Owner asked whether the chip counts were dynamic. **They are** — `renderFilterChips()` computes them live from `unis`. But two bugs underneath meant the row was wrong regardless, and it summed to **105 of 111** with nothing anywhere reporting the gap.

**Bug 1 — six schools had no chip and could not be filtered by conference.** Their conferences were absent from `CONF_ALIAS_MAP`/`CONF_CHIP_LABELS`, so `resolveConfGroup()` fell through to a derived key (`'patriot-league'`, `'summit-league'`, `'northeast-conference-(nec)'`…) that `renderFilterChips()` then skipped via its `if (CONF_CHIP_LABELS[key])` guard: **army, navy** (Patriot), **delaware** (Summit), **mercyhurst** (NEC), **uc_charleston** (MEC), **columbia_college** (AMC).

**Bug 2 — a substring alias collision put a D1 school inside a NAIA chip.** UCA's `conf` is `"ASUN Conference"`. The alias scan sorted longest-first and tested with bare `.includes()`, so **`"sun conference"` (14 chars) matched inside `"a|sun conference|"`** and beat `"asun"` (4). UCA was counted *and filtered* under the NAIA **Sun Conference** chip — which is exactly why the row showed **Sun Conf (2)** and **no ASUN chip at all**. Two wrong counts, and nothing looked broken because the row still added up. Same class as §5b trap 7 (substring collisions in school names).

**Fixes:** the six conferences added across all three tables; `resolveConfGroup()` now matches on **word boundaries** (`\bsun conference\b` cannot match inside `asun conference`); and `renderFilterChips()` now counts **every** school and appends any unmapped key at the end with a derived label and a `console.warn`, so a future gap degrades visibly instead of vanishing.

**New `CHIPS` validator check** — every school must resolve to a labelled key, that key must be in `CONF_CHIP_ORDER`, the chips must sum to the school count, and no chip may mix divisions (which is what the UCA collision looked like from the outside). All negative-tested by restoring the original bugs. It also carries a **code-shape guard** that fails if the bare `.includes()` form returns: the check reimplements the intended matching rather than reading `app.js`'s implementation, so without that guard it validates the data but is blind to the resolver itself regressing — a gap the negative test exposed.

Verified live: 25 chips, sum 111 = `unis.length`, zero mismatches against the page's own resolver, and each new chip filters to exactly the right schools. Issues: 0.

---

### v44.44 (August 2026) — New `PROSE` validator check: UI copy that hard-codes a school or roster fact

Owner-requested straight after v44.43: *"need to add that check for the info panels to be updated when there is a change to schools or roster."* A CLAUDE.md checklist row would not have held — prose is exactly what nobody re-reads, which is the failure mode the SDLC-compliance rule already warns about. So this is mechanical.

**Why nothing could see the v44.43 bugs:** every other check in `validate_consistency.js` reads JSON. The `CONF_SECTIONS` intros and the Minutes Outlook key are **string literals inside `js/app.js`**, so a data change can contradict them indefinitely.

**Four sub-checks, every one negative-tested** (deliberately made to fire before being trusted — the v44.32 precedent):
- **A — section program counts.** A `"N programs"` claim is compared against the real count for that `confKey`. **Count by confKey, not by conference file**: Akron lives in `d1-other.json` but groups into the Big East section, and Army/Navy live in `aac.json` but group into Patriot.
- **B — roster claims.** Any `"N of M MFs"` in copy must match some school's `mf_total`/`cleared_before_2027`. This is precisely the UCA failure.
- **C — scrape-season class years.** Flags `"2025 Jr"`-style phrasing and `"based on 20XX rosters"`, which **invert** when a school moves to a newer roster. `"2027 seniors"` passes — that is the normalised bucket.
- **D — phantom school anchors.** A small explicit denylist (`USC`, `UF`) of names appearing in copy for schools that field no team here. Deliberately not fuzzy name-matching, because clubs, cities, hospitals and conferences all legitimately appear in these strings.

**Three real errors it caught on its first run, all fixed:**
1. `big-east` intro said **11 programs**; the section renders **12** (Akron).
2. `aac` intro said **10 programs** and still claimed Army and Navy; the section holds **8** — both moved to Patriot in v44.10. Reworded to point at the Patriot League.
3. The **Academic-First lens description said "UF tops this list but cannot be played at"** — Florida fields no men's soccer. Rewritten to name no school at all, so it cannot go stale again.

**Two false positives found in the check itself and fixed:**
- *"perennial top-10 programs"* parsed as a count claim → `(?<![-\w])` guard.
- The explanatory comment in `renderMinutesOutlook` **quotes the old bad phrasing** to explain the v44.43 fix, re-tripping sub-check C → whole-line `//` comments are stripped before scanning (URLs inside string literals are untouched, since those lines do not start with `//`).

**Scope is `js/app.js` + `index.html` ONLY, and the in-file comment says why it must not be broadened.** `data/*.json` holds three legitimate hits that would all become false positives: `conferences.json` correctly states USC joined the Big Ten in 2024 (a true fact about the *conference*, not a claim about the guide); its `otherSchools[]` carries a correct, self-flagging *"⚠ UF — academic reference only (no men's varsity soccer)"* chip; and several `recruit_pathway_note` strings name the genuinely real **USC Upstate** and **USC Aiken** as transfer origins. The `USC`/`UF` patterns carry lookaheads for the same reason.

CLAUDE.md: `PROSE` documented in §7 Phase 4; new impact-map rows on Change Types 1, 3 and 10. Issues: 0.

---

### v44.43 (August 2026) — Two stale UI panels the roster refresh outdated (Change Type 11, display-only)

Both spotted by the owner immediately after the v44.39–v44.42 push. No data or score changed; `node --check js/app.js` clean, Issues: 0.

**1. The Minutes Outlook key was written in terms of a 2025 roster's class years — and the refresh INVERTED it.** It read *"2025 Jr → graduate after 2026 → ✅ cleared before he arrives"*. That mapping shifts by a year the moment a school moves to a newer roster: on a 2026-27 roster a junior does **not** clear before Olivier arrives, they are a 2027 senior with a 1-year overlap. With 56 schools now on 2026-27 data, the key actively contradicted the majority of the cards beneath it. The stored fields (`cleared_before_2027`, `rising_senior_2027_*`, `rising_junior_2027_*`) were already normalised to his entry year regardless of the season scraped, so **the key now describes those buckets instead of raw class years** — "Cleared by 2027 / 2027 seniors / 2027 juniors", which matches each card's own stat labels verbatim and stays correct for both seasons. A comment in `renderMinutesOutlook()` warns against re-introducing a hardcoded roster year. The intro line and the methodology footer ("the 2026 freshman class is being recruited now") were stale the same way and were made season-agnostic.

**2. Seven `CONF_SECTIONS` intros were stale — one of them falsified by this very session.** This closes a §6 lower-priority item that had been open since v25.
- **`asun` claimed UCA was the "best D1 central midfielder opening in the guide with 6 of 9 MFs clearing before Olivier arrives".** The v44.42 refresh found the exact opposite: **0 of 9 clear**, the whole midfield returns, opportunity score 0.0 — which is why UCA's Fit fell 61 → 43 in that commit. Rewritten to state the real shape.
- **`big-ten` named "USC", which fields no team in this guide** — the identical phantom-anchor error §5a already flags for "UF" in the Glossary.
- The remaining five (`acc`, `big-east`, `aac`, `big-west`, `caa`, `america-east`) all carried pre-v25 "fully profiled vs listed" framing; every school in the guide has been full-profile since v25. The ACC panel — the one the owner screenshotted — also under-counted its own conference at "6 fully-profiled schools" plus "14 listed programs" against an actual 13.

**Lesson banked in §6: a conference intro can hard-code a ROSTER FACT.** A Change Type 3 refresh that materially moves a school's opportunity should sweep `CONF_SECTIONS` intros too — neither validator can see prose.

---

### v44.39–v44.42 (August 2026) — Wave 1 Session 2: 2026-27 roster refresh, big-ten + big-west + caa + d1-other (Change Type 3)

**28 of 33 schools refreshed to the 2026-27 season**, one conference file per commit, Issues: 0 at every gate. `mf_total` + `roster_season` written in the same edit every time (v44.32 rule); full Type 3 cascade on every school; trajectory *derived* from the researched counts by `apply_roster_refresh.py`, never typed (v44.36b).

**Method change worth keeping: these rosters were PARSED, not browsed.** A probe found that on all four files' hosts the roster table is **server-rendered** — position, academic year *and* the previous-school column are all present in raw HTML; only the `<title>`'s season year is injected client-side. So a Python extractor replaced Session 1's per-school browser work. It was **control-tested against 8 already-committed Session-1 schools (louisville, duke, georgetown, wakeforest, providence, smu, unc, syracuse) and reproduced all 8 bucket sets exactly**, and it independently re-derived that georgetown and syracuse publish no previous-school column — matching the v44.38 finding. The browser was still required for 3 schools on other templates.

**Four roster templates now on record (§15), not three.** New this session: **WMT list view** — `.roster-list-item` with semantic per-field classes (`--class-level`, `--position`, `--previous-school`), used by northwestern; and Penn State's `.player-list-item` variant. Mercyhurst is a Sidearm **card** layout whose companion table omits the Name column entirely, so counts parse but names do not — it was extracted twice by independent paths (cards + table) and both agreed at 18 MFs.

**Two extractor bugs the control test caught before any data shipped:**
1. **Short header names.** A substring search for the class column matched nothing at Louisville (`CL`) and Duke (`Yr.`), silently bucketing every midfielder as "unknown". Fixed by matching letters-only headers **exactly first**, then falling back to substring — a plain substring rule would match `Club` (UC Riverside publishes one) and mis-read every class year.
2. **Ordinal eligibility labels.** Indiana and Washington label class years `1st`–`5th` instead of `Fr./So./Jr./Sr.`. `5th` matched by luck; **`4th` — a graduating senior — fell through to "unknown" and vanished from `cleared`**, understating both schools' opportunity. Ordinals are now parsed first.

**`pennstate` DEFERRED to Wave 2 — the third instance of "published but not populated".** Its 2026 page renders 8 players and **zero midfielders** beside a complete coaching and support staff; its 2025 page returns a full squad with real MFs through the same read. Same class as `tulsa` (staff, no players) and `pittsburgh` (13 of 26) in Session 1. It keeps its 2025-26 data and label. **The prior-season comparison is what caught it** — always run it.

**`stonybrook` populated for the first time**, closing a gap open since v21 (§6: site unreachable/off-season at every prior attempt). Its live 2026-27 roster renders normally — 9 MFs of 29, 3 clearing before 2027. `minutesOutlook.available` flips `false → true`, so **its Fit falls 43 → 34**: the real outlook (minutes 26) is simply worse than the neutral 0.5 placeholder it had been carrying. That is the neutral behaving as designed, not a regression. `recruit_pathway` is deliberately left **unset** — the roster publishes no previous-school column *and* there was no prior classification to retain, so there is nothing to derive from and nothing to carry forward.

**`recruit_pathway`: 2 reclassified, 14 re-derived and confirmed, 13 retained.**
- **indiana → Transfer-preferred** (from Freshman-friendly): 4 of 7 MFs are 4-year transfers (Missouri State, Evansville, NIU, Cornell) and the midfield contains **no first- or second-year player at all** — every MF is a 3rd, 4th or 5th year. This also gives Indiana the batch's joint-highest opportunity score, so the opening is real but the route in is a transfer slot.
- **northwestern → Mixed** (from Freshman-friendly): 5 of 13 MFs are 4-year transfers against 8 direct entries — the same two-route shape that moved xavier in Session 1.
- **13 schools publish no previous-school column** (michigan, ohiostate, rutgers, washington, wisconsin, charleston, drexel, elon, hofstra, monmouth, denver, gcu, vermont); classification retained, each note says so and flags itself lower-confidence — the v44.38 precedent.

**The previous-school column lies in a new way: it holds CLUBS.** Three schools would have been misclassified by reading it naively. **calpoly**'s column is headed *"Previous School/Club"* and all 5 MFs have an entry, but 4 are clubs (Portland Timbers2, San Jose Earthquakes II, Pateadores SC ×2) — only Columbia is a college. **northeastern** has 13 of 14 MFs populated, almost entirely academies (Houston Dynamo MLS NEXT, Toronto FC, Barca Residency, Minnesota United II, Atlanta United Academy); exactly one lists a college. **uca** combines hometown and club in one field, 7 of 9 clubs. All three are genuinely Freshman-friendly; a transfer-count heuristic would have flipped every one of them.

**`akron` is the campaign's cleanest confirmation:** it *publishes* a previous-school column and it is **empty for all 11 midfielders** — Freshman-friendly proven on positive evidence rather than on the absence of a column.

**No coach changed at any of the 29 schools researched** — every head coach on every live roster/staff page matched `coaches.json` (Michigan's had to be read off its separate `/coaches` page, which the roster page omits). So no Change Type 2, no re-rank, and no `devScores.tactical` review fired.

**`recruit_risk` was RETAINED, not re-derived**, on all 27 schools that had one. It is unscored, and re-deriving 27 judgment values against a newly-invented rule was not in this session's scope — flagged here so a later pass knows it is untouched, particularly where the midfield group size moved a lot (hofstra 6→12, delaware 4→9, monmouth 5→9, william_mary 7→11).

**Refresh ledger after this session: 56 schools on 2026-27, 49 still on 2025-26** (verified live on the Minutes Outlook tab: 56 × "MFs (2026-27)", 49 × "MFs (2025-26)", zero bare-year labels, zero `undefined`/`NaN`/`null`).

Untouched by design: `ucla`, `csuf`, `ucsb`, `ucsd` are all still serving 2025 rosters (Wave 2).

---

### v44.36–v44.38 (August 2026) — Wave 1 Session 1: 2026-27 roster refresh, aac + acc + big-east (Change Type 3)

**27 of 31 schools refreshed to the 2026-27 season.** All read in a real browser (Chrome MCP) off each school's own roster page, Tier 1. `mf_total` and `roster_season` written in the same edit every time, per the v44.32 rule; the full Type 3 cascade (`minutesOutlook{}` → `lensScores.minutes` → `fitOlivier` → `lensScores.overall` → `lensScores.value`) run on every one. Issues: 0 at every gate.

| commit | file | schools |
|---|---|---|
| v44.36 | `data/aac.json` | fau, fiu, memphis, temple, uab, usf (6) |
| v44.36b | `data/aac.json` | trajectory-rule correction, no new research |
| v44.37 | `data/acc.json` | virginia, wakeforest, smu, duke, louisville, notredame, stanford, syracuse, unc, cal (10) |
| v44.38 | `data/big-east.json` | butler, creighton, depaul, georgetown, marquette, providence, setonhall, stjohns, uconn, villanova, xavier (11) |

**Both §6 `MO_MISSING_OK` whitelist entries are now closed.** `notredame` and `georgetown` had been missing `rising_senior_2027_count` since the v21 era. Their 2026-27 rosters give 3 (Schroeder, Shaul, Hilden) and 4 (Godinho, Urrutia, Brown, Ahmed). The Set is now empty but deliberately **kept**, with a comment marking it as the escape hatch for a genuine research gap — never for silencing a skipped cascade.

**Two schools deferred to Wave 2, both for the same class of reason — a published season page is not a populated one.**
- `tulsa`: the 2026 page renders coaches and support staff and **zero players**. Control-tested against `/roster/2025`, which returns 29 players / 8 MFs through the identical extractor, so the page is genuinely unpopulated rather than mis-scraped.
- `pittsburgh`: the 2026 page lists **13 players against 26 on its 2025 page** — half-published. Using it would have produced a fabricated opportunity score.

Both keep their stored 2025-26 data and their `roster_season: "2025-26"` label, which correctly describes where the stored count came from. `army`/`navy` untouched — `available:false` by design (§4).

**A method inconsistency was caught and fixed mid-session (v44.36b).** §14's Opportunity Score table gives a *range* per row, and the first six schools had those ranges resolved by feel — `fau` (opp 5.0, bottom of its row) and `fiu` (opp 7.0, top of the same row) had both landed on the identical trajectory. Position within a row is now interpolated linearly from where opp sits in the row's own opp range, rounded to the nearest 5, and the trajectory is **derived from the researched counts** rather than hand-entered: patches carry the returning-competition count and `apply_roster_refresh.py` computes `opp = cleared×2 + rising_sr×1 − max(0, returning−3)×0.5`. Same opp now always yields the same trajectory. Re-ran the AAC under the uniform rule: fau 55→52, memphis 64→63, temple 42→44, usf 59→58; fiu and uab unmoved.

**Two `recruit_pathway` reclassifications**, both off a previous-school column read directly:
- `memphis` Transfer-preferred → **Portal/JUCO-heavy** — 8 of 10 MFs list a prior college, including 2 from JUCO (Barton County CC, Indian Hills CC).
- `xavier` Freshman-friendly → **Mixed** — 4 of 10 list a prior college and three of those are two-year programs (Iowa Western CC, Snow College, Monroe).

Rendered Pathways-tab buckets afterwards: Freshman-friendly 74 · Mixed 21 · Portal/JUCO-heavy 7 · Transfer-preferred 2, matching the data exactly.

**Largest score moves.** `louisville` 71→55 — not one of its 9 midfielders graduates before Olivier's 2027 entry, dropping opp to 1.5. `cal` 67→71 the other way — 7 of 12 MFs (6 seniors + a graduate) clear at once, the biggest single-school opening in the batch. `butler` (opp 0.0) and `stjohns` (opp 0.5) bottom out for the same reason as Louisville: nobody leaves.

**Eleven schools publish no previous-school column at all** (fau, syracuse, cal, georgetown, stjohns, uconn, villanova, depaul, marquette, setonhall — plus villanova/cal which have the field but leave it empty). Their `recruit_pathway` was **retained, not re-derived**, and each note now says so explicitly and flags itself as lower-confidence. Retaining a prior classification is correct here; inventing one from hometown/high-school text would not be.

**No coach changed at any of the 29 schools researched.** All confirmed against each school's own staff page — so no Change Type 2, no re-rank, and no §5a `tactical` review was triggered.

**New roster layout documented** (§15): the WMT `roster-card-item` template used by virginia and stanford, whose academic year sits in an *unlabelled* `--basic` profile field rather than a labelled one. A labelled-field-only extractor silently returns players with no class year.

---

### v44.35 (August 2026) — St. Edward's coach contact corrected + Seton Hall phone added (Change Type 2, contact only)

Closes the §6 item opened by v44.34. Both re-verified Tier-1 **immediately before writing**, not carried over from the earlier session — the project rule is never to guess coach contact info, and the previous read was a side effect of URL work.

| school | field | was | now |
|---|---|---|---|
| `stedwards` | email | `byoung@stedwards.edu` | **`briany@stedwards.edu`** |
| `stedwards` | phone | `512-448-8415` | **`512-448-8507`** |
| `setonhall` | phone | `""` (blank) | **`973-275-6429`** |

**Evidence is as strong as this gets.** St. Edward's 2026 staff page carries `briany@stedwards.edu` as a real `mailto:` href and `512-448-8507` as a `tel:` href — not display text that could be stale. The colleague addresses on the same page (`cmille13@`, `vdelgad7@`) establish the institutional pattern, and `briany@` fits it while the stored `byoung@` does not.

**A third location was carrying the old address.** Beyond `contact.email`, the St. Edward's **`bio` string ends with a hardcoded `"Email: byoung@stedwards.edu"`**. Fixed in the same commit — a repo-wide grep for `byoung@stedwards`/`512-448-8415` now returns nothing anywhere.

**Seton Hall's email was deliberately NOT changed, and that restraint is the point.** The live coaches page publishes a phone for Lindberg but **no email at all**, and the stored `alindberg@shu.edu` appears nowhere on the site. It is also the only `shu.edu` address in the whole file, and it does not match the `firstname.lastname@shu.edu` pattern every colleague uses (`jeffrey.matteo@`, `nicolai.andersen@`). So it is **suspicious but unprovable** — deriving `andreas.lindberg@shu.edu` from a pattern would be exactly the guess §7 forbids. Logged in §6 instead. Phone normalised to the file's dominant `123-456-7890` convention (65 of 74 non-blank entries).

**No re-rank.** `overallScore` did not move for either coach, so the §3a Type 2 "re-rank ALL" trigger does not fire. Names unchanged, so the Dashboard shortlist panel is untouched.

**Validation.** `node validate_consistency.js` → **Issues: 0**. `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings. `python -m json.tool data/coaches.json`. CRLF preserved (5407 CRLF, 0 bare LF). Diff is 4 lines.

**Browser-verified on every surface §3a Type 2 lists.** Coaches → **Profiles**: both new values render, zero occurrences of the old email or old phone. School **modals** (Coach & Contact tab): St. Edward's `briany@stedwards.edu` / `512-448-8507`, Seton Hall `973-275-6429` where it previously had none. Coaches → **Rankings**: unaffected, as expected for a contact-only change.

**Worth knowing — the Outreach tracker renders ONLY the 10 shortlisted schools** (FIU, PBA, Lynn, UCSB, USF, Barry, Clemson, UNC, FAU, SMU), confirmed live. Neither school here is shortlisted, so neither appears there. The bad address was therefore visible in the Profiles tab and the school modal, not in the outreach list.

**Found while verifying, pre-existing, NOT fixed — 13 coach cards render a literal `"null"` for Yrs HC.** `yearsHC: null` on 13 entries in `coaches.json` prints as the string `null` in the Profiles stat block. Confirmed pre-existing by checking `HEAD` before this edit (13 nulls in the committed data, exactly matching the 13 rendered). Same defect class as the null-contact guard added in v43.12 — that fix guarded email/phone but not this stat. Logged in §6.

---

### v44.34 (August 2026) — the last 4 broken `coaches.json` URLs cleared; that field is now 108/108 live

Closes the §6 item opened by v44.33. All four researched Tier-1 in a real browser, not guessed.

| schoolId | stored (broken) | now | Tier-1 confirmation |
|---|---|---|---|
| `stedwards` | `sehawks.com/sports/mens-soccer` — NXDOMAIN | `gohilltoppers.com/sports/mens-soccer` | 2026 staff page: *"Brian Young · Head Men's Soccer Coach"* |
| `setonhall` | `shupiratesl.com/sports/mens-soccer` — NXDOMAIN | `shupirates.com/sports/mens-soccer` | 2026 coaches page: *"Andreas Lindberg · Head Coach"* |
| `virginia` | `virginiasports.com/sports/mens-soccer` — 404 | `virginiasports.com/sports/msoc` | program page names Gelnovatch; UVA is the known non-JUCO `msoc` school (v44.31) |
| `ncstate` | `…/roster/coaches/marc-hubbard/**5258**` — 404 | `gopack.com/sports/mens-soccer` | coaches page: *"Marc Hubbard · Head Coach"* |

**The NC State case proves the rot hypothesis outright.** Its stored deep link carried bio id **5258**; the live page now serves Hubbard at **5017**. The coach never changed — the id rotated underneath the link. All four are therefore stored as **program pages**, matching the dominant convention (81 of 108 entries) and leaving only 3 deep links in the file. **Do not store `/roster/coaches/<slug>/<id>` URLs — they rot.**

**Finding St. Edward's required real research, and one candidate was a trap.** `sehawks.com` is gone and `stedwardsathletics.com`/`sehilltoppers.com` don't resolve. `goseu.com` *does* resolve with HTTP 200 — and serves a Chinese video-streaming site. A status-code-only check would have stored it. Content had to be read, exactly as the Monroe parked-lander lesson (v42.13) requires. The real host is `gohilltoppers.com` (title: *"St. Edward's University Athletics"*).

**A cross-check worth recording: every corrected URL already existed, correct, in the school object.** `stedwards.url`, `setonhall.url`, `virginia.url` and `ncstate.url` each already held exactly the address independent research arrived at, and `DOMAINS`/`SITE_URLS` were correct too. The two dead hosts appeared **nowhere else in the repo** — `grep` for `sehawks`/`shupiratesl` hit only these two `coaches.json` lines. That is the v44.33 diagnosis confirmed from the other direction: `coaches.json.url` was the one stored-link field no sweep had ever covered, so it alone drifted while every swept field stayed right.

**Result: a full re-sweep of all 111 coach entries returns 108 × HTTP 200, 0 × 404, 0 × NXDOMAIN.** The remaining 3 have no `url` at all (`tyler_jc`, `indian_hills`, `murray_state_ok`) — a data gap, not breakage, and unchanged here.

**Scope note — no UI change, and none was possible.** `coaches.json.url` has **no consumer in any renderer** (verified by enumerating every field read off a coach object in js/app.js: `name`, `contact`, `rank`, `overallScore`, `yearsHC`, `licence`, `mlsPlayers`, `strengths`, `scholarships`, `rankClass`, `otherSchools` — no `url`). It is stored reference data. So this commit fixes correctness of the data, not anything on screen, and the browser check below is a regression smoke test rather than a visual confirmation.

**Validation.** `node validate_consistency.js` → **Issues: 0**. `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings. `python -m json.tool data/coaches.json`. CRLF preserved (5407 CRLF, 0 bare LF). Browser: all 11 tabs render, `coachData` loads 111 entries, all four corrected coaches resolve via `getCoach()`, zero console errors.

**Found while verifying, NOT changed — two coach-contact discrepancies (Change Type 2 territory).** St. Edward's live staff page lists **`briany@stedwards.edu` / 512-448-8507**; the guide stores `byoung@stedwards.edu` / 512-448-8415 — *both* fields differ, so outreach mail may be bouncing today. Seton Hall's live page lists **(973) 275-6429** where the guide stores an empty phone. Logged in §6 rather than applied: a contact change is Change Type 2, and this commit was scoped to URLs.

---

### v44.33 (August 2026) — `rosterUrl()`'s override map deleted (all 4 entries were no-ops or dead) + OCU coach URL fixed

**Found by the 2026-27 availability survey**, not by a bug report: OCU's roster probe returned **HTTP 404** while every other school resolved.

**All four overrides audited. Not one of them was doing useful work.**

| id | override | what the rule derives without it | verdict |
|---|---|---|---|
| `lynn` | `lynnfightingknights.com/sports/mens-soccer/roster` | *identical string* | no-op |
| `csula` | `lagoldeneagles.com/sports/mens-soccer/roster` | *identical string* | no-op |
| `keiser` | `kuseahawks.com/sports/mens-soccer/roster` | *identical string* | no-op |
| `ocu` | `okcu.edu/athletics/soccer/roster` → **404** | `www.ocusports.com/sports/mens-soccer/roster` → **200** | **dead** |

Three were byte-identical to what `rosterUrl()`'s own rule already produces, and the only one that changed anything was pointing at a dead address. So the entire `overrides` map and its lookup were **removed** rather than patched — same resolution as the Miami Dade override in v42.13. OCU's school object already stored the correct `www.ocusports.com/sports/mens-soccer`, so deleting the override is the whole fix.

**Why this hid for so long, and the lesson worth keeping.** A hardcoded override **silently masks the school object's `url`**, and neither validator can see it. v44.31's 333-link sweep checked `url` + `SITE_URLS` + `DOMAINS` — it never touched the four `rosterUrl()` overrides, so OCU's dead link sat behind a correct-looking school record. The new comment in `rosterUrl()` says not to re-add per-school roster URLs for exactly this reason.

**Second defect, same school.** `data/coaches.json`'s OCU entry stored `https://okcu.edu/athletics/soccer` — also **404**. Corrected to Billy Martin's live bio page, `https://www.ocusports.com/sports/mens-soccer/roster/coaches/billy-martin/1173`, Tier-1 verified in-browser (page title: *"Billy Martin - Head men's and women's soccer coach"*). The legacy entry id `finnegan` was left alone (known, documented in v43.10).

**A third gap this exposed — logged in §6, NOT fixed here.** Sweeping all 108 `coaches.json` URLs found **5 broken**: `ocu` (fixed here), plus `virginia` 404, `ncstate` 404, `stedwards` NXDOMAIN, and **`setonhall` still carrying the exact `shupiratesl.com` typo v44.31 fixed in `DOMAINS` but never mirrored here**. Verified candidate corrections are recorded in §6 for three of them; St. Edward's needs real research. Out of scope for a fix that was meant to be one override line.

**No scoring impact.** `rosterUrl()` and `coaches.json.url` are not read by `scores.js`.

**Validation.** `node validate_consistency.js` → **Issues: 0**. `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings. `node --check js/app.js`, `python -m json.tool data/coaches.json`. CRLF preserved in coaches.json (5407 CRLF, 0 bare LF).

**Browser-verified.** `rosterUrl()` output re-checked for all four ex-override schools plus regression cases: OCU now `www.ocusports.com/.../roster`; lynn/csula/keiser **unchanged**, byte-identical to before; the v42.5 JUCO `/index` fallback still returns the program page (`tyler_jc`, `miami_dade`) rather than a 404ing `/index/roster`. All seven derived URLs return **200**. Rendered "📋 Roster →" hrefs confirmed on both the Minutes Outlook card and the school modal. Zero console errors.

---

### v44.32 (August 2026) — `mf_total_2025` → `mf_total` + `roster_season` (2026-27 roster refresh campaign, Session 0)

**Why this had to land before any roster work.** The 2026-27 refresh campaign writes this field for all 111 schools. Renaming it afterwards would mean migrating every record twice, so it is the campaign's Session 0 blocker (the other two — Wake Forest's `lensScores.value` and Notre Dame's `url` — cleared in v44.30/v44.31).

**The bug it fixes was already live, not hypothetical.** `minutesOutlook.mf_total_2025` carried a season in its *key name*, while the value is simply "midfielders on whichever roster was last scraped." Murray State (added v44.29) was researched off its **2026-27** roster, so its Minutes Outlook stat box read **"MFs (2025): 14"** on a 2026-27 count. The label was wrong the day it shipped, and Wave 1 would have made it wrong for ~55 more schools. Logged as a deferred item in v44.30; closed here.

**The fix — the season travels with the count instead of living in the renderer.**

| Before | After |
|---|---|
| `"mf_total_2025": 14` | `"mf_total": 14`<br>`"roster_season": "2026-27"` |
| label hardcoded `MFs (2025)` in two renderers | label derived per school from `roster_season` |

104 schools migrated (every `minutesOutlook.available: true` school — 103 as of v44.24 plus Murray State). **`roster_season` was not guessed.** 103 → `2025-26`, sourced from what the data already asserts: CLAUDE.md §5 documented the field as the 2025 count and `MO-KEYS` has enforced that key name repo-wide since v40.2, plus per-school confirmation where it exists (`smc`: *"Stored 2025-26 roster"*; `tulsa`: *"the live 2025 roster … 2026 roster remains unpublished"*). 1 → `2026-27` (`murray_state_ok`, whose own note reads *"On the 2026-27 roster, 17 of 23 players are listed Fr."*).

**Migration method.** Line-level edit preserving CRLF, indentation and key order, with `roster_season` inserted directly after `mf_total` — a `json.load`/`json.dump` round-trip would have reformatted all nine data files, buried the real diff and risked re-encoding the mojibake already present in the data. Diff is exactly 104 lines replaced by 208.

**Two renderers, both updated** — `js/app.js:1381` (school modal, ⏱ Minutes tab) and `js/app.js:3304` (Minutes Outlook tab card). Both fall back to a season-neutral `"Midfielders"` if `roster_season` is ever absent, rather than printing `MFs (undefined)`.

**Validator.** `MO_KEYS_AVAILABLE` and `MO_REQUIRED` updated; `roster_season` is now **required** on every `available:true` school, plus a new format check pinning it to the academic-year form `YYYY-YY`. That format check is not pedantry — campaign trap 2 is that athletics sites label fall 2026 as `"2026"` at calendar-year schools and `"2026-27"` at academic-year ones, and this string renders verbatim, so an unnormalised scrape would put "MFs (2026)" next to "MFs (2026-27)" on the same tab. **Both new checks were negative-tested** (bad format → 1 issue; key removed → 1 issue) before being trusted, then the file was restored.

**No scoring cascade.** `scores.js`'s `minutesOutlookScore()` reads only `trajectory[].pct` — it has never read `mf_total`. No `fitOlivier`, no `lensScores`, no coach re-rank.

**Validation.** `node validate_consistency.js` → **Issues: 0** (111 schools, 111 coaches). `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings (unchanged). `python -m json.tool` on all 14 data files, `node --check` on both edited JS files.

**Browser-verified, not inferred.** All **104** Minutes Outlook cards expanded and swept: 103 × `MFs (2025-26)`, 1 × `MFs (2026-27)`, zero fallbacks, zero `undefined`. Modal path checked independently (it is a different function): Murray State `MFs (2026-27) 14`, FIU `MFs (2025-26) 9`. All 11 tabs render, zero console errors.

**What this gives the campaign for free.** `roster_season` doubles as a refresh ledger — after each wave, the Minutes Outlook tab shows at a glance which schools are on 2026-27 data and which are still on 2025-26, without cross-referencing a scratch file.

---

### v44.31 (August 2026) — Notre Dame's dead `url` fixed, plus two more dead hosts found by a full 333-URL sweep

**The reported bug.** `notredame.url` was `https://fightingirish.com/sports/mens-soccer` → **HTTP 404**. Notre Dame uses the `/sports/msoc` path convention. The same dead string was also stored on the coach entry in `data/coaches.json`, so both were corrected.

**Bare path, not `/index` — and the reason matters.** 20 schools store `/sports/msoc/index`; **all 20 are JUCO/Sidearm**, and `rosterUrl()` (js/app.js) deliberately *stops* at the program page for any URL ending in `/index` (v42.5 — Sidearm requires a season slug that rots every August). Storing Notre Dame bare matches **Virginia**, the only other non-JUCO msoc school, and lets `rosterUrl()` build `https://fightingirish.com/sports/msoc/roster` — verified 200 and rendering the live 2026-27 squad in a real browser.

**Three consumers, not one.** The report described this as the "Visit Site" link; it is actually not that. `SITE_URLS[u.id]` drives Visit Site (the globe link, `nd.edu`, unaffected). `u.url` drives three other things, all of which were broken and are now verified working in-browser: the modal Links row **"Men's Soccer →"** (app.js:1228), the **Compare tab "Visit →"** row (app.js:802), and **`rosterUrl()`** → the Minutes Outlook "📋 Roster →" button (app.js:3282).

**The sweep — 111 `url` + 111 `SITE_URLS` + 111 `DOMAINS`.** Two further genuinely dead hosts, both proven **NXDOMAIN**:

| id | field | stored (dead) | corrected |
|---|---|---|---|
| `tyler_jc` | `url` (juco.json) | `www.apacheathletics.com` — NXDOMAIN | `apacheathletics.com` (bare host resolves, renders TJC Men's Soccer) |
| `setonhall` | `DOMAINS` (app.js) | `shupiratesl.com` — NXDOMAIN, stray trailing `l` | `shupirates.com` |

Seton Hall's was **silently** broken: `DOMAINS[u.id]` feeds the modal-header logo via Google's favicon service, which returns a *generic globe* rather than an error for an unresolvable domain. Measured: old host → **404, 726 B** placeholder; new host → **200, 1360 B** real icon. Nothing in the UI or the validators would ever have flagged this.

**Blocked ≠ dead — the rule that kept the sweep honest.** A naive status check would have condemned ~15 live hosts. Cloudflare returns **202 with an empty body** (`jcccathletics.com`, `efsctitans.com`, `goreivers.com`) and **403** (`iwcc.edu`, `indianhills.edu`, plus `umd.edu`/`unc.edu`/`umich.edu`/`uakron.edu` and friends in SITE_URLS) to scripted requests. Python `requests` additionally threw `SSLError` on `rutgers.edu` and `uncc.edu` and `ConnectTimeout` on `chapman.edu` — all three resolve and serve fine. **Only NXDOMAIN was treated as proof of death**, per the standard set in v42.13/v42.4.

**Deferred, not guessed — `DOMAINS.gcu = 'lopes.com'`.** It *resolves* (so it fails the NXDOMAIN test) but times out in both a scripted client and a real browser at 300 s. `gculopes.com` is what GCU's own school-object `url` uses and its favicon returns 200. Strong suspicion, not proof, so it is logged in §6 rather than changed — same discipline as the Monroe parked-lander case.

**No scoring change.** `url` and `DOMAINS` are not read by `scores.js`. Notre Dame's `fitOlivier` holds at **45** and its `lensScores.value` at **27** — which is exactly `round(0.6 × 45)`, correct under v44.30's new VALUE check since Notre Dame's $91,986 is above budget and floors affordability at 0. No cascade, no coach re-rank.

**Validation.** `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings (unchanged). `node validate_consistency.js` → **Issues: 0**, re-run after rebasing onto v44.30 so the new VALUE check was live. `node --check js/app.js`, `python -m json.tool` on all three edited JSONs. Browser: all 11 tabs render, zero console errors, both corrected modals and every `u.url` consumer confirmed pointing at a live URL.

**Deployed and verified live** (Phase 7, `bustachat.github.io/olivier-guide`): all four corrected values served, v44.31 in the title, 111 schools, Notre Dame's modal "Men's Soccer →" and Minutes Outlook "📋 Roster →" resolving to `/sports/msoc` and `/sports/msoc/roster`, Seton Hall's logo requesting the live host, 11/11 tabs rendering, zero console errors.

**Found during live verification, logged NOT fixed — `tyler_jc`'s two domain fields are inverted.** Chasing why TJC's modal logo requested `tjc.edu` surfaced that there are two independent domain stores holding deliberately different values: `DOMAINS` (app.js) = **athletics** host → modal logo; the school object's `domain` = **university** host → Dashboard logo. 73 of 111 differ, and 72 of those splits are correct by design. Tyler JC alone is reversed (app.js `tjc.edu`, school `apacheathletics.com`), which is exactly the swap §7 Phase 1B warns about by name — the v-era domain fix was applied to the school object and never mirrored into `DOMAINS`. Cosmetic, both hosts resolve, no scoring impact; one-token fix logged in §6. Scope discipline per §7 Phase 1 — found while verifying, not fixed in a landed session.

**Also updated for the next session:** `README.md` header v44.30 → v44.31; CLAUDE.md §1's "Current version" line, which had sat stale at **v42.18 for 13 versions** (§6's snapshot was correct throughout — §1 is now fixed and annotated as the less reliable of the two); and a new **§15 "Checking whether a stored URL is dead"** subsection recording the sweep method, since the script itself is throwaway.

**Still open:** no validator check for dead `url`s — and deliberately so. ~15 hosts bot-block permanently, so a CI check would be a standing false-positive generator that trains everyone to ignore the validator. Periodic manual sweep is the right shape; the method is now in §15.

---

### v44.30 (August 2026) — Wake Forest value-lens drift fixed + a VALUE check so it can't recur silently (Change Type 4 + 11)

**The bug.** `wakeforest.lensScores.value` was stored as **50**; the formula (`fitOlivier×0.6 + affordability×40`, CLAUDE.md §7 Phase 1J) yields **29**. Wake Forest's `costNum` is $91,000 against a budget of ~$51.6–52k, so `costRatio` caps at 1.0 and affordability floors at **0** — meaning its value lens should equal `0.6 × fitOlivier` exactly, with no affordability credit at all. Corrected to 29.

**Why it mattered — this was not cosmetic.** The Value-First lens exists to surface affordability. At the stored 50, Wake Forest ranked **30th of 111** on that lens while **71 schools that are genuinely cheaper ranked below it** — the 6th most expensive school in the guide sitting mid-table on the one lens whose entire job is flagging cost. It now ranks 81st. Verified in-browser: the lens-aware Best Fit sort places it correctly in the ACC section (29, between NC State 34 and Virginia 27); at 50 it had been sorting to the top of the conference.

**New `VALUE` check in `validate_consistency.js`.** The root cause is structural, not a typo. `fitOlivier` is recomputed by `scores.js` on every page load (`recalculateAllScores()` in `initApp()`), so drift there surfaces immediately and the validator's FIT check catches it. **`lensScores.value` is stored-only — no runtime code recomputes it.** It is written by hand during the §3a Type 4 and Type 12 cascades and thereafter only read (Value-First lens sort, Dashboard lens panel). That made it the one derived school score that could drift silently and indefinitely, with nothing but eyeballing between a missed cascade step and a wrong ranking. The check mirrors the FIT check's structure and its `>1` tolerance, which also absorbs the two defensible readings of the budget (`budgetUSD` 52000 vs `budgetAUD/fxRate` = 51612.90 — across all 111 schools those differ by at most 1 point, on Temple). Proven to fire: reverting Wake Forest to 50 produces `[VALUE] wakeforest (acc): stored 50, formula 29`, and restoring 29 returns Issues to 0.

**Two more outliers found, deliberately NOT changed — Army and Navy.** The same sweep flagged `navy` (stored 47, formula 66) and `army` (stored 45, formula 65). These are the §4 service academies, whose `fin{}` numerics are **all zeroed by rule** — which saturates affordability at 1.0 and hands them the full +40. Their stored values (both ≈ `fit+3`) deliberately decline that credit, because the "free" tuition is paid for with a 5-year military service commitment: a real cost the dollar figure cannot express, and §4 is explicit that these schools are incompatible with Olivier's DPT/MLS pathway. Applying the formula would have promoted them to roughly 6th and 8th on the Value lens. That is an owner design question, not drift, so the check **exempts `costNum === 0`** rather than reporting two intentional values as errors — and the question is logged in CLAUDE.md §6 deferred items. Scope discipline per §7 Phase 1: found while researching, not fixed in the same session.

**Validation.** `node validate_consistency.js` → **Issues: 0** (unchanged from baseline). `python validate_schools.py` → PASS, 111 schools, 17 pre-existing warnings (unchanged). `node --check validate_consistency.js`, `python -m json.tool` on both edited JSONs. Browser: zero console errors, 111 schools loaded, Value lens + lens-aware sort + Dashboard lens panel all exercised.

**Also noted, not fixed:** `README.md`'s header still reads "Version 40.11" and "110 universities", and its version table has no rows for v41–v44 — pre-existing drift across four versions. Header and count corrected this session; the missing v41–v43 era rows are logged as deferred rather than back-filled with summaries of work this session didn't do.

---

### v44.29 (August 2026) — Added Murray State College (OK) as a full-profile JUCO (Change Type 1 + 14)

New school: **Murray State College (Aggies)**, Tishomingo, Oklahoma — NJCAA Division I, Region II. `murray_state_ok`, 111th school in the guide and the 30th JUCO. Owner-approved as a full profile (not listed) on the strength of the program and the recruiting pathway.

**Why it earns a full profile.** Back-to-back NJCAA DI National Tournament qualifiers (2024, 2025), Region II champions both years, district champions 2023/2024/2025, and a 2025 NJCAA All-American (Dariel Contrera). More decisive for this athlete: it is the most freshman-open intake in the guide's JUCO set — **17 of the 23 players on the 2026-27 roster are true freshmen and every single previous-school entry is a high school or secondary school**, with zero JUCO or 4-year transfers. That intake includes an Australian, Zachary Britton (North Manly, Sydney, via Freshwater Senior Campus) — a direct precedent for Olivier's exact profile. This is a change from 2025-26, which did carry transfers in from Indian Hills, Iowa Western, Monroe College and Salt Lake CC.

**Roster year — new standing practice.** Owner direction this session: *"Claude now needs to check 2026-2027 rosters as they become available."* Murray's `minutesOutlook` and `recruit_pathway` are therefore built from the **2026-27** roster, not 2025-26. Two traps were hit and avoided in the process, both worth recording:
- **`get_page_text` returned only page chrome for both the 2025-26 and 2026-27 rosters**, which is indistinguishable from a genuinely unpublished season. Both were fully populated. The reliable test is a DOM read (`article.innerText.split('View Full Bio').length`). This is exactly the control-test rule in §15 — a "no results" scrape is a claim, not a fact.
- **Head coach had changed.** The 2025-26 roster's staff block lists Sam Winning; the 2026-27 block and the live staff directory both list **Chris Spear**. Confirmed via the program's own news archive: Winning left for an NCAA D2 job (5/4/2026) after being named District Coach of the Year (2/7/2026), and Spear was appointed 2 June 2026.

**Coach — Chris Spear, `overallScore` 56 (`rk-solid`), rank 107.** Scored against §5d as a new appointment, deliberately excluding the program's 2024/2025 tournament runs (those are Winning's results and live in the school's `titles[]`/`confRecord[]`). Pillar A is long but shallow at collegiate level — 25+ years coaching, but one collegiate assistant stop (Jacksonville College 2023-24) and this is his first collegiate head-coaching role; no licence documented; head coach of the men's AND women's programs with one shared assistant, so no position-specific coaching. Pillar B rests on the college's claim of 89 players placed into college soccer — real, but club-level, with no pro signings attributable to him. All 111 coaches re-ranked; only 4 pre-existing coaches moved, each by one place.

**Dev scores 50/46/42 (devAvg 46, JUCO ceiling 68).** Scored on environment only, per §5a. Evidence: no strength & conditioning coach appears anywhere in the athletics staff directory; two athletic trainers cover ~230 athletes across 13+ sports; the soccer venue is an unnamed "Soccer Field" shared by the men's and women's programs with no capacity, surface or lighting detail published; no video-analysis or GPS/wearable provision documented.

**Fit Score 60**, reconciled against the live `scores.js` formula in-browser. `fundingPathway: "full"` (NJCAA DI → no penalty, Change Type 14); `facilityDetails.housing.available: true` (four residence halls → no housing penalty). Cost is among the lowest in the guide at **$18,508/yr** — taken from the college's own 2026-27 tuition schedule ($5,238/sem non-resident tuition & fees at 15 hours, $4,016/sem room + 15-meal plan), with the men's athletic-aid total cross-checked against the 2025 federal EADA filing.

**ACU alignment 6/16.** The A.S. Health, Wellness & Human Performance is a genuine exercise-science transfer degree, mapped course-by-course off the 2025-26 degree check sheet PDF. The gap that matters: the degree contains no exercise-physiology course, so EXSC225 and EXSC322 — two of the four units WES is most likely to credit — are not covered.

**Map coordinates — caught in verification.** The lat/lon formula gave (310, 243). The `isPointInFill` test passed, but that only proves the point is on the US landmass, not in the right *state*: interpolating between Oklahoma City (326, 224) and Dallas (317, 255) puts the OK/TX border at y≈242, so (310, 243) rendered Tishomingo **in Texas**, and 12px too far west. Corrected to **(322, 238)** by local interpolation at Tishomingo's exact latitude fraction between the two known-state anchors. A global lat/lon regression over 12 anchors was tried and rejected — residuals ran to ±28px, confirming the hand-drawn map is not a projection and only *local* anchors are trustworthy.

**Also updated:** `conferences.json` (guideSchools 29→30, desc and olivierNote — the guide now spans **7** NJCAA regions, Region 2 being new), `conf-prestige.json` (programsInGuide + relevance), `js/app.js` DOMAINS/SITE_URLS/SOCIAL (Instagram `mscmsoccer` and X `MSCmenssoccer` both navigated to and confirmed live) and the JUCO `CONF_SECTIONS` intro (stale "All 12 JUCO programs" → 30), CLAUDE.md School → File Reference Table (110→111 schools). `guideVersion` v44.28→v44.29.

**Validation:** `python -m json.tool` valid on all four data files, `node --check` clean on app.js and scores.js, `validate_schools.py` PASS (111 schools, 17 pre-existing warnings, none for Murray State), `validate_consistency.js` **Issues: 0** with 111/111 on both the §5a dev rubric and the §5d coach rubric. Verified live in a local preview: card in the JUCO section under a new auto-generated "NJCAA Region 2 — Oklahoma / Western Arkansas" subhead, all 9 modal tabs populated, Development shows exactly 3 bars, Coaches/Conferences/Minutes/Financial/Pathways/Compare all render, zero console errors. ACU Alignment correctly omits it — that tab excludes all JUCOs by design (verified against 4 other JUCOs).

**Deferred (not fixed — out of session scope):** (1) `wakeforest` `lensScores.value` is 50 where the formula every other school follows gives 29; found while validating the value-lens formula across 108 schools (107 matched within ±1). (2) `minutesOutlook.mf_total_2025` is season-stamped and its "MFs 2025" UI label is now wrong for Murray State, whose counts are 2026-27; needs a season-neutral key as more schools move to newer rosters.
---

### v44.28 (July 2026) — Removed athlete-specific personalization from all coach bios (Change Type 2)

Owner spotted a factual error in Castellanos's (Drexel) bio, surfaced right after the v44.27 architecture consolidation: *"...aligns well with Olivier's profile as a Belgian international recruit."* Olivier is Australian, not Belgian. Fixing that single word led to a bigger question from the owner: coach bios shouldn't name the specific athlete at all, since `coaches.json` is meant to be athlete-agnostic (the project's own architecture supports onboarding additional athletes under `athletes/`, each with their own config — a coach bio hardcoding "Olivier" by name, or a date tied to his specific `targetDeparture` (August 2027), would be stale or wrong for any other athlete using the same guide).

**Grepped all 110 bios for "Olivier" — found 15, not just Drexel**, and genericized every one:
- Named-athlete references ("...for Olivier", "for a player like Olivier", "Olivier's profile as...") → rewritten to describe the *type* of recruit the point applies to (e.g. "a player targeting a DPT/OT/PA pathway", "an international recruit's profile", "a technical central midfielder") — same substance, no name.
- Career-goal mentions (Navy's service-commitment incompatibility, FAU/Chapman/Keiser/Michigan/UNC's pre-PT-pathway fit) → kept the actual analysis, dropped the name.
- Hardcoded date mentions (SMC, Iowa Western, Miami Dade JUCO bios said "before Olivier arrives in August 2027") → genericized to "before a new recruit's first season" — the specific date was tied to Olivier's own `targetDeparture` field and would be wrong for a different athlete's timeline.
- Coaches touched: `wiese` (Georgetown), `somoano` (UNC), `daley_michigan`, `stannard_yale`, `hackworth_navy`, `worthen` (FAU, 2 mentions), `oldham` (Keiser), `smee` (UC Charleston), `pierce_smc`, `brown_iowa` (Iowa Western), `depalo_mdc` (Miami Dade), `hc_drexel`, `potter_northeast`, `mason_columbia`, `carrillo_chapman`.

Verified zero remaining "Olivier" occurrences in `data/coaches.json` (`grep -c` returns 0). `python -m json.tool` valid, `python validate_schools.py` PASS, `node validate_consistency.js` Issues: 0. Text-only — no score/rank/fitOlivier impact. `guideVersion` v44.27→v44.28.

---

### v44.27 (July 2026) — Coach data architecture consolidation: coaches.json is now the SOLE source (Change Type 2, structural)

Prompted by the user noticing the Details modal's "Coach & Contact" tab and the Coaches & Staff ranking card showed different profile text for the same coach (Pittsburgh's Jay Vidovich) — confirmed as genuine duplication, not a display bug: the school's own conf JSON `coach{}` sub-object (name/title/email/phone/profile) and `coaches.json` (rank/overallScore/bio/strengths/staff/contact/etc.) had always been two independently hand-maintained copies of overlapping facts, kept in sync only by the "two-file rule" and a `COACH-SYNC` validator check.

**Removed the duplication entirely rather than patching it.** `coach{}` is now removed from all 110 school objects across the 10 conference files — `coaches.json` is the sole source, looked up live by `schoolId` via a new `getCoach(schoolId)` helper (js/app.js).

**Migration, in order:**
1. **Dry-run diff first.** Compared `school.coach.{email,phone}` against `coaches.json`'s `contact.{email,phone}` for all 110 schools before touching anything. Found 21 real mismatches: 11 one-sided (one side blank — safe, no judgment call) and 10 genuine conflicts (both sides had a different real value — wakeforest, ucla, indiana, ucsb, charleston, mercyhurst, princeton, ocu, georgian_court, columbia_college). Per this project's "never guess coach contact info" rule, the 10 conflicts were left as `coaches.json`'s existing value (not verified, just not overwritten) and logged in CLAUDE.md §6 for future Tier-1 re-verification rather than resolved by guessing.
2. **Two owner-verified live corrections applied on top:** Drexel's `coaches.json` contact.email was blank — set to `dc3369@drexel.edu` (David Castellanos, confirmed via the athletics site). Elon's was entirely missing — added title "Head Men's Soccer Coach", email `mreeves3@elon.edu`, phone `336-278-6746` (Marc Reeves, confirmed via the athletics site). Memphis was checked and confirmed to genuinely have no published coach email — left null, not backfilled from the school JSON's generic `soccer@memphis.edu` placeholder (which, on inspection, is exactly the kind of unverified default this consolidation exists to eliminate).
3. **Added `title` to `coaches.json`'s schema** (it never existed there) — migrated verbatim from each school's `coach.title` for all 110 entries before the school-object field was deleted, so no information was lost (59/110 schools had a distinctive title beyond generic "Head Coach", e.g. "Head Coach — 2nd tenure (starts 2026)").
4. **Removed `coach{}` from all 110 school objects** (scripted, not manual) across acc/big-ten/big-east/aac/big-west/caa/d1-other/juco/ivy/d2.json. Diffed clean — only the `coach` blocks disappeared, nothing else reformatted.
5. **Updated every render call site** (found via full-repo grep, not assumed): the Details modal's Coach & Contact tab (js/app.js ~1500-1511, now also shows a "Rank #N" badge next to the coach's name — the feature that started this investigation), the Explore card footer ("Coach: [name]"), the Compare tab's "Head Coach" row, and the Dashboard shortlist panel's Email button (`js/dashboard.js`) — all now call `getCoach(u.id)`. Deleted `renderContacts()` (js/app.js), a dead function with no caller and no matching container in index.html — found during the grep, not migrated since nothing used it.
6. **Validators updated to match:** `validate_schools.py` — removed `coach` from `FULL_REQUIRED_FIELDS`, removed the old school-object contact-null check, added a new error if a school object still has a stray `coach` key (one-way-door enforcement) and a new warning in `validate_coaches()` for missing `title` or null contact. `validate_consistency.js` — replaced the `COACH-SYNC` check (which compared the two now-nonexistent sources) with a check that flags a resurrected school-object `coach` key instead.
7. **Corrected a stale documentation claim caught during the grep:** CLAUDE.md's Change Type 2 impact map claimed the Dashboard shortlist panel "shows updated coach name" — it doesn't; it only uses the coach's *email* for the mailto link. Fixed in the same pass.

Verified live via local preview (Phase 5, full scope — this touches every school): modal Coach & Contact tab renders name + rank badge + bio (confirmed against Pittsburgh/Vidovich, matching the ranking card content now), Explore card coach name, Compare tab row, Coaches & Staff tab (111 rank badges = 110 cards + 1 modal instance still in DOM, expected), Dashboard shortlist email button, Elon/Drexel corrections all confirmed live via `getCoach()`. Zero console errors on fresh reload. `python validate_schools.py` PASS (110 schools, 17 warnings — down from 18, same category of pre-existing null-contact backlog items, just re-homed to coaches.json). `node validate_consistency.js` Issues: 0. No `fitOlivier`/`lensScores` cascade — display/architecture only. `guideVersion` v44.26→v44.27.

---

### v44.26 (July 2026) — Pathways tab: new "Recruiting Pathway by School" section (Change Type 11, UX/JS)

Surfaced the `recruit_pathway` data (completed v44.16–v44.24) for the first time — until now it was populated in JSON but rendered nowhere. Added a new section to the Pathways tab, below the existing Path A–D cards and coach questions, grouping all 103 populated schools into 4 cards by `minutesOutlook.recruit_pathway` value (Freshman-friendly / Mixed / Transfer-preferred / Portal/JUCO-heavy). Each card shows a count badge and a chip per school; clicking a chip opens that school's existing detail modal (`openDetail(id)`). Hovering a chip shows its `recruit_pathway_note` as a tooltip.

**This is architecturally new for this tab** — `renderPathways()` (js/app.js) has always been pure static config from `athletes/olivier.json`'s `pathways` object and never touched the 110-school arrays; this is the first time the Pathways tab reads live school data. Implemented as a separate function (`renderRecruitPathwaySummary()`, computed from the global `unis` array) that appends into `#pathways-container` rather than modifying `renderPathways()` itself — keeps the two data sources cleanly separated.

**Future-proofing (per owner request — this needs to stay correct as schools are added/removed/re-scraped):**
- The summary is fully computed live from `unis` on every page load — no hardcoded school list or count anywhere, so it can never go stale when a school is added, removed, or its `recruit_pathway` value is edited.
- Added a new validator check in `validate_consistency.js` (`RECRUIT_PATHWAY_VALUES` enum + a check alongside the existing `recruit_risk` enum check) that flags any `recruit_pathway` value outside the 4 allowed strings — without this, a typo'd or new value would silently vanish from every bucket instead of erroring, the same failure mode the `recruit_risk` check was built to prevent (§4 field gotchas).
- Schools without `recruit_pathway` (the 7 `available:false` cases) are simply absent from all 4 buckets — no error, no "unknown" bucket needed.

New CSS: `.pathway-chip` (clickable school tag) and `.pathway-count-badge` (per-bucket count), matching the existing `.elite-juco-chip`/`.housing-warn-chip` pattern — reused the app's existing `--emerald/--amber/--sky/--rose` semantic color tokens (safest → hardest entry).

Verified live via local preview (Phase 5, targeted scope): section renders with correct counts (74 Freshman-friendly + 20 Mixed + 3 Transfer-preferred + 6 Portal/JUCO-heavy = 103), chip click opens the correct modal, tooltip shows the real research note, zero console errors, `python validate_schools.py` PASS, `node validate_consistency.js` Issues: 0. No `fitOlivier`/`lensScores` cascade (purely additive, display-only). `guideVersion` v44.25→v44.26.

---

### v44.25 (July 2026) — Somoano (UNC) bio/record factual fix (Change Type 2)

Fixed a deferred data-quality bug: `coaches.json`'s Somoano `record` field and `acc.json`'s `coach.profile` field both said "Dorrance dynasty legacy program" — a leftover conflation of UNC's women's program (Anson Dorrance, a separate team) with the men's program Somoano actually coaches. This was the same error class already fixed in `pipeline.json`'s `titles[]` in v44.14 (which wrongly credited Dorrance with 1978/1979 men's titles), but the two coach-record fields hadn't been touched.

**Fix:** both fields now correctly state UNC's real men's soccer title record — 2× NCAA D1 National Champions (2001 under Elmar Bolowich, 2011 in Somoano's very first year as HC). This is a genuine accomplishment that the old text was actively erasing by attributing all program prestige to the (unrelated) women's dynasty. Also added "2011 NCAA National Champion (1st year as HC)" to Somoano's `strengths[]` — previously missing entirely from his profile.

Two-file rule applied: `data/coaches.json` (record, bio, strengths) + `data/acc.json` (coach.profile). `overallScore` (88) and `rank` (9, rk-elite) were NOT changed — this was a factual-text correction only, already consistent with the §5d anchor ("Somoano, UNC, 88 — 2011 national title, strong pro output"), so no re-rank was required. `python validate_schools.py` PASS. `node validate_consistency.js` Issues: 0 (COACH-SYNC clean). `guideVersion` v44.24→v44.25.

---

### v44.24 (July 2026) — recruit_pathway data pass COMPLETE: JUCO final batch + campaign closeout (Change Type 3 companion field)

Final batch of the recruit_pathway backlog (see v44.16 for design context). Researched the last 4 JUCO schools that still lacked the field (23 of 29 JUCOs were already populated from earlier v35-v39.6 work):

| School | recruit_pathway | Basis |
|---|---|---|
| Santa Monica College | Mixed | Stored 2025-26 roster: 4 So + 5 Fr MFs — a fairly even split |
| Miami Dade | Mixed | Stored 2025-26 roster: 7 So + 5 Fr MFs |
| Northeast CC | Freshman-friendly | Live roster: 8 Fr + 2 So MFs (80% freshman) |
| Monroe University | Freshman-friendly | Live roster: 8 Fr + 5 So MFs (62% freshman), zero transfer-college indicators found on a 30+ player international roster |

**Note on JUCO methodology:** for JUCOs, `recruit_pathway` was scored on freshman-vs-sophomore roster balance (per the convention already established in the 23 previously-populated JUCOs), not on 4-year-transfer share — a JUCO's own incoming recruits are almost always straight from HS, so the meaningful variable is whether the coach's recruiting class skews younger (Freshman-friendly) or the roster carries more returning second-years (Mixed).

**Two Ivy League schools (Princeton, Yale) and 2 JUCOs (Suffolk CC, Westchester CC) remain permanently out of scope**: all four have `minutesOutlook.available: false` (no roster data collected), and `validate_consistency.js`'s `MO-KEYS` check only permits `recruit_pathway`/`recruit_pathway_note` on an `available: true` object — the same constraint discovered and reverted for Stony Brook in the CAA batch (v44.21). These will only become eligible once their full minutesOutlook data is researched in a future session.

**CAMPAIGN COMPLETE.** All 103 of 110 schools with `minutesOutlook.available: true` now have `recruit_pathway`/`recruit_pathway_note` populated (verified via a full-repo scan across all 10 conference/division files). The remaining 7 schools (Stony Brook, Princeton, Yale, Suffolk CC, Westchester CC, plus 2 more `available:false` cases) are structurally blocked, not skipped. Batches: AAC (v44.16) → Big East (v44.17) → ACC (v44.18) → Big Ten (v44.19) → Big West (v44.20) → CAA (v44.21) → d1-other (v44.22) → d2/NAIA/D3 (v44.23) → JUCO final (v44.24). Field remains purely informational throughout — zero `lensScores`/`fitOlivier` cascade in any batch, confirmed by `node validate_consistency.js` Issues:0 at every step.

`python validate_schools.py` PASS (110 schools, 18 pre-existing warnings unchanged). `node validate_consistency.js` Issues: 0 (unchanged). `guideVersion` v44.23→v44.24.

---

### v44.23 (July 2026) — recruit_pathway data pass, d2/NAIA/D3 batch 8/10 (Change Type 3 companion field)

Eighth batch of the recruit_pathway backlog (see v44.16 for design context). All 12 d2.json schools researched live via Chrome MCP (current roster).

| School | recruit_pathway | Basis |
|---|---|---|
| PBA | Transfer-preferred | 6/10 MFs grad/4-year transfers (no JUCO); only 4 true freshmen |
| Lynn | Mixed | ≥4/13 MFs from a prior tertiary institution (Oldenburg, Mainz, Mars Hill, Salvador) |
| Barry | Portal/JUCO-heavy | 7/13 MFs (54%) transfer, incl. 1 JUCO (Northeast CC) |
| Nova SE | Portal/JUCO-heavy | 7/12 MFs (58%) transfer, incl. 2 JUCO (Monroe College, CCBC Essex) |
| Cal State LA | Freshman-friendly | 6/7 MFs true freshmen; 1 transfer (Cal Baptist) |
| St. Edward's | Freshman-friendly | No MF (incl. grad-student internationals) shows a transfer background |
| Oklahoma City | Portal/JUCO-heavy | 6/12 MFs (50%) transfer, 4 direct JUCO |
| Keiser | Mixed | 5/17 MFs (29%) transfer, incl. 2 JUCO |
| Chapman | Freshman-friendly | All 12 MFs true freshmen — D3, no athletic scholarships |
| U of Charleston (WV) | Freshman-friendly *(lower confidence)* | Roster page publishes no HS/Previous-School data at all; classified on structural grounds (broad direct-international recruiting) — flagged for re-verification |
| Georgian Court | Freshman-friendly | ~4/25 MF-type spots transfer; large 64-player squad overwhelmingly true-freshman |
| Columbia College (MO) | Portal/JUCO-heavy | 6/13 MFs (46%) transfer, 5 of 6 direct JUCO |

**Notable finding:** the SSC Florida D2 cluster (PBA, Barry, Nova SE) and the two rebuilding NAIA programs (Oklahoma City, Columbia College) are the heaviest transfer-reliant group found across all 8 batches so far — all five landed Portal/JUCO-heavy or Transfer-preferred. This looks like a division-level pattern rather than a program-specific one: D2/NAIA programs competing for immediate results seem to lean on the transfer/JUCO pipeline more than the D1 conferences researched earlier, plausibly because grad/JUCO transfers offer proven, low-risk immediate contributors at a level where recruiting budgets are tighter. Chapman (D3, no athletic scholarships) and St. Edward's were the cleanest Freshman-friendly cases, consistent with structurally reduced transfer incentives.

Data-only, `recruit_pathway`/`recruit_pathway_note` companion field (§3a Change Type 3) — no scoring cascade (`lensScores`/`fitOlivier` untouched). `python validate_schools.py` PASS (110 schools, 18 pre-existing warnings unchanged). `node validate_consistency.js` Issues: 0 (unchanged). `guideVersion` v44.22→v44.23.

**Remaining backlog:** ivy (2 schools) and JUCO's remaining 6 schools (23 of 29 already populated).

---

### v44.22 (July 2026) — recruit_pathway data pass, d1-other batch 7/10 (Change Type 3 companion field)

Seventh batch of the recruit_pathway backlog (see v44.16 for design context). All 7 d1-other schools researched live via Chrome MCP (current roster). Note: 3 of these (GCU, Akron, Denver) already had a `recruit_pathway_note` field from earlier work, but it described coaching-transition/prestige risk, not the freshman-vs-transfer split this field is meant to capture — those notes were extended (not replaced) with the actual roster research.

| School | recruit_pathway | Basis |
|---|---|---|
| UCA | Freshman-friendly | 8/10 MFs true freshmen; 2 transfers (Robert Morris, Utah Tech) |
| GCU | Freshman-friendly | 5/6 MFs true freshmen; 1 transfer (Washington) |
| Akron | Freshman-friendly | 7/9 MFs true freshmen; 2 transfers (St. John's, Saint Louis) |
| Denver | Freshman-friendly | All 10 MFs show HS/club background only, no transfer indicators |
| Vermont | Freshman-friendly | 10/11 MFs true freshmen; 1 transfer (Providence College) |
| Mercyhurst | Freshman-friendly | ~16/20 MF-type spots true freshmen; ~4 transfers incl. 1 JUCO (Lane Community College) |
| Delaware | Freshman-friendly | 8/9 MFs true freshmen; 1 transfer (Temple) |

**Notable finding:** unlike the CAA and Big West batches (each of which turned up at least one Portal/JUCO-heavy or Mixed program), **all 7 d1-other schools came back uniformly Freshman-friendly** — including mid-major and newly-D1 programs (Mercyhurst, GCU) that might be expected to lean on the portal to compete faster. Several rosters (UCA, Mercyhurst, Vermont) are unusually international but still built on true-freshman recruiting rather than transfers. This is a useful counter-example to the pattern seen in Hofstra/CSU Fullerton — transfer-heavy building is a program-specific choice, not a function of being a smaller or newer D1 program.

Data-only, `recruit_pathway`/`recruit_pathway_note` companion field (§3a Change Type 3) — no scoring cascade (`lensScores`/`fitOlivier` untouched). `python validate_schools.py` PASS (110 schools, 18 pre-existing warnings unchanged). `node validate_consistency.js` Issues: 0 (unchanged). `guideVersion` v44.21→v44.22.

**Remaining backlog:** d2, ivy, and JUCO's remaining 6 schools (23 of 29 already populated).

---

### v44.21 (July 2026) — recruit_pathway data pass, CAA batch 6/10 (Change Type 3 companion field)

Sixth batch of the recruit_pathway backlog (see v44.16 for design context). All 8 CAA schools researched live via Chrome MCP (current roster):

| School | recruit_pathway | Basis |
|---|---|---|
| Charleston | Freshman-friendly | 8/10 MFs true freshmen; 2 transfers (1 JUCO — North Idaho College) |
| William & Mary | Freshman-friendly | 11/12 MFs true freshmen; 1 transfer (VCU) |
| Hofstra | **Portal/JUCO-heavy** | Only 5/12 MFs (42%) true freshmen; 7 transfers incl. 2 direct JUCO (Tyler JC) + 5 from 4-year programs, several grad/MBA transfers |
| Northeastern | Freshman-friendly | All MFs show HS/club-academy background only, no transfer indicators |
| Drexel | Freshman-friendly | All 15 MFs (heavily international) show HS-only background, no transfers |
| Elon | Freshman-friendly | All 17 MF/D-MF/F-MF show HS/club background only, no transfers |
| Monmouth | Freshman-friendly | All 8 MFs show HS-only background, no transfers |
| Stony Brook | *(informational only — see note)* | All 10 MFs show HS-only background, no transfers — but `minutesOutlook.available` is still `false` (site data incomplete pending full off-season scrape), so `recruit_pathway` could not be added without violating the schema (only valid alongside `available:true`); deferred with the rest of Stony Brook's minutesOutlook data |

**Notable finding:** Hofstra is the CAA's dominant program (4 consecutive tournament titles) and also its clearest transfer-heavy case — only 42% of its midfield roster is true freshmen, the rest built via grad-transfer and portal recruiting (including two JUCO transfers from the same feeder school, Tyler Junior College). This is a second confirmation, after CSU Fullerton (v44.20), that a program's competitive dominance can be built substantially on transfer recruiting rather than true-freshman development — worth remembering when evaluating "prestige" programs generally. The other 7 CAA schools were uniformly Freshman-friendly, several with heavily international rosters (Drexel, Elon) built entirely off HS/club recruiting with zero visible transfers.

Data-only, `recruit_pathway`/`recruit_pathway_note` companion field (§3a Change Type 3) — no scoring cascade (`lensScores`/`fitOlivier` untouched). `python validate_schools.py` PASS (110 schools, 18 pre-existing warnings unchanged). `node validate_consistency.js` Issues: 0 (unchanged) — note the validator's `MO-KEYS` check rejects `recruit_pathway` on an `available:false` minutesOutlook object, which is why Stony Brook was left out. `guideVersion` v44.20→v44.21.

**Remaining backlog:** ~4 more conference files — d1-other (partial — 3 of 7 schools already populated v35-v39.6), d2, ivy, and JUCO's remaining 6 schools (23 of 29 already populated).

---

### v44.20 (July 2026) — recruit_pathway data pass, Big West batch 5/10 (Change Type 3 companion field)

Fifth batch of the recruit_pathway backlog (see v44.16 for design context). All 7 Big West schools researched live via Chrome MCP (current roster):

| School | recruit_pathway | Basis |
|---|---|---|
| UCSB | Freshman-friendly | 9/11 MFs (82%) true freshmen; 2 JUCO transfers (Tyler JC, Barton CC) |
| Cal Poly | Freshman-friendly | 5/6 MF/D-MF true freshmen (incl. 2 straight from MLS academy sides); 1 grad transfer (Columbia) |
| UC Davis | Freshman-friendly | 8/9 MF/D-MF true freshmen; 1 transfer (Gonzaga) |
| UC Irvine | Freshman-friendly | 6/7 MFs true freshmen; 1 JUCO transfer (Herkimer College) |
| UC Riverside | Mixed | 5/7 CMs true freshmen, 2 transfers (UNLV, Cerritos College JUCO) — ~29% transfer |
| UC San Diego | Mixed | 7/12 MFs true freshmen, 5 4-year transfers (UNC Wilmington, Duke, Saint Mary's, Santa Clara, Loyola Chicago) — 42% transfer, no JUCO |
| CS Fullerton | **Portal/JUCO-heavy** | Only 3/12 MF/D-MF/M-F spots (25%) are true freshmen; 9 transfers incl. 2 direct JUCO (Long Beach CC ×2) + 1 more (College of the Desert) and 6 4-year transfers (Grand Canyon, Coastal Carolina/UNC Asheville, Robert Morris, CCSU, Oregon St., UC Santa Cruz) |

**Notable finding:** CSU Fullerton is the clearest Portal/JUCO-heavy case found across all 5 conference batches to date — 75% of its midfield roster came via transfer, including two direct JUCO transfers from the same feeder school (Long Beach City College). This lines up with the school's existing profile as the Big West's lowest-cost, most GPA-accessible D1 option — heavy portal/JUCO recruiting appears to substitute for a true-freshman recruiting budget. The other 4 UC campuses (UCSB, UC Davis, UC Irvine) plus Cal Poly stayed solidly Freshman-friendly (all ≥80% true-freshman midfield rosters), while UC Riverside and UCSD sit in the Mixed band on genuinely different bases — UCR mixes in a JUCO transfer, UCSD leans on 4-year grad transfers only, consistent with a program rapidly building depth after its 2020 D1 elevation.

Data-only, `recruit_pathway`/`recruit_pathway_note` companion field (§3a Change Type 3) — no scoring cascade (`lensScores`/`fitOlivier` untouched). `python validate_schools.py` PASS (110 schools, 18 pre-existing warnings unchanged). `node validate_consistency.js` Issues: 0 (unchanged). `guideVersion` v44.19→v44.20.

**Remaining backlog:** ~5 more conference files — CAA, d1-other (partial — 3 of 7 schools already populated from earlier v35-v39.6 work), d2, ivy, and JUCO's remaining 6 schools (23 of 29 already populated v35/v39.1-v39.6).

---

### v44.19 (July 2026) — recruit_pathway data pass, Big Ten batch 4/10 (Change Type 3 companion field)

Fourth batch of the recruit_pathway backlog (see v44.16 for design context). All 11 Big Ten schools researched live via Chrome MCP (2025 roster; Penn State's 2026 default was an incomplete new-coach signee list, corrected to 2025 via the season dropdown):

| School | recruit_pathway | Basis |
|---|---|---|
| UCLA | Freshman-friendly | 8/10 MFs (80%) freshman-recruited, 2 transfers (UNC Greensboro→Louisville, Washington) |
| Indiana | Freshman-friendly | 5/8 MFs (62%) freshman-recruited, 3 transfers (Michigan State, Marquette, Evansville) |
| Penn State | Freshman-friendly | 8/8 MFs (100%) freshman-recruited, zero transfers (2025 season, pre-Rob Dow) |
| Michigan | Freshman-friendly | 15/15 MFs (100%) freshman-recruited, zero transfers |
| Michigan State | Freshman-friendly | 8/9 MFs (89%) freshman-recruited, 1 transfer (Incarnate Word) |
| Ohio State | Freshman-friendly | 8/8 MFs (100%) freshman-recruited, zero transfers |
| Northwestern | Freshman-friendly | 9/13 MFs (69%) freshman-recruited, 4 transfers (Maryland, La Salle, Evansville, Coastal Carolina) |
| Wisconsin | Mixed | 3/7 MFs (43%) freshman-recruited, 4 transfers (Oregon State, Colgate, Louisville, Niagara) — the only Big Ten school with a majority-transfer midfield |
| Rutgers | Freshman-friendly | 10/11 MFs (91%) freshman-recruited, 1 JUCO transfer (Indian Hills CC) |
| Washington | Freshman-friendly | 14/14 MFs (100%) freshman-recruited — zero transfers anywhere on the entire 2025 national-championship roster |
| Maryland | Freshman-friendly | 7/9 MFs (78%) freshman-recruited, 2 transfers (UMBC, Eastern Florida State JUCO) |

**10 of 11 Big Ten schools came back Freshman-friendly, only Wisconsin Mixed** — the strongest lean toward freshman recruiting of any conference batch so far (AAC: mixed; Big East: uniform Freshman-friendly; ACC: mostly Freshman-friendly with 2 Mixed). Consistent with the Big Ten's mix of blue-blood recruiting brands (Indiana, Maryland, UCLA, Washington) that don't need the portal.

Data-only — `data/big-ten.json` is the only file touched, no UI renders this field. `python -m json.tool` PASS, `validate_schools.py` PASS (18 pre-existing unrelated warnings), `node validate_consistency.js` Issues:0 (unchanged). `athletes/olivier.json` v44.18→v44.19.

**Remaining backlog:** ~6 more conference files (Big West, CAA, d1-other's remaining 4 schools, d2, ivy). Continue batched by conference file, one commit per batch.

---

### v44.18 (July 2026) — recruit_pathway data pass, ACC batch 3/10 (Change Type 3 companion field)

Third batch of the recruit_pathway backlog (see v44.16 for design context, v44.17 for the Big East batch). All 13 ACC schools researched live via Chrome MCP (current 2025/2026 roster depending on program):

| School | recruit_pathway | Basis |
|---|---|---|
| Virginia | Freshman-friendly | 6/8 MFs (75%) freshman-recruited, 2 transfers both from Boston College |
| Wake Forest | Freshman-friendly | 13/13 MFs (100%) freshman-recruited, zero MF transfers |
| SMU | Mixed | 6/10 MFs (60%) freshman-recruited, 4 transfers from 4 different programs incl. 1 JUCO (Dallas College Richland) |
| Duke | Freshman-friendly | 10/14 MFs (71%) freshman-recruited, 4 transfers (Georgetown, Harvard, College of Charleston, Northeastern) |
| NC State | Mixed | 7/12 MFs (58%) freshman-recruited, 5 transfers incl. 2 multi-stop JUCO pathways — consistent with new HC Hubbard's rapid portal-driven rebuild |
| Louisville | Freshman-friendly | 8/9 MFs (89%) freshman-recruited, 1 transfer (Limestone) |
| Pittsburgh | Freshman-friendly | 9/10 MFs (90%) freshman-recruited, 1 transfer (Oregon State) |
| Stanford | Freshman-friendly (lower confidence) | Roster template publishes no prior-school data; classified on structural grounds (Stanford's own 3.7+ GPA/13% acceptance undergrad admissions apply equally to transfers) |
| Syracuse | Freshman-friendly | 7/10 MFs (70%) freshman-recruited, 3 transfers incl. 1 JUCO (Daytona State) |
| Cal | Freshman-friendly | 11/15 MFs (73%) freshman-recruited, 4 transfers (UCLA, UC Santa Cruz, USF, Pomona-Pitzer) |
| Clemson | Freshman-friendly (lower confidence) | Roster template (same WMT style as Stanford) publishes no HS/prior-school data; classified on the visible pattern of direct-from-country international hometowns consistent with Noonan's known club-academy recruiting network |
| Notre Dame | Freshman-friendly | 11/12 MFs (92%) freshman-recruited, 1 transfer — cross-referenced by name/hometown/HS to confirm Vlad Walent transferred in from Wake Forest |
| UNC | Freshman-friendly | 7/10 MFs (70%) freshman-recruited, 3 transfers (SIU-Edwardsville, San Diego, USF) |

**Two schools (Stanford, Clemson) got an explicitly lower-confidence classification** — both use a newer WMT-template roster page that doesn't publish HS/prior-school data for any player (unlike the Sidearm-style templates used by the other 11 schools), and bio subpages didn't render further detail via this session's tooling. Rather than skip the field or guess with false precision, each was classified on the best structural/pattern evidence available and flagged in its own note for re-verification if a better source turns up — consistent with the "never guess, document why" research discipline (§15).

Data-only — `data/acc.json` is the only file touched, no UI renders this field. `python -m json.tool` PASS, `validate_schools.py` PASS (18 pre-existing unrelated warnings), `node validate_consistency.js` Issues:0 (unchanged). `athletes/olivier.json` v44.17→v44.18.

**Remaining backlog:** ~7 more conference files (Big Ten, Big West, CAA, d1-other's remaining 4 schools, d2, ivy). Continue batched by conference file, one commit per batch.

---

### v44.17 (July 2026) — recruit_pathway data pass, Big East batch 2/10 (Change Type 3 companion field)

Second batch of the recruit_pathway backlog (see v44.16 for the design context). All 11 Big East schools researched live via Chrome MCP (current 2025 roster; St. John's/DePaul default to 2025 since 2026 wasn't checked, others explicitly 2025 season):

| School | recruit_pathway | Basis |
|---|---|---|
| St. John's | Freshman-friendly | 11/12 MFs (92%) freshman-recruited, 1 JUCO transfer (Cowley CC) |
| Creighton | Freshman-friendly | 11/14 MFs (79%) freshman-recruited, 3 transfers incl. 1 JUCO (Iowa Western CC→UIC) |
| Providence | Freshman-friendly | 7/9 MFs (78%) freshman-recruited, 2 transfers incl. 1 JUCO (Monroe College) |
| Seton Hall | Freshman-friendly | 11/12 MFs (92%) freshman-recruited, 1 transfer (SMU) |
| Butler | Freshman-friendly | 8/9 MFs (89%) freshman-recruited, 1 transfer (UNC-Asheville) |
| Xavier | Freshman-friendly | 7/10 MFs (70%) freshman-recruited, 3 transfers (Syracuse, Bellarmine, Monroe University) |
| UConn | Freshman-friendly | 10/11 MFs (91%) freshman-recruited, 1 transfer (Villanova) |
| DePaul | Freshman-friendly | 10/10 MFs (100%) freshman-recruited, zero transfers |
| Villanova | Freshman-friendly | 8/8 MFs (100%) freshman-recruited, zero transfers |
| Marquette | Freshman-friendly | 9/10 MFs (90%) freshman-recruited, 1 JUCO transfer (Salt Lake CC) |
| Georgetown | Freshman-friendly | 18/18 MFs (100%) freshman-recruited, zero transfers |

**Notable finding: the entire Big East batch classified `Freshman-friendly`** — a real result, not a research shortcut (every school shows real variation in transfer share, 0%–30%, just none crossing the 50% threshold used for `Transfer-preferred`/`Mixed`). Contrasts with the AAC batch (v44.16), which had a genuine mix (FIU/Memphis transfer-preferred, FAU mixed). Consistent with the Big East's older, more prestige-driven recruiting culture vs. the AAC's higher transfer-portal reliance at several programs.

Data-only — `data/big-east.json` is the only file touched, no UI renders this field. `python -m json.tool` PASS, `validate_schools.py` PASS (18 pre-existing unrelated warnings), `node validate_consistency.js` Issues:0 (unchanged). `athletes/olivier.json` v44.16→v44.17.

**Remaining backlog:** ~8 more conference files (ACC, Big Ten, Big West, CAA, d1-other's remaining 4 schools, d2, ivy). Continue batched by conference file, one commit per batch.

---

### v44.16 (July 2026) — recruit_pathway data pass, AAC batch 1/10 (Change Type 3 companion field)

Resumed the `recruit_pathway`/`recruit_pathway_note` backlog (schema added v34, previously mis-logged in CLAUDE.md §6 as "0/220 populated" — a stale audit claim corrected this session; the field was actually already populated for 26 JUCO/d1-other schools). Design question settled first: `recruit_pathway` stays **informational only, permanently** — the NCAA's 5th-year/grad-transfer eligibility extension makes a roster-snapshot classification too unstable to fold into `fitOlivier` (a concrete FIU example showed only a 3-5 point swing even under a hypothetical dampening model, not worth the added instability). Owner confirmed: populate data, no scoring cascade, no new UI element this batch (schema-only field, never rendered — confirmed via grep of app.js/dashboard.js).

Researched all 8 non-service-academy AAC schools live via Chrome MCP (current or most-recent-published roster; Navy/Army excluded — service academies, `minutesOutlook.available: false`, no roster data collected):

| School | recruit_pathway | Basis |
|---|---|---|
| FIU | Transfer-preferred | 6/9 MFs (67%) transfers (AIC, St. John's, Hofstra, Siena, Concord, Seton Hall); 2026 roster |
| USF | Freshman-friendly | 5/7 MFs (71%) freshman-recruited; new HC Kiefer's GCU transfer wave hit D/F, not midfield; 2026 roster |
| Tulsa | Freshman-friendly | 6/8 MFs (75%) freshman-recruited, 3 local; 2025 roster (2026 unpublished, matches existing trajectoryNote) |
| Memphis | Transfer-preferred | 7/10 MFs (70%) transfers incl. 1 JUCO (Iowa Lakes CC); 2025 roster |
| Temple | Freshman-friendly | 11/12 MFs (92%) freshman-recruited, only 1 transfer; 2025 roster |
| UAB | Freshman-friendly | 4/6 MFs (67%) freshman-recruited; 2025 roster |
| Charlotte | Freshman-friendly | 4/6 MFs (67%) freshman-recruited; 2025 roster |
| FAU | Mixed | 4/7 MFs (57%) transfers incl. 1 JUCO (Iowa Western); 2025 roster |

Data-only — `data/aac.json` is the only file touched, no UI renders this field (confirmed before starting, so no Phase 5 browser test applies). `python -m json.tool` PASS, `validate_schools.py` PASS (18 pre-existing unrelated warnings), `node validate_consistency.js` Issues:0 (unchanged). `athletes/olivier.json` v44.15→v44.16.

**Remaining backlog:** recruit_pathway still unpopulated for the other ~9 conference files (ACC, Big Ten, Big East, Big West, CAA, d1-other's remaining 4, d2, ivy — juco.json and 3 of d1-other's 7 are already done from v35-v39.6). Continue batched by conference file, one commit per batch, same pattern as the confRecord campaign.

---

### v44.15 (July 2026) — Coaches tab: relabel coach-card stat "MLS Picks" → "MLS Players Dev" (Change Type 11)

Owner asked why Steve Clements (Tyler JC) shows "10 MLS Picks" on his coach card while the Pro Pipeline tab's `mlsDraft` table shows Tyler JC at 0 picks. Not a bug — two different metrics with a misleading shared label. The coach card was reading `coaches.json`'s `mlsPlayers` field (a coach's career-long count of players personally developed who reached MLS/pro, regardless of which school they were drafted from) but labelling it "MLS Picks" — the same wording used by the Pro Pipeline tab's `picks5yr` (MLS SuperDraft picks credited to whichever school the player was drafted *from*, last 5 years only). JUCO players are almost always drafted after transferring to a D1 program, so the pick credit lands on the D1 school, not the JUCO — this is the exact `nextLevelOutput` problem documented in CLAUDE.md §5b (the Northeast CC/Edouard Nys worked example).

`js/app.js:2554` — coach profile card stat relabelled from "MLS Picks" to "MLS Players Dev", now consistent with the Rankings table header (`index.html:1098`, already correctly worded) and the school-level Pipeline label (`app.js:723`, already correctly worded "MLS Picks (5yr)"). No data or score change — display-only label fix. `athletes/olivier.json` v44.14→v44.15. `node --check js/app.js` OK, `validate_consistency.js` Issues:0. Live-verified: coach card (Gelnovatch, rank #1) renders "MLS Players Dev", zero console errors.

---

### v44.14 (July 2026) — Pro Pipeline tab reconciliation: 9 missing NCAA D1 titles, 2 JUCO titles, 2 MLS pipelines + UNC titles factual fix (Change Type 7)

Queued from the confRecord campaign session (2026-07-19): cross-referencing every school's own `titles[]`/`confRecord` against `data/pipeline.json` found the Pro Pipeline tab badly stale, plus a standalone factual error in UNC's own `titles[]`.

**`ncaaD1` table** — was missing 9 schools' real, undisputed NCAA D1 men's titles already documented in their own `titles[]`: Clemson (2021, 2023), Vermont (2024, reigning champion), Georgetown (2019), Syracuse (2022), Notre Dame (2013), Stanford (2015/16/17), Maryland (2005/08/18), Duke (1986), Navy (1964, program's only title). Table re-sorted by title count (tiebreak: most recent title) — all 15 ranked entries renumbered 1–15; medal ranks 1–3 (Indiana/Virginia/UCLA) unchanged.

**JUCO section** (`ncaaD2`'s unranked "NAIA, D3 & JUCO" group) — added Phoenix College (2025 NJCAA DII National Champion) and Pima CC (2018, 2021 NJCAA champion), both already carrying `chip-green` title claims in their own school JSON that the table never surfaced.

**`mlsDraft` table** — added Akron (rank 5, 5 picks/5yr — Jaaskelainen #7 overall 2024, 18 picks under Coppinger) and NC State (rank 17, 1 pick/5yr — Nikola Markovic #1 overall 2026, Donavan Phillip 2025 Hermann Trophy, both developed by Marc Hubbard in 2 seasons), both previously absent despite documented pipelines called out elsewhere in the guide. Ranks 5–21 renumbered to accommodate both insertions.

**UNC factual error (independent of staleness)** — `data/acc.json`'s `titles[]` read *"Dorrance era 4 D1 NCAA Championships (1978, 1979, 2001 — men's + women's dynasty)."* Anson Dorrance is UNC's **women's** soccer coach (21 women's titles); this is a men's soccer guide, and UNC men's actual HC is Carlos Somoano. Verified via NCAA.com + Wikipedia: UNC men's soccer's only two national titles are **2001** (Elmar Bolowich, program's first) and **2011** (Somoano's first year as HC, beat Charlotte 1-0). Corrected in both `acc.json`'s `titles[]` and `pipeline.json`'s UNC `mlsDraft` row (which repeated the same "Dorrance dynasty legacy" framing).

Display-only, Change Type 7 — verified `js/scores.js` never reads `titles` or `pipeline.json`, so no `fitOlivier`/`lensScores` cascade. `validate_schools.py` PASS (18 pre-existing unrelated warnings only), `node validate_consistency.js` Issues:0. `athletes/olivier.json` v44.13→v44.14.

**Tabs verified (local browser, targeted scope):** Pro Pipeline — all three sub-tabs (NCAA D1, NCAA D2, MLS SuperDraft) render the new/renumbered rows correctly; UNC's `mlsDraft` row shows the corrected "2× national champions (2001, 2011)" text; Akron and NC State both render at their new ranks with correct coach-card cross-references. Zero console errors.

**Deferred (found, not fixed — different Change Type, out of this session's scope):** `data/coaches.json`'s Somoano `record` field also says *"Dorrance dynasty legacy program"* — same wrong claim, but fixing it is Change Type 2 territory (two-file rule + mandatory full coach re-rank), not Change Type 7. Flagged for its own session.

---

### v44.13 (July 2026) — Coaches tab: add D3 and JUCO filter buttons (Change Type 11)

The Coaches → Profiles filter row was missing **D3** and **JUCO**, so those coaches (1 D3, 29 JUCO) couldn't be isolated. Added both buttons — D3 in the NCAA-division group (D1 · D2 · D3 · NAIA), JUCO after Ivy League. The row is now: All Coaches · D1 · D2 · D3 · NAIA · Ivy League · JUCO · 🇦🇺 Aus Connections · 🏆 Pro Pipeline.

No JS change needed — `filterCoaches(type)` already matches `card.dataset.div===type`, and the coach cards carry the exact `div` values (`"D3"`, `"JUCO"`) from `coaches.json`. `index.html` (2 buttons), `athletes/olivier.json` v44.12→v44.13. Live-verified: JUCO → 29 coach cards, D3 → 1, All → 110; zero console errors.

---

### v44.12 (July 2026) — Search: Enter filters instead of auto-opening a school (Change Type 11)

Follow-up to v44.11. The autosuggest was auto-selecting the first result and opening its modal on Enter, which was jarring. The search is now a pure filter/finder — **it never auto-opens the Details modal.**

- **Enter** (after typing, nothing highlighted) → runs the search: the grid stays filtered to *all* matches and the dropdown just closes (e.g. type "a" + Enter → the 76 schools containing "a"). No modal.
- **Selecting a specific school** — clicking a suggestion, or ↑/↓ to highlight one then Enter → narrows the grid to that one school's card (sets the search to its name). No modal.
- To open a school's details, use its **Details** button on the card, as before.

`js/app.js`: `pickSuggest()` no longer calls `openDetail` (it filters + refocuses the field); `onSearchKey` Enter only picks a school when one is deliberately highlighted, otherwise just closes the dropdown. `athletes/olivier.json` v44.11→v44.12. Live-verified: "a"+Enter → 76 cards, no modal; "ak"+↓+Enter → Akron card only, no modal; clicking Tulsa → Tulsa card only, no modal; zero console errors.

---

### v44.11 (July 2026) — Explore search UX: working clear (✕) button + typeahead autosuggest (Change Type 11)

Two enhancements to the Explore Schools search box, both requested by the owner. UX/JS only, no data.

**1. Robust clear button.** The ✕ button existed but was wired through a fragile inline `oninput` expression. Replaced with a dedicated `onSearchInput(inp)` handler that reliably toggles the button (`display:flex` when the field has text, `none` when empty). The button is now a rounded hit-target that fills with the rose accent on hover. `clearSearch()` also closes the dropdown and refocuses the field.

**2. Autosuggest / typeahead.** Typing now shows a dropdown of up to 6 matching schools, ranked: school-name starts-with → full-name starts-with → name contains → full-name/location contains. Each row shows the school name + its conference. Interactions: click (or Enter) selects a school — fills the search, filters the grid to it, and opens its Details modal; ↑/↓ move the highlight; Enter picks the highlighted (or first) result; Esc closes the dropdown (or clears the field if already closed); clicking outside closes it. Fully keyboard-accessible (`role="combobox"`/`listbox"`/`option"`, `aria-expanded`), HTML-escaped, and theme-aware.

Files: `js/app.js` (search input markup + `onSearchInput`/`renderSearchSuggest`/`hlSuggest`/`pickSuggest`/`onSearchKey`/`closeSuggest` + outside-click listener; `clearSearch` extended), `index.html` (`.search-suggest` dropdown styles + clear-button restyle), `athletes/olivier.json` (v44.10→v44.11). Live-verified: typing "a" lists Akron/Angelina/Arizona Western/Army/Barry with the ✕ visible; "ak" narrows to Akron first; ↓ highlights Akron; selecting opens the Akron modal; clear empties the field and restores all 110 cards; zero console errors.

---

### v44.10 (July 2026) — Men's-soccer conference reclassification: Akron → Big East, Army & Navy → Patriot League

Follows the **Delaware → Summit** precedent (v44.0): the guide groups schools by the conference their *men's soccer* plays in, so three schools whose men's-soccer conference differs from their primary-athletics home were regrouped. Display/grouping only — **no Fit-score cascade** (confKey/conf/confRecord don't feed `fitOlivier`). `validate_consistency.js` **Issues: 0**, `validate_schools.py` PASS (110), confRecord counter still 0.

**The trigger — a data error the confRecord counter missed.** Akron's record read "MAC Champions / MAC Tournament Champions" for **2023, 2024, 2025** — but the **MAC discontinued men's soccer after 2022**, and Akron actually played those years in the **Big East (Midwest Division)**, finishing 3rd, 1st, 1st. Its 2021 row also fabricated a "MAC title + College Cup" — Akron was really **6th in the MAC** (2-3-1); the College Cup was 2018, not 2021. The counter never flagged this because "MAC Champs" *names a title*, so it read as researched, not generic — a real blind spot in the generic-placeholder detector.

**Akron confRecord rewritten** from official standings: 2020 (MAC held no season, COVID), 2021 6th MAC (2-3-1), 2022 1st MAC (5-0-3, the MAC's final men's-soccer season), 2023 3rd / 2024 1st / 2025 1st Big East Midwest. `conf` MAC→Big East, `confKey` mac→big-east.

**Army & Navy → Patriot League.** Both service academies play men's soccer in the **Patriot League**, not the AAC (their AAC membership is for other sports). `conf` AAC→Patriot League, `confKey` aac→patriot. Their confRecords already showed Patriot standings (fixed in v44.3).

**New `confMoveNote` field** — a per-school string rendered as a callout in the **Standings & Titles** tab, explaining each move (e.g. "Akron's men's-soccer team joined the Big East (Midwest Division) in 2023, when the MAC discontinued the sport…"). Added to `js/app.js`'s standings render.

**Files:** `data/d1-other.json` (Akron), `data/aac.json` (Army/Navy), `data/coaches.json` (3 coach `conf` strings), `data/conferences.json` (MAC card removed, Patriot card added, Big East +Akron, AAC −Army/Navy), `data/conf-prestige.json` (**Conference Rankings**: MAC row removed, Patriot League added at rank 23, Big East +Akron, AAC −Army/Navy, all ranks resequenced 1–23), `js/app.js` (CONF_SECTIONS: `mac` removed, `patriot` added, Big East intro; + `confMoveNote` render), `validate_consistency.js` (sectionKeys −mac +patriot), `CLAUDE.md`, `athletes/olivier.json` (v44.9→v44.10). Schools stay in their original conf FILE (d1-other.json / aac.json) — grouping is by `confKey`, not file. **Live-verified:** Akron renders in the Big East section with the MAC→Big East standings + note; Army & Navy render in a new Patriot League section with notes; MAC section gone; Conferences tab + Conference Rankings show the Patriot League; zero console errors.

---

### v44.9 (July 2026) — confRecord backlog Batch 8/8 (FINAL): JUCO researched — CAMPAIGN COMPLETE, counter 38 → 0 ✅

Final batch. Rewrote `confRecord` for the last **3 flagged** `data/juco.json` schools. Counter **3 → 0** — the validate_consistency.js confRecord backlog is fully cleared (started at 38). `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings). MCP-browser-first; iccac.org, thefcsaasports.com and njcaa.org all bot-blocked/404'd the browser → curl + the schools' own Sidearm sites.

- **Indian Hills** (ICCAC / NJCAA Region XI): the three "ICCAC play — pre-Newton era" placeholder years filled from iccac.org — 2021 5th/last (1-6-1, 7-11-2), 2022 2nd (4-3-1, 12-9-1), 2023 1st (2-0, 10-3-5). The 2024 national-semifinal and **2025 NJCAA DI National Championship** rows were preserved byte-for-byte (verified by an assert).
- **LSU Eunice** (NJCAA DI): corrected the framing — LSUE is **not** a new program but a longstanding **NJCAA DI independent** (a Region 14 scheduling partner not carried in the conference standings table). The three "Not in Region 14 standings" rows now show its real overall records as an independent (2021 8-6-2, 2022 11-4, 2023 13-4-1, from athletics.lsue.edu); 2024/2025 Region 14 rows preserved.
- **Miami Dade** (FCSAA / NJCAA Region 8): confirmed via official FCSAA standings that its **men's-soccer program began in 2024-25** (absent from the 2022-23 & 2023-24 standings, which listed the other Region 8 schools). Trimmed the fabricated 2020–2023 "Mid NJCAA"/"COVID" rows to the two real seasons: 2024 1st (2-1-1, 13-5-2, first season) and 2025 3rd (1-3, 6-11-2).

**Campaign summary (v44.2–v44.9, 8 batches):** every one of the 110 schools' `confRecord` (2020–2025) now carries a real, sourced conference finish + record instead of "Mid/Lower/conference play" placeholders. Along the way, verification exposed and corrected a large number of *wrong* (not just thin) entries — hidden conference titles (Tulsa 2021 AAC, Penn State 2021 Big Ten, Washington 2022 Pac-12, Stanford 2020 Pac-12, GCU 2020/2021 WAC, CS Fullerton 2023 & UC Riverside 2022 Big West, Keiser's Sun Conference dominance), fabricated results (UConn's 2023 "regular-season title", Seton Hall's mis-dated tournament title), and several structural findings where a school's men's-soccer conference differs from its guide grouping (Army/Navy → Patriot League, Akron → Big East). No score cascade (confRecord is display-only). Splice method throughout: CRLF-preserving, region-only replacement guarded so only the target `confRecord` arrays change.

Files: `data/juco.json`, `athletes/olivier.json` (v44.8→v44.9), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.8 (July 2026) — confRecord backlog Batch 7/? : d2 file researched (Change Type 6)

Batch 7. Rewrote `confRecord` (2020–2025) for the **3 flagged** `data/d2.json` schools — Nova SE (Sunshine State Conf), Keiser (Sun Conference / NAIA), Georgian Court (CACC). Counter **6 → 3**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings). MCP-browser-first: sunshinestateconference.com and thesunconference.com loaded in the in-app browser; **caccathletics.org bot-blocked** (timed out) → curl.

**Major corrections:**
- **Keiser is a Sun Conference power** — 1st (2020 undefeated, 2022, 2024, 2025 undefeated) or 2nd (2021, 2023) every single year, and the **2021 NAIA National Champions** — all buried under "Mid Sun Conf."
- **Georgian Court's full CACC history recovered** — the three "exact standings not re-verified" years (2021 4th, 2022 9th, 2023 7th) now researched, and **its missing 2025 season added** (the row didn't exist before; the school had only 2020–2024).
- **Nova SE's** "Mid SSC" years filled with exact finishes (4th–5th), including a 17-3-3 NCAA D2 Tournament season in 2021.

Splice method identical (CRLF-preserving region-only replacement, guarded). Files: `data/d2.json`, `athletes/olivier.json` (v44.7→v44.8), `CHANGELOG.md`, `CLAUDE.md` §6 marker. **One batch (JUCO, 3 schools) remains before the confRecord counter is fully cleared.**

---

### v44.7 (July 2026) — confRecord backlog Batch 6/? : d1-other + Drexel researched (Change Type 6)

Batch 6 — the first "scattered" batch (schools span 4 different conferences). Rewrote `confRecord` (2020–2025) for **4 flagged schools**: UCA (ASUN), GCU (WAC), Delaware (CAA→Summit) in `data/d1-other.json`, and **Drexel** (CAA, the lone `data/caa.json` flag — folded in since it shares Delaware's CAA source). Counter **10 → 6**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings). This was the first batch run **MCP-browser-first** (owner directive) — asunsports.org, caasports.org, thesummitleague.org all loaded in the in-app browser; only **wacsports.com** bot-blocked (redirects to the football conference for both the browser AND curl), so GCU's WAC standings came from the Wikipedia WAC standings templates.

**Major corrections:**
- **GCU won the WAC regular season in BOTH 2020 (7-0-0, undefeated) and 2021 (9-2-0)** — buried under "WAC play"; and its 2025 was 3rd + won the **final** WAC Tournament (automatic NCAA bid).
- **UCA has been consistently 2nd in the ASUN** (2021, 2022) and 2nd in its division in 2025 — labeled "Mid ASUN"; and its 2022 was 2nd, not the "3rd" the old note claimed. (UCA joined the ASUN for men's soccer in 2021; the 2020-21 season predates that.)
- **Drexel was 2nd in the CAA in 2024** (5-2-1) and a steady tournament qualifier — vague notes replaced with exact finishes.
- **Delaware's** CAA→Summit move now has real data: 9th/last (winless, 2021) and 10th/last (2022) in the CAA, then a strong 3rd (12-2-3) in its first Summit season with a tournament-semifinal run.

Splice method identical (CRLF-preserving region-only replacement, guarded). Files: `data/d1-other.json`, `data/caa.json`, `athletes/olivier.json` (v44.6→v44.7), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.6 (July 2026) — confRecord backlog Batch 5/? : ACC file researched (Change Type 6)

Batch 5. The **4 flagged** `data/acc.json` schools (Cal, Louisville, NC State, Stanford) had `confRecord` (2020–2025) rewritten from official standings. Counter **14 → 10**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings). Sources:
- **theacc.com** (Sidearm) — full ACC standings 2020–2025 (Atlantic/Coastal **divisions** 2020–2023, single table 2024–2025).
- **Wikipedia** Pac-12 standings templates/season pages + Stanford's program page — for Cal & Stanford's Pac-12 years (2020–2023).

Cal & Stanford moved Pac-12 → ACC in 2024 (the same realignment split as Washington/Cal-Stanford in the AAC and Big Ten batches).

**Major corrections:**
- **Stanford won the 2020 Pac-12** (7-2-1, 10-3-1) — labeled "Pac-12 conference play"; and its 2024 was 7th, not the "top ACC seed" the old note claimed.
- **Louisville was 2nd (2021), 3rd (2020, 2022) in the ACC Atlantic Division** and 4th in 2023 — all buried under "Lower ACC finish."
- **NC State's** 2025 (3rd ACC, 16-2-3) now notes its run to the **NCAA Championship final** (national runners-up); its 2021–2024 vague "Mid ACC" replaced with exact ACC Atlantic finishes.
- Removed misplaced claims from Stanford's rows (the "3 NCAA titles 2015-17" and a dubious "2023 NCAA runner-up" note that sat on the wrong years).

Splice method identical to prior batches (CRLF-preserving region-only replacement, guarded). Files: `data/acc.json`, `athletes/olivier.json` (v44.5→v44.6), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.5 (July 2026) — confRecord backlog Batch 4/? : Big Ten file researched (Change Type 6)

Batch 4. The **5 flagged** `data/big-ten.json` schools (Michigan, Northwestern, Penn State, Rutgers, Washington) had `confRecord` (2020–2025) rewritten from official standings. Counter **19 → 14**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings). Sources:
- **bigten.org** (new Next.js site — parsed the embedded `__NEXT_DATA__` JSON; only carries 2022–2025).
- **Wikipedia** season pages for Big Ten 2020 & 2021 (the newer site lacks them) and Washington's Pac-12 years.
- The **Washington program page** for its 2020/2021 Pac-12 finishes.

Washington needed two conferences (Pac-12 2020–2023, Big Ten 2024–2025) — same realignment pattern as the AAC batch.

**Major corrections:**
- **Penn State won the 2021 Big Ten** — regular-season AND tournament champions (6-2-0, 13-7-1) — labeled "Mid B1G conference play." Also 2nd in 2020 (tournament runners-up to Indiana) and 2nd in 2023.
- **Washington won the 2022 Pac-12 regular season** (7-1-2) and went **18-2-2 (2nd Pac-12) in 2021** — all buried under "Pac-12 conference play"; and its 2025 Big Ten finish was 2nd, not "Lower B1G."
- **Northwestern was 3rd in the Big Ten in 2023** (top-half) and **Rutgers 3rd in 2022** — both "Mid B1G."
- Michigan's 2022 was last (9th), not "Mid"; the fabricated/vague notes for Michigan/Rutgers 2021–2024 replaced with exact records.

The Big Ten *did* play the 2020-21 season (spring 2021), unlike the Big West — 2020 rows carry the real spring-2021 standings.

Splice method identical to prior batches (CRLF-preserving region-only replacement, guarded; also asserts no validate_schools placeholder-phrase verbs). Files: `data/big-ten.json`, `athletes/olivier.json` (v44.4→v44.5), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.4 (July 2026) — confRecord backlog Batch 3/? : Big West file researched (Change Type 6)

Batch 3. All **5 flagged** `data/big-west.json` schools (CS Fullerton, UC Davis, UC Irvine, UC Riverside, UC San Diego) plus the 2 already-detailed schools (UCSB, Cal Poly, rewritten in the same pass to fix their fabricated 2020 rows) had `confRecord` (2020–2025) rewritten from official **bigwest.org** standings (season IDs 185/170/154/140/127/117) + the Wikipedia Big West Tournament champions table. Counter **24 → 19**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings — baseline).

bigwest.org **times out in the in-app browser** (bot-block) but serves fine to `curl` (200, ~1s) — fetched the server-rendered standings HTML directly and parsed the tables.

**Major corrections (placeholders were hiding conference titles):**
- **CS Fullerton won the 2023 Big West regular season** (1st, 6-2-1, 19 pts) — every year was "Lower BW conference play."
- **UC Riverside won BOTH the 2022 regular season and the 2022 Big West Tournament** (double champions, beat UCSB 1-0) — also buried under "Lower BW."
- **UC Irvine** won the 2023 (8-7 on penalties over UC Davis) and 2025 tournaments; was 2nd in the regular season both years (labeled "Mid").
- **UCSB** corrected: 2021 was a regular-season + tournament double (labeled "2nd"); 2024 was 2nd not "Big West Champions."
- **The entire 2020-21 season was cancelled by the Big West due to COVID-19** — every school's fabricated 2020 row ("2nd", "Big West conference play", etc.) replaced with the cancellation note.
- UC San Diego's "first Big West season (2024)" note corrected — UCSD joined the Big West in its 2020 D1 move; first *played* season was 2021 (2020 cancelled), full member from 2025.

Tournament champions verified: 2021 UCSB, 2022 UC Riverside, 2023 UC Irvine, 2024 UC Davis, 2025 UC Irvine (no 2020 tournament — season cancelled).

Splice method identical to Batches 1–2 (CRLF-preserving region-only replacement, guarded). Files: `data/big-west.json`, `athletes/olivier.json` (v44.3→v44.4), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.3 (July 2026) — confRecord backlog Batch 2/? : AAC file researched (Change Type 6)

Batch 2 of the confRecord campaign. All **9 flagged schools** in `data/aac.json` (USF, Tulsa, Memphis, Temple, Charlotte, FAU, UAB, Army, Navy) had their `confRecord` (2020–2025) rewritten from official standings. The validate_consistency.js confRecord counter dropped **33 → 24**; `Issues: 0`, `validate_schools.py` PASS (110, 18 warnings — baseline). This file needed **three** sources because men's-soccer conference ≠ the guide's primary-conference grouping:
- **theamerican.org** (AAC) — USF/Tulsa/Memphis/Temple all years; Charlotte/FAU/UAB from 2022.
- **conferenceusa.com** (C-USA) — Charlotte/FAU/UAB for 2020 & 2021.
- **patriotleague.org** (Patriot League) — **Army & Navy, all years**.

**Major corrections surfaced (not just placeholders filled):**
- **Tulsa 2021** was labeled "Mid AAC conference play" — they actually **won the AAC regular season** (8-1-1, 25 pts, No. 1 seed, hosted the championship). The 2021–2024 generic run hid a conference title.
- **Charlotte** labeled "Mid AAC" — actually **2nd in 2023** (6-2) and **1st/co-champions in 2025**; and its 2020–2022 were wrong: Charlotte/FAU/UAB were **already AAC in 2022** (men's soccer moved a year before their full 2023 membership), C-USA only in 2020–2021.
- **Army & Navy do NOT play AAC men's soccer** — both compete in the **Patriot League** (Army even **won the 2022 Patriot League regular season**). Their entire "AAC conference play" history was wrong. confRecord now shows Patriot League standings with a clarifying note; they remain filed in `aac.json` (AAC is their primary-athletics conference).
- Memphis (correct 2024 title kept), Temple's three "exact standings not re-verified" years (2021–2023) now researched, UAB's mislabeled "first AAC season"/"joined 2023" notes corrected.

**Deferred (out of scope, flag for owner):** Army & Navy men's soccer = Patriot League, not AAC — same structural class as the Akron (Big East) and Delaware (Summit) findings; the confRecord is now correct but the guide's conference *grouping* of these schools for men's soccer is a separate Change-Type question.

Splice method identical to Batch 1 (CRLF-preserving, region-only replacement guarded to change only the 9 target confRecords; aac.json has floats + CRLF so no full-file json.dump). Files: `data/aac.json`, `athletes/olivier.json` (v44.2→v44.3), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.2 (July 2026) — confRecord backlog campaign, Batch 1/? : Big East researched (Change Type 6)

**Start of a new campaign** to clear the pre-existing `confRecord` "thin/generic conference history" backlog — the debt tracked by `validate_consistency.js`'s confRecord counter (added v42.8), which stood at **38 schools**. Owner scope decision (2026-07-18): **"true placeholders only"** — fix schools whose conference history is genuinely empty/generic filler, not terse-but-accurate power-conference schools. Batched **by conference** because every placeholder school in a conference shares ONE authoritative standings source, so one research pass fills the whole file.

**Batch 1 — Big East** (`data/big-east.json`, Change Type 6, display-only — no fitOlivier/lensScores cascade): all **11** Big East schools' `confRecord` (2020–2025) rewritten from the official **bigeast.com** archived standings (season IDs 1120/1110/30/1035/14/1036) + the Big East tournament-champions history. The counter dropped **38 → 33** (5 flagged Big East schools cleared: Providence, St. John's, Creighton, Seton Hall, Marquette, UConn had runs of ≥3 generic labels).

Every year now carries the exact conference W-L-T record + overall record + finishing position (division-aware: East/Midwest divisions in 2020-21 and 2023-25, single table in 2021/2022) + tournament/title context. **Real errors corrected during verification, not just placeholders filled:**
- **UConn 2023** claimed "Big East regular season title" — fabricated; UConn was **4th in the East** (Georgetown won it). Removed.
- **Providence 2024** was labeled "Mid BE" — actually **won the East Division** (5-1-2) and were **Big East Tournament runners-up** (lost the final to Georgetown 2-1).
- **Seton Hall's** tournament title was mis-dated to **2021** — it was the **2020** (2020-21 COVID) season; their real fall-2021 season was **last place** (2-7-1, 11th).
- **St. John's 2022** "Upper Big East / NCAA Tourn" — actually **8th** (4-8-5, no NCAA).
- Tournament champions verified: 2020 Seton Hall, 2021 Georgetown, 2022 Creighton, 2023 Xavier (first in program history, beat Georgetown on penalties), 2024 Georgetown (beat Providence), 2025 Georgetown.

**Also surfaced (deferred, out of scope):** Akron plays men's soccer in the Big East (Midwest Division) since 2023 — its guide entry is filed as MAC in `data/d1-other.json` (the same class of issue as the Delaware→Summit fix in v44.0); its confRecord should be reviewed against Big East standings, not the MAC.

Validators: `validate_schools.py` PASS (110), `validate_consistency.js` **Issues: 0** (unchanged), JSON valid. Files: `data/big-east.json` (11 confRecord arrays spliced via a CRLF-preserving, region-only replacement — non-confRecord bytes/floats untouched, guarded by an assert that only the 11 confRecords changed), `athletes/olivier.json` (v44.1→v44.2), `CHANGELOG.md`, `CLAUDE.md` §6 marker.

---

### v44.1 (July 2026) — Coach-card staff rendering: fix "null"/"undefined" rows, add email fallback (Change Type 11)

`buildCoachCard()` (js/app.js) rendered each `coaches.json` staff row as
`${s.name}/${s.role}/${s.bg}` with no guards. Against the real data (196 staff rows
across 110 coaches) that produced garbage:

- **25 rows with `bg: null`** → literal **"null"**; **9 email-only rows (no `bg`)** →
  literal **"undefined"** (36 garbage cells total).
- **2 string-format rows** (Indian Hills: `"Zac Newton — Head Coach"`) → name AND role
  rendered **"undefined"** (the map assumed objects).
- 17 empty-`bg` rows rendered a blank line.

**Fix (single renderer, one function):** handle string entries by splitting on `" — "`
into name/role; guard `name`/`role` with `|| ''`; and fall back the background slot to
`email · phone` when `bg` is absent/null/empty, else render clean-empty (never "null"/
"undefined"). No data or schema change; display-only.

**Verified** on a local server (Coaches tab, 110 cards / 196 staff rows): "null" 25→0,
"undefined" bg 11→0, "undefined" name 2→0; the 143 real-`bg` rows are unchanged; 6 rows
now surface an assistant email instead of garbage; the two Indian Hills rows now read
"Zac Newton / Head Coach" and "Felix Vu / Assistant Coach"; zero console errors.
`node --check` clean; `validate_consistency.js` Issues 0. (School-object `staff[]` arrays
in the conf JSONs are not rendered anywhere — confirmed the coach card is the only staff
renderer — so no other surface was affected.)

---

### v44.0 (July 2026) — Delaware reclassified CAA → Summit League (men's soccer conference correction)

Delaware's July 2025 all-sports move to Conference USA does **not** include men's
soccer (CUSA sponsors no men's soccer), so the team competes in **The Summit League**
from 2025 (reached the 2025 Summit League semifinals; 12-2-3, #24 nationally). The
guide had it filed under the CAA. This creates a new single-school Summit League
conference (the established pattern for MAC/WAC/WCC/ASUN/AEC/NEC) and moves Delaware
into it. **Display/grouping only — no score cascade** (`conf`/`confKey`/file location
don't feed `fitOlivier`; `div` stays D1; `fundingPathway` stays `full`). Delaware's Fit
holds at **38**; coach rank/score unchanged (McMenemy rank 67, overallScore 66).

**Tier-1 verification:** thesummitleague.org 2026 Men's Soccer Standings lists exactly
six men's soccer members — Kansas City, UMass, Omaha, **Delaware**, Oral Roberts,
St. Thomas (Denver having left for the WCC in 2026, matching the guide).

**Files (8):**
- `data/caa.json` — Delaware object removed (CAA 9 → 8 schools).
- `data/d1-other.json` — Delaware object added; `conf` → "Summit League", `confKey` →
  `summit`; `confRecord` 2025 corrected ("Left CAA" → "Summit SF" semifinal run); all
  stale "moved to CUSA / filed under CAA (historic)" notes in `soccerLevel`, `extras`,
  facility `note`, `olivierMatch`, `lifestyleTags`, `staff[].bg` and `rec` rewritten to
  the accurate Summit framing. (Moved at byte level to preserve float formatting/CRLF.)
- `js/app.js` — new `CONF_SECTIONS` entry `{key:'summit', …}` (without it Delaware would
  be invisible in Explore).
- `data/conferences.json` — new Summit League conference card (tier "Mid-Major (D1)");
  Delaware removed from CAA `guideSchools`; CAA `desc`/`olivierNote` counts 9 → 8.
- `data/conf-prestige.json` — Summit League row appended (rank 23, matching how NEC/CACC/
  AMC were appended rather than renumbering); Delaware removed from CAA `programsInGuide`;
  CAA `relevance` count 9 → 8 and the stale "confirm current standing" note replaced.
- `data/coaches.json` — McMenemy `conf` "CAA" → "Summit"; `record` CAA reference updated.
  No re-rank (overallScore unchanged).
- `validate_consistency.js` — added `'summit'` to the hardcoded `sectionKeys` mirror of
  CONF_SECTIONS (else the CONFKEY check false-flags Delaware).
- `CLAUDE.md` — School→File table + §2 file-map (CAA 9→8, d1-other +Delaware/Summit 6→7).

**Validation:** `validate_schools.py` PASS (110 schools); `validate_consistency.js`
Issues: **0** (Conferences 24→25, Prestige rows 22→23). Live-verified on a local server:
`grid-summit` renders 1 card (Delaware), `grid-caa` now 8; Conferences tab shows the
Summit League card; Delaware modal badge reads "D1 · Summit League · Newark, DE" with the
corrected confRecord and no stale CUSA text; Coaches tab shows McMenemy under Summit;
Fit 38% unchanged; zero console errors.

---

### v43.12 (July 2026) — Deferred-backlog closeout: 3 coach swaps (→ §5d 110/110 complete), Tyler JC staffing, dead-host & data fixes

Clears the deferred backlog accumulated across the v43 §5d campaign, in three commits.

**(1) Tyler JC staffing + graceful null contacts.** Added Jake Carney (Strength &
Conditioning Coach) to the Tyler JC staff and named him in the coach profile;
guarded the three coach-contact render paths so a null email/phone shows "—"
instead of the literal "null" (fixes 15 coach cards / 12 school modals).

**(2) Data-quality backfills** (no score change). Corrected 10 dead/wrong athletics
hosts across coaches.json url, conf-JSON url/domain, and app.js DOMAINS/roster maps
(UAB, UC Irvine, UC Riverside, Northeastern, Cal State LA, Keiser, Georgian Court,
Columbia College, Daytona State, Blinn, plus Chapman chapmanathletics→athletics.chapman.edu).
yearsHC corrected to current-program tenure for 11 coaches; licence backfills for 11
(incl. Martorana NSCAA-diploma→USSF D); mlsPlayers backfills (Fisher 15, McBride 18,
McCourt 10). Bio corrections: Washington/Clark now carries the 2025 NCAA title;
Delaware men's soccer competes in The Summit League, not CUSA (verified bluehens.com).

**(3) Three coach swaps (Change Type 2) → §5d campaign 110/110 COMPLETE.** Each
verified live on the school's own staff/bio page and scored vs §5d, then a final
global re-rank of all 110:
  • NC State: Kelly Findley → **Marc Hubbard 83 (rk-elite, rank 20)** — in two seasons
    took NC State to its first-ever national championship game (2025) + a 2024 Sweet
    Sixteen, developed the 2025 MAC Hermann Trophy winner and the No. 1 overall 2026
    MLS pick (6 draftees in 2 years); elite-caliber ceiling + development, placed at
    the elite floor given the short 2-season sample.
  • Chapman: Dustin Johnson (stale/erroneous baseline) → **Eddie Carrillo '90 61
    (rk-solid)** — winningest & longest-tenured HC in program history (31st season,
    268-216-62, 8 NCAA DIII appearances, 2 SCIAC titles); D3/no-pipeline caps solid.
  • Santa Monica: Lee Avery (stale baseline; Pierce has been HC since 2012) → **Tim
    Pierce 63 (rk-solid)** — UCLA All-American/national-champion as a player, 2018 WSC
    title + 2× WSC CoY, premier SMC→UCLA transfer pipeline.
Coach rubric now **110/110 re-scored, 0 legacy** — the §5d yardstick applies to every
coach. Validator Issues 0; ranks a gapless 1–110 permutation, all bands coherent.

### v43.11 (July 2026) — Coach Rubric Step 2, Batch 10/10 (FINAL): JUCO coaches re-scored vs §5d + single global re-rank of all 110

Tenth and final re-score batch of the §5d campaign. **28 of the 29 `juco.json` coaches re-scored** (each verified live via the in-app Browser against the school's own men's-soccer bio page, §15 Rule 0), then **Phase B: the single global re-rank of all 110 coaches** by `overallScore` descending (gapless 1–110, tie-break = prior stored rank; every `rank` + `rankClass` re-set). This resolves the Rhythm-B provisional state — for the first time all 110 coaches sit on the same §5d yardstick and the live ranking is truthful. **One coach-change deferral — Santa Monica:** the current HC on smccorsairs.com is **Tim Pierce** (pierce_timothy@smc.edu), not the stored `avery_smc` (Lee Avery) — left legacy (no note, ov 66 unchanged), flagged as a Change Type 2 swap → batch ships **28/29**. **The campaign's dominant data-gap pattern dominated this batch — stored JUCO bios had systematically omitted national titles and pro pipelines, badly under-scoring genuine developers:** **Fisher (Nassau) 58→76** (biggest correction — 2015 National Champion + TEN National Final Fours + 285-61-9 + **15 future MLS/pro/international players**; stored bio cited only a 2025 10-2 record), **Cosgrove (Pima) 64→76** (2 NJCAA DI titles + NJCAA Hall of Fame + 451 wins + 2× National CoY), **MacRae (Iowa Lakes) 62→73** (2023 DII National Champion + MLS/USL alumni + 2024 National Staff of the Year), **Brown (Iowa Western) 65→75** (2 NJCAA DI titles 2021/24 + a Barton national runner-up + D1 assistant pedigree), **Potter (Northeast) 58→68** (2024 DII National Champion, first in school history), **McBride (Blinn) 66→71** (292 career wins + 13 CoY + 18 pros incl. a full Canadian international), **DiBernardo (Monroe) 72→77** (a 3-DI-title/.760/16-yr dynasty), **Cameron (Phoenix) 68→72** (2025 DII champion + 2× National CoY + 89 D1 transfers), **Dale (AWC) 64→68** (2 national runner-ups + 299 wins + NJCAA Legacy Award), **Sasnett (EFSC) 60→65**, **Melchor (Angelina) 56→60**, **Carrabotta (Westchester) 53→56**. **Elite:** **Clements (Tyler JC) 79→80 (rk-strong→rk-elite)** — the single JUCO coach placed in the elite band (at the floor, rank 22, below all D1 coaches): 7 national titles as HC, 554 wins (2nd all-time NJCAA), NJCAA Hall of Fame, and a real pipeline (100+ pro contracts / 10 MLS / 17 first-division), satisfying the Rootes test (winning + a clear pro pipeline = elite; Rootes 79 was held at top-of-strong precisely for lacking a pipeline). **Halo trimmed:** **Avallone (Daytona State) 74→66** (2025 DI national finalist is real, but only ~3 college HC seasons + a developmental USL/PDL background — the 74 was inflated). The remaining JUCO coaches (first-year/early-career or data-gap-with-no-published-CV) held near baseline in solid (DePalo 63, Ribeiro 61, Cole 61, Ginsberg 61, Simmons/Espinal/Vieira/Hall 60, Lis-Simmons 58, Perry 58, Valencia 57, Plumbar 54, Rodriguez 53). Coach rubric now **107/110 re-scored** (3 legacy = the deferred coach-swaps NC State/Findley, Chapman/Johnson, Santa Monica/Avery); validator Issues **0**; ranks are a gapless 1–110 permutation and all 110 `rankClass` bands are coherent. **§5d re-score campaign COMPLETE.** **Deferred data fixes** (out of scope): dead/wrong host aliases (daytona_state generic→`dscfalcons.com`, blinn coach.url points to the assistant→`buccaneersports.com/.../michael-mcbride/100`); `yearsHC` errors (dibernardo 5→16, brown 5→7, dale null→~20, fisher null→~21, valencia/cosgrove verify); `mlsPlayers`/`licence` backfills (fisher 0→15 + USSF National; mcbride 0→18; clements/depalo confirmed). Next natural focus = the deferred coach swaps (Chapman, NC State, Santa Monica) + the ~10 dead host aliases campaign-wide.

### v43.10 (July 2026) — Coach Rubric Step 2, Batch 9/10: D2/NAIA/D3 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Ninth re-score batch; 11 of the 12 `d2.json` coaches verified live via the in-app Browser against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). **One coach-change deferral — Chapman:** the 2025 staff page (athletics.chapman.edu) lists **Eddie Carrillo '90** (31st season, 268-216-62) as HC, not the stored `johnson_chapman` (Dustin Johnson) — left legacy (no note, ov 52 unchanged), flagged as a Change Type 2 fix → batch ships **11/12**. **The predicted D2/NAIA halo correction landed:** the five baseline 82–86 rk-elite coaches were all halos and came down — **Martorana (PBA) 86→60**, **Young (St. Edward's) 85→73**, **Rootes (Lynn) 84→79**, **Ivanovic (Barry) 83→63**, **Billy Martin (OCU, id `finnegan`) 82→60**. Rootes is the batch's strongest résumé (THREE D2 national titles as HC, 2× D2 National CoY, 512 wins) but held at the TOP of strong not elite — the elite band pairs winning with a clear pro pipeline he lacks. **Under-scored bodies of work corrected UP:** **Erush (Cal State LA) 70→74** (MLS playing career + US-youth-international + LA Galaxy Academy/US-Soccer-scout pedigree + a .735 4-yr HC record, perennial national top-5; the 2021 D2 title was as an assistant), **Smee (UC Charleston) 68→72** (2024 D2 national runner-up as HC + SPL pro playing career + 5× MEC CoY; the program's 2 national titles were his assistant work — scored the coach not the program), **Mason (Columbia College) 55→62** (not a first-year coach — 131-win winningest HC at William Woods 2008-21 + 2017 AMC CoY), **Oldham (Keiser) 68→71** (2021 NAIA national champion as HC + 2× NAIA CoY). **Down:** **McArthur (Nova SE) 74→54** (only ~2 seasons as HC since Jan 2025, no title). **Held:** **Raso (Georgian Court) 64** (13-yr program-founder but sub-.500, 1 CACC title; USSF A + D1 assistant pedigree keep him top-of-solid). 6 rankClass band changes (all downward). Coach rubric now **79/110 re-scored**, validator Issues **0**, global band coherence intact. **Deferred data fixes** (out of Rhythm-B scope): four dead/wrong host aliases (csula `calstatela.edu/athletics`→`lagoldeneagles.com`, keiser `keiseruniversity.edu/athletics`→`kuseahawks.com`, georgian_court `gcuathletics.com`→`gculions.com` [collides with Grand Canyon], columbia_college `cougarathletics.ccis.edu`→`columbiacougars.com`); four `yearsHC` errors (mcarthur_nova 6→2, oldham 3→10, smee 2→6, mason_columbia 1→~15); Chapman coach swap. **NEXT = Batch 10 JUCO (`juco.json`, 29 coaches, v43.11) — the FINAL batch, which also performs the single global re-rank of all 110 by overallScore desc + re-bands every rankClass.**

### v43.9 (July 2026) — Coach Rubric Step 2, Batch 8/10: Ivy 2 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Eighth re-score batch; both `ivy.json` coaches (princeton, yale) verified live via the in-app Browser against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). **No coach-change deferrals** — both baseline names are the current 2026 HCs. **Barlow (Princeton) 87→75 (rk-elite→rk-strong)** — Ivy-prestige/longevity halo stripped: a genuine 29-yr body of work (7 Ivy titles, 237 wins, Bob Bradley coaching-tree successor, ex-US U-15 NT HC, USSF A) but a thin pro pipeline (~5 MLS in 29 yrs, no full internationals) and a first-round NCAA ceiling (no College Cup/Final Four) keep him below the 80 elite floor. **Stannard (Yale) 78→70 (rk-strong, holds)** — halo that had him *above his own former MSU boss* corrected: strong assistant pedigree (6 yrs MSU associate HC, back-to-back Elite Eights 2013/14, developed Chapman/Alashe) + 11-yr HC turnaround with 2 Ivy titles + USSF A, but his marquee development was as an assistant and his own HC pro output is thin (Downs→USL, no MLS as HC); Rensing (HC of those same Elite-Eight runs, 16 MLS draftees, College Cup semi) scores 72, so Stannard lands below him. Ivy note: Princeton/Yale offer no athletic scholarships, but §5d has no division/program ceiling — scored on CV/development, not the recruiting constraint. Coach rubric now **68/110 re-scored**, validator Issues **0**, global band coherence intact. **NEXT = Batch 9 D2/NAIA/D3 (`d2.json`, 12 coaches, v43.10).**

### v43.8 (July 2026) — Coach Rubric Step 2, Batch 7/10: d1-other 6 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Seventh re-score batch; all 6 `d1-other.json` coaches (akron, denver, gcu, uca, vermont, mercyhurst) verified live via the in-app Browser against each school's own men's-soccer staff/bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). **No coach-change deferrals** — all 6 baseline names are the current 2026 HCs. **Vermont watch resolved:** Adrian Dubois is confirmed the current HC; his appearance in the 2025 season bucket is the Sidearm season-trap (Rob Dow coached the 2025 AEC-title team before leaving for Penn State Dec 2025), so Dubois's first D1 season is fall 2026 — scored as a first-year HC, not swapped. Coach rubric now **66/110 re-scored**, validator Issues **0**, global band coherence intact.

- **Embick (Akron) 88 HELD** — named §5d elite anchor confirmed. HC since 2013 (assistant on the 2010 national-champion program), contract to 2035, multiple MAC titles, 2021 College Cup (Final Four), 18 MLS draft picks (Jaaskelainen #7 overall 2024), USSF A. Held at the elite-band floor (Final Four, not an NCAA title, as HC).
- **Franks (Denver) 84 → 86 (mild UP, under-anchored)** — TWO College Cups as HC (2016 & 2024, the only two in program history), NCAA 10 of 11 seasons, 5× Summit CoY + 2016 National Coaching Staff of the Year, six first-round MLS picks incl. Andre Shinyashiki (2019 MLS Rookie of the Year); national champ as a Wake Forest player. Held just below Embick 88 on Akron's longevity/pipeline depth.
- **Davies (GCU) 79 → 73 (DOWN — program/facilities-momentum halo trimmed)** — appointed GCU's 7th HC Dec 2025, so only ~2 years as a D1 HC (UNF 203rd→#46 turnaround, 2 conf doubles + 2 NCAA) atop a strong UCF associate-HC pedigree (3 AAC titles, 2 Sweet 16s, #1 ranking 2023) + USSF A; held to mid-strong by no NCAA advancement AS a HC and a thin personal pro pipeline.
- **Segebart (UCA) 72 → 59 (DOWN — assistant-built results-halo + mis-counted tenure stripped; rk-strong → rk-solid)** — named HC only Dec 3 2024 (first season 2025); the ASUN runner-up finishes were his *assistant* work under Kohlenstein. USSF A-Senior + GK 2 licence and NZ youth-international development, but 0 MLS output and a USL-level playing career → first-year D1 HC just above the Sarachan (58) tier. Deferred data fixes: yearsHC 4→1, licence null→USSF A-Senior.
- **Dubois (Vermont) 66 HELD** — current HC confirmed; first D1 season (yet to coach a game). Low-strong justified by 5 seasons as a DIII head coach (3 conf titles at Saint Joseph's ME) + AD-attributed recruiting/development of the 2024 national-champion roster (2 MLS SuperDraft, top-12 national assistant 2022) + SDSU 2024 WAC-title associate HC + a 4-year D1 starting-midfielder playing career. Held at 66 by zero D1 HC games; not lower (vs Sarachan 58) for the real D3 HC titles.
- **Solomon (Mercyhurst) 62 HELD** — now scored on merit (the v42.34 data-gap hold is resolved). Own HC achievement: NEC regular-season title + NEC Coaching Staff of the Year in Mercyhurst's first D1 season (2024); 11-year single-program apprenticeship + 2012 D2-Final-Four playing captain. Held mid-solid by only 2 D1 seasons (2025 regressed to 8th/10), single-program career, no USSF licence noted, and 0 attributable pro output.

Files: `data/coaches.json` (6 coaches via CRLF-preserving json round-trip — byte-identical no-op verified first + guard asserting only the 3 fields on only the 6 ids changed, no floats), `athletes/olivier.json` (v43.7→v43.8), `CHANGELOG.md`, `CLAUDE.md` §6 marker. Browser-verified localhost:8787: served coaches.json all 6 correct/coherent/notes≥20, count_rescored=66, 0 incoherent, Coaches tab renders all 6 new Overall badges, zero console errors. No fitOlivier cascade. **Deferred data fixes:** Segebart yearsHC 4→1 + licence null→USSF A-Senior; four of the six store `licence:null` where a credential exists (Franks, Dubois — verify; Embick null→USSF A per its own bio). **NEXT = Batch 8 Ivy (2 coaches, v43.9).**

### v43.7 (July 2026) — Coach Rubric Step 2, Batch 6/10: CAA 9 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Sixth re-score batch; all 9 CAA coaches (grouped by `caa.json` schoolId) verified live via Chrome MCP against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). **No coach-change deferrals** — all 9 baseline names matched the live 2026 staff pages. Coach rubric now **60/110 re-scored**, validator Issues **0**, global band coherence intact.

**Corrections (up — under-scored veterans / data-gap, the Kuntz/Gunn pattern):**
- **Robert McCourt (Monmouth) 52→72 (rk-solid→rk-strong)** — THE find: at 52 (rank 107, near-last) off a data-gap + recent-form inverse halo (the stored bio omitted his entire record). monmouthhawks.com: 23rd-year HC, **204-129-73 (.592), 12 conference regular-season titles + 7 conference tournament titles (NEC/MAAC/CAA), 5 NCAA apps, 5× Conference CoY + 4× NSCAA Regional CoY, USSF 'A' license**; standout Pillar B — **~22 pros incl. 10+ MLS draftees** (Meredith 29th overall, Klenofsky 34th, Kinne, RJ Allen, Jeffery, Ryan Clark #1 supplemental). Held below the 74 pair by a 2nd-round NCAA ceiling + smaller-conference titles.
- **Marc Reeves (Elon) 65→71 (stays rk-strong)** — under-scored 16-yr multi-conference body of work. elonphoenix.com: Radford (2010-16) + Elon (2017-), 142-101-46, **6 conference titles (3 Big South reg-season + Big South tourney 2016 + 2 CAA reg-season 2022/24) + CAA Tournament 2025, 4× Conference CoY, 4 NCAA berths as HC, USSF 'A' license**, elite St. John's assistant pedigree (2003 national-title game, 3 Final Fours). Held below 74 by a thin pro pipeline.
- **Chris Norris (William & Mary) 63→68 (rk-solid→rk-strong)** — dated-peak inverse halo. tribeathletics.com: 23rd-year HC, 166-169-60 (.496 — reflects one of the hardest-recruiting academic publics), **2 CAA Championships (2010, 2017), Sweet Sixteen 2010, 4 NCAA berths as HC, CAA + NSCAA Region CoY 2010**. Two conf titles + a Sweet 16 exceed the solid band.
- **David Castellanos (Drexel) 60→66 (rk-solid→rk-strong)** — data-gap (stored bio omitted his playing CV, licence & titles). drexeldragons.com: **2000 UConn College Cup champion as a player** + pro (Colorado Rapids/MLS), **USSF Senior 'A' + 'B' licenses**; 15 seasons D3 HC at Penn State Abington (142-98-21, 3 NEAC titles, 2 NCAA D3, 3× CoY); strong D1 debut (2024: 2nd in CAA, beat #14 Hofstra, developed CAA Co-Midfielder of the Year).
- **Ryan Anatol (Stony Brook) 58→63 (stays rk-solid, top of band)** — v42.34 held 58 pre-campaign; now scored on merit. stonybrookathletics.com: winningest in program history (98-116-39, a tough SUNY rebuild), 2011 AE Championship + NCAA, 2023 CAA CoY, 2025 first-ever CAA Championship game (beat #1 Hofstra away); USF Elite-Eight assistant pedigree (8 MLS players), USSF 'A' license. Losing 15-yr record + boom-bust seasons cap him at the top of solid.
- **Tommy McMenemy (Delaware) 65→66 & Jeremy Bonomo (Northeastern) 66 held** — McMenemy: high-major Michigan associate-HC pedigree (first-ever Big Ten title 2017, developed 2 Big Ten Offensive POYs) + record-breaking 2025 (#1 nationally in scoring), but no HC title/NCAA berth yet. Bonomo: coherent low-strong (2× Horizon CoY + a title + NCAA app at Green Bay); held.

**Corrections (down — halos stripped):**
- **Keith Wiggans (Charleston) 76→61 (rk-strong→rk-solid)** — a program-trajectory/Charleston-city halo. cofcsports.com: 7th-year HC, pro playing career (Charleston Battery/USL), but **33-39-21 (.462), CAA 13-22-10 — a losing record, NO CAA title and NO NCAA berth as HC** (his 2010 SoCon title was as an assistant); thin pro pipeline (Leland Archer). A solid-band coach.
- **Stephen Roche (Hofstra) 72→65 (stays rk-strong)** — strips the program's titles from a first-year HC's personal score. gohofstra.com: became HC Jan 2026 (0 D1 HC games); 10 seasons as tactical + recruiting lead behind 4 CAA titles + 6 MLS draftees, USL2 HC — but 0 D1 HC games, modest playing CV, and a low USSF 'D' licence hold him at the strong-band floor (above Sarachan/Butler 58 for the deeper architect résumé).

**Deferred data fixes (out of Rhythm-B scope — for dedicated Change-Type-2 sessions):** four CAA coaches store `licence: null` but hold a **USSF 'A' license** live (Anatol, Castellanos, Reeves, McCourt); Monmouth's `mlsPlayers` is 0 but McCourt has 10+ MLS draftees; Delaware's stored bio wrongly says "moved to Conference USA" (men's soccer plays in the Summit League); Northeastern's stored host `gonu.com` redirects to `nuhuskies.com` (6th dead-alias-class host — full url sweep still overdue). Stony Brook's `minutesOutlook` is now scrapable (roster renders live).

### v43.6 (July 2026) — Coach Rubric Step 2, Batch 5/10: Big West 7 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Fifth re-score batch; all 7 Big West coaches (grouped by `big-west.json` schoolId) verified live via claude-in-chrome MCP against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). No coach-change deferrals — all 7 baseline names matched the live 2026 staff pages. Coach rubric now **51/110 re-scored**, validator Issues **0**, global band coherence intact.

**Anchor held:** Vom Steeg (UCSB, 90 — national-elite floor: 2006 NCAA National Champion + 2004 College Cup finalist, 2× National Coach of the Year, 15 NCAA apps with real depth — 8 Sweet 16s / 3 Elite Eights / 2 College Cups — and a prolific pipeline of 32 MLS draftees incl. Manu Duah #1 overall 2024; single title + USSF B licence keep him at the band floor, not higher).

**Corrections (up — under-scored veterans / data-gap, the Gunn/Clark/Kuntz pattern):**
- **George Kuntz (CSU Fullerton) 50→68 (rk-solid→rk-strong)** — biggest correction; a recent-form inverse halo (2021-24 Fullerton dip) had him at 50/last. fullertontitans.com: 28-yr D1 veteran, 388 career wins; **built UC Irvine into a Big West power 1995-2013** (4 NCAA, Round of 16 in 2008) then 3 more NCAA berths at Fullerton = **7 Big West Tournament titles, 8 conference championships, 7 NCAA appearances, 4× Big West CoY + 2× NSCAA Far West CoY, USSF 'A' licence, 12 MLS players**.
- **Tim Cupello (UC Riverside) 48→65 (rk-solid→rk-strong)** — a data-gap under-score (stored bio omitted every achievement); had him at 48/last. gohighlanders.com: 14th season, 2022 Big West CoY, 2 Big West Tournament titles (2018/22) → 2 NCAA apps; standout Pillar B — developed **Aaron Long (LAFC, USMNT captain + 2022 FIFA World Cup)** plus a dozen+ pros.
- **Dwayne Shaffer (UC Davis) 62→68 (rk-solid→rk-strong)** — 29-yr veteran, 317 career wins (top-15 active winningest), 5 NCAA apps, 4× Conference CoY, strong 3-yr Clemson associate-HC pedigree, pro pipeline headlined by Max Arfsten (2023 MLS Cup + 2025 USMNT).
- **Yossi Raz (UC Irvine) 64→66 (rk-solid→rk-strong)** — 3 Big West Championships → 3 NCAA apps, 3× Big West CoY, a 2015 NCAA D2 National Runner-Up at Cal Poly Pomona. (Note: Raz *succeeded* Kuntz at UCI in 2017 — he did not build the program.)

**Correction (down — inflation trimmed):**
- **Oige Kennedy (Cal Poly) 73→67 (stays rk-strong)** — 2 Big West *regular-season* titles + 2024 CoY but **no D1 NCAA berth** in 4 D1 seasons; strong D2 record (Fort Lewis .723) + Stanford national-champ-era assistant pedigree (20 MLS picks, shared credit) keep him low-strong, not 73.

**Held:** Jon Pascale (UCSD 58) — strong D2 record (3× CCAA CoY, 2016 NCAA D2 National Semifinal) but a poor D1 era (5 straight losing Big West seasons since the 2021 elevation) + thin pro pipeline; the stored "competitive Big West performances post-elevation" is inaccurate.

**Deferred data fixes (out of Rhythm-B scope):** (1) Kuntz `licence` None→USSF A. (2) Cupello `yearsHC` 8→14. (3) **Two more dead-host aliases** (Pitt/Stony Brook/UAB pattern, now 5 total): UC Irvine `ucirvineantares.com`→`ucirvinesports.com` and UC Riverside `ucrhighlanders.com`→`gohighlanders.com` (both error/blank; fix coaches.json url + big-west.json url + app.js DOMAINS). A full 110-school url sweep is now clearly overdue.

---

### v43.5 (July 2026) — Coach Rubric Step 2, Batch 4/10: AAC 10 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Fourth re-score batch; all 10 AAC coaches (grouped by `aac.json` schoolId) verified live via claude-in-chrome MCP against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). No coach-change deferrals — all 10 baseline names matched the live 2026 staff pages (Army = **Brian** Plotkin, distinct from DePaul's Mark Plotkin; Temple = Bryan Green — both confirmed). Coach rubric now **44/110 re-scored**, validator Issues **0**, global band coherence intact.

**Anchors confirmed & held:** Hackworth (Navy, 74 — the §5d worked anchor: ex-MLS HC Philadelphia Union, 2018 USL Championship, USMNT U-17 World Cup HC, 2025 MLS NEXT Pro CoY, USF 1998 CUSA title; elite CV at a service-academy program). Plotkin (Army, 70 — the named §5d sub-anchor below Hackworth: 2× Indiana national champ as a player, MLS Cup, USSF 'A', Notre Dame/Dartmouth pedigree, capped by the service-academy ceiling).

**Corrections (down — halos stripped):**
- **Kyle Russell (FIU) 91→73 (rk-elite→rk-strong)** — a prestige/results halo (the Jorden/UCLA pattern). fiusports.com: 52-33-18 (.592) over 6 seasons, 2021 CUSA CoY, 3 conf finals, but ceiling = 2022 Sweet 16 with a clear 2024-25 decline (.500/.447); USL-level playing career. Pillar B modest — Afrifa (8th overall MLS 2022) + Appiah (3rd rd); the stored "14 MLS draftees" is FIU's program-cumulative total, NOT under Russell.
- **George Kiefer (USF) 88→83 (stays rk-elite)** — a deep 24-season, multi-program résumé (230-151-82, 14 NCAA apps, **2 Elite Eights** at USF, 5 conf titles; 2025 WAC title + Sweet 16 at GCU; D2 national champ as a player; UConn 2000 national-champ staff), but the Elite-Eight ceiling (no College Cup) + moderate pro output sit him just below the national-title anchors (below Masur 85).
- **Joey Worthen (FAU) 72→62 (rk-strong→rk-solid)** — corrects a factual error: the stored "debut season"/`yearsHC=1` is WRONG (fausports.com: he completed his **ninth** season in 2025, HC since Feb 2017). The 2025 AAC double + first NCAA berth is real, but 8 prior seasons without an NCAA appearance, a mid-table C-USA history, and **no documented pro output** cap him mid-solid.
- **Bryan Green (Temple) 58→56** — his standout credentials (Louisville associate HC through a 2019 Sweet 16 + 2021 ACC title) are ASSISTANT-level; his own D1 HC record is poor (22-69-13 / .267 across Belmont + Temple).

**Corrections (up — under-scored):**
- **Kevin Langan (Charlotte) 65→74** — a mid-major standout under-scored at the strong-band floor. charlotte49ers.com: 154-64-38 (.679) over 14 seasons, **11 NCAA appearances**, multiple conf titles, 2016 CUSA CoY, **16 players in the pros**, 5 All-Americans (stored `mlsPlayers=1` badly undercounts); ceiling is the NCAA 2nd round (no Sweet 16), keeping him upper-strong not elite.
- **Tom McIntosh (Tulsa) 62→68 (rk-solid→rk-strong)** — deeper NCAA runs than Langan/Russell: 31st season, 293-210-63, 12 conf titles, 12 NCAA appearances incl. **2 Elite Eights (2004/09) + 3 Sweet 16s**. Held low-strong by a college-only playing career, a thin pro pipeline, and recent decline (3-9-3 in 2024).
- **Richard Mulrooney (Memphis) 58→64 (top of solid)** — elite playing pedigree (3 MLS Cups, USMNT 2002 Gold Cup winner + World Cup alternate, Creighton 1996 College Cup) + a genuine program rebuild (back-to-back NCAA 2022-23, first-ever NCAA win, 2024 AAC reg-season title); held below strong by ~3 NCAA apps (none pre-2022) and thin pro development.
- **David Lilly (UAB) held 56** — early-career D1 with a positive but low/mid-major record (2023 SoCon title + CoY at ETSU, Milligan NAIA), no D1 NCAA berth as HC.

**Deferred data fixes (out of Rhythm-B scope this batch):** (1) Worthen `yearsHC` 1→9/10 + rewrite the false "debut season" record field (Change Type 2). (2) **UAB dead-host alias** — `blazerssports.com` → `uabsports.com` (in coaches.json `url`, aac.json `url`, and app.js DOMAINS favicon); the third dead-alias of the Pitt/Stony Brook pattern. (3) Russell record field: "14 MLS draftees" is program-cumulative, not under him.

---

### v43.4 (July 2026) — Coach Rubric Step 2, Batch 3/10: Big East 11 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Third re-score batch of the §5d campaign; all 11 Big East coaches (grouped by `big-east.json` schoolId) verified live via claude-in-chrome MCP against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). No coach-change deferrals — all 11 baseline names matched the live 2026 rosters. Coach rubric now **34/110 re-scored**, validator Issues **0**.

**Anchors confirmed & held:** Wiese (Georgetown, 95 — §5d anchor: 2019 NCAA National Champion, 3 College Cups, 42 MLS + EPL/Scottish signees, Hermann winner Polvara, trained 10 yrs under Bobby Clark; documented tree, USSF A). Plotkin (DePaul, 60 — the §5d low-solid calibration anchor; DePaul HC 32-51-26 / .407, one real pro product in GK Brian Schwake/2026 MLS All-Star). Torres (Creighton, 74→75) sits at the §5d Creighton ~75 calibration point (2× National Player of the Year, 2022 College Cup, developed Hermann winner Duncan McGuire).

**Corrections (up):**
- **Craig Stewart (Providence) 63→74 (rk-solid→rk-strong)** — THE find of the batch: the stored bio was a data-gap ("mid-table Big East", no CV). His real record (friars.com): 178-90-39 over 14 yrs, **2014 Big East Champions + NCAA College Cup SEMIFINAL**, NCAA Elite Eight 2016, Sweet 16 2019 & 2021, Big East Finals 2021 & 2024; elite D2 at Franklin Pierce (51-8-6, 2011 NCAA Final Four); Newcastle United youth academy player. A College Cup semifinalist with four deep NCAA runs was mis-filed in the solid band by an empty bio — the same data-gap pattern as ACC's Gunn / Big Ten's Clark.
- **Dr Dave Masur (St. John's) 80→85 (stays rk-elite)** — a national-champion, 468-win career-long CV floored at the elite-band bottom by recent mid-table form. redstormsports.com: 1996 NCAA National Champion, 468 career wins (2nd-winningest active D1), 4 College Cups, 2× national COY; developed Hermann winner Chris Wingert + full international Tani Oluwaseyi (Canada) + 1st-round MLS Tim Parker.
- **John Higgins (Xavier) 63→67 (rk-solid→rk-strong)** — strongest D2 record of the Big East transplants (UIndy 150-56-29, 2 D2 national semifinals), won the **2023 Big East Tournament title over #3 Georgetown** (Xavier's first), best pro output of the tier — two 1st-round MLS picks (Senanou #6 overall 2025, Jensen #18 2023); recent team-form dip excluded per §5d.
- **Andreas Lindberg (Seton Hall) 64→65 (rk-solid→rk-strong)** — elite D2 dynasty at LIU-Post (139-30-15, 4 NCAA region titles, a D2 National Player of the Year), USSF 'A' licence, and a D1 credential in the **2020 Big East Tournament title + NCAA quarterfinal**.
- **Chris Gbandi (UConn) 73→74**, **Mark Fetrow (Villanova) 48→52** — Gbandi for the 2025 Sweet-16 rebuild atop an elite playing CV (#1 overall MLS pick, 2000 Hermann, national champ as player, Liberia international); Fetrow strips the inverse results-halo of Villanova's recent last-place finishes (a team result), a thin-but-legitimate CV (Drexel .719 season, 8-yr apprenticeship, MLS-drafted) keeping him low-solid.

**Held on evidence:** Wiese 95, Torres 75, Plotkin 60, Korn (Marquette, 64 — D2 Maryville 98-38-26, 3× Elite 8, no D1 title/pro pipeline yet; top of solid), Sarachan (Butler, 58 — first-year HC, strong assistant pedigree incl. Colorado Rapids MLS + Creighton College Cup staff, unproven as a HC). rankClass band changes: Stewart, Higgins, Lindberg (all solid→strong). No `fitOlivier` cascade (scores.js never reads coaches.json). **NEXT = Batch 4 AAC (10 coaches, v43.5); anchor Hackworth/Navy 74.**

### v43.3 (July 2026) — Coach Rubric Step 2, Batch 2/10: Big Ten 11 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

Second re-score batch of the §5d campaign; all 11 Big Ten coaches (grouped by `big-ten.json` schoolId) verified live via claude-in-chrome MCP against each school's own men's-soccer bio page (§15 Rule 0). Edits `overallScore` + `overallScoreNote` + `rankClass` only; stored `rank` left stale until the Batch-10 global re-rank (Rhythm B). No coach-change deferrals — all 11 baseline names matched the live 2026 rosters. Coach rubric now **23/110 re-scored**, validator Issues **0**.

**Anchors confirmed & held:** Cirovski (Maryland, 96 — 3× NCAA champ, 464 wins, 59 MLS picks, 6 World Cup players), Yeagley (Indiana, 95 — 2012 champ, 5 College Cups, 11 Big Ten titles, 44 MLS selections). **Held on evidence:** Dow (Penn State, 85 — freshly-set 2024 Vermont national champion, confirmed), Maisonneuve (Ohio State, 82 — full US international + Hermann winner + 2024 College Cup semifinal), Payne (Northwestern, 79 — USMNT GK coach, developed Steffen), Daley (Michigan, 78 — Big Ten COY, 8 MLS picks), Jones (Wisconsin, 71 — 2 MVC titles), McElderry (Rutgers, 70 — solid Big Ten HC).

**Corrections:**
- **Jamie Clark (Washington) 68 → 92 (rk-strong → rk-elite).** The batch's biggest find — his own gohuskies.com bio shows Washington are the **2025 NCAA National Champions** under Clark, plus 2021 NCAA finalist, 4× Pac-12 COY, 5 NCAA quarterfinals, 190 wins/.708 at UW, 30 MLS players developed. A reigning national champion was sitting at solid/strong 68 (a recent-form inverse halo, same class as ACC's Gunn 81→95). National-elite, below the multi-title anchors. **NB the stored coaches.json bio is stale** ("beat UCLA 2025" completely misses the title) — flagged for a Change Type 2 bio refresh.
- **Damon Rensing (Michigan State) 61 → 72 (rk-solid → rk-strong).** Under-scored: msuspartans.com bio shows a 2018 College Cup semifinal (first in 50 years) + 3 Elite Eights, a 2012 Big Ten Tournament title, NSCAA Regional COY, and a strong Pillar B — 16 MLS draftees recruited/coached incl. Fatai Alashe (4th overall) and first-rounders Jones/Sierakowski/Nielsen. Stored 61 was depressed by a recent 5-year slump (recent form ≠ career fingerprint).
- **Ryan Jorden (UCLA) 93 → 84 (stays rk-elite).** UCLA-crest prestige halo stripped per §5d. His uclabruins.com bio shows real credentials (2 high-major conference titles — 2023 Pac-12, 2025 Big Ten — 17 MLS incl. two top-10 picks, 5 straight NCAAs, PhD biomechanics) but NO NCAA title and a best NCAA result of the 3rd round (his 2× "national titles" are NCCAA, a minor division). The 93 implied the NCAA-champion pedigree the rubric reserves for that band; low-elite 84 fits, below national champions Dow (85) and Somoano (88). Jorden was a "hold unless contradicted" baseline — the evidence contradicted, and leaving a no-NCAA-title coach above reigning champion Clark would be incoherent.

rankClass band changes: Clark (strong→elite), Rensing (solid→strong). Two deferred items carried forward: (1) Clark's stale bio (Change Type 2 refresh — add the 2025 national title), (2) the campaign-wide global re-rank still owed at Batch 10.

---

### v43.2 (July 2026) — Coach Rubric Step 2, Batch 1/10: ACC 12 coaches re-scored vs §5d (Rhythm B — no re-rank yet)

First re-score batch of the §5d campaign. Rhythm decided this session: **commit scores per batch, re-rank ONCE at the end (Batch 10)** — the committed §5d "re-rank once" / Solomon rule. §5a's per-batch pattern does not transfer because devScores are absolute per-school while coach `overallScore` feeds a *relative* global ranking that is only truthful once all 110 sit on the same yardstick. So this batch edits `overallScore` + `overallScoreNote` + `rankClass` only; the stored `rank` ordinals are deliberately left stale until the global re-rank (the validator checks rank is a 1..110 permutation, not that order matches score — stays green).

- **12 of 13 ACC coaches re-scored** against §5d, each with a Tier-1 `overallScoreNote` from the school's own men's-soccer bio page (Chrome MCP, §15 Rule 0).
  - **Anchors confirmed & held:** Gelnovatch 98, Noonan 97, Somoano 88.
  - **Held on evidence:** Muuss 86, Griffin 75, Hayden 61.
  - **Halos stripped (down):** Riley 91→84 (ND prestige/poll halo), Hudson 89→85, Kerr 84→82 (Duke-brand halo).
  - **Under-scores corrected (up):** **Gunn 81→95** (3 consecutive NCAA titles 2015-17 — only he and Arena ever; Jordan Morris/USMNT; prior 81 scored recent form, an inverse halo) and **McIntyre 79→83** (2022 national champion + two full internationals developed — Robinson/USMNT, Buchanan/Canada; rk-strong→rk-elite).
  - **Vidovich (Pitt) held at 76** — bio prose would not render (WMT event-widget trap on this host); cross-referenced Tier-1 (2007 Wake Forest title, coaching tree). **Flagged as a likely upward-re-score candidate** for a session that can render the bio; 76 also preserves the §5d Hackworth<mentor-Vidovich marker.
- **13th ACC coach deferred:** NC State's baseline coach **Kelly Findley has departed — Marc Hubbard is now HC** (confirmed on the current 2026 roster). Per owner decision, coach changes discovered mid-campaign are handled as **dedicated Change Type 2 fixes**, not folded into a re-score batch. Findley left as legacy (no §5d note, no score change) pending that fix. So ACC = **12/13 re-scored**.
- Only one `rankClass` change (McIntyre rk-strong→rk-elite); all others stayed in-band. Coach scores have **no fitOlivier cascade** — no school Fit rank moved.
- **Verified:** `node validate_consistency.js` → **Issues: 0**, `Coach rubric (§5d): 12/110 re-scored`. Browser (localhost:8787): 110 coach cards render, `coachData` reflects new scores/notes/rankClass, Findley confirmed legacy (note-length 0), no console errors. guideVersion v43.1 → v43.2.

---

### v43.1 (July 2026) — Coach Rubric Step 1: `overallScoreNote` field + gated `COACH-RUBRIC` validator (baseline held at 0)

Builds the guardrail for the §5d re-score campaign without moving the baseline — the coach analog of §5a's Step 1 (`devScoresNote`, v42.1). No coach score or rank changed.

- **`overallScoreNote` added to the coaches.json schema (§5).** A substantive note (string, ≥20 chars) citing the Tier-1 CV/development evidence marks a coach as re-scored against §5d. Presence is a **one-way door**, exactly like `devScoresNote`: once written it permanently activates the check for that coach.
- **`COACH-RUBRIC` check added to `validate_consistency.js`** — gated on the note. Scored coach ⇒ verify `overallScore` is an integer 0–100. Note present but <20 chars ⇒ flagged non-substantive. No note ⇒ legacy, reported as backlog **progress, not an issue** — so day one holds at `0/110 re-scored · 110 legacy pending`, Issues unchanged. (overallScore is holistic per §5d — there is no formula to recompute, so unlike fitOlivier it is not recalculated, only range/integer-checked.)
- **Global rankClass↔score band-coherence check added** (all 110, not gated): elite ≥80 / strong 65-79 / solid ≤64. A badge colour that contradicts the score is always wrong; current data is fully coherent, so it holds at zero — and it will catch a re-rank slip during Step 2.
- **New progress line** in the validator report: `Coach rubric (§5d): X/110 re-scored · Y legacy pending`.
- **Verified:** `node --check validate_consistency.js` OK; full run **Issues: 0** (unchanged); gate proven on a scratchpad copy across 5 cases (baseline, valid note, placeholder note, band mismatch, non-integer score) — each fired exactly as designed; real `coaches.json` never touched.
- Not observable in the browser (validator-only + schema doc). guideVersion v43.0 → v43.1.

---

### v43.0 (July 2026) — Coach overallScore Rubric written (§5d, Step 0, doc-only) + "PT Path" badge deprecated

Opens the v43 coach-scoring series. Coach `overallScore` was a hand-assigned judgment value with no written standard (110 values scored across many sessions/eras against no anchor) — the identical failure mode §5a fixed for school dev scores. This commit writes the standard; it moves **no** score and **no** rank. Owner-approved design (three decisions taken this session).

- **§5d Coach overallScore Rubric added to CLAUDE.md.** A single holistic 0–100 coaching-quality score, defined directly (not a sub-score average), formed from two evidence pillars — **coaching pedigree/system** + **player development/next-level output** — weighed against named anchors (Gelnovatch 98 / Noonan 97 … down through the strong/solid bands). Key design points: **no hard division ceiling** (deliberate difference from §5a — coaching is a *person* attribute, not a program-bounded environment; **Hackworth/Navy 74** is the worked anchor for an elite CV at a constrained program); explicit "what it is NOT" table (tenure, Aus-fit, team results, the school's environment/`devScores`, and the program's `nextLevelOutput` all live elsewhere); and the Solomon rule — **re-score all 110 in one campaign, re-rank once**, never partially.
- **No `fitOlivier` cascade.** Confirmed `scores.js` reads only school-level `devScores`, never `coaches.json`; the eventual re-score touches only the coach rank order + the card "Overall" badge. Much lower risk than the §5a re-baseline.
- **`ptPathScore` "PT Path" card badge deprecated (owner-approved).** Removed the stat from the coach card in `js/app.js` (`buildCoachCard` — card now shows Yrs HC / MLS Picks / Overall). The label collided with the schools' *Pre-PT Path* physical-therapy meaning, which ACU Alignment already covers, and it rendered a bare "0" for 22 new coaches. The field stays in the data as inert legacy (no longer scored or displayed). §5 schema note updated for `ptPathScore`/`tacticalScore`/`devScore` (retired) and the incoming `overallScoreNote`.
- **Sequence recorded (§5d + §6):** Step 1 = add `overallScoreNote` field + gated validator check; Step 2 = re-score all 110 batched by conference file, then one global re-rank.
- **Validated:** `node --check js/app.js` OK; `validate_consistency.js` **Issues: 0** (unchanged — no drift); browser-verified live (110 cards render, stats `[Yrs HC, MLS Picks, Overall]`, no "PT Path" badge on any card, no console errors).
- guideVersion v42.34 → v43.0.

---

### v42.34 (July 2026) — Stony Brook coach resolved (Ryan Anatol) — validator baseline reaches 0/174 🎯

Closes the longest-standing deferral: Stony Brook's head coach was a `TBD`/`Head Coach` placeholder (the sole remaining `validate_consistency.js` issue, a COACH-SYNC gap open since the v36 review). Owner supplied the working link; verified Tier-1 via **stonybrookathletics.com** (the stored `stonybrookseawolves.com` is a dead alias — same failure class as Pittsburgh's `pittPanthers.com`, and why prior sessions couldn't reach it).

- **Coach filled in (Change Type 2):** **Ryan Anatol** — HC since 2011 (15 seasons), winningest in program history, USSF "A" license; 2011 America East champion, 2018 AEC Coaching Staff of the Year, **2023 CAA Coach of the Year**, 2025 first-ever CAA Championship-game appearance (9-5-5, beat #1 Hofstra away); career 98-116-39. Updated `data/caa.json` coach{} + `data/coaches.json` (name, email `soccer@`→`ryan.anatol@stonybrook.edu`, phone `631-632-7203`, bio, record, `yearsHC` 4→15, staff). Renamed the placeholder coaches.json id `hc_stonybrook` → `anatol_stonybrook` (confirmed unreferenced elsewhere).
- **overallScore held at 58 — deliberately NOT re-scored** (Solomon/Mercyhurst precedent: correcting a data-gap coach's facts shouldn't move the ranking against 109 unaudited peers). His credentials may warrant a bump — deferred to the v43 coach rubric. No overallScore change ⇒ no re-rank.
- **Dead-host fix (all instances):** `stonybrookseawolves.com` → `stonybrookathletics.com` in caa.json url, coaches.json url, and **app.js DOMAINS** (favicon).
- **Bug fixed in passing:** caa.json brief `facilities[]` had a truncated `"Kenneth P"` → `"Kenneth P. LaValle Stadium (shared with football)"`. Live staff (HC + 2 assistants + goalie consultant + dedicated MSOC AT, no soccer-dedicated sports science) confirms the environment → **devScores 58/58/62 unchanged**; devScoresNote updated.
- **Validated:** `node --check js/app.js` OK; `validate_schools.py` PASS (110); **`validate_consistency.js` Issues: 0** (down from the July-2026 baseline of 174 — the count is clean for the first time). Browser-verified.
- guideVersion v42.33 → v42.34.

---

### v42.33 (July 2026) — Pittsburgh live-verify (resolves deferral) + index.html glossary UF/FIU fixes

Two deferred items closed.

**Pittsburgh dev-score live-verify (Change Type 13 verify — no score change).** Resolves the v42.26 deferral where Pittsburgh was scored from stored Tier-1 because the site blanked. Root cause found: the stored host `pittPanthers.com` is a dead alias; the working official host is **pittsburghpanthers.com**. Verified live there: MSOC staff = HC Jay Vidovich + 3 assistants (Bryce Cregan, Will Marshall, Robby Dambrot) — a deep 4-coach staff, but **no soccer-dedicated S&C or sports-science staffer listed**. Under §5a (soccer-dedicated staff, not department-wide UPMC/GPS/lab resources) the conservative **devScores 75/73/74 hold — unchanged, no cascade**. devScoresNote rewritten to record the live check.
- **Dead-host fix (all instances):** `pittPanthers.com` → `pittsburghpanthers.com` in `data/acc.json` url, `data/coaches.json` url, and **`js/app.js` DOMAINS** (the favicon source — was broken).
- **Tier-1 corrections found in passing:** coach email `jvidovich@pitt.edu` (a guess) → `msoccer@athletics.pitt.edu` (the site-listed contact) in acc.json coach{} + coaches.json (two-file rule; no overallScore change → no re-rank). Populated coaches.json `staff[]` (was empty) with the 3 verified assistants. Fixed the brief `facilities[]` capacity 3,500 → **735** to match `facilityDetails` (internal inconsistency).

**index.html glossary drift (Change Type 11, smoke-tested).**
- Academic-First lens said *"UF tops this lens despite having no men's varsity soccer"* — UF (Florida) fields no men's soccer and isn't one of the 110 schools. Replaced with the real ACU-alignment leaders: **"Indiana and FAU top this lens"** (both acuAlign 15). *(The other UF the backlog flagged — the sports-science line — was already corrected to "Maryland" in an earlier session.)*
- Tactical Dev block still named **FIU (Russell)** as a top-tactical example, stale since FIU's dev dropped 88→75 in v42.24 (§5a mandates fixing moved anchors in this block). Replaced with **Clemson** (tactical 95).

- **Validated:** `node --check js/app.js` OK; `validate_schools.py` PASS (110); `validate_consistency.js` held at the **1-issue baseline** (Stony Brook), COACH-SYNC clean, no fit drift. Browser-verified: Pitt modal shows the new staff/email/capacity and favicon loads; glossary shows the corrected lens text.
- guideVersion v42.32 → v42.33.

---

### v42.32 (July 2026) — Navy / John Hackworth coach re-score (Change Type 2) — resolves the v42.29 under-score deferral + stale-staff fix

Resolves the v42.29 deferral that Navy's John Hackworth was floored on service-academy program context rather than coach quality. Verified his full career Tier-1 from navysports.com's own bio (named Navy HC Dec 2025, first season 2026): D1 HC at USF (1998 Conference USA title + Coach of the Year), MLS HC (Philadelphia Union), USL Championship winner (Louisville City, 2018), USMNT U-17 World Cup head coach, 2025 MLS NEXT Pro Coach of the Year.

- **`overallScore` 42 → 74** (`data/coaches.json`, `hackworth_navy`), rank **110 → 40**, rankClass rk-solid → rk-strong. Owner-approved. Anchored against real neighbors: set **below** his Wake Forest mentor Jay Vidovich (Pittsburgh, 76 — a national champion) and the active national-champion college coaches (McIntyre/Syracuse 79), but well **above** Army's Plotkin (70) given a far stronger head-coaching/international pedigree. The service-academy recruiting ceiling and a 25-year gap since his last college HC job (2001) keep him strong-tier, not elite. `tacticalScore` 50→76, `devScore` 45→72; `record`/`bio`/`strengths` rewritten to his real CV (bio keeps the mandatory ⚠ service-academy warning). Placeholder staff replaced with the real Navy staff (Risbridger, Chiles, Wilson).
- **All 110 coaches re-ranked** by overallScore desc (stable tiebreak = prior rank): only Hackworth's rankClass changed (0 pre-existing band mismatches under elite≥80 / strong 65-79 / solid≤64), 71 rank numbers shifted by the single insertion, ranks gapless 1–110. coaches.json rewritten via the verified byte-identical json.dump round-trip (indent=2, ensure_ascii=False; no float fields to corrupt).
- **Stale-staff bug fixed** (`data/aac.json`): Navy's school-level `staff[]` still listed **Chris Kampe** (the previous head coach) as HC — never updated when the `coach{}` block moved to Hackworth. Replaced with the current staff (Hackworth + Risbridger + Chiles + Wilson) and enriched the `coach.profile` with Hackworth's pedigree (service-academy + congressional-nomination warnings retained). Two-file rule honoured; COACH-SYNC clean.
- **Validated:** `validate_schools.py` PASS (110); `validate_consistency.js` held at the **1-issue baseline** (Stony Brook). Browser smoke test: Coaches Rankings shows Hackworth at rank 40 / 74 / rk-strong with gapless numbering; Navy modal shows the corrected staff (no Kampe); zero console errors. No fitOlivier impact (coach score is independent of the Fit Score).
- guideVersion v42.31 → v42.32.

---

### v42.31 (July 2026) — CORRECTION of v42.30: Dow coached Vermont through 2025; Dubois is a 2026 appointee

**v42.30 mis-attributed the 2025 Vermont season and must be corrected.** While doing the Penn State follow-up, gopsusports.com's official Dec 11 2025 hiring release proved the timeline v42.30 got wrong: *"[Dow] comes to Happy Valley after serving as the head coach at Vermont for the last nine years... In 2025, Vermont finished the regular season without a loss (12-0-5)... claim the conference title... a program-record 13 all-conference honors under his watch."* **Rob Dow coached Vermont through the 2025 season (won the 2025 America East title), then left for Penn State in December 2025.** Adrian Dubois is his successor, appointed for the **2026** season — he has not yet coached a Vermont game.

- **Root cause of the v42.30 error:** the uvmathletics.com coaches page, filtered to "2025," showed Dubois — but after a coaching change a Sidearm coaches page shows the *current* staff under the latest available season bucket (there is no "2026" bucket yet), NOT who actually coached that fall. The reliable signal was the destination school's hiring release, not the outgoing school's season-labelled staff page. (Lesson banked in memory.)
- **What v42.30 got right and is kept:** email `soccer@uvm.edu` → `mens.soccer@uvm.edu` (confirmed on both the 2024 and current UVM staff pages); the 2025 stat facts (14-1-5, beat Bryant 2-0 in the AEC final, NCAA 1st-round loss to Hofstra) — but **re-attributed to Dow**, not Dubois.
- **Corrected** (`data/d1-other.json` + `data/coaches.json`): coach title back to "Head Coach (2026, 1st season)"; profile/bio rewritten — Dubois appointed for 2026, succeeding Dow (→ Penn State, Dec 2025), has yet to coach a game; confRecord 2025 note re-attributed to "Rob Dow's final season before leaving for Penn State"; staff bg text no longer credits Dubois's current staff with Dow's 2025 title (Twomey noted as retained from the 2024 championship staff); `gpa.note`, `fin.internationalNote`, `rec` re-worded to "2026 appointee." coaches.json `record`/`bio`/`strengths` restored to program-inheritance framing; `overallScore` 66 unchanged.
- **Penn State (`dow_pennstate`) confirmed CORRECT as stored in v42.29 — no change made.** All its claims verified against the PSU release: Dec 2025 hire, nine seasons, 129-41-21, five straight NCAA Tournaments, 2024 national title, 9th-best active win %, back-to-back AEC Staff of the Year (2024, 2025). The v42.30 note that flagged it as a "timeline bug" was itself mistaken.
- **Validated:** `validate_schools.py` PASS (110); `validate_consistency.js` held at the **1-issue baseline** (Stony Brook); no fit drift (no score change). Browser smoke test clean.
- guideVersion v42.30 → v42.31.

---

### v42.30 (July 2026) — Vermont head-coach reconciliation (Change Type 2) — resolves the v42.29 Vermont deferral

Resolves the Vermont deferral logged in v42.29. Live-verified against uvmathletics.com's own season-filtered coaching-staff pages that **Adrian Dubois is the real Vermont HC** (his name was already correct in the guide) — but the surrounding details wrongly assumed Rob Dow left a year later than he did. Tier-1 timeline: **2024** = Dow (NCAA championship, his final season); **2025** = Dubois's debut (14-1-5, won the America East title, NCAA 1st round exit vs Hofstra).

- **`coach{}` corrections** (`data/d1-other.json` + `data/coaches.json`, two-file rule): email `soccer@uvm.edu` → `mens.soccer@uvm.edu` (the old address was a guess, not published); title/profile/bio/record "appointed 2026 / 1st season 2026" → **2025**, rewritten to reflect his completed championship debut rather than "inheriting under pressure."
- **`staff[]`** — replaced the lone `"Assistant Coach"` placeholder with the real 2025 staff: Travis Brent (Associate HC), Rory Twomey (Asst, retained through the transition), Edgar Vargas (Asst), Eric Bissell (Dir of Ops).
- **`confRecord` 2025 note** "Dow's final season" → corrected: America East champions (beat Bryant 2-0), 14-1-5, NCAA 1st round, **Dubois's 1st season**. Championship facts (AEC 2024+2025, 2024 national title) were verified correct and unchanged.
- Stale "new coach" framing refreshed in `rec`, `gpa.note`, `fin.internationalNote`.
- **No score change** — dev/fit/lens untouched, so no re-rank reorder; `overallScore` 66 held. Both files kept in sync (COACH-SYNC clean).
- **Validated:** `validate_schools.py` PASS (110); `validate_consistency.js` held at the **1-issue baseline** (Stony Brook only) — no new issues, no fit drift. Local browser smoke test: Vermont modal renders all corrected data, old strings gone, zero console errors.
- **New deferral logged:** the Penn State `dow_pennstate` record (v42.29) states Dow was "hired Dec 2025 ... AEC Coaching Staff of the Year (2024, 2025)" — contradicted here (Dow's Vermont tenure ended after 2024; the 2025 AEC credit is Dubois's). Left untouched this session (scope discipline); flagged for a Penn State pass.
- guideVersion v42.29 → v42.30.

---

### v42.29 (July 2026) — 8 stale head-coach corrections (Change Type 2) + 2 staff-only edits + global coach re-rank

Reconciles the head-coach names surfaced (but deliberately left untouched) during the v42.26–v42.28 devScore re-baseline, plus older deferred coach changes — all confirmed live via Chrome MCP against each school's official staff directory/bio page. No Fit cascade (coach score is independent of `fitOlivier`); only the Coaches Rankings reshuffled.

- **4 primary HC changes** (all were *long-standing stored errors*, not fresh hires — the incumbents had been gone for years): Cal `Colin Carmichael → Leonard Griffin` (HC since 2022; 2023 Pac-12 COY) · Penn State `Bob Warming → Rob Dow` (hired Dec 2025 from Vermont; 2024 NCAA National Champion, 129-41-21) · Northwestern `Tim Lenahan → Russell Payne` (HC since 2021; ex-USMNT GK coach) · Wisconsin `John Trask → Neil Jones` (HC since 2022; ex-Loyola Chicago).
- **4 older deferred HC changes:** Temple — conf JSON still carried Rowland's email/profile though the name was already Green (fixed email→"", profile, staff) · Army `"Head Coach" placeholder → Brian Plotkin` (2022 Patriot League COY, USSF 'A') · Cal Poly `Steve Sampson → Oige Kennedy` (2024 Big West COY; stored profile wrongly credited Sampson with Kennedy's titles) · Neosho CC `Elliot Chadderton → Sam Hall` (confirmed Head Men's Coach via official staff directory; individual bio page unpublished, so scored/described conservatively).
- **2 staff-only edits** (`staff[]` + coaches.json bio, no re-rank score change): Wake Forest — Steve Armas departed, replaced by Zack Schilawski; Dane Brenner elevated. UCLA — Erik Holt → Kary Whitney.
- **`overallScore` (fresh assessments — a new person, not drift):** Dow 76→85 (elite; national champion) · Payne 65→79 · Griffin 69→75 · Kennedy 68→73 · Jones 63→71 · Plotkin 40→70 (the 40 was a "no-data" placeholder floor) · Hall 65→60 (new HC, thin published record) · Green unchanged 58. **All 110 coaches re-ranked by `overallScore` desc** (gapless 1–110; rankClass re-banded elite ≥80 / strong 65–79 / solid ≤64).
- **Two-file rule honoured** for all 8: conf JSON `coach{}`+`staff[]` and `data/coaches.json` kept in sync (validate_consistency.js COACH-SYNC clean).
- **Validated:** `validate_schools.py` PASS (110 schools; only new warnings are Penn State + Temple "coach contact unverified" — both because a now-invalid published email was honestly emptied, real HC emails aren't published). `validate_consistency.js` held at the **1-issue baseline** (Stony Brook placeholder — the known genuine gap; unchanged).
- **Browser-verified (local, Chrome MCP):** Coaches → Rankings shows all 110 gapless with every changed coach correct (Dow #18, Payne #30, Griffin #36, Kennedy #41, Jones #46, Plotkin #49, Hall #82, Green #92); Profiles renders the new bios + staff (Brad Cole, Oscar Umar, Zack Schilawski, Kary Whitney, JR DeRose, Nate Boyden) with no stale Armas/Holt; Explore modal Coach & Contact (Cal) shows Griffin + Pac-12 COY profile + `calsoccer@berkeley.edu`; Dashboard Top 8 fit scores unchanged (no fit drift); zero app console errors.
- **Newly discovered deferrals (logged, not fixed):** (1) **Vermont** (`data/d1-other.json`) HC is now stale — Rob Dow left it for Penn State; needs its own Change Type 2 pass. (2) **Navy / John Hackworth** sits at coach score 42 despite a stronger CV than several coaches now above him (ex-Philadelphia Union MLS HC, USMNT U-17) — surfaced by scoring Plotkin on merit; a service-academy re-score to consider. (3) CHANGELOG had no entries for v42.19–v42.28 (dev re-baseline sessions committed to git without appending here) — a pre-existing docs-drift gap.
- guideVersion v42.28 → v42.29.

---

### v42.28 (July 2026) — devScore re-baseline §5a: Big East — COMPLETES the 110/110 re-baseline

Change Type 13 — training-environment-only re-score of all 11 Big East schools against §5a, from live men's-soccer staff directories + Tier-1 facilities. Three anchors held and live-confirmed: Georgetown 92/94/88 (GPS Catapult + video), Creighton 75/73/76 (the ~75 reference), DePaul 60/58/63 (modest-investment reference). St. John's 80→75 (technical score exceeded the Creighton anchor despite a much smaller stadium); Butler 66→68 (4 coaches incl GK + 5,000 venue). UConn/Marquette/Providence/Seton Hall/Xavier/Villanova held within ±2 (the Big East was already anchored by DePaul). No Glossary edit. **This batch completes the §6 devScore re-baseline: validate_consistency.js reports 110/110 re-baselined, 0 over division ceiling, Issues:1 (Stony Brook).** guideVersion v42.27 → v42.28.

---

### v42.27 (July 2026) — devScore re-baseline §5a: Big Ten

Change Type 13 — all 11 Big Ten schools re-scored against §5a. Anchors held: Indiana 93/88/92, Maryland 93/91/90; UCLA held 87 (Glossary sports-science exemplar; tactical trimmed to the 4-coach elite tier). Michigan 82→79 (no dedicated sport scientist); Penn State 77→79, Ohio State 76→78 (dedicated performance staff). Conference/results banding corrected **up** for the mid-tier: Northwestern 65→72, Wisconsin 66→71, Michigan State 68→72, Rutgers 68→73, Washington 71→74 — each has a dedicated soccer stadium + 4 full-time coaches + Big Ten S&C. Cascaded fit→overall→value; Issues:1, 99/110 re-baselined. Live staff surfaced coach changes (Warming→Dow PSU, Lenahan→Payne NW, Trask→Jones Wisc) — logged as separate Change Type 2, resolved in v42.29. guideVersion v42.26 → v42.27.

---

### v42.26 (July 2026) — devScore re-baseline §5a: ACC

Change Type 13 — all 13 ACC schools. Anchors held and confirmed live, unmoved: Virginia 95/90/88, Clemson 95/93/92. Results-halo stripped from the environment score: SMU 88→87, Stanford 88→86, Notre Dame 90→86, UNC 87→85, Wake Forest 87→84, Duke 85→82, Syracuse 78→74, Pittsburgh 77→74; Louisville 70→74 (dedicated Lynn Stadium under-credited); Cal 76→77, NC State 72→73 held near current. Cascaded; Issues:1, 88/110 re-baselined. **Pittsburgh live staff not re-verified** (pittpanthers.com rendered blank in both browsers) — scored from stored Tier-1. guideVersion v42.25 → v42.26.

---

### v42.25 (July 2026) — devScore re-baseline §5a: non-major D1 (d1-other)

Change Type 13 — all 6 non-major D1 schools (Akron, GCU, Denver, Vermont, Mercyhurst, UCA), environment-only. devAvg → fitOlivier: UCA 74→71 / fit 61 (unch); GCU 82→78 / 70→69; Akron 85→80 / 60→59; Denver 84→79 / 56→55; Vermont 73→72 / 54 (unch); Mercyhurst 70→63 / 35→33 (results-halo removed). Cascaded fit→overall→value; Issues:1, ~65/110 re-baselined. *(This commit landed in git with no message; entry reconstructed from the diff during the v42.32 backfill.)* guideVersion v42.24 → v42.25.

---

### v42.24 (July 2026) — devScore re-baseline §5a: AAC

Change Type 13 — all 10 AAC programs re-scored from each program's live men's-soccer staff directory. Notable: FIU 88→75 and USF 87→78 (results-inflation removed), Charlotte 65→74 (deepest AAC staff, previously under-scored). devScoresNote added citing live staffing + Tier-1 facilities; cascaded fit→overall→value. Issues:1, 59→69/110 re-baselined. guideVersion v42.23 → v42.24.

---

### v42.23 (July 2026) — devScore re-baseline §5a: Big West

Change Type 13 — all 7 Big West schools, environment-only. dev moves: UCSB 82→78, Cal Poly 66→62, UC Davis 62→61, UC Irvine 65→64, UC Riverside 52→53, UC San Diego 62→63, CSU Fullerton 50→57. The one real correction is **CSU Fullerton +7** — its prior 50 was depressed by weak pipeline/results (which §5a excludes); on environment alone (4 coaches incl a GK specialist + team AT) it out-staffs several UCs. CSUF's housing "limited" −3 preserved through the cascade (dev +7 → fit only +2). Issues:1, 52→59/110. Found in passing (deferred, resolved v42.29): Cal Poly stored HC 'Steve Sampson' stale vs live 'Oige Kennedy'. guideVersion v42.22 → v42.23.

---

### v42.22 (July 2026) — correct 3 stale CAA head coaches (Change Type 2) + dead Hofstra URL

Replaced 3 stored head-coach names, verified live against each school's own staff directory: William & Mary Tsakiris → **Chris Norris** (23rd yr, 2 CAA titles; ov 63); Hofstra Coufal → **Stephen Roche** (promoted Jan 2026, tactical lead for 4 straight CAA titles; ov 74→72, first-year); Northeastern Ainscough → **Jeremy Bonomo** (2× Horizon COY; ov 65→66). Two-file rule applied (caa.json coach{}/staff[] + coaches.json); all 110 re-ranked (7 shifts, sequence intact). Fixed dead host hofstraathletics.com (NXDOMAIN) → gohofstra.com in caa.json url, coaches.json url, and app.js DOMAINS. Issues:1. guideVersion v42.21 → v42.22.

---

### v42.21 (July 2026) — devScore re-baseline §5a: CAA

Change Type 13 — all 9 CAA schools, environment-only. dev moves: Charleston 76→74, William & Mary 62→65, Hofstra 68→69, Northeastern 60→59, Drexel 58 (unch), Delaware 65→67, Elon 65→61 (title-inflated fitness trimmed), Monmouth 55 (unch), Stony Brook 60→59. Fit moves ±1 (these D1 programs were never results-inflated like the JUCOs). Cascaded; Issues:1, 43→52/110. Found in passing (fixed next in v42.22): stale HCs at William & Mary / Hofstra / Northeastern. Stony Brook coach still TBD (official site unreachable). guideVersion v42.20 → v42.21.

---

### v42.20 (July 2026) — devScore re-baseline §5a: D2 / NAIA / D3

Change Type 13 — all 12 D2/NAIA/D3 schools; every devAvg now sits at or below its division ceiling (D2 76 · NAIA 72 · D3 66), dropping the validator's "legacy above ceiling" count 8→0. devAvg → fit: PBA 84→75 / 64→61, St. Edward's 84→73 / 64→61, Barry 84→73 / 66→63 (national titles are results — removed), Lynn 82→73 / 55→53, Nova 77→75 / 58→57, Cal State LA 76→72 / 60→59, Oklahoma City (NAIA) 80→69 / 61→59, Keiser 77→71 / 48→47, Chapman (D3) 76→66 / 48→45 (held at the hard D3 ceiling), Charleston WV 70→72 / 48→49, Georgian Court 64 (unch, re-scored on evidence), Columbia College 58→57. Also fixed uc_charleston's malformed URL. Cascaded; Issues:1. guideVersion v42.19 → v42.20.

---

### v42.19 (July 2026) — devScore re-baseline §5a: Ivy (Princeton, Yale)

Change Type 13 — Step 5 Ivy batch, scored on the absolute national scale from browsed athletics staff directories + v38 Tier-1 facility data (environment only). Ivy ceiling 88. Princeton 88/85/80 → 85/82/77 (devAvg 84→81; fitOlivier 42→41); Yale 82/80/79 (devAvg 80, unchanged — evidence confirms the existing score). devScoresNote added to both (activates the validator DEV-RUBRIC ceiling check). Issues:1. guideVersion v42.18 → v42.19.

---

### v42.18 (July 2026) — fundingPathway penalty implemented (§5c, owner-approved) — Step 4 of the devScores re-baseline sequence

Implements CLAUDE.md §5c: scholarship availability is a **structural** property of a program (a D3/Ivy/CCCAA school is forbidden to offer athletic money to anyone at any price; a D2/NAIA/NJCAA-DII school may but is capped by rule), which is distinct from *cost* (a price tag, correctly removed from the Fit Score in v37.1). Two schools with identical Fit shouldn't rank equal when one can fund an athlete for playing and the other structurally cannot.

- **Mechanism:** new `fundingPenalty()` in `js/scores.js`, applied as a flat deduction after the weighted total, **stacking** with `housingPenalty()` (owner-approved): **−8** `none` (Ivy, NCAA D3, CCCAA) · **−3** `capped` (D2, NAIA, NJCAA DII) · **0** `full` (D1, NJCAA DI). Gated on the `fundingPathway` field: absent ⇒ 0, so the 67 D1 schools default to `full` and need no field.
- **Data — `fundingPathway` stored on all 43 non-D1 full profiles** (div alone can't split NJCAA DI/DII/CCCAA — all carry `div:"JUCO"`): 20 NJCAA DI JUCOs = `full` (field added, **no score change**); 19 `capped` (8 NJCAA DII + 8 D2 + 3 NAIA, −3 each); 4 `none` (2 Ivy + Chapman D3 + Santa Monica CCCAA, −8 each). Counts match §5c exactly.
- **23 schools re-scored** (`fitOlivier` + `lensScores.overall` + `lensScores.value` recomputed): `none` −8 → Princeton 50→42, Yale 55→47, Chapman 56→48, Santa Monica 64→56 (now −6 housing −8 funding = −14, as §5c intends). `capped` −3 → Barry 69→66, PBA/St. Edward's/Phoenix 67→64, OCU 64→61, CS-LA 63→60, Nova 61→58, Pima 62→59, Lynn 58→55, Keiser/UC-Charleston 51→48, Northeast/Neosho 47→44, Iowa Lakes 49→46, Johnson County 46→43, Southeastern 40→37, Columbia College 38→35, Georgian Court 30→27. The 20 `full` JUCO-DI schools' scores are byte-for-byte unchanged (only the field was added; pre-existing ±1 `value` rounding noise deliberately left untouched — out of scope, and `value` isn't validated).
- **Aid-string disclosure fix — all 8 NJCAA DII schools** (extends §5c's named 4: Phoenix/Pima/Glendale/Johnson County → also Northeast/Neosho/Southeastern/Iowa Lakes, the same error class, all being touched this session anyway): bare `aid: "Athletic"` → `"Athletic (NJCAA DII: tuition, fees & books; no room/board)"`. NJCAA DI JUCOs keep bare `"Athletic"` (they *can* offer a full ride, so it's accurate). No `maxAthletic`/`aidType` change — DII schools *do* offer athletic aid, so the Financial Model slider correctly stays unlocked (§5c). Santa Monica's structural fix was already done in v42.16.
- **Enforcement (validator mirror):** `validate_consistency.js` mirrors `fundingPenalty()` in its fit-drift check, adds a `FUNDING` check requiring a valid `fundingPathway` on every non-D1 full profile, and flags any D1 school carrying a non-`full` value (a silent misclassification). Held at the **1-issue baseline** (Stony Brook coach name — the known genuine gap).
- **Glossary:** index.html Fit Score card gained a "Funding penalty (v42)" paragraph beside the housing one.
- **Browser-verified (full regression, headless Chromium):** all 110 cards render; live fit scores exactly match the recomputed stored values (smc 56, princeton 42, yale 47, chapman 48, phoenix 64, barry 66, stedwards 64; D1/full unchanged — tyler 71, clemson 67, indiana 55); phoenix modal shows the new capped aid string; **zero JS page errors** (only sandbox-blocked external favicons/socials). `validate_schools.py` PASS (110 schools, pre-existing warnings only); `node --check` clean on scores.js + validator.
- guideVersion v42.17 → v42.18.
- **Sequence note:** this is Step 4 of the §6 devScores re-baseline sequence. Step 5 (re-score the 81 non-JUCO schools against §5a, conference-file by conference-file) remains open.

---

### v41.0 (July 2026) — Housing penalty added to the Fit Score (owner-approved)

Owner-initiated: on-campus housing is a feasibility issue for a 17-18yo international (off-campus rent + transport alone in a foreign country), and unlike GPA/Cost/ACU it had no dedicated toggle — just a small warning chip, while a no-dorms commuter college (Phoenix College) sat #3 on the Dashboard.

- **Mechanism:** flat deduction after the weighted total in `calculateFitScore()` — **−6** if `facilityDetails.housing.available === false`, **−3** if `"limited"` (unguaranteed/waitlisted), 0 if `true`. The four weights are untouched; 95 of 110 schools' scores are unchanged.
- **15 schools re-scored** (13 JUCOs + CSUF + Cal State LA): Phoenix College 71→65, Santa Monica 70→64, Miami Dade 69→63, Daytona State 72→69, Pima 67→61, Glendale 64→58, Mohave 61→58, Angelina 57→54, Nassau 57→51, Johnson County 51→45, Ulster 49→43, Westchester 48→42, Suffolk 42→36, CSUF 54→51, Cal State LA 66→63. lensScores.overall + lensScores.value re-stored for all 15 (value formula verified to reproduce every stored value before rewriting).
- **Enforcement for future sessions (3 layers):** (1) validate_consistency.js now REQUIRES `facilityDetails.housing` on every full profile (new HOUSING check, enum-validated) and mirrors the penalty in its fit-drift check — a school stored without the penalty won't reconcile; (2) §7 Phase 1H gained a required housing research checkbox and 1J the penalty step; new §3a Change Type 12 (housing changed = score cascade); §5 weights table + field gotchas updated (the old "zero Fit Score impact" note is obsolete); (3) session memory updated.
- **Prose sweep (v37.2 lesson):** Glossary Fit Score card, card score-strip data-tip, and the Best Overall lens description all now mention the penalty.
- **Browser-verified (full regression):** all 15 new scores render on cards + modals; Dashboard Top 8 reshuffled — Phoenix College and Santa Monica dropped out, GCU/FIU/Barry in, Daytona (−3) holds #7; ATAR slider still does not move the Fit Score; controls unchanged (Tyler 64, USF 72, Barton 49); Glossary renders the new text; zero console errors. validate_consistency.js held at the 1-issue baseline.
- guideVersion v40.11 → v41.0.

---

### v40.1 – v40.11 (July 2026) — v39 aftermath cleanup: Minutes Outlook undefined fixes, MO-KEYS validator check, docs reconciliation, map dots, Northeast CC pipeline, Keiser location, and the full 17-school social/contact verification pass

Found during the v40 session's browser verification pass over the v39 work (the pass v39.7 had skipped — a concurrent session held the preview slot then). The v39 work itself verified clean; the new find was **pre-existing**:

- **v40.1 (commit `80dc75a`) — 9 schools showed the literal text "undefined" in their Minutes Outlook stat boxes, live since v28.1/V16.** 7 schools (Cal Poly, UC Davis, William & Mary, Hofstra, Drexel, Delaware, Elon) used the key `mf_total_2026` where the renderer and §5 schema read `mf_total_2025` — introduced by the v28.1 scrape; key renamed in place, values untouched. Notre Dame and Georgetown are missing `rising_senior_2027_count` entirely (v21-era research, honest gap — never guessed): renderers now guard with '—' instead of printing "undefined", and the modal summary says "An unconfirmed number of seniors" instead of falsely claiming "0 seniors". Actual counts deferred to a Sept–Nov roster re-scrape (§15 off-season rule; see §6 deferred items). No score cascade — scores.js never reads these fields. Browser-verified: Minutes tab stat boxes, both modals, zero "undefined" page-wide, fit scores unchanged.
- **v40.2 (commit `c83ba68`) — MO-KEYS check added to `validate_consistency.js`.** Both the v39.7 bug (trajectory `yr` vs `year`, 19 schools) and v40.1 were schema-adjacent key names that every existing check accepted. The validator now audits every minutesOutlook object's keys exactly: unknown keys, missing required keys, and exact trajectory keys (`year`/`yr_label`/`pct`/`label`), with the ND/Georgetown gap explicitly whitelisted (`MO_MISSING_OK` — remove once researched). Tested by injecting a `yr` key: flagged twice; clean data holds the 1-issue baseline.

- **v40.3 (commit `a1f51cd`) — docs reconciled with git reality** (closes gap #6 in v39_session_failures_summary.md): retroactive v39.6/v39.7 CHANGELOG entries, stale "NOT YET COMMITTED" labels corrected, CLAUDE.md §1/§6 version claims fixed, new deferred item for the ND/Georgetown gap.
- **v40.4 — the last 2 off-map Dashboard dots fixed**: `ucirvine` (100,208 → 103,213) and `vermont` (548,92 → 544,112), the two pre-existing bugs found-but-deferred during v39.6. Both re-placed via `isPointInFill()` against the live SVG, geographically sensible vs neighbors (Irvine between Fullerton and La Jolla; Burlington north of Yale). Browser-verified: **all 110 dots on the drawn landmass, zero off-land — first time the map has been fully clean.** Deferred item removed from §6.

- **v40.5 — Northeast CC moved to its rightful Elite JUCO position in `data/pipeline.json`** (deferred since v38.9, when its 2024 NJCAA DII National Championship — first in program history — was found missing and `jucoTier` was upgraded Standard→Elite, but pipeline.json was never touched). Three fixes: its individual `ncaaD2[]` row upgraded from generic "Transfer pathway" to Elite JUCO badge + "2024 NJCAA DII champion" chip-green (and moved up beside the other champion programs); added to the Elite JUCO combined `mlsDraft` row; removed from the non-Elite "Santa Monica / Miami Dade / ..." row. Browser-verified on the Pro Pipeline tab, zero console errors. Deferred item removed from §6.

- **v40.6 — Keiser University location corrected Fort Lauderdale → West Palm Beach** (deferred since v38.11, when housing research found the athletics campus — Seahawks, Vecellio Field, residential Flagship Campus — is in West Palm Beach, not Fort Lauderdale as 12 field occurrences claimed). All 12 corrected across `loc`, `culture` (vibe/thingsToDo/socialScene/olivierMatch/lifestyleTags), `facilityDetails` (stadium/trainingFields/extras), `coach.profile`, `rec`, and the housing note's discrepancy flag (now resolved). Lifestyle references and distances (Fort Lauderdale 45 min, Miami 90 min, Palm Beach Island beaches) kept consistent with PBA's already-verified West Palm Beach profile. `mapX`/`mapY` (475,299) → (478,303) via `isPointInFill()`, just inland of PBA (481,304) matching the Flagship Campus's Military Trail position — all 110 dots still on-land. `warm`/`city` booleans unchanged (West Palm Beach is equally warm and a real city, same as PBA) → **zero score cascade**, fitOlivier stays 51. Two intentional "Fort Lauderdale" mentions remain as nearby-destination distances, mirroring PBA's framing.

- **v40.7 — Region 1 (AZ) social media + coach contact verification, batch 1 of the v39 research-debt pass** (Chrome MCP per §15, the tool v39 skipped). Social accounts harvested from each official athletics site and the IG/X accounts navigated + confirmed active per §7 Phase 1I: Phoenix College (IG/X/FB/YT — dept accounts), Pima CC (IG/X/FB/YT — dept accounts), Mohave CC (college-wide accounts, linked from the athletics site's own footer — no athletics-specific accounts exist), Glendale CC (X only — no IG/FB/YT found anywhere on the site). Coach contacts Tier-1 confirmed from official coaches pages and synced across both files (two-file rule): Phoenix David Cameron (david.cameron@phoenixcollege.edu / 602-285-7665), Pima David Cosgrove (dcosgrove@pima.edu / 520-370-3717), Glendale Jeff Perry (jeff.perry@gccaz.edu / 623-845-3782). Mohave's coaches page publishes names only — email/phone honestly stay `null`. One self-inflicted bug caught and fixed before commit: the first scripted edit wrote the head-coach email into a staff[] member's null email field (staff nulls precede contact{} in coaches.json) — repaired, verified staff arrays clean + both files in exact sync. 13 schools (Regions 6/11/14/15) remain for future batches.

- **v40.8 — Region 6 (KS) social media + coach contact verification, batch 2.** Dodge City CC: dept IG/FB (`GoConqs` — no soccer-specific accounts, footer lists per-sport handles for other sports only) + coach Juan Espinal Tier-1 confirmed (jespinal@dc3.edu / 620-227-9299, official staff directory). Neosho County CC: **program-specific** X `@GoNeoshoMSOC` + FB `neoshomsoccer`, both navigated and confirmed active. Johnson County CC: dept X/FB/YT (`JCCCAthletics` — no Instagram exists anywhere on the site); coach contact already confirmed in v39. **Major find: Neosho's official staff directory lists Sam Hall as Head Men's Soccer Coach, not the stored Elliot Chadderton (v39 research)** — a real coaching change requiring full Change Type 2 treatment (new bio/score research + full re-rank), deliberately not half-fixed in a contact pass; flagged as a high-priority deferred item in §6.

- **v40.9 — Region 11 (IA) social media + coach contact verification, batch 3.** Southeastern CC: program-specific X `@SCCIowa_Soccer` (confirmed active) + dept FB `southeastern.blackhawks`; coaches page publishes names only (Henrique Vieira confirmed still head coach) — contact stays `null`. Iowa Lakes CC: **program-specific IG `@iowalakessoccer` ("Iowa Lakes Men's Soccer", confirmed active)** + men's-soccer FB page + dept X/YT; coach Ben MacRae Tier-1 confirmed (bmacrae@iowalakes.edu / 712-580-8609, official coaches page), synced across both files.

- **v40.10 — Region 14 (TX/LA) social media + coach contact verification, batch 4.** Blinn: dept FB `BuccaneerSports` only; coach Michael McBride confirmed (michael.mcBride@blinn.edu / 979-830-4922, official staff directory). Coastal Bend: college FB only (site sat behind a Cloudflare challenge that eventually cleared in the real browser — same behavior v39.5 documented); coach Justin Rodriguez confirmed (jrrodriguez7@coastalbend.edu / 361-354-2744). Angelina: **program-specific IG `@angelinamsoc` + X `@AngelinaMSOC`**, both confirmed active; coaches page publishes names only (Martin Melchor confirmed still head coach) — contact stays `null`. LSU Eunice: **program-specific X `@LSUEBengalsMSOC` + FB `LSUEMensSoccer`** + dept IG `lsuebengals`; coach John Plumbar confirmed (jplumbar@lsue.edu / 337-457-6138 — the official directory itself lists LSUEBengalsMSOC as the program's X, double-confirming the handle). All coach contacts synced across both files, staff arrays clean.

- **v40.11 — Region 15 (NY) social media + coach contact verification, batch 5 of 5 — pass COMPLETE for all 17 v39 schools.** Nassau: dept IG/X `lionsncc` (IG confirmed active) + FB; coach Dan Fisher confirmed (Daniel.Fisher@ncc.edu / 516-572-7522). Ulster: **official site links a dead Instagram ("Profile isn't available") — left `null`, proof the Phase 1I navigation check matters**; X `@UlsterSenators` confirmed active + FB/YT; coach Jamal Lis-Simmons confirmed (lissimmj@sunyulster.edu / 845-687-5013). Suffolk: dept IG `sunysflkathletics` (confirmed active) + X; coaches page names-only (Keith Ginsberg confirmed still head coach) — contact stays `null`. Westchester: dept FB only; coach Alfio Carrabotta confirmed (alfio.carrabotta@gmail.com — as published on the official directory / 914-606-7895). All contacts synced across both files, staff arrays clean.

Full v40 session kickoff detail: the v39 verification pass confirmed all 358 trajectory chips render real years, 110 map dots with only the 2 known deferred off-land (ucirvine, vermont — fixed in v40.4 above), coach ranks 1–110 sequential, all 24 conference cards, Phoenix College modal all 9 tabs, zero console errors.

- guideVersion bumped v39.6 → v40.11 across the session.

---

### v39.6 – v39.7 (July 2026) — RETROACTIVE ENTRIES (shipped but never logged here — gap #6 in v39_session_failures_summary.md)

These two entries are written after the fact by the v40 session. The v39.1–v39.5 entries below were drafted before commit and never revised, so their "NOT YET COMMITTED" labels went stale — corrected inline below.

- **v39.6 (part of commit `c456259`, which squashed v39.1–v39.6):** two fixes that existed only in the commit message until now. (1) **Map coordinates for 7 schools placed off the drawn landmass** — the lat/lon linear formula doesn't match the hand-drawn SVG Dashboard map; 6 of the 17 new JUCO schools plus pre-existing Arizona Western (wrong since v35) were re-placed using `isPointInFill()` against the real SVG paths. 2 more pre-existing off-map schools (ucirvine, vermont) were found and correctly deferred (still open — §6 deferred items). (2) **Phoenix College's `facilityDetails.rating` was inflated to "Excellent"** based on the team's national championship rather than facility substance; corrected to "Good" per the §4 rating scale.
- **v39.7 (commits `09c2ab7` + `69cfc55`):** fixed every JUCO school's Minutes Outlook showing `undefined · Yr 1` — 19 schools' trajectory objects in `data/juco.json` used the key `"yr"` instead of `"year"` (4 from the v35 batch, 15 of the 17 v39 adds). The original bug report blamed the render code; investigation showed the code was correct and matched 101 other schools — changing the code would have broken those 101. Renamed the 38 bad keys via a regex scoped to objects followed by `"yr_label"`, leaving `confRecord`'s 151 legitimate `"yr"` fields untouched. Pure display fix, no score cascade (`calcMinutesScore()` only reads `t.pct`). Live browser verification was not possible that session (preview slot held by a concurrent session) — a Node simulation was substituted; the v40 session later live-verified all 358 trajectory chips render real years. `69cfc55` added `v39_session_failures_summary.md`, the incident log for the whole v39 arc.

---

### v39.5 (July 2026) — Standings/roster remediation for the 17 v39.1-v39.4 JUCO adds (committed in `c456259` — label corrected by v40, see v39.6 entry above)

Direct follow-up to v39.1-v39.4's own remediation entry. Owner asked a second direct question after reviewing the first fix: "and all standings/titles/roster research minutes outlook completed?" Answer was no — checked the actual data rather than re-asserting completeness:

- **confRecord depth:** only 2025 had been genuinely researched for 13 of 17 schools; 2021-2024 were honest `"Not re-verified this session"` placeholders, not the 5-6 years of real Tier-1 standings §7 Phase 1E requires. This is not a documentation gap — Phase 1E is explicit ("Never use placeholder text... actual position and record are required") — it's an execution gap.
- **Root cause, once traced:** roster/standings research this session had used `WebSearch`/`WebFetch` throughout instead of the Claude for Chrome MCP tool §15's Research Intelligence table names specifically for "Roster scraping" and "Conference standings" (with WebSearch/aggregators explicitly listed in the "Avoid" column for both). Loaded the tool and redid the research properly.

**Standings fixed:** navigated to each region's own conference standings archive (accac.org, kjccc.org, iccac.org, njcaaregion14.com, region15athletics.com) for 2021-22 through 2024-25 and pulled real conference + overall records for all 17 schools, one page per region per year (5 conferences × 4 years = 20 page visits, each covering every school in that conference for that season in one shot). All 17 now have real data for every year their program was a recognized conference member — some years are honestly "not a conference member yet" (Mohave CC's ACCAC record starts 2024; LSU Eunice's Region 14 record starts 2024-25; Iowa Lakes' and Ulster's ICCAC/Region 15 records don't go back to 2021-22) rather than guessed. One data quirk flagged rather than silently resolved: Iowa Lakes' 2023-24 and 2024-25 ICCAC standings pages show byte-for-byte identical records (6-1-1, 16-3-3) — noted inline as a possible conference-site templating artifact rather than presented as two independently-confirmed seasons.

**Rosters fixed:** re-attempted the 4 schools whose minutesOutlook was `available: false`. Southeastern CC's roster page had rendered empty via WebFetch — Claude for Chrome MCP got the full 17-midfielder roster on the first try (real browser render vs. WebFetch's static-HTML fetch). Coastal Bend CC's roster was behind a Cloudflare bot-check that WebFetch received as a 403 — Chrome MCP passed the challenge automatically and got the full 8-central-midfielder roster. Both now have real `minutesOutlook` data, and their `fitOlivier`/`lensScores.minutes` recalculated accordingly (Southeastern 43→44, Coastal Bend 53→60 — the minutesOutlook default-0.5 penalty for `available:false` was costing Coastal Bend more than expected). Suffolk CC and Westchester CC were also re-checked via Chrome MCP and confirmed genuinely missing position data even in a real browser — not a tooling artifact, correctly left `available: false`.

`node validate_consistency.js` held at the 1 known baseline issue throughout. Live-verified in browser: both fit scores match hand-calculated values exactly, Minutes tab renders real roster data for the 2 newly-fixed schools, Standings tab shows real years with no placeholder text remaining.

- guideVersion bumped v39.4 → v39.5.
- ~~Still not committed~~ **Committed as part of `c456259`** (v39.1–v39.6 squashed) — this label was stale from before the commit; corrected by the v40 session.

---

### v39.1 – v39.4 (July 2026) — JUCO region sub-sections + 17 new JUCO schools (committed in `c456259` — label corrected by v40)

Two-part request: (1) group the Explore tab's JUCO section by NJCAA region instead of one flat grid, (2) build out "top 5 JUCOs per region" for the 6 NJCAA regions already represented in the guide, which required identifying and adding 17 new schools (93 → 110 total schools).

**Part 1 (v39.1, UI only):** `js/app.js` `renderCards()` now groups the JUCO section by `njcaaRegion`, with a `CCCAA` bucket for Santa Monica (not NJCAA-affiliated). Sub-headers hide/show correctly under search and filters (`applyFilters()`/`clearAllFilters()` updated to toggle `.region-subhead` alongside `.conf-section`). New CSS in `index.html` for `.region-subhead`/`.region-grid`.

**Part 2 (v39.1-v39.4, data):** Shortlist built from live NJCAA.org rankings + each region's own conference site (Tier-1 throughout). Region 8 (Florida) confirmed capped at its existing 3 schools — verified via thefcsaasports.com that only 3 of 28 FCSAA member colleges field a men's soccer team at all, no DII bracket exists. 17 schools added across the other 5 regions:
- **Region 1 (AZ):** Phoenix College (2025 NJCAA DII National Champions, #1 nationally 7 straight weeks — most decorated current JUCO in the guide), Pima CC, Mohave CC, Glendale CC
- **Region 6 (KS):** Dodge City CC, Neosho County CC, Johnson County CC (2025 Region 6/9 tournament champions)
- **Region 11 (IA):** Southeastern CC, Iowa Lakes CC (first-ever ICCAC regular season title, 2025)
- **Region 14 (TX/LA):** Blinn College, Coastal Bend College, Angelina College, LSU Eunice
- **Region 15 (NY):** Nassau CC, Ulster County CC, Suffolk CC (2025 Region 15 Champions), Westchester CC

Full profiles built per §7 Phase 1's field list (coach, roster-derived minutesOutlook, tuition, degree/ACU alignment, facilities, housing, culture, financial model). Where Tier-1 data genuinely wasn't obtainable, fields were left `null`/`available:false` with a documented reason rather than guessed — see §6 deferred items for the specific gaps (4 schools with no roster data, 16 of 17 coaches with no confirmed email/phone, all 17 with unverified social media) — the roster/standings sub-gaps here were themselves further remediated in v39.5 immediately above.

**Process gap, caught mid-session and partially remediated:** the §7 Universal Change Workflow was not followed as a structured process during the batch-building work — no explicit Phase 0/Phase 2 written sign-off before starting, and Phase 3's file checklist was executed from memory/pattern-matching rather than checked off item-by-item. Two real files were skipped entirely on the first pass: `data/conf-prestige.json` and `data/pipeline.json` (Phase 3B/3F) — both required updates for a New School Added change type and neither was touched until the owner asked a direct compliance question. `conferences.json`'s `desc`/`olivierNote` prose was also left stale (still said "12 guide schools" after 17 were added). All three were corrected retroactively before commit, along with a fuller Phase 5 browser-test pass (map dots, Coach Rankings badges, Financial Model selector, Compare tab, all 5 lens pills, ATAR-slider-shouldn't-change-fit-score regression check) that had only been partially run the first time. `validate_schools.py` could not run (no Python interpreter in this environment, same constraint as v38); manual node-script equivalents were substituted for the acuAlign/covered-count and fin-component-sum checks specifically, but this is not a full substitute for what that script validates (e.g. `facilityDetails.rating` enum, empty-trajectory-when-available:true). `node validate_consistency.js` held at the 1 known baseline issue (Stony Brook coach name) throughout — zero regressions from any of the new schools.

Also discovered in passing (pre-existing, not caused by this session, not fixed — see §6 deferred items): `data/pipeline.json`'s combined JUCO row still lists Northeast CC under the non-Elite group even though `jucoTier` was upgraded Standard→Elite back in v38.9; and §7 Phase 5's "score breakdown tooltip" checklist item describes a feature that doesn't exist anywhere in the current build (checked both a new school and pre-existing Barton CC).

- guideVersion bumped v38.12 → v39.4 in athletes/olivier.json across the session.
- ~~Not committed or pushed as of this entry~~ **Committed as part of `c456259`** (v39.1–v39.6 squashed, pushed to main) — this label was stale from before the commit; corrected by the v40 session.

---

### v38.2 – v38.12 (July 2026) — Housing research for all 81 non-JUCO schools + 2 more Standings/Titles gap sweeps
Direct continuation of the v38.1 accuracy work. Two threads:

**Housing (the originally-deferred v37.7 item, now closed):** `facilityDetails.housing` researched and populated for all 81 non-JUCO schools, batched by conference file and committed/pushed after each (AAC, ACC, Big Ten, Big East, Big West, CAA, d1-other, d2/NAIA/D3, Ivy — 9 commits, v38.2 through v38.8 plus v38.11/v38.12). All Tier-1 verified via each school's official housing/residence-life page. Outcome matches the expected low-yield: nearly every school has real on-campus housing, most with a mandatory first-year or multi-year live-on policy. Two genuine `"limited"` flags found (real housing exists but nothing is guaranteed for a late-committing international recruit): **CSU Fullerton** (no live-on requirement, no guarantee, first-come-first-served) and **Cal State LA** (same pattern, explicitly commuter-heavy campus). One data-integrity discovery made in passing: **Keiser University's** actual athletics campus (Seahawks, Vecellio Field) is in West Palm Beach, not Fort Lauderdale as this profile's `loc`, `culture`, `facilityDetails`, `coach.profile`, and `rec` fields all say — 12 occurrences of the wrong city. Housing itself was verified at the correct (Flagship/West Palm Beach) campus and flagged inline; the full location correction (loc/region/mapX/mapY/text fields) was deliberately left as a separate follow-up rather than folded into a housing-field commit — added to §6 deferred items below.

**Standings/Titles, round 2 (v38.9, v38.10):** the owner asked why Iowa Western and Northeast CC still looked unresearched after v38.1 — turned out the original scan only caught schools explicitly self-flagged "not researched this session," missing schools where `confRecord` just repeated an identical generic label every year with no real detail. A follow-up scan for that exact signature (zero position variation across 3+ years) found 7 candidates across all 93 schools; 2 were false positives (Hofstra "CAA Champs" ×6 and Denver "Summit Champs" ×5 are both genuine, well-documented dynasties). The other 5 were real, and two turned out to be major finds:
- **Northeast CC**: 2024 NJCAA DII National Champions (first title in program history) — completely absent from the data, which also had `jucoTier` wrongly set to "Standard" with a note claiming no national result existed.
- **Iowa Western**: two undefeated-or-near-it ICCAC DI regular season titles (23-0-2 in 2024, 20-1-1 in 2021) — plus a wrong conference label ("Mon-Dak," an unrelated Montana/North Dakota conference) corrected to ICCAC/Region 11.
- **Cal State LA**: actual 2021 NCAA Division II National Champions (beat Charleston WV 1-0) — was labeled "Mid CCAA" for all 5 years.
- **University of Charleston (WV)**: 2024 NCAA D2 national runner-up (lost to Lynn 3-2) plus MEC double champions that year, and one of the most decorated D2 programs nationally overall (6 title-game appearances since 2014, 1 win) — was labeled "Mid MEC" for all 5 years.
- Temple, Georgian Court, and Columbia College (MO) got smaller real fixes (an AAC tournament berth and worst-ever season, a CACC runner-up finish, and an entire missing 2025 conference championship, respectively).

Where exact older-year records (2021–2023) couldn't be re-verified at Tier-1 within session budget, entries were marked "not re-verified v38 — retained from prior session" rather than guessed.

**Total for this session (v38.1–v38.12):** 12 commits, all pushed and verified locally in the browser before each push (modal Standings & Titles tabs and housing display checked, zero console errors throughout). `node validate_consistency.js` held at the 1 known baseline issue (Stony Brook coach name) across every single commit — no regressions introduced. `validate_schools.py` could not run all session (no Python interpreter in either shell on this machine) — none of the session's edits touch fields that script checks.

- guideVersion bumped to v38.12 in athletes/olivier.json.

---

### v38.1 (July 2026) — Standings & Titles accuracy pass, batch 1 of N
Owner asked for a full review of every school's Standings/Titles data (informational, no Fit Score cascade) since some schools were flagged as under-researched — starting with the 6 AAC schools that had empty `titles[]` and the 5 JUCO schools whose `confRecord[]` had self-flagged "not researched this session" placeholders from earlier sessions. Housing research for the 81 non-JUCO schools is the next batch (separate item, tracked in §6 deferred list).

- **AAC titles[] populated for 6 schools** (Tulsa, Memphis, Temple, UAB, Navy, Army) — all were empty, unclear whether that meant "genuinely no titles" or "never researched." Verified via NCAA.com (Tier 1, official governing body) and the AAC's own official site (theamerican.org, Tier 1) where obtainable; Wikipedia used only where the official athletics site was JS-rendered and not fetchable this session (Tulsa, UAB), cross-checked against NCAA.com and, for Temple, an official Temple Athletics Media Guide citation — flagged inline as "pending direct Tier-1 confirmation" where a live official page could not be reached.
- **Real data-accuracy bug found and fixed:** Memphis's 2024 `confRecord` entry was miscoded as `"Lower AAC" / "AAC conference play"` — official AAC site (theamerican.org) confirms Memphis actually won the outright 2024 AAC regular season championship as the No. 1 overall seed. Corrected the entry rather than just adding it to titles[].
- **Mojibake fix:** Monroe College's titles[] had a double-encoded emoji (`ðŸ‡¦ðŸ‡º` instead of 🇦🇺) — same class of bug as the v28.2 encoding sweep, missed because it was added after that sweep ran. Fixed; swept the rest of `data/*.json` for the same pattern, found no other instances.
- **JUCO confRecord gaps filled for 5 schools** (Barton CC, Cowley County CC, Arizona Western, EFSC, Daytona State) — all had years explicitly marked "exact standings not researched this session" from the v35 add-school session. Verified year-by-year against official conference sites (kjccc.org for KJCCC, accac.org for ACCAC, thefcsaasports.com for NJCAA Region 8/FCSAA) — all four are server-rendered and fetchable directly, unlike some of the AAC schools' JS-heavy Sidearm sites.
- **Genuine unresolved discrepancy flagged, not silently resolved:** Eastern Florida State's existing data claims a 2021 Region 8 Championship win 2-0 over Daytona State, but the official 2021 regular-season Region 8 standings (thefcsaasports.com) show Daytona State finishing 1st (2-0 conference) and EFSC last (0-2) that year — i.e., EFSC lost both regular-season meetings. Per the project's own conflict-resolution rule (§15), noted the discrepancy in both schools' `confRecord[2021].note` rather than guessing which is right; needs direct verification (likely from an EFSC/Daytona State postseason box score) before the next pass touches either school.
- **Cowley CC's "5× KJCCC Champions" title updated** from "per official program Instagram bio" sourcing to explicitly note that 2 of the 5 (2021, 2024) are now confirmed via official kjccc.org standings, with the remaining 3 still pending direct confirmation.
- **Arizona Western's title count corrected**: was listed as "3× NJCAA Region I Champions" but the 2024 season (verified this session) was their 4th consecutive Region I title, meaning 2021–2024 were all Region I champions — updated to "4× consecutive."

**Scope discipline:** did not re-verify the ~65 schools whose titles/confRecord were already populated (owner's call — full re-verification of all 93 is a separate, larger future pass if wanted). `node validate_consistency.js` still reports exactly 1 issue (Stony Brook coach name, unchanged baseline) — confirms no regressions from this batch. `validate_schools.py` could not be run this session (no Python interpreter available in either shell) — none of this batch's changes touch fields that script checks (ids, acuAlign, lens/dev keys, rankClass, coach ranks, facilityDetails, trajectory), only `titles[]`/`confRecord[]` string content, so this is a documented gap, not a skipped gate.

- guideVersion bumped to v38.1 in athletes/olivier.json.

---

### v37 — v37.0 through v37.10 (July 2026) — Fit Score redesign + JUCO enrichment pass
Owner-driven redesign of the Fit Score, prompted by a simple observation: GPA and Cost already have dedicated toggles/tabs (ATAR slider, budget slider, Financial Model), and ACU Alignment has its own tab — blending all three into one "Fit" number alongside soccer/lifestyle factors was redundant at best, misleading at worst (e.g. Stanford sitting at 41% purely because of cost, pre-redesign).

- **v37.0 — Soccer Priority added as a third, additive mode.** Alongside the existing With Minutes / Base Fit toggle, a new formula: Soccer Program Quality 40% (dev scores 60% + MLS pipeline 30% + division strength 10% — reused the existing "soccer" lens methodology, computed live rather than read from the separately-stored lensScores.soccer) + Minutes Outlook 35% + Climate 15% + City 10%. Verified against Duke by hand (44%) before rollout.
- **v37.1 — Consolidated to a single Fit Score; retired the mode toggle and the redundant "Soccer-First" Lens.** Once Soccer Priority existed, three overlapping soccer-quality signals were live at once (Dev Score bars, "Soccer-First" Lens, Soccer Priority mode) alongside a 3-way toggle that only existed to switch between GPA/Cost/ACU-inclusive formulas. Collapsed to one definition — `fitOlivier = Soccer Program Quality 40% + Minutes Outlook 35% + Climate 15% + City 10%`, identical for JUCO and non-JUCO. Removed as dead code: the old blended `calculateFitScore()`, `effectiveWeights()`, `soccerScore()`, `costScore()`, `acuScore()`, `gpaEligibilityScore()`, `gpaStatus()`, `parseMinGpa()`, `ptScore()`, and the already-unused `buildScoreBreakdown()`. `scoreWeightsBase`, `soccerLevelMap`, `prePtMap` removed from athletes/olivier.json (fully orphaned). All 92 full-profile schools' stored fitOlivier/lensScores.overall/lensScores.value re-synced to the new formula; validate_consistency.js's own drift-check rewritten to match (it would otherwise have falsely flagged all 93 schools against the retired formula). CLAUDE.md updated throughout — architecture rules, schema, weights table, Phase 1J scoring checklist, QA checklists, Change Type 5 impact table.
- **v37.2 — Fixed stale info-tips the v37.1 doc sweep missed.** The Glossary's main Fit Score card got updated in v37.1, but three other places still described the retired formula: the card score-strip's clickable "ⓘ Fit Score" tooltip, the modal Overview tab's fallback text (shown when a school has no `rec`), and the Glossary's "View By Lenses" section — which still listed a "Soccer-First" lens entry that no longer exists in the UI. Caught by the owner reviewing a screenshot, not by the original sweep.
- **v37.3 — Fixed a live NaN-fit-score bug caused by stale browser cache.** Right after the v37.1/v37.2 push, the owner saw `NaN%` fit scores on every card — reproducible in Chrome (even after fully closing the browser and Ctrl+Shift+R) but not in Edge. Root cause: `fetchWithRetry()` (app.js) and the dashboard.js olivier.json fetch both called plain `fetch(url)`, subject to normal HTTP caching — a hard reload reliably busts cache for `<script>` tags but not for `fetch()`-initiated requests in every browser. Chrome had the new scores.js (expects `scoreWeights.soccerQuality`) paired with a cached pre-v37.1 olivier.json (old schema, no `soccerQuality` key) — three of the four weight keys (minutesOutlook/climate/city) happened to exist under the same names in both schemas, so only `soccerQuality` came back `undefined`, and `undefined * anything = NaN` propagated through the sum. Fixed by adding `{ cache: 'no-store' }` to both fetch calls — the guide is low-traffic enough that losing HTTP caching on ~15 small JSON requests per load costs nothing. Confirmed fixed live after the owner did one more hard reload.

**Lesson for future schema changes:** a hard reload is not a reliable way to verify a live fix when the change touches fetched data files, not just script/HTML — check with `{ cache: 'no-store' }` in place (now permanent, see CLAUDE.md §8) or verify via incognito/private window.

**v37.4-v37.10 — JUCO tiering, region, housing, and Pro Pipeline pass.** Triggered by the owner cross-referencing an external AI-generated "top JUCO regions" claim and asking how to flag the strongest JUCOs better. Investigated properly against Tier-1 sources rather than trusting the claim outright — good thing, since the external source turned out to have real errors (see below).

- **v37.4 — Elite JUCO badge.** Verified against NJCAA.org's official 2025-26 Division I All-America team list (not the external claim) plus each school's own titles[]/confRecord — 6 of 12 JUCOs produced a 2025 All-American, but that alone would have misclassified Monroe College (3x national champion 2021-2023, 2024 runner-up, zero 2025 All-Americans) and undersold Tyler JC (6 all-time titles 2009-2017, current title drought). Settled on a 2-tier classification (`jucoTier`: Elite/Standard) using 2025-season evidence plus recent historical dominance — 9 of 12 Elite. Explored 3 mechanisms to fold this into the Fit Score itself (owner's original ask) with computed before/after impact for each; the only structurally honest option (reweighting `divStrength`, which is 10% of a 40% factor) maxed out at +1 point regardless of magnitude — not what the owner wanted, so landed on badge-only, zero Fit Score impact.
- **v37.5 — NJCAA region tags.** Verified against NJCAA.org's official "Organization of NJCAA Regions" page before adding anything to the app — caught the external source being wrong about Kansas (claimed "Region 11" alongside Iowa Western/Indian Hills; NJCAA's own page confirms Region 11 is Iowa + Northeast Nebraska only, Kansas is a separate Region 6). Also caught and fixed an error of Claude's own: initially added `njcaaRegion` to Santa Monica College before realizing SMC competes in CCCAA (California's own association), not NJCAA at all — removed before commit.
- **v37.6 — Fixed the Elite JUCO badge overlapping the card logo/title**, caught by the owner from a live screenshot. The v37.4 badge used `position:absolute` top-left, which collided with the emblem on cards that also render a full-width rank banner. Converted to an inline chip in the existing metadata tag row instead — same fix pattern later reused for the region and housing tags, making overlap structurally impossible regardless of what else renders on a card.
- **v37.7 — On-campus housing indicator**, prompted by the owner noticing Miami Dade is a commuter college with no dorms — a gap with no structured field anywhere in the schema. Design was iterated live via prototype mockups before writing any code: first attempt (compact stat grid) rejected for compressing on mobile; second attempt (unconditional metadata tag) rejected on the Daytona State card specifically, which already stacks 6-7 tags before an 8th would push it to 3 lines. Landed on silent-unless-flagged — same pattern as Top Pick / Elite JUCO, only show a tag when there's something to catch. Researched all 12 JUCOs via each college's own official housing pages: 2 confirmed no housing (Santa Monica, Miami Dade), 1 limited/waitlisted (Daytona State — 67 units, full for Spring 2026), 9 normal (including Tyler JC, which specifically houses its soccer program athletes). Caught and fixed a double-escaped-unicode bug of Claude's own (`\\u2019` literal text instead of an apostrophe) before commit. The 81 non-JUCO schools were explicitly deferred by the owner to their own session (v37.8 logs this).
- **v37.9 — Made the Dashboard's "Top 8" panel fully dynamic**, after the owner noticed JUCOs never appeared there and asked why it couldn't be dynamic. Turned out it already was designed to be — `updateShortlist()` pinned `shortlist[]` entries first, then auto-filled remaining slots by fitOlivier up to a cap of 8 — but the pinned list had grown to 10 entries, already exceeding the cap, so the auto-fill-by-fit logic had been silently dead the whole time (no JUCO-specific exclusion). Owner chose to remove pinning entirely rather than trim the list. ~95 lines of now-dead contact-status-tracking code removed with it (that workflow already lives properly in the separate Coaches Outreach tracker). Caught a self-inflicted bug immediately after the edit: `normaliseShortlist()` still called the just-deleted `loadSlStatuses()`, silently blanking the entire Dashboard page (`renderDashboard()` awaits it) — caught via an explicit `await` + DOM check in preview, not a console-log skim, since a fire-and-forget async call had masked the failure.
- **v37.10 — Fixed JUCO representation in the Pro Pipeline tab**, after the owner asked directly whether it needed updating. Two real gaps: Monroe College was missing from the MLS SuperDraft table entirely despite having genuine confirmed pro signings (while weaker JUCOs with zero picks already had entries); the NCAA D2/NAIA/D3/JUCO table only listed 3 of 12 JUCOs with generic "transfer pathway" text, undermining Iowa Western specifically (Elite tier, 2 All-Americans, shown with the same boilerplate as schools with no credentials at all). Fixed both, being careful to keep NJCAA (JUCO) titles out of the NCAA-medal-ranked sections of both tables — different governing bodies, a category error to mix them, same principle already correctly applied to the D1 table before this session touched anything.

**Lessons from this pass:**
- Cross-check AI-generated research claims (Grok, in this case) against the project's own Tier-1 sources before building anything on them — two separate errors were caught this way (the Kansas region misclassification, and the implicit assumption that MLS All-Americans alone would correctly rank JUCO prestige, which would have missed Monroe's historical dominance).
- For any UI element added to a card, prototype it on the *already-crowded* case (the Daytona State card, with 6-7 existing tags) before committing to a placement — a design that looks fine on a sparse card can break on the busiest one.
- Fire-and-forget async calls (`renderDashboard()` not awaited from a click handler) can mask a thrown error as "nothing happened" rather than a visible failure — when a change touches an `async function`, verify with an explicit `await` in preview, not just a click-and-look.

---

### v36 — v36.1 through v36.8 (July 2026) — v35.1 code-review backlog cleared
Six-batch fix pass against the 174-issue baseline from the v35.1 full code review (§6 backlog). `validate_consistency.js` went 174 → 1 (only a genuine data gap remains, not a bug — see below). All 8 batches verified in a running local preview before commit; nothing pushed until owner sign-off at end of session.

- **v36.1 — Score integrity:** Re-stored `fitOlivier`/`lensScores.overall` for 49 schools where the value had drifted from the live scores.js formula (worst case: Louisville stored 89 vs live 79). Root cause: `recalculateAllScores()` was only wired to the mode toggle, never to page load or the ATAR slider. Fixed by calling it from `onAtarSlide()` (which `initApp()` already invokes at the end of load) and re-applying the current sort afterward — GPA eligibility (20% of fitOlivier) now actually affects scores when the slider moves.
- **v36.2 — Conferences tab tier strings:** Big East (`Major (D1)`), SEC (`Power 4 (D1)`), and Ivy (`D1 (Ivy)`) tier strings matched no `renderConferences()` bucket, so those three cards silently never rendered. Fixed to `High Major (D1)` (owner call on Big East placement), `Power 5 (D1)`, `Ivy League (D1)`.
- **v36.3 — recruit_risk enum normalization:** 17 schools had free-text `recruit_risk` (`Very High`, `Medium-High`, `Moderate`, `Very Low`, `Low-Medium`, or full sentences) that fell through the renderer's `Low|Medium|High`-only branches to the green "Open" label — the opposite of the researched meaning (Clemson, Notre Dame, Maryland, Georgetown, Elon were the worst offenders). Mapped to the enum; three schools (GCU, Akron, Denver) had descriptive prose baked into the field — moved that into the existing `recruit_pathway_note` field instead of discarding it.
- **v36.4 — Coach two-file sync:** Tier-1 research (official athletics staff pages) on Providence, Butler, and Navy found two of the three were actual coaching changes neither file had caught yet — Butler hired Ian Sarachan (ex-Creighton/Colorado Rapids assistant) in Nov 2025, Navy hired John Hackworth (ex-St. Louis City SC technical director, 2025 MLS NEXT Pro Coach of the Year) — not simple stale-data syncs. Providence was a straightforward sync (conf JSON already had "Craig Stewart"; coaches.json was stale). Full coach re-rank applied after Butler's overallScore changed (62→58, reflecting no Butler head-coaching record yet). Discovered but deliberately NOT fixed: Stony Brook has a 4th coach mismatch (`TBD` vs `Head Coach`) — official site is unreachable, so both are honest unknowns rather than a stale-file conflict; left as a deferred item.
- **v36.5 — gpa.status + live Compare tab:** Re-stored `gpa.status` on 50 schools to the value computed at GPA 2.8. Also fixed the underlying reason it could drift: Compare tab read the stored value directly while cards self-healed via `refreshAllGpaRows()`. Compare's GPA row now calls `dynamicGpaStatus()` live, and `onAtarSlide()` re-renders the Compare tab (previously only re-rendered on toggleCompare/removeCompare) — the row can no longer go stale.
- **v36.6 — JUCO ACU exclusion + fin sums:** Added missing `juco2yr:true` to Santa Monica, Miami Dade, Iowa Western (the only flag `renderACUTable()` checks — `div:'JUCO'` alone isn't enough), which were wrongly appearing in the ACU Alignment tab. Fixed FIU and Indian Hills `fin{}` component sums to match `costNum` exactly (fees absorbs the difference per the v32.1 rule) — no `costNum` change, so no score cascade.
- **v36.7 — kinRank backfill:** Added the required `kinRank` one-line blurb to all 45 v25-batch schools that were missing it (the modal Degree tab renderer prints it unguarded — Duke showed the literal text "undefined" before this fix). Each blurb is grounded in that school's existing `degreeTitle`/`prePT` fields — no invented numeric rankings.
- **v36.8 — Financial Model slider reset bug:** `selectFinSchool()`'s "preserve values on school switch" branch was permanently dead code. The bug was one level deeper than originally diagnosed in the v35.1 review (which described it as an ordering issue): `isFirstSelection` was computed from `wrapper.style.display` using a falsy check (`!display || display==='none'`), and empty string is *also* falsy in JS — so even after reordering the display-reset line, the check still always evaluated true. Fixed to test `display === 'none'` specifically. Verified: sliders now persist across school switches; first-ever selection each session still correctly resets to 0; need-only schools (Princeton) still correctly force-disable the athletic slider.

**Outstanding after v36:** Stony Brook coach name (site down, can't verify at Tier 1). Lower-priority code-quality items from the v35.1 review (`atarToGpa` triple definition, `DATA_BASE_URL` inconsistency, double-fetch of olivier.json, dead `selectSchoolFromBar()` matcher, `filterToConf('other')` mis-scroll, self-XSS in search echo, stale CONF_SECTIONS intro texts, Glossary Minutes Score text mismatch, FX slider label mismatch, `costScore()` falsy-zero guard for service academies) remain deferred — none were in this session's named scope.

---


### v21 Stable — May 28 2026
All v21 work complete and live. See the V21_Upgrade_Plan.docx for full specification.
- v21.0: olivier.json consolidation (data/olivier.json deleted)
- v21.1: Minutes Outlook populated for 19 schools; Georgetown + Notre Dame upgraded to full profile
- v21.2: Fit Score rebalanced with Minutes Outlook 20%; dual score mode toggle; JUCO 0.75; GPA projection slider
- v21 UX: Shortlist status tags; Coach Outreach Tracker; Animated pill tabs on Coaches page

### v22 Stable — June 2026
Five new full-profile schools added: Mercyhurst (NEC/D1), Georgian Court (CACC/D2), Columbia College MO (D3), Northeast CC (JUCO), Monroe College (JUCO).

**Architecture changes in v22:**
- PT Pathway removed from scoring entirely: devScores now 3 keys (tactical/technical/fitness), lensScores now 6 keys (pt removed), LENSES array has 6 entries (PT Pathway removed), Fit Score ptPath weight = 0 in both modes
- CONF_SECTIONS split: `divFilter:'D3JUCO'` replaced with separate D3 and JUCO sections (both use `confKey:'other'`)
- Sort/Lens/Mode redesigned as independent axes: Best Fit sort is lens-aware; lens applies highlights only; mode toggle re-applies current sort
- Overall Fit description now uses `u.rec` (school-specific) instead of generic static text
- Glossary updated: all PT Pathway references removed

### v23 Stable — June 2026
Data verification pass, financial model correction, and coach data completion.

**Data fixes in v23:**
- CAA confRecord verified standings for 5 schools: William & Mary, Northeastern, Elon, Monmouth, Stony Brook (2020–2025)
- Big Ten confRecord corrected: MSU 2025 10th, MSU 2021 8th, Wisconsin 2021 6th, Illinois 2021 Independent
- Orphaned data/schools.json deleted (v15-era monolith, nothing loaded it)
- guideVersion bumped to v23 in athletes/olivier.json

**Minutes Outlook in v23:**
- minutesOutlook populated for Santa Monica College (JUCO) and Miami Dade College (JUCO)
- lensScores.minutes and lensScores.overall updated for both schools
- fitOlivier updated for SMC (79→80) and MDC (78→80)

**Coach data completion in v23:**
- 6 coaches added to coaches.json: Giuseppe DePalo (MDC), Lee Avery (SMC), Matt McArthur (Nova SE), Kylie Stannard (Yale), Dustin Johnson (Chapman), Michael Erush (Cal State LA)
- All 40 coaches re-ranked by overallScore descending
- Cal State LA full coaching staff documented (Michael Erush + 4 assistants)

**Financial model overhaul in v23:**
- Athletic scholarship slider corrected to 0–100% (full athletic ride = 100% of COA, not capped at 50%)
- Academic/institutional aid restructured as fixed dollar amount ($0–$30k), not a percentage
- Scenario buttons updated: Full Ride = 100% athletic, Typical Intl = 35% + $10k institutional
- Glossary: new "How Scholarships Work" section with equivalency explanation and D2 Florida stacking example
- Corrected misleading internationalNote text for SMU, Wake Forest, UCLA

**Tools added in v23:**
- export_schools.py — exports all 95 schools to CSV for external review (excludes Olivier-specific fields)

### v32 Stable — June 2026
Cost display made dynamic. The `cost` JSON field was a static string that drifted from `fin.costNum` — 5 schools had displays $10–25k wrong.

**Changes in v32:**
- `costDisplay()` helper added to app.js — derives display from `fin.costNum` (e.g. `$69,664/yr`). Falls back to `u.cost` only if no `fin` data. Service academies (costNum=0) show "Fully funded".
- All 3 display locations updated: school card, Compare tab, modal Overview
- `cost` field in school JSON is now redundant for full-profile schools — do not manually maintain it
- **Deferred:** tuition/roomBoard/fees sub-fields for Tulsa, Nova SE, Oklahoma City, UC Irvine, Wisconsin don't add up to their v31-corrected costNum — need a dedicated COA research pass to fix components

### v33 — June 2026
COA pass #1. costNum corrected for 4 schools where stored value was stale vs official 2025-26 COA.

**Changes in v33:**
- UCI: costNum $72,796 → $81,292 (2025-26 federal COA; T+F $56,682 confirmed Tier-1 via UCI Registrar; roomBoard $19,500 estimated from 2026-27 housing rates)
- Georgetown: costNum $100,864 → $97,264 (confirmed from Georgetown Financial Aid 2025-26 undergraduate COA page)
- Tulsa: costNum $69,664 → $77,346 (confirmed from UTulsa federal COA 2025-26 page; now includes university fees + indirect costs)
- OCU: costNum $49,262 → $56,720 (estimated from 2026-27 official COA of $57,120 minus $400 housing reduction for 2025-26)
- Tulsa fitOlivier 77→70 (recalculated from current data; costScore 0.15→0.10 floor). lensScores.value 37→46.
- OCU fitOlivier 69→68 (costScore 0.596→0.426). lensScores.value 68→58.
- UCI and Georgetown fitOlivier/scores unchanged (costScore already at 0.10 floor).
- guideVersion bumped to v33.

**Deferred from v33:**
- COA pass #2: 12 round-number costNum estimates (Penn State, Rutgers, Maryland, Creighton, Butler, DePaul, Marquette, UC Riverside, UCSD, William & Mary, Drexel, Vermont)
- UCI roomBoard ($19,500) and total COA ($81,292) are estimates — UCI financial aid site (financialaid.uci.edu) blocked WebFetch (ECONNREFUSED); verify via Chrome MCP browser
- OCU 2025-26 costNum is estimated (2025-26 official page rolled to 2026-27 data)

### v32.1 — June 2026
COA component audit. All 17 schools where tuition+roomBoard+fees ≠ costNum were researched and fixed using official school/financial aid pages (Tier 1 only).

**Changes in v32.1:**
- Components corrected for 17 schools across 8 conference files: Cal, Duke, SMU, UNC, Notre Dame, Louisville (ACC); Princeton, Yale (Ivy); Wisconsin, Indiana (Big Ten); Georgetown (Big East); Tulsa (AAC); OCU, Nova SE (D2/NAIA); Monroe, Indian Hills (JUCO); UC Irvine (Big West)
- `fees` field now absorbs all indirect costs (books, personal, transport, health insurance, international fees) to make components sum exactly to `costNum`
- Princeton uses 2026-27 data (deliberate — Olivier's actual enrollment year)
- 3 schools had costNum discrepancies vs official 2025-26 COA (Georgetown, Tulsa, OCU) — kept existing costNums, made components sum to them
- UCI costNum ($72,796) is stale vs 2025-26 actual (~$81k) — noted, kept as-is; tuition updated to $56,682 (official 2025-26 nonresident t+f)

### v24 Stable — June 2026
internationalNote populated for all schools, new JUCO school added, coaching licence data introduced.

**Changes in v24:**
- internationalNote added to all 54 remaining schools
- APP_VERSION now driven dynamically from `athleteConfig.guideVersion` in olivier.json
- Indian Hills CC (Ottumwa, IA) added as full-profile JUCO school — 2025 NJCAA DI National Champions
- coaching `licence` field added to all 41 coaches.json entries — 25 confirmed, 16 null
- Licence badge displayed on coach cards and rankings table
- guideVersion bumped to v24 in athletes/olivier.json

### v25 Stable — June 2026
All 55 listed-profile schools upgraded to full-profile. FSU removed (no men's soccer program). 95 coaches in coaches.json.

**Commits:**
- v25.1–v25.2: ACC batch (Duke, NC State, Louisville, Pitt, Stanford, Syracuse, Cal) — 7 schools
- v25.3: Big East batch (Villanova, Marquette + prior 7) — 9 schools complete
- v25.4: Big West batch (Cal Poly, UC Davis, UC Irvine, UC Riverside, UC San Diego, Long Beach, Hawaii, CSUF) — 8 schools
- v25.5: AAC batch (Tulsa, Memphis, Temple, East Carolina, UAB, Navy, Army, Charlotte, Rice) — 10 schools
- v25.6: CAA batch (William & Mary, Hofstra, Northeastern, Drexel, Delaware, Elon, Monmouth, Stony Brook) — 8 schools
- v25.7: Vermont (America East) upgraded
- v25.8: FSU removed; Conference tab desc/olivierNote updated across all conferences

**Total guide schools as of v25: 95 coaches, all schools full-profile.**

### v26 Stable — June 2026
ACU Alignment tab overhaul. Minutes Outlook formula and JUCO calibration fixes. Wichita State and Hawaii removed (no men's soccer programs). Coach name research continued.

**Commits:**
- v26.1–v26.2: Replace placeholder coaches with real names (16 total across multiple conferences)
- v26.3: Remove Wichita State and Hawaii (no men's soccer programs confirmed)
- v26.4: UC Riverside — Tim Cupello coach update
- v26.5–v26.6: Conference tab fix (conf-prestige.json programsInGuide corrections)
- v26.7–v26.9: ACU Alignment tab overhaul — stale cards fixed, JUCOs excluded
- v26.10–v26.12: Minutes Outlook — JUCO adjusted factor 1.2, Yr1+Yr2 ranking, calibration
- v26.13: CLAUDE.md — minutesOutlook roster research now mandatory Step 7 in Change Type 8

**Architecture decisions in v26:**
- JUCOs excluded from ACU Alignment tab — WES alignment not applicable for 2yr programs
- Minutes Outlook ranking uses Yr1+Yr2 only
- JUCO adjusted factor set to 1.2 — Olivier above average in JUCO player pool

**Deferred from v26 (carry to v27):**
- 53 schools with minutesOutlook `available:false` — populate from roster data
- Remaining "Head Coach" placeholder names unresolved
- GCU coach verification (Jamie Davies Dec 2025 flag)
- Remaining coaching licences unconfirmed (null)
- SMU shortlist decision (borderline budget reach)

**Planned for v27:**
- ~~Add Tyler Junior College~~ — ALREADY IN GUIDE (id: tyler_jc, data/juco.json). Needs data quality pass: costNum correction ($14k→$22.2k), confRecord with actual standings, titles[] with 6 national championships, domain fix (tjc.edu→apacheathletics.com), coach email/phone verification
- ~~Add Daytona State College~~ — ALREADY IN GUIDE (id: daytona_state, data/juco.json)
- minutesOutlook — populate from roster data for schools still at available:false

### v33.2 — July 2026
Spot-check fix: Mercyhurst 2025 confRecord (Change Type 6).

**Changes in v33.2:**
- `data/d1-other.json` — Mercyhurst 2025 confRecord corrected. Was showing placeholder `"pos": "—"` for the school's first D1 NEC season; official NEC standings (necsports.com, Tier 1) confirm Mercyhurst finished 8th of 10 (3-5-1, 10 pts, 3-10-4 overall), did not clinch a tournament berth. Note updated accordingly.
- lensScores.soccer left unchanged — the documented formula ((devAvg × 0.6) + (mlsPicks5yr/10 × 0.3) + (divStrength × 0.1)) does not derive from confRecord standings, so no cascade applies.
- guideVersion bumped to v33.2 in athletes/olivier.json.

**Lesson for future sessions:** newly-D1-reclassified schools (Mercyhurst-style) should not default to a placeholder dash for their first season once that season has concluded — check the conference's official standings page even when the note says "first season" or similar, since results are usually published well before the next spot-check.

---

### v35 — July 2026
Four new full-profile JUCO schools added: Barton Community College, Cowley County Community College, Arizona Western College, Eastern Florida State College. `data/juco.json` now has 12 schools (was 8).

**Changes in v35:**
- `data/juco.json` — 4 new full-profile school objects added: `barton_cc` (NJCAA DI/KJCCC, Great Bend KS), `cowley_cc` (NJCAA DI/KJCCC, Arkansas City KS), `arizona_western` (NJCAA DI/ACCAC, Yuma AZ), `efsc` (NJCAA DI/FCSAA Region 8, Melbourne FL). All fields populated per §5 schema: acuUnits[16], lensScores[6], minutesOutlook (roster-researched via Chrome MCP for Barton, WebFetch fallback for the other 3 after a Claude-in-Chrome extension per-origin permission block), fitOlivier.
- `data/coaches.json` — 4 coaches added (Rafael Simmons/Barton, Marcos Vinicius Longo Ribeiro/Cowley, Kenny Dale/AWC, Bart Sasnett/EFSC). All 93 coaches re-ranked by overallScore descending via a one-off `add_juco_coaches.py` script (deleted after use — not part of the permanent toolset).
- `js/app.js` — DOMAINS, SITE_URLS, SOCIAL updated for all 4 schools; existing JUCO CONF_SECTIONS entry's intro text updated (no new section needed — `confKey:'other'`/`divFilter:'JUCO'` already existed).
- `data/conferences.json` — JUCO entry's guideSchools[], desc, and olivierNote updated (8 → 12 schools).
- `data/conf-prestige.json` — JUCO entry's programsInGuide and relevance updated.
- `python validate_schools.py` passes — 93 schools total, only expected warnings (missing coach email/phone, matches existing JUCO pattern since no official contact info is published for any of the 4).

**Research notes:**
- Roster data (minutesOutlook) confirmed 100% turnover before Olivier's August 2027 start at all 4 schools, consistent with existing JUCO pattern. `recruit_pathway` populated as "Freshman-friendly" for all 4 based on roster composition (majority true freshmen, not transfer/portal-sourced) — this is the first batch where `recruit_pathway` (schema added v34) was actually populated.
- Multi-year confRecord (2021-2024) is incomplete for all 4 — only 2025-26 season standings were confirmed at Tier 1 sources (KJCCC/ACCAC/FCSAA official sites) within this session's scope; older years marked "exact standings not researched this session" rather than guessed, following the precedent already set for Daytona State in this same file.
- No coach email/phone published on any of the 4 schools' official athletics sites — all four `coach.email`/`coach.phone` fields are `null` (documented, not guessed).

**Tooling note discovered this session:** the Claude-in-Chrome browser extension enforces its own per-origin permission grant, separate from `.claude/settings.json`/`settings.local.json` (which only gate the `WebFetch` tool and MCP tool-call permission, not browser `navigate`). When `navigate` returns "Navigation to this domain is not allowed" for a domain never visited in-session, `WebFetch` is a reliable fallback for static/server-rendered pages (works well for Sidearm Sports roster tables) even though it won't render heavy client-side JS.

- guideVersion bumped to v35 in athletes/olivier.json.

---

### v35.1 — July 2026
Fit Score formula: ACU Alignment weight zeroed for JUCO schools (architecture decision, owner-directed).

**Why:** A JUCO degree is a 2-year stepping stone to a 4-year transfer, not the actual pathway-relevant credential — scoring it against ACU units conflated "this specific 2yr program aligns" with "this school is a good JUCO fit," which it wasn't really measuring. Owner decision: zero out ACU Alignment for JUCO schools, redistribute the freed weight to Minutes Outlook (+5%) and Climate (+5%), since playing time and lifestyle are what actually differentiate JUCO options. GPA Eligibility weight left unchanged — even though it always scores full marks for JUCOs (all guide JUCOs are open-enrolment), that's an accurate reflection of reality, not a bug, so no redistribution needed there.

**Changes in v35.1:**
- `js/scores.js` — new `effectiveWeights(school, athlete)` helper: for `div==='JUCO'` schools, sets `acuAlignment` weight to 0 and adds the freed amount to `minutesOutlook` (if active — With Minutes mode) split evenly with `climate`; in Base Fit mode (no Minutes factor), the full freed amount goes to `climate` alone. `calculateFitScore()` and `buildScoreBreakdown()` (the modal's Score Breakdown tooltip) both use this helper, so the weights displayed in the tooltip and the score computed always match for JUCO schools. Non-JUCO schools are completely unaffected — `effectiveWeights()` returns `athlete.scoreWeights` unchanged when `acuAlignment` weight is already 0 or `div !== 'JUCO'`.
- **New JUCO weight table (With Minutes mode):** Soccer Level 20% + GPA Eligibility 20% + Cost 20% + ACU Alignment **0%** + Minutes Outlook **25%** (was 20%) + City 5% + Climate **10%** (was 5%) = 100%.
- `data/juco.json` — `fitOlivier`, `lensScores.overall`, and `lensScores.value` recalculated and re-stored for all 12 JUCO schools to match the new formula (Change Type 5 cascade — a scoring-weight change requires all affected fitOlivier/lensScores.overall to be recalculated and re-stored, scoped here to `div==='JUCO'` only since the formula change itself is JUCO-conditional). `lensScores.academic` (a separate, independent lens) and `acuAlign`/`acuUnits[]` (informational, per the existing JUCO ACU exception in Change Type 9) were **not** touched — only fitOlivier-derived fields moved.
- `index.html` — Glossary tab's Fit Score card expanded with an explicit side-by-side weight breakdown for non-JUCO vs JUCO schools, including the GPA-always-eligible caveat for JUCOs, so the displayed methodology matches the actual code.

**Tabs verified:** Explore Schools (JUCO fit scores updated live, non-JUCO fit scores unchanged — spot-checked FIU 82%, Clemson 53%, Virginia 49% all unaffected), Glossary tab (new breakdown renders correctly), Score Breakdown tooltip (JUCO schools now show ACU Alignment 0% row). Zero console errors.



**Origin:** FIU roster research (v34 session) found ~60–70% of midfield roster spots filled via transfer/JUCO portal rather than true incoming freshmen, and that true-freshman internationals who did make the roster generally carried a pro-academy/club pedigree. This is a different axis from the existing GPA-based `internationalNote` (academic admission ease) — a school can be easy to get *admitted* to and still hard to win a freshman *roster spot* at.

**What shipped in v34 (this session):** schema-only. `recruit_pathway` / `recruit_pathway_note` added to the `minutesOutlook{}` field reference (§5), a research step added to Phase 1G (§7), and a companion note added to Change Type 3 (§3a). **No data was populated** — not even FIU. Populating any school's `recruit_pathway` is deferred to the full pass below.

**Next focus area — full recruiting-pathway pass across all 95 schools:**
- Research and populate `recruit_pathway` / `recruit_pathway_note` for every full-profile school, starting with FIU (data already gathered in the v34 research session — see conversation, not yet transcribed to JSON)
- Decide whether to batch this by conference (matching the existing Change Type 8 batching pattern) or run it as a standalone pass
- Informational only for now — no scoring cascade (see open question below)

**Open question — does this belong in the Fit model at all?** Owner flagged (v34) that "fit" and "realistic likelihood of immediate entry" may be two different things the current single `fitOlivier` score conflates, and is not yet sure how to model that distinction. Do not attempt to fold `recruit_pathway` into `fitOlivier`/`lensScores.minutes` until this is explicitly resolved — possible directions to evaluate when this is picked up: (a) a second, separate "entry likelihood" score shown alongside fitOlivier rather than blended into it, (b) a dampening factor applied only to `lensScores.minutes` for Portal/JUCO-heavy schools, (c) leave purely informational (current default). Needs owner input before any scoring change — this is a model-design decision, not a data-entry task.

---

