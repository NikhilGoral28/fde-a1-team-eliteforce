# Part B3: Stakeholder map

**Student: Siddhi Patil**  |  **Case:** FleetCare for Konkan Freight Lines (KFL)

> **Source tags:** (Farah) (Rohan) (Neha) = interview · (shadowing) · (calculation) · (assumption) · (case fact sheet) = Section 1.2.
> The High/Low ratings are my judgement from the case evidence (assumption). I would check them with Farah in the first week.

---

## 1. Stakeholder roles and grid placement

**Rating rule (used for both the tables and the grid):** every role is rated **High** or **Low** on each axis, so the table and the grid cannot disagree.
- **Power = High** if the role can approve, fund, block, or make or break adoption by its own action or refusal. Otherwise Low.
- **Interest = High** if the role uses the system daily or is directly affected by the outcome. Otherwise Low.
- **Box:** High power + High interest = Manage closely · High power + Low interest = Keep satisfied · Low power + High interest = Keep informed · Low power + Low interest = Monitor.

### Inside KFL

| # | Role | Count | Power | Interest | Box | One-line reason |
|---|---|---|---|---|---|---|
| 1 | Farah Sheikh, Head of Fleet Operations (sponsor) | 1 | High | High | **Manage closely** | Sets the targets, approves above ₹1.5 lakh and decides the 1 June deadline (Farah). |
| 2 | Depot managers (including Rohan, Nagpur) | 3 (Farah) | High | High | **Manage closely** | They hold the ₹25,000 to ₹1.5 lakh approval step, which is where estimates "sit for a day or two" (Farah). Rohan sets his own ₹10,000 limit (Rohan). |
| 3 | Workshop supervisors | 9 (Farah) | High | High | **Manage closely** | The main daily users, so their non-use stops the project: "If supervisors aren't using it by 1 June, forget it until October." (Farah) |
| 4 | Accounts team (including Neha) | 6 (Farah) | High | High | **Manage closely** | They decide whether an invoice is paid or held (about 30% held (Farah)) and run Tally. They also feel the 9-day hold clearance (Neha). |
| 5 | Internal auditors | 2 (Farah) | High | Low | **Keep satisfied** | "the auditors want to see who approved every rupee" (Farah). Their rules shape invoice holds (Neha). Interest is limited to the approval trail (assumption). |
| 6 | KFL IT (one person) | 1 (Farah) | High | Low | **Keep satisfied** | The only in-house technical person (Farah) will carry support and the link with the Tally partner, so they can slow integration or support. Their interest in the project is not stated in the case (assumption: Low). |
| 7 | Drivers (including relief drivers) | 520 (Farah) | Low | High | **Keep informed** | They create the first report each day. Each has no formal say, but low take-up would make the data poor. |
| 8 | Mechanics | 40 (Farah) | Low | High | **Keep informed** | They fix small jobs and write parts chits on paper (shadowing), so a change to how parts are requested affects them directly. |
| 9 | Dispatch | Not stated (open question) | Low | High | **Keep informed** | Dispatch "keeps calling" supervisors to ask if the job is done (Rohan). They would gain from seeing job-card status. |
| 10 | Parts store | Not stated (open question) | Low | Low | **Monitor** | Mechanics walk parts chits to "the store" (shadowing). It is outside the requests so far. |

### Outside KFL

| # | Role | Count | Power | Interest | Box | One-line reason |
|---|---|---|---|---|---|---|
| 11 | Partner garages | About 25 (Farah) | Low (each garage) | High | **Keep informed** | They send estimates and invoices (one login each, "I suppose" (Farah)). Each garage alone cannot stop the project, but two Nagpur garages have already walked away (Farah), so their view needs listening to. |
| 12 | Outside Tally partner | 1 firm (Farah) | High | Low | **Keep satisfied** | "The partner only takes change requests in April." (Farah). Any Tally change depends on them. |
| 13 | GPS company | 1 (Farah) | Low | Low | **Monitor** | Supplies location and odometer data and "say they have an API" (Farah). Move to Keep informed if the API test fails. |
| 14 | Insurer's surveyor | Not stated | Low | Low | **Monitor** | Accident repairs are "a separate process and it takes weeks" (Farah), so out of scope for now. |
| 15 | RTO (fitness certificates) | Not stated | High (legal) | Low | **Keep satisfied** | "a truck without a valid one can't legally run" (Farah). The project only needs to comply. |
| 16 | Customers (FMCG and pharma manufacturers and distributors) | Not stated | Low (over the project) | Low | **Monitor** | They feel VOR through late loads (₹42,000 spent on another transporter for one pharma load (Farah)), but they do not touch the system and do not decide anything about it. |

**Counts:** 10 roles inside KFL and 6 outside. The case requires at least 3 outside (garages, Tally partner, GPS company, insurer's surveyor, RTO and customers all qualify).

### Grid summary (generated from the Power and Interest columns above)

| | **Low interest** | **High interest** |
|---|---|---|
| **High power** | **Keep satisfied:** internal auditors (5); KFL IT (6); Tally partner (12); RTO (15) | **Manage closely:** Farah (1); depot managers (2); workshop supervisors (3); accounts team (4) |
| **Low power** | **Monitor:** parts store (10); GPS company (13); insurer's surveyor (14); customers (16) | **Keep informed:** drivers (7); mechanics (8); dispatch (9); partner garages (11) |

---

## 2. The two stakeholders most likely to stop the project

### (1) Internal auditors

**Why:** a recorded approval for every rupee is a hard requirement. Today approvals are given on WhatsApp ("I approve some of them from a photo of a quote" (Farah)), and 15% of garage repairs had no approval recorded before work started (Neha). If the new approval trail does not pass their test, they can refuse it late. Rework would then run into 1 June and the freeze from 15 June to 30 September (Farah).

**What I would do:**
1. **Week 1:** meet both auditors (2 (Farah)). Ask what counts as acceptable approval evidence: who, how much, when, and which quote. Write the answer down as acceptance criteria.
2. **Week 1:** ask them whether zero tolerance on invoice differences is audit's rule or a habit. Neha says "that's what audit told us", and garages want 10% (Neha). Bring the answer to Farah.
3. **Each sprint review:** show them a sample audit trail from the current build, so surprises come early.
4. **Before 1 June:** get written sign-off that the approval trail meets their test. Make them a read-only user so they can check it themselves.

### (2) Depot managers (especially Rohan, Nagpur)

**Why:** they own the middle approval band, and they are the biggest known delay (1–2 days (Farah)). They are "in the yard all day" and see estimates "on WhatsApp at night" (Rohan). Rohan uses a ₹10,000 limit and not ₹25,000 because "I don't trust them with ₹25,000 yet." (Rohan). If depot managers keep approving on WhatsApp, approvals stay off the system, the audit gap stays open and VOR does not fall.

**What I would do:**
1. **Week 1:** spend half a day with Rohan in the yard. Watch how he sees and approves estimates, and what he would need to approve on the spot.
2. **Week 2:** bring the ₹10,000 versus ₹25,000 conflict to Farah as a written decision, so managers do not feel it is being decided behind their backs.
3. **Before design is final:** ask all 3 managers what cover rule they want for leave (the case gives none).
4. **Pilot:** show the data. Estimates sit for 1–2 days (Farah). Let managers see their own numbers and choose a rule they can live with.

**Watch list:** the Tally partner (April window, plan around it) and the workshop supervisors (adoption by 1 June).

---

## 3. Facts, assumptions, risks, open questions

| Type | Statement |
|---|---|
| **Fact** | Counts of drivers, mechanics, supervisors, managers, accounts, auditors and garages are from Farah. |
| **Assumption** | Power and interest ratings are my judgement. Check: ask Farah to review the grid. |
| **Assumption** | There is one IT person and the Tally partner is one firm (from Farah's wording). |
| **Risk** | The 2 auditors may set approval-evidence rules after the design is fixed. |
| **Risk** | Garages already left over late payment; if the system adds work for them without faster payment, more may leave. |
| **Question** | How many people work in dispatch and the parts store, and do they need access? Owner: Farah. |
| **Question** | Who is the audit lead who can sign off? Owner: Farah. |
