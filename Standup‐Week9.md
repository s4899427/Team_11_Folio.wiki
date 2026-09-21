**Project:** Folio — DECO3500, Team 11
**Prototype:** https://s4899427.github.io/Team_11_Folio/

## 1. Research findings

Thirteen interviews were conducted across two rounds (six concept-validation, seven behaviour/motivation), synthesised in `docs/research/interviews/round-2/round2-synthesis.md` and `docs/research/all-interviews-deidentified.md`. Three findings are load-bearing for the current design:

1. **Inspiration vs. passive consumption.** Five of five Round 2 participants, interviewed separately by two different team members, independently described the same distinction between deliberate cultural inspiration and passive "killing time" on existing platforms. This is the most repeated, most independently-corroborated finding across the project and is treated as the primary evidence base for the product's core design decision (a bounded daily edition rather than an open feed).
2. **Algorithmic fatigue.** Participants across both rounds named algorithmic recommendation as an active detractor from, not a neutral feature of, cultural discovery.
3. **Platform fragmentation.** Participants consistently described switching between single-purpose apps (e.g. Spotify, Pinterest, Instagram, Letterboxd) to piece together a single cultural experience, with no unifying context between them.

## 2. Experience requirements

Derived directly from the findings above and tracked against implementation status in `docs/research/current-vs-expected.md`:

| Requirement | Evidence | Status |
|---|---|---|
| No algorithmic ranking; human-curated discovery | 6/6 concept-validation interviews | Implemented |
| Bounded, non-infinite experience (clear start/end) | 5/5 Round 2 inspiration-vs-killing-time finding | Implemented |
| Cross-domain discovery in one place | Fragmentation finding, all interviews | Implemented |
| Low-pressure, optional social interaction | Multiple participants, both rounds | Implemented |
| Credible, non-random curator selection | 3/3 Round 2 participants conditioned retention on this | **Unresolved — highest-priority open requirement** |

Nine of fourteen requirements in the full traceability table are currently met by the build; the remaining gaps converge on a single unresolved decision, detailed in Section 4.

## 3. Prototype

A functional, deployed proof-of-concept is live at the link above (React/Vite, continuously deployed via GitHub Actions on every push to `main`). It implements the full core user journey: onboarding → Today (the daily curated Thread) → posting and commenting → Archive (locked, dated past editions) → Me (profile). Authentication is simulated, per the assignment brief's explicit guidance not to build production login for a proof-of-concept. Routing is hash-based specifically to support GitHub Pages as a static host without server-side routing.

## 4. Evaluation findings

Evaluation to date has been concept-validation through structured interviews (Section 1), not yet task-based usability testing of the live build. This is an acknowledged gap the team is addressing before the Week 12 exhibit: an in-app feedback mechanism (`prototype/src/pages/Feedback.jsx`, backed by `src/lib/feedback-capture.js`) is already built and ready to collect structured responses from real users ahead of the tradeshow, either locally or synced to a shared spreadsheet for analysis.

The clearest evaluative signal obtained so far is negative-condition evidence: three Round 2 participants, on being shown the concept, each independently conditioned their willingness to return on curator credibility ("I'd probably ignore it if the curation started feeling random or promotional"). This is treated as the project's most urgent open risk rather than a minor caveat.

## 5. Risks and next steps

- **Curator credibility/rotation model is unresolved** and is the single decision blocking the largest number of remaining requirements (retention, perceived freshness, trust). This is the team's top priority for the next sprint.
- `docs/design/smc-concepts-to-features.md` and `timeline-ux-spec.md` still describe the pre-pivot concept and require reconciliation with the current build before final submission.
- Location-aware content and "on this day" theme seeding are currently simulated; a live data source (Wikipedia/Wikidata) has been identified but not yet integrated.
- Planned before Week 12: a further, task-based round of user evaluation using the built-in feedback flow; the A2 tradeshow poster; resolution of the curator model.

## 6. Team contributions

| Member | Contribution this sprint |
|---|---|
| Dylan | Research synthesis, documentation, repository structure and continuity |
| Pranav | Round 2 audience/behaviour interviews, content research |
| Mohammad | Prototype implementation, CI/CD deployment pipeline, feedback capture system |