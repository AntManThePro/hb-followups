# Hood Boss Follow-Up OS — NEX•US Field Cadence

**Week 1 · Week 2 · Week 4 · Monthly** performance reviews for new technicians.

## Live

https://hb-followups.netlify.app/

Team-login gated — the live site answers 401 until you sign in with the team login. That gate is on purpose: this holds real crew reviews, so it does not open for the public. No login, no roster.

## How to use it

1. Open the live link and sign in with the team login.
2. **Roster** — add each new tech (name, callsign, region, mentor, hire date). The roster starts EMPTY on purpose: no sample crew, only your real people. Returning devices keep whatever is already saved.
3. **Command** — check the hot queue for reviews due or overdue (W1 / W2 / W4 / Monthly windows).
4. **Review** — pick the tech and gate, score the 8 dimensions, write what you actually saw, then LOCK REVIEW. Verdict and risk compute live from the scores and flags.
5. **Trajectory** — radar, score delta, repeat misses, 30-day callback signal, solo index.
6. **Packet** — printable / downloadable review packet per tech.
7. **Vault** — export JSON before wiping or swapping a device; import to restore. RESET TO EMPTY wipes back to a blank roster, so export first if you need the data.
8. Phone: Share → Add to Home Screen (iPhone) or Install App (Android) for the offline PWA.

Built for DoubleA @ AntManThePro — Hood Boss Field Ops / QA.

## Why this exists

Academy trains them. QA grades the job. Team Lead OS promotes leaders.

Nobody owned the **probation cadence**.

This system turns follow-ups into an evidence trail + risk trajectory — not a forgotten PDF.

## What it does

- Roster of new techs with hire-date clocks
- Gate-specific reviews: W1 / W2 / W4 / Monthly
- 8-dimension field rubric aligned to Hood Boss QA protocol (NFPA 96 / photo discipline / deficiency spotting)
- Live **trajectory engine**: week-over-week deltas, repeat-miss detection, 30-day callback / safety / solo-ready prediction
- Auto coaching + management verdict (ADVANCE / COACH & HOLD / EXTEND / ESCALATE)
- Printable review packet + JSON vault (backup / restore)
- Offline PWA — add to home screen, custom neon icon
- Works phone-in-the-truck and desktop-in-the-office

## Deploy

Drop the folder on Netlify / GitHub Pages. Open `index.html`. No build step.

## Data

Everything lives in `localStorage` key `hb.followup.os.v1`. Export JSON from Vault before wiping a device.

## Verdict logic (management aid — not auto HR)

Hard fails (any CRITICAL safety flag) force ESCALATE.

Otherwise weighted score vs gate threshold:

| Gate    | Pass bar | Focus |
|---------|----------|--------|
| Week 1  | 62       | Safety, photos, coachability |
| Week 2  | 70       | Station ownership, notes, pace |
| Week 4  | 78       | Deficiency ID, solo-ready signals |
| Monthly | 80       | Consistency, revenue protection, brand |

## Signature

NEX•US // AntManThePro
Hood Boss does not guess. Hood Boss measures.
