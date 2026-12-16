*This page is published from [`docs/README.md`](https://github.com/bmasters-dev/TheaBBS/blob/main/docs/README.md) in the repository (commit `c228df1`). Edit the file there: an edit made here is copied back before the next publish.*

# TheaBBS specifications

These are the specifications, for building TheaBBS. The guides for the people who use it are [`guides/terminal.md`](Terminal-Guide) for members, [`guides/admin.md`](Admin-Guide) for admins and [`guides/conf.md`](Configuration-Guide) for the configuration app (D-46), kept up to date at the end of each milestone. Every decision is in [`DECISIONS.md`](Decisions).

The files in the repository are the master copy. The wiki is published from them (`scripts/wiki.py`, D-69): change a file, commit, then publish.

| File | What it covers |
|---|---|
| [`DECISIONS.md`](Decisions) | Every decision, with the options, the recommendation and the answer |
| `ISSUES.md` | Where the issues went: GitHub's issue tracker, with the same numbers |
| [`FOR-YOU.md`](For-You) | What the admin needs to do at the machine, and choices made on their behalf |
| [`architecture.md`](Architecture) | The parts (server, terminal, admin tool), deployment on Debian 13, the Cargo workspace |
| [`screen-format.md`](Screen-Format) | The `.screen` file format: items, buttons, conditions, actions, transitions |
| [`expressions.md`](Expressions) | The condition and placeholder language |
| [`protocol.md`](Protocol) | How the terminal and server talk: TLS, channels (slots), screens, transfers |
| [`data-model.md`](Data-Model) | Database tables (SQLite) |
| [`accounts.md`](Accounts) | Joining, sign-in, flags, permissions, admin powers, time and download limits, credits |
| [`content.md`](Content) | Documents, forums, mail, file libraries, chat, search |
| [`e2e.md`](End-to-End-Encryption) | End-to-end encryption of private mail and private chat |
| [`addons.md`](Add-ons) | Server-side add-ons in WebAssembly |
| [`terminal.md`](Terminal-Design) | The design of the graphical terminal, `thea-term` |
| [`admin.md`](Admin-Design) | The design of installing and running a board and building screens |
| [`roadmap.md`](Roadmap) | Milestones M0 to M8 |
| [`releasing.md`](Releasing) | Versions and how a release is made; what changed is in the top [`CHANGELOG.md`](Changelog) |
| [`plan-m0-m1.md`](Plan-M0-M1) | Work plan for M0 and M1: foundations, screens on screen (done) |
| [`plan-m2.md`](Plan-M2) | Work plan for M2: the first call (done) |
| [`plan-m3.md`](Plan-M3) | Work plan for M3: who you are (done) |
| [`plan-m4.md`](Plan-M4) | Work plan for M4: talk, with forums, mail, chat and paging (done) |
| [`plan-m5.md`](Plan-M5) | Work plan for M5: files (done) |
| [`plan-m6.md`](Plan-M6) | Work plan for M6: the admin's chair (done) |
| [`plan-m7.md`](Plan-M7) | Work plan for M7: add-ons (done, 0.7.0) |
| [`plan-m8.md`](Plan-M8) | Work plan for M8: ready to live with (agreed, D-86; D-89 replaced the service) |
| [`plan-m9.md`](Plan-M9) | Work plan for M9: easy to install, easy to keep up to date (agreed, D-87, D-90) |
| `plan-m10.md` | Work plan for M10: the screen builder (agreed, D-91 to D-97) |
| [`tests/m4-guide-test.md`](Guide-Test-M4) to [`tests/m7-guide-test.md`](Guide-Test-M7) | Walks through the guides, step by step, at the end of M4 to M7 |
