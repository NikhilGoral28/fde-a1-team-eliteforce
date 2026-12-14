# B3. Stakeholder map

A stakeholder is anyone who can fund, use, approve, block or support the system. Counts come from Farah's list of users (Farah) and the other interviews. Fact sheet figures are tagged (Farah). I did not interview some groups (IT, garages, dispatch, the Tally partner), so their power and interest are my judgement from what others said.

## 1. All stakeholder roles in the case

| # | Role | Inside KFL? | How many | Power | Interest | Box | One-line reason |
|---|---|---|---|---|---|---|---|
| 1 | Farah Sheikh, Head of Fleet Operations (sponsor) | Inside | 1 (Farah) | High | High | **Manage closely** | Sets the KPIs, approves estimates above ₹1.5 lakh and owns the 1 June deadline (Farah). |
| 2 | Depot managers (including Rohan, Nagpur) | Inside | 3 (Farah) | High | High | **Manage closely** | They approve estimates from ₹25,000 to ₹1.5 lakh (Farah) and Rohan already uses his own limit of ₹10,000 at Nagpur (Rohan). |
| 3 | Workshop supervisors | Inside | 9, three per depot (Farah) | High | High | **Manage closely** | They open job cards and release trucks. If they are not using it by 1 June, the project fails until October (Farah). |
| 4 | Drivers (including relief drivers) | Inside | 520 (Farah) | Low | High | **Keep informed** | Largest user group and the source of defect slips, but each has little say. They need to know what changes. |
| 5 | Mechanics | Inside | 40 (Farah) | Low | Medium | **Keep informed** | They fix small jobs and write parts chits (shadowing). Affected, but they do not decide. |
| 6 | Accounts (including Neha, Accounts Executive, Nashik) | Inside | 6 (Farah) | Low | High | **Keep informed** | They hold mismatched invoices on hold (Neha) but follow audit's rule rather than set it. |
| 7 | Internal auditors | Inside | 2 (Farah) | High | Low | **Keep satisfied** | They want to see who approved every rupee (Farah) and their zero-tolerance advice drives invoice holds (Neha). They don't use the system daily. |
| 8 | IT person | Inside | 1 (Farah) | High | Medium | **Keep satisfied** | The only in-house technical person (Farah). The project depends on them to support it, and they were not interviewed. |
| 9 | Dispatch | Inside | Not stated | Low | Medium | **Keep informed** | They keep phoning supervisors to ask "is the job done?" (Rohan) and use "released" differently (Rohan). They would benefit from clear job status. |
| 10 | Parts store | Inside | Not stated | Low | Low | **Monitor** | Mechanics walk a parts chit to the store (shadowing). Not part of the first request. |
| 11 | Partner garages | **Outside** | About 25 (Farah) | Low | High | **Keep informed** | One login each (Farah). Individually small, but two good garages in Nagpur have already stopped taking KFL trucks (Farah). |
| 12 | Outside Tally partner | **Outside** | 1 firm (Farah) | High | Low | **Keep satisfied** | Only takes change requests in April (Farah). Controls timing of any Tally change. |
| 13 | GPS company | **Outside** | 1 firm (Farah) | Low | Low | **Monitor** | Gives location and odometer data and says it has an API (Farah). Useful for the dashboard, but not a decision-maker. |
| 14 | Insurer's surveyor | **Outside** | Not stated | Low | Low | **Monitor** | Accident repairs go through them in a separate process that takes weeks (Farah). Outside this project. |
| 15 | RTO (fitness certificates) | **Outside** | Not stated | Low (over the project) | Low | **Monitor** | A truck without a valid certificate can't legally run (Farah). A rule we must respect, but the RTO does not influence the project. |
| 16 | Customers (manufacturers and distributors of FMCG and pharma loads) | **Outside** | Not stated | Low (over the project) | Low | **Monitor** | Their loads are delayed when a truck is off road (the clutch case moved a pharma load by another transporter (Farah)). They are not users of FleetCare. |
| 17 | Other transporters | **Outside** | Not stated | Low | Low | **Monitor** | Paid ₹42,000 to move one pharma load (Farah). Only an effect of VOR. |

## 2. Power-interest grid

| | **Low interest** | **High interest** |
|---|---|---|
| **High power** | **Keep satisfied:** Internal auditors, Outside Tally partner, IT person | **Manage closely:** Farah, Depot managers, Workshop supervisors |
| **Low power** | **Monitor:** Parts store, GPS company, Insurer's surveyor, RTO, Customers, Other transporters | **Keep informed:** Drivers, Mechanics, Accounts, Partner garages, Dispatch |

## 3. The two stakeholders most likely to stop the project

### 1) Depot managers (for example Rohan, Nagpur)

**Why they could stop it:** they are the approval bottleneck. Estimates sit with them for a day or two (Farah). Rohan is "in the yard all day" and approves on WhatsApp at night (Rohan). He approves everything above ₹10,000 himself (Rohan), while Farah's policy says supervisors approve up to ₹25,000 (Farah). If depot managers ignore the new approval flow, estimates keep arriving on WhatsApp and VOR will not fall.

**How I would engage them:**
- Meet Rohan and the two other depot managers early, at a time they are not in the yard (Rohan reads estimates at night (Rohan)), and ask them to describe their last three estimate approvals.
- Bring the ₹10,000 versus ₹25,000 conflict to Farah as a decision to make with them, so they feel heard and the rule is not imposed.
- Design approval so it can be done from a phone in a few seconds, since they are away from a desk.
- Show them a working approval at each depot before 1 June, and ask for their feedback after each demo.

### 2) Internal auditors

**Why they could stop it:** they are a small group (2 (Farah)) with a lot of power over rules. Their advice created the zero-tolerance rule (Neha), they want to see who approved every rupee (Farah), and they have already asked why 15% of repairs had no approval recorded (Neha). If they see the new approval record as weak, they can reject it late, and garage invoice tolerance (zero versus 10% (Neha)) depends on them.

**How I would engage them:**
- Meet them before building the approval and invoice parts and ask in writing what evidence they need ("who approved what, when, and at what amount").
- Ask them directly whether any tolerance is acceptable. This is an open question, not an assumption.
- Share the approval design for review before it is built, then invite them to the demo of the approval trail.
- Keep them informed with a short note each sprint, so there is no surprise at the end.

**Note on the Tally partner:** they are also a risk, but only to the timing of the Tally change (April only (Farah)). Payments stay in Tally and the first releases can work without a Tally change, so I rated them a delay risk rather than a "stop" risk. I would still tell them early what we may need in April.
