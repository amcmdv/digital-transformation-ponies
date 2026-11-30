# Independent Code Review — Public Summary

| | |
| --- | --- |
| Subject | Digital Transformation Decision Simulation Game |
| Reviewed revision | Private source commit `8261bea` (12 November 2024); released here as `index.html`, unchanged |
| Review date | 30 November 2026 |
| Review type | AI-assisted code review. Not yet confirmed by an independent human reviewer |
| Release | Published at the repository owner's direction, 30 November 2026 |

## 1. Summary

The game runs as written. Its single output can exceed 100%, and its model always favours the same methodology. The review raised 15 findings: 2 High, 4 Medium, 6 Low and 3 Informational. None is an exploitable security weakness.

- **Reviewed:** all code and documentation at the reviewed revision (229 lines across 3 files), its full change history, and its development controls.
- **Not reviewed:** rendering in specific browsers and devices. There is no hosting to review.
- **Assurance:** behaviour is verified by running every combination of choices and scenarios (96 in total) through the original scoring code. Design intent is largely undocumented, so most rationale below is labelled inferred or unknown.

## 2. Architecture and purpose

The game is one HTML page with inline CSS and JavaScript. It has no dependencies, no server, no network calls and no data storage, so its whole trust boundary is the visitor's browser.

```mermaid
flowchart LR
  M["Methodology choice<br/>(runs the simulation)"] --> R["Base rate R<br/>Agile 0.85 · Agnostic 0.75 · Waterfall 0.70"]
  S["Stakeholder choice<br/>P1–P4"] --> I["Influence I<br/>0.65 to 1.30"]
  L["Page load<br/>3 random draws, fixed until reload"] --> I
  L --> E["External E<br/>0.75 to 1.00"]
  R --> X["Score = R × I × E<br/>SUCCESS if above 0.6"]
  I --> X
  E --> X
  X --> V["Displayed verdict<br/>labelled a probability; shows up to 110.50%"]
```

## 3. Design decisions

One of ten design decisions has a documented rationale. Trade-offs are the reviewer's assessment.

| Decision | Evidence grade | Rationale | Trade-off |
| --- | --- | --- | --- |
| Single self-contained page, no dependencies | Inferred | Portability; zero setup | No supply-chain risk, but logic cannot be tested in isolation |
| Page originally saved with a `.js` extension | Unknown | Not recorded | Prevented the page opening in a browser; corrected in this release by renaming |
| Fixed methodology rates, Agile highest | Unknown | Not recorded; no source cited | Easy to follow, but the ranking never changes |
| Score = product of three factors, success above 0.6 | Unknown | Not recorded | Simple, but unbounded and without context interactions |
| Scenario drawn once per page load | Unknown | Not recorded; may be deliberate, to compare choices under the same conditions | Comparable runs, but no new scenario without a reload |
| Random draws reduced to on/off steps | Inferred | Simplicity | Displayed percentages suggest a gradual effect the model does not have |
| Stakeholder roles named P1–P4 | Corroborated | Make roles neutral and applicable to any organisation or country | Wider applicability, less descriptive for players |
| Interface built with direct HTML injection and pop-up alerts | Inferred | Speed of building | Blocks a strict content security policy; accessibility gaps |
| MIT licence | Documented | Permissive reuse | No warranty |
| Solo workflow, direct commits, no review or CI | Inferred | Speed on a single-author project | No review, traceability or regression safety |

## 4. Review methodology

1. Line-by-line manual review of all code and documentation.
2. Design-history reconstruction from every commit, with each decision graded Documented, Corroborated, Inferred or Unknown.
3. Exhaustive execution of the original scoring code over all 96 combinations of stakeholder, methodology and scenario.
4. Behavioural tests of the unmodified page in a simulated browser: click order, scenario persistence, output range over 2,000 page loads, and which factors are displayed.
5. Review of development controls: branch protection, code review, issue tracking, automated testing and releases.

Severity (Critical to Informational) was recorded separately from certainty and judged against the product's purpose as an educational simulation.

## 5. Findings

All findings are confirmed and open at the reviewed revision, except F-02, which this release addresses by renaming the file.

| ID | Severity | Finding | How verified |
| --- | --- | --- | --- |
| F-01 | High | "Success Probability" can exceed 100% (maximum 110.50%) and is a deterministic score, not a probability | Exhaustive run; browser test over 2,000 loads |
| F-02 | High | The page was saved with a `.js` extension and had no run instructions. **Addressed in this release** (renamed to `index.html`; run steps added to the README) | File inspection |
| F-03 | Medium | Agile scores highest for every stakeholder in every scenario; context never changes the ranking | Exhaustive run |
| F-04 | Medium | The "trained" experience level is scored the same as "untrained" | Code trace; exhaustive run |
| F-05 | Medium | Geopolitical risk affects the result but is never shown; the cargo-cult percentage is shown but acts only as an on/off step | Browser test |
| F-10 | Medium | No automated tests, CI, code review or branch protection | Repository settings and history |
| F-06 | Low | The scenario stays fixed until the page reloads | Browser test |
| F-07 | Low | The result depends on which button is clicked first | Browser test |
| F-08 | Low | Direct HTML injection and inline handlers prevent a strict content security policy. Not exploitable: no outside input reaches them | Code trace of every injected value |
| F-09 | Low | Results are not announced to screen readers | Manual inspection |
| F-11 | Low | Model parameters have no stated source or rationale | Code and commit review |
| F-12 | Low | The original README had a placeholder video link and no run steps. **Addressed in this release's README** | Manual review |
| F-13 | Info | A naming change was spread over several commits. The private history is not carried into this repository | Commit history |
| F-14 | Info | Commit messages record no rationale | Commit history |
| F-15 | Info | The original repository title and description did not describe the product. This release uses a descriptive README title | Repository metadata |

**Root causes.** Two missing controls account for 10 of the 15 findings (67%): no written specification of the scoring model, and no verification before code reached the main branch.

## 6. Validation, assurance and limitations

**What the evidence supports.**

- The full outcome space is known: 12 choices × 8 equally likely scenarios.
- Scores range from 0.34 to 1.105.
- The code has no third-party dependencies, network activity, data storage or personal-data handling.

**Limitations.**

- No developer documentation of intent exists.
- Rendering in real browsers and accessibility tooling were not tested.
- The review was AI-assisted and has not yet been confirmed by an independent human reviewer.
