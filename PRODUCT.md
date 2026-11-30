# Rivet — Product Brief

*Product lead: Hetong (Chloe) Zhou · Engineering & AI architecture: Zilin (Daniel) Li*

## The problem

Small blue-collar operators — landscapers, property managers, cleaning and maintenance crews — know which jobs are dangerous, repetitive, or impossible to staff. What they lack is:

- someone to translate a job ("clear weeds out of a wetland pond") into robot requirements,
- a way to tell marketing ROI from real ROI, and
- the purchasing power to get a fair price.

Robotics startups have the opposite problem: hardware that works, and no clear view of which operators would buy it.

## Who it's for

| User | What they need from Rivet |
|---|---|
| **Operator** (small trade business) | Describe a job in plain words and get a short, honest list of robots that could do it, with the payback shown |
| **Robotics team / vendor** | Validated demand: real operators with a defined job and budget |

## Core flows

1. **Describe the job** — plain words, a site video, or the spreadsheet the operator already keeps. No robotics vocabulary required.
2. **Get ranked robots** — fit, evidence and payback are computed deterministically from vendor-page specs, not from an LLM's opinion.
3. **Buy together** — verified demand is pooled so operators get volume pricing and vendors get committed orders.
4. **Post a bounty** — when nothing fits, operators with the same gap co-fund a bounty; robotics teams claim it with customers already waiting.

## Key product decisions

- **Rankings come from code, not a model's opinion.** Operators are spending real money; a ranking they can trace back to published specs is easier to trust than a generated recommendation.
- **Meet operators where they already are.** Accepting a video or an existing spreadsheet removes the biggest drop-off point: having to write a technical spec.
- **Turn "no match" into demand.** An empty result becomes a bounty, so unmet needs are captured instead of lost — and become a signal for robotics teams.
- **Two-sided from day one.** The engineer-facing bounty board updates live, so builders see demand as it forms.

## Links

- Live demo: https://rivet-rose.vercel.app
- Built at Cal Hacks 13.0 — see [hackathon.md](hackathon.md)
