# Digital Transformation Decision Simulation Game

An interactive, single-page browser simulation in which you take the role of a decision-maker managing the digital transformation of an organisation or country (the two are interchangeable here). You pick a stakeholder profile and a delivery methodology, and the page scores how likely the transformation is to succeed once experience, certification, geopolitical risk and the "cargo cult" mindset are taken into account.

In this game, you will:
- Choose from four stakeholder profiles (P1, P2, P3, P4).
- Decide which project management approach to follow: **Agile**, **Waterfall** or **Agile-Agnostic**.
- See how experience, certification and geopolitical conditions affect the outcome.
- See how superficial adoption of a methodology (cargo cult) can undermine a project.

---

## How to run

There is nothing to install or build.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click it, or drag it into a browser window).

The page makes no network requests and stores no data.

---

## How to play

1. **Choose a stakeholder.**
    - **P1 (Experienced, Certified)**: a seasoned leader with certification to back their skills.
    - **P2 (Experienced, Uncertified)**: a technically sharp decision-maker without formal certification.
    - **P3 (Trained, Certified)**: a professional with up-to-date credentials.
    - **P4 (Untrained, Uncertified)**: neither trained nor certified.
2. **Choose a methodology**: Agile, Waterfall or Agile-Agnostic. Choosing a methodology runs the simulation, so pick the stakeholder first.
3. **Read the result.** The page shows the outcome (SUCCESS or FAILURE), the political context, the cargo-cult factor and a success score.

Each page load draws one external scenario (geopolitical risk, political stability, cargo-cult factor) and keeps it until you reload. That lets you compare different choices under the same conditions. Reload the page for a new scenario.

---

## How the score works

```
score   = methodology base rate × stakeholder influence × external factor
outcome = SUCCESS if score > 0.6, otherwise FAILURE
```

| Component | How it is set |
| --- | --- |
| Methodology base rate | Agile 0.85, Agile-Agnostic 0.75, Waterfall 0.70 |
| Stakeholder influence | Starts at 1.0. +0.2 if experienced (otherwise −0.1), +0.1 if certified (otherwise −0.05), −0.2 if the cargo-cult draw is above 50% |
| External factor | Starts at 1.0. −0.15 if the geopolitical-risk draw is above 50%, −0.1 if the context is unstable |

The parameter values are illustrative. They are not drawn from published studies.

---

## Known limitations

An independent code review of this release is summarised in [docs/REVIEW.md](docs/REVIEW.md). The behaviours a player will notice are:

- The value labelled "Success Probability" is a score, not a probability, and can display above 100% (up to 110.50%).
- Agile scores highest for every stakeholder in every scenario, so the external context changes whether you succeed, never which methodology is best.
- The "Trained" profile (P3) receives the same experience penalty as "Untrained".
- The geopolitical-risk draw affects the result but is not displayed. The cargo-cult percentage is shown, but only whether it is above or below 50% matters.

These are tracked for a future version; see the review for the full list.

---

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The complete game: markup, styles and script in one self-contained page |
| `docs/REVIEW.md` | Public summary of the independent code review |
| `LICENSE` | MIT licence |

---

## Provenance

This repository is the public release of a private development repository, published from its commit `8261bea` (12 November 2024). `index.html` is byte-for-byte identical to the game file at that commit, which was named `Ofcourseitsnotwaterfall.js`; it was renamed so that browsers open it as a web page. The private repository's commit history is not included.

## Licence

MIT. See [LICENSE](LICENSE).
