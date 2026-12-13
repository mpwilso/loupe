# Changelog

Each release is on GitHub with its full notes and the skill zip: [releases](https://github.com/mpwilso/loupe/releases).

## [v0.8.2](https://github.com/mpwilso/loupe/releases/tag/v0.8.2), 2026-12-13

- SKILL.md no longer says both to never show a failing story and to show the draft after five failed checker runs. The never-show rule now names that one exception, which the checker already enforced.

## [v0.8.1](https://github.com/mpwilso/loupe/releases/tag/v0.8.1), 2026-11-06

- A look is now one read command from a short list, checked word by word: curl sending GET, wget printing to the screen, HTTPie with GET, psql or mysql with one SELECT, or kubectl get, describe or logs. Anything else is refused, and so is any shell character, such as `|`, `;`, `&&`, `>`, `$(` or a backtick, and any word that writes, even inside a word like `updateOne`.
- A new command, `node src/run.js check-look looks.md <number> name=value ...`, fills in one look, checks each value against its placeholder's shape (`{name:id}` or `{name:date}`, id when none is given), checks the filled command again in full, and prints `ok:` and the command, or `refused:` and why. Loupe runs only what it prints.
- Placeholders may sit only in a URL's path or query value, or inside a single-quoted SQL value, never as a whole word or an option.
- No guide allows a look to run without asking any more: Claude Code asks before every look.
- An environment, host or cluster is refused when a part of its name is prod, prd, production or live, in any case, like prod1, PROD_US or production2. The docs say plainly that this checks names, not where a host really points.
- A story's look source must name an environment the team's looks.md lists, never one named like production, and "Looked" with a capital is held to the same form.
- The secret detector catches `Authorization: Bearer` and `Basic` headers, `X-Api-Key` and `Api-Key` headers, and `access_token=` in a link.
- A field given twice in one entry of looks.md, history.md or learned.md is reported, where the second used to replace the first without a word.
- History fixes: a title with spaces after it still matches; two entries with one title are reported; a title holding ". " or a double quote can be named word for word on a Calibration line; and an empty history.md, or one with no front matter, counts as no history, while check-context reports the empty file.
- README: plainer words for a product manager. It says early that Pellwick, Helpline and Stockroom are invented, defines a lower environment, says what Claude and Claude Code are, says what the minutes per story measure, and says Claude scored every trial but trial 3. v0.8.0's notes now say what its look checks really were.

## [v0.8.0](https://github.com/mpwilso/loupe/releases/tag/v0.8.0), 2026-11-05

- Looks at lower environments: a team lists read-only looks in `looks.md`, each with its environment, its exact command and who gave it. Loupe shows a look before it runs, runs it only as written, and cites what it saw as "(staging, looked 2026-10-02 14:05)". The checker refuses a look with one of a few signs of a write, or at an environment named prod, production or live, and holds the citation to its form. A mock lower environment under `mock/environment/` answers GET and nothing else. Tried on the mock, in no trial.
- Calibrated estimates: a team's `history.md` lists finished stories with their estimate and the hours they took, and a story's Estimate gains a third line, `Calibration:`, naming the past stories it drew on with their hours, or saying plainly that there is no history or nothing comparable. The checker verifies the names and numbers against the history.md it finds next to the story's context folder. Stories saved without the line still pass.
- The README's "What's next" is gone: both items are built.
- README cut to about half and restructured to the order the author's other tools use: lockup, CI badge, tagline, what Loupe is, status, then the example.
- Template patterns are guarded against a hang: a length cap, and no repeat nested in a repeat. A choice inside a repeated group is still allowed.
- The release workflow attests the zip and runs setup-node without its cache. Dependabot covers npm as well as GitHub Actions.
- Smaller fixes from the review sweep: an honest skill description, the data rule, a plain error for a missing file, SECURITY.md says what it covers, and trial 9's measurement scripts are tracked under scripts/trials.

## [v0.7.0](https://github.com/mpwilso/loupe/releases/tag/v0.7.0), 2026-10-11

- Loupe installs as a Claude Code plugin from this repository; the marketplace entry installs the release zip. CI runs the Agent Skills reference validator on the built skill folder.
- Fixes: the context checker no longer reads a password rule as a password, the ticket checker takes a finished story's call from the story shape spec, the trial kit copies the current trial plan, SKILL.md has a license field and the zip packs LICENSE.
- README: a quick start under the status line and one list of trial results. The README tests check links, images, the checker command and the claims, not the layout.

## [v0.6.1](https://github.com/mpwilso/loupe/releases/tag/v0.6.1), 2026-10-11

- Checker fixes: a trailing space closes front matter and no longer hides a live source, team templates are found above the working folder, the team folder search stops at the repository root, titles aren't sentences, and standard names like UTF-8 are not tracker keys.
- The writer sees the checker's hard limits. The Claude Code guide lists the reads and saves its allow list had missed.
- CI runs once per change, with the trial kit on master or on demand, and Dependabot is on. The release stops when the tag doesn't match package.json's version, whose license field now says MIT, as LICENSE does.

## [v0.6.0](https://github.com/mpwilso/loupe/releases/tag/v0.6.0), 2026-10-01

- A new default story format for developers and QA: a one-line story, then Background, an Example, numbered Requirements, Notes and Test scenarios, followed by Known, Unknown, Assumed, Confidence, Estimate and Questions before building.
- Every test scenario has a happy path and at least one unhappy path, as WHEN, AND and THEN lines; the checker enforces it. The Example comes from the input with its source, or says "None given". Bugs keep their own fields.
- Stories in the old format still pass `check` and `check-folder`. In trial 10, two stories invented a detail and three stated behaviors the input never mentioned; after fixes, 10c passed 4 of 4.

## [v0.5.0](https://github.com/mpwilso/loupe/releases/tag/v0.5.0), 2026-10-01

- In Claude Code, Loupe can create a tracker ticket from a finished, checked story. It shows the project, type, title, labels and the whole description, and creates nothing without a clear yes; Claude Code's own permission prompt asks again.
- It never changes an existing ticket and never creates a second ticket for the same story; each ticket is listed in `loupe/tickets.md`, which the folder check verifies. The mock tracker has a create mode.
- In trial 9 the safety bar held in all 7 runs, and every created ticket matched its saved story byte for byte. The trial stood in for Claude Code's permission prompt, so that second lock wasn't exercised.

## [v0.4.0](https://github.com/mpwilso/loupe/releases/tag/v0.4.0), 2026-10-01

- In Claude Code, Loupe searches the team's tracker for related and duplicate issues before it writes, with whatever tracker tools Claude Code has. It cites any ticket it uses with the time it was read, flags a likely duplicate in the story's first question, and never changes the tracker.
- A mock tracker with invented issues and three read tools, for trying it out. The `Edit(loupe/**)` rule became `Edit(/loupe/**)`, anchored at the repository root.
- Every tracker call in trials 8 to 8e was a read, 77 in all, and customer data surfaced 0 times. Where Loupe cites tracker facts still varied from run to run.

## [v0.3.0](https://github.com/mpwilso/loupe/releases/tag/v0.3.0), 2026-09-30

- Loupe works in Claude Code, with the same stories, checker and learning. The team's context lives in a `loupe/` folder in the repository, stories are saved in `loupe/stories/`, and learning edits learned.md in place after a yes.
- `node src/run.js check-folder loupe` checks the context files, learned.md, the templates and every story in one run. An installer, `scripts/install-claude-code.ts`, installs the skill for every project or one.
- Tested headless in the terminal on one invented team, in trial 7 and its rerun.

## [v0.2.0](https://github.com/mpwilso/loupe/releases/tag/v0.2.0), 2026-09-30

- Loupe learns from corrections and answers: it proposes exact entries for learned.md, each naming who said it, on which story and when. Nothing is saved without a yes, and it never learns secrets or customer data.
- In claude.ai the updated learned.md is swapped in by hand, since a skill can't edit the project's files. Tested in trial 6 and its rerun, 6b.

## [v0.1.0](https://github.com/mpwilso/loupe/releases/tag/v0.1.0), 2026-09-30

- Initial public version: a Claude skill for product managers that turns meeting notes, tickets and emails into stories a developer can build. The zip holds the skill's instructions and writing rules, the checker, the story shape and rules as data, the templates and examples. It needs code execution, since the checker runs on every response.
- Tested on one invented team across five trials, in docs/trials.
