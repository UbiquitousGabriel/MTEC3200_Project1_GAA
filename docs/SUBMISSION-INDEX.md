# Project 1 submission index and status

**Live app:** https://mtec-3200-project1-gaa.vercel.app (returned HTTP 200 on 2026-12-16) · Gabriel A. Aguilar · checked 2026-12-16

✅ done · ⚠️ partly done · ⛔ blocked: needs Gabriel or more participants

| Requirement | Evidence | Status |
|---|---|---|
| 3–5 interviews | `docs/interview-1.md` … `interview-7.md` (7) | ✅ count met |
| At least half outside my friend group | I4 outside (confirmed 2026-12-16); I7 outside (marked on the form); I3, I5 and I6 personal circle; I1 and I2 not recorded | ⛔ 2 of 7. Half would need 4 |
| Target users (UU) | No UU participant | ⚠️ documented as a hypothesis (`research-plan.md`) |
| Research plan, questions, self-log | `docs/research-plan.md`, routine audits | ⚠️ no dated self-log exists, and none was invented |
| Synthesis, affinity map, insights, persona, POV, HMW | `docs/synthesis.md`, `affinity-map.md/.png`, `insight-statements.md`, `persona.md`, `pov.md` | ✅ |
| Wireframes and spec | `docs/wireframes/`, `docs/spec.md`, `PRD.md` | ✅ |
| Design rationale (Norman) | `docs/design-rationale.md` | ✅ |
| Figma | none exists; wireframes were made with hand sketches plus Claude Design | ⛔ not made in Figma (stated honestly) |
| Copilot Agent Mode / Codespaces | Claude Code was used instead | ⚠️ disclosed in `design-rationale.md` |
| Feedback and testing | `docs/wireframe-feedback.md` (I3, I6), `docs/usability-test.md` (I4, completed with help) | ✅ recorded; suggestions not built |
| Prompting log | `docs/prompting-log.md` (blanks filled from Gabriel's Dec 16 answers) | ✅ |
| Reflection | `reflection.md` | ✅ |
| Code defense | `docs/defense-guide.md` | ✅ |
| Content permission | UUA readings are attributed, but permission to republish them is not confirmed | ⚠️ |

## Checks run on 2026-12-16
`npm ci` ✅ · `npm run lint` ✅ · `npm run build` ✅ (all reading pages pre-built) · Playwright on a local production build at phone size:
- search finds results, and a no-results search shows none
- the reader opens a reading
- a note survives a reload
- a saved highlight paints after a reload
- My notes lists the reading
- a missing reading returns 404
- the topics page loads
- no page errors

All pass. Minor finding: on phones the Notes and Text buttons show only an icon, with no screen-reader label. Not fixed; the project is concluded.
