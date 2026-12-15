# Team B3: Stakeholder map (merged)

**Case:** FleetCare for Konkan Freight Lines (KFL). **Merged from:** the six individual stakeholder files (see `merge-log.md`, items 3 to 7).

**Source tags:** (Farah) (Rohan) (Neha) (shadowing) (assumption). Counts are Farah's. Power and interest ratings are the team's judgement from the case (assumption). Check: ask Farah to review the grid in week 1.

**Rating rule (one rule for the whole team)**
- **Power = High** if the role can approve, fund, block, or make or break adoption by its own action or refusal. Otherwise Low.
- **Interest = High** if the role uses the system daily or is directly affected by the outcome. Otherwise Low.
- A role that is a legal rule we must obey but cannot delay the project (RTO) is Low power over the project. The rule itself goes into the requirements.

## 1. Stakeholder roles

### Inside KFL

| # | Role | Count | Power | Interest | Box | One-line reason |
|---|---|---|---|---|---|---|
| 1 | Farah Sheikh, Head of Fleet Operations (sponsor) | 1 (Farah) | High | High | **Manage closely** | Sets the KPIs, approves estimates above ₹1.5 lakh and owns the 1 June deadline (Farah). |
| 2 | Depot managers (including Rohan, Nagpur) | 3 (Farah) | High | High | **Manage closely** | They approve ₹25,000 to ₹1.5 lakh (Farah), estimates sit with them a day or two (Farah), and Rohan uses a ₹10,000 limit (Rohan). |
| 3 | Workshop supervisors | 9 (Farah) | High | High | **Manage closely** | Main daily users. If they are not using it by 1 June, the project waits until October (Farah). |
| 4 | Accounts (including Neha, Nashik) | 6 (Farah) | High | High | **Manage closely** | They decide whether an invoice is paid or held (about 30% held (Farah)) and run Tally. |
| 5 | KFL IT (one person) | 1 (Farah) | High | High (assumption) | **Manage closely** | The only in-house technical person (Farah) will carry support, the GPS link and the Tally link. Their interest is not stated (assumption; ask Farah). |
| 6 | Internal auditors | 2 (Farah) | High | Low | **Keep satisfied** | They want to see who approved every rupee (Farah) and their advice created the zero-tolerance rule (Neha). They are not daily users. |
| 7 | Drivers, including relief drivers | 520 (Farah) | Low | High | **Keep informed** | Largest group and the source of every defect report, but none has a formal say. Low take-up would make the data poor. |
| 8 | Mechanics | 40 (Farah) | Low | High | **Keep informed** | They fix small jobs and write parts chits (shadowing). Affected, but they do not decide. |
| 9 | Dispatch | Not stated (open question) | Low | High | **Keep informed** | Dispatch keeps calling supervisors to ask if the job is done (Rohan). They would gain from clear job status. |
| 10 | Parts store | Not stated (open question) | Low | Low | **Monitor** | Mechanics walk parts chits to the store (shadowing). Not part of the requests so far. |

### Outside KFL

| # | Role | Count | Power | Interest | Box | One-line reason |
|---|---|---|---|---|---|---|
| 11 | Partner garages | About 25 (Farah) | Low (each garage) | High | **Keep informed** | One login each (Farah). No single garage can stop the project, but two Nagpur garages already walked away (Farah). Move to Manage closely if more leave. |
| 12 | Outside Tally partner | 1 firm (Farah) | High | Low | **Keep satisfied** | Takes change requests only in April (Farah). Controls the timing of any Tally change. |
| 13 | GPS company | 1 firm (Farah) | High (assumption) | Low | **Keep satisfied** | Location and odometer data, and "they say they have an API" (Farah). Any dashboard or service-date link depends on that API, which is not verified. Drop to Monitor if the API test passes (R-04). |
| 14 | Insurer's surveyor | Not stated | Low | Low | **Monitor** | Accident repairs go through them in a separate process that takes weeks (Farah). Outside this project. |
| 15 | RTO (fitness certificates) | Not stated | Low (over the project) | Low | **Monitor** | A truck without a valid certificate can't legally run (Farah). A rule to respect, not a party that can delay us. |
| 16 | Customers (FMCG and pharma manufacturers and distributors) | Not stated | Low (over the project) | Low | **Monitor** | They feel VOR as late loads (Farah) but do not use or decide anything about FleetCare. |
| 17 | Other transporters | Not stated | Low | Low | **Monitor** | KFL paid one ₹42,000 to move a pharma load (Farah). Only an effect of VOR. |

**Counts:** 10 roles inside KFL, 7 outside (the assignment asks for at least 3 outside).

## 2. Power-interest grid

| | **Low interest** | **High interest** |
|---|---|---|
| **High power** | **Keep satisfied:** internal auditors (6); outside Tally partner (12); GPS company (13) | **Manage closely:** Farah (1); depot managers (2); workshop supervisors (3); accounts (4); KFL IT (5) |
| **Low power** | **Monitor:** parts store (10); insurer's surveyor (14); RTO (15); customers (16); other transporters (17) | **Keep informed:** drivers (7); mechanics (8); dispatch (9); partner garages (11) |

## 3. The two stakeholders most likely to stop the project

We chose by what each could do to the project, not by how many of us named them (see `merge-log.md`, item 5).

### (1) Depot managers (especially Rohan, Nagpur)

**Why they could stop it:** they own the middle approval band and are the biggest known approval delay: estimates sit a day or two (Farah). Rohan is in the yard all day and sees estimates on WhatsApp at night (Rohan). He approves everything above ₹10,000 (Rohan) while policy says ₹25,000 (Farah). If managers keep approving on WhatsApp, approvals stay off the system, the 15% audit gap stays open (Neha) and VOR does not fall.

**What we would do:**
1. Week 1: spend half a day with Rohan in the yard, and ask all 3 managers to walk us through their last three estimate approvals.
2. Week 2: bring the ₹10,000 versus ₹25,000 conflict to Farah as a written decision (DEC-001), so managers do not feel it is decided behind their backs.
3. Ask all 3 managers what cover they want when they are on leave (the case gives none, Q-03).
4. Show each manager a working approval at their own depot before 1 June, and take their feedback after each demo.

### (2) Internal auditors

**Why they could stop it:** a recorded approval for every rupee is a hard requirement (Farah). Audit already asked why 15% of garage repairs had no approval recorded (Neha), and zero tolerance on invoices is "what audit told us" (Neha). If the new approval trail fails their test late, the rework runs into 1 June and the freeze from 15 June to 30 September (Farah).

**What we would do:**
1. Week 1: meet both auditors (2 (Farah)) and write down what counts as acceptable approval evidence (who, how much, when, which quote) as acceptance criteria.
2. Week 1: ask whether zero tolerance is audit's rule or a habit, because garages want 10% (Neha). Take the answer to Farah (Q-04).
3. Each sprint review: show them a sample approval trail from the current build, so surprises come early.
4. Before 1 June: get written sign-off, and give them a read-only view so they can check it themselves.

### Watch list (not "stop" risks, but we plan around them)

| Role | Why it is on the watch list, not in the top two | Plan |
|---|---|---|
| Outside Tally partner | Four of six of us named them. They can only delay Tally changes (April only (Farah)). Payments stay in Tally (assumption) and the first releases can work without a Tally change, so this is a delay risk, not a stop risk. | Tell them early what we may need in April. Keep R1 and R2 independent of any Tally change (R-01). |
| Workshop supervisors | Adoption by 1 June decides everything (Farah). They are on the manage-closely list already, and two of Rohan's three joined this year (Rohan). | Training and a pilot at each depot before 1 June (R-03). |
