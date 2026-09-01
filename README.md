# Hood Boss Follow-Up OS — NEXUS Field Cadence

**Week 1 · Week 2 · Week 4 · Monthly** performance reviews for new technicians.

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

NEXUS // AntManThePro
Hood Boss does not guess. Hood Boss measures.
