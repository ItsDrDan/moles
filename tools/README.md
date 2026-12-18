# Holy Moley! checks

`NODE_PATH=/path/to/node_modules node tools/check-deeplink.js` (needs Playwright): deep links at phone and desktop sizes.

`node tools/check-mathfmt.js`: runs the page's script in Node and checks every worked solution through the shared `games/brand/mathfmt.v1.js`. Needs the `games` clone next to this repo.

Both also run from `github/run-checks.js`.

Changelog: 2026-12-18 v2.0 🔁 Replay (shared `games/brand/replay.v1.js`, `ddReplay`; first pilot with Sig Fig Sleuth). A missed first try (or Show answer before trying) is saved as where it came from plus its question code (`L:<stop>`, `M:<quest>` or `C:<Skill Check label>`, then `ddItem(q)`) and comes back as a new problem of that code in 🔁 Review after 18 hours, then 3 days; 2 right answers fix it, then one 7-day check-up. Practice Quests mix in a due one from the same quest (any quest in Mixed Practice) every 4th problem. New "🎯 Your skills & mistakes" panel (day streak, Review button, skill bars from the last 10 first tries per problem type), "✅ You can now" summary when a Learn Trail stop is mastered, after Skill Check Prep and after Review; compounds (molar mass, percent composition) and health-science stories shown recently in any mode come up last; a tour step for the panel. Saved per class in `localStorage` `ddReplay.moles.3A` / `.1A`; Reset my progress clears it too. The game works the same if the file does not load.
