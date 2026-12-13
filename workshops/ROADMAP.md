# Workshop Roadmap — six months, Sep 2026 → Feb 2027 (draft v0)

> Status: **DRAFT.** Six working sessions that seat the committee, ratify the outcomes, draft the metrics and rubric, specify the testbed, and hand call-text inputs to the host before applications open (planned Jan 2027). Each session rides an existing calendar anchor where one exists. All dates provisional until confirmed by organizers. Records use `TEMPLATE.md`.

| # | When (target) | Anchor | Inputs | Outputs / decisions |
|---|---|---|---|---|
| **W1 — Kickoff** | late Sep 2026 | GDC26 (Sep 1–3) meeting report; CBT session (~Sep 17) | NEDO briefing; `OUTCOMES.md` v0; `GOVERNANCE.md` v0 | Repository chartered; **OUTCOMES ratified**; governance v0 adopted provisionally; committee nominations opened; conveners named |
| **W2 — Committee & metrics** | mid Oct 2026 | EF Quantum Retreat (Oct 9–12); **BGIN Block 15 (Oct 15–16, Georgetown University Capitol Campus, Washington D.C.; PQC sessions 09:50–13:00, NIST-facing)**; CSS / BWS (Oct 19–23) | Nominations + COI forms; `METRICS.md` v0; `SCHEMES.md` v0 | **Committee seated (Phase A)**; chairs elected; metrics register v0 → v1; **scheme scope rulings** (decision records); open questions 1–5 assigned; ruling on the open-benchmark model (`decisions/0001`) |
| **W3 — Testbed** | Nov 2026 | CSS / BWS drafting output | `testbed/` v0 | Harness interface + result schema adopted; reference CPU class / block mix decided; **COI policy adopted**; node-host call issued (with the sandbox contract); T1 calibration track opened if 0001 passed (`decisions/0002` = k + tolerance); governance-fit method drafted |
| **W4 — Rubric & call text** | Dec 2026 | **SSR co-located PQC workshop (Dec 13, Baltimore)** — formal call text targeted around this window | `RUBRIC.md` with proposed weights; scope rulings | **Rubric v1**; **"PQC-ready chain" definition v1** (GDC26 names this as the December deliverable); **call-text input package tagged and delivered to METI/NEDO (O5)**; academic checkpoint |
| **W5 — Pilot** | Jan 2027 | Applications open (planned) | Volunteer node offers; harness v0 | Pilot nodes (3–5) running reference runs; reproduction tolerance calibrated; rubric v1.1 from pilot findings |
| **W6 — Retrospective & standards outline** | Feb 2027 | CoDecFin 2027 at FC'27 (Feb 8–12, Barbados; proposed special area *PQC Migration, Evaluation, and Crypto Agility*) | Pilot results; Phase A record | Phase A retrospective; Phase A2 / B continuation confirmed; **BGIN Standard outline v0 (O6)**; maintainer group named |

## Where the series stands (12 December 2026)

The table above is the plan as drafted in September. This is what has happened against it.

| # | State |
|---|---|
| W1 | No separate kickoff session was recorded. `OUTCOMES.md` and `GOVERNANCE.md` remain draft v0 and unratified. |
| W2 | Held at BGIN Block 15 on 15 October 2026: a keynote and two PQC Migration sessions. The reports of the two PQC Migration sessions are published on the [Block 15 meeting reports page](https://bgin-global.org/events/20261015-block15/meeting-reports); a digest of their candidate agreements, unresolved matters and actions is to be added here. The roster in `COMMITTEE.md` is still empty, and no scope ruling or decision record came out of the day. |
| W3 | No testbed session has been recorded here. The open academic workshop that the W4 page announced in Tokyo was held on 30 November 2026 at the University of Tokyo (Komaba). A draft record (3 December) went to the IKP working group and has not yet been confirmed; a digest is added here once it is. `decisions/0002` (k and tolerance) is not yet drafted. |
| W4 | Sunday 13 December 2026, 09:00–18:10 ET, Baltimore. Programme published; see [`W4-ssr-2026-12-13.md`](W4-ssr-2026-12-13.md). The day drafts a specification. Rubric v1 and the call-text package depend on decisions that have not yet been taken, so they follow the workshop and are not expected from it. |
| W5, W6 | Unchanged. |

**Date change.** The W4 workshop page gives **February 2027** as the planned start for formal call-for-proposal text. The September plan above says applications open in January 2027. The host's call settles the date; until then the page is the more recent source.

## What has been done, and what remains to establish the competition

Two lists, as presented in the overview at the W4 workshop. The first is a record. The second is the conveners' proposed sequence, not a commitment: every step ends in a written record in this repository, and the host's call sets the binding rules and dates.

### Done, to 13 December 2026

| When | What | Record |
|---|---|---|
| Spring 2026 | IKP working-group sessions and a lecture series on the quantum threat to public chains | BGIN Discourse, IKP working group |
| July 2026 | Community briefing on the prize programme | [`resources/`](../resources/README.md) |
| 1–3 Sep 2026 | GDC26: threat framing; the gaps named, including the "PQC-ready chain" definition | published meeting report, linked from [`resources/`](../resources/README.md) |
| Sep 2026 | This repository opened: outcomes, governance, gates G1–G4, a 22-row metric register, a scheme register, the testbed specification and calibration track T1, all draft v0. Public Discourse category opened; Evaluation Committee nominations opened | this repository; [Discourse category](https://bgin.discourse.group/c/post-quantum-crypto-agility-competition/44) |
| 15 Oct 2026 | BGIN Block 15: a keynote and two PQC Migration working sessions | [published session reports](https://bgin-global.org/events/20261015-block15/meeting-reports) |
| 30 Nov 2026 | Open academic workshop in Tokyo: readiness, agility, long-term validity | draft record with the IKP working group, not yet confirmed |
| 13 Dec 2026 | SSR 2026 workshop: two reviewed papers, work-in-progress and short talks, two panels; a first draft of the specification | [`W4-ssr-2026-12-13.md`](W4-ssr-2026-12-13.md) |

### Still to do

| When (proposed) | Step, and what gets written | Who |
|---|---|---|
| Dec 2026 | The record of W4: agreements, matters not resolved, actions. The specification draft published with a source on every clause, and one issue per open question | conveners; the day's authors |
| Dec 2026 – Jan 2027 | **Seat the Evaluation Committee**: nominations closed, conflict-of-interest disclosures published, chairs named ([`COMMITTEE.md`](../COMMITTEE.md) is empty today) | BGIN; nominees |
| Jan 2027 | Decision records: what an entry is (unit of submission); scope rulings on variants, hybrids, stateful schemes and aggregation; the reference hardware class; how many nodes must reproduce a result and within what tolerance (`decisions/0002`) | Evaluation Committee |
| Jan – Feb 2027 | Metric register v1; rubric v1 with weights; "PQC-ready chain" definition v1 (M-22) | Evaluation Committee |
| Feb 2027 | Call-text input package tagged and handed to the host (outcome O5); checkpoint at CoDecFin 2027 (FC'27) | conveners, to METI/NEDO |
| 2027 | Call for node hosts; pilot nodes; a public harness that runs T1 on one machine, so a team can try the measurement before entering | node hosts; BGIN |

The committee is the step the others wait on. Each decision above needs either a seated committee or an explicit interim rule.

## Between workshops

- Discourse threads carry the discussion; PRs carry the record; decision records carry the rulings.
- Conveners publish a short status on Discourse after each workshop, linking the record.

## After W6

Phase A2 (pilot, to Sep 2027) and Phase B (evaluation rounds, from Nov 2027) continue under `GOVERNANCE.md` §2 and the host process. A second roadmap is written at W6.
