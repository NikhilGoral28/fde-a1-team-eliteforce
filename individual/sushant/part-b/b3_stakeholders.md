# B3: Stakeholder Map
## FleetCare for Konkan Freight Lines

**Scope and method.** This map covers roles explicitly named in the case pack, including external parties and operational roles observed during shadowing. Power means the ability to stop, delay, constrain, or materially change delivery or adoption. Interest means how directly the role is affected by FleetCare. Where the case does not establish power or interest, the assessment is marked **(inference)** rather than presented as a fact. Source tags follow assignment section 4.3: (Farah), (Rohan), (Neha), (shadowing), and (assumption).

## 1. Stakeholder roles

| # | Role | Inside / outside KFL | Headcount | Power | Interest | Grid box | One-line reason |
|---|---|---|---:|---|---|---|---|
| 1 | Farah Sheikh, Head of Fleet Operations | Inside | 1 (fact sheet) | High | High | **Manage closely** | Sponsor, sets operational targets and approves estimates above ₹1.5 lakh (Farah); she defines success and can make or withhold key decisions. |
| 2 | Depot managers (including Rohan Kulkarni, Nagpur) | Inside | 3 (Farah) | High | High | **Manage closely** | Approve estimates under Farah's stated policy and influence local adoption; Rohan's current approval practice conflicts with that policy (Farah; Rohan). |
| 3 | Workshop supervisors | Inside | 9 (Farah) | High | High | **Manage closely** | Open job cards, approve smaller estimates and check/release trucks; go-live adoption by 1 June is explicitly critical (Farah). |
| 4 | Accounts (including Neha Pillai, Nashik) | Inside | 6 (Farah) | High | High | **Manage closely** | Control invoice matching/holds and vendor records in Tally; their workflow directly affects garage payment delays (Neha; Farah). Power is assessed high because they can hold mismatched invoices (inference). |
| 5 | Internal auditors | Inside | 2 (Farah) | High | Medium | **Keep satisfied** | Set the zero-tolerance invoice rule and require evidence of who approved each rupee; they can challenge controls but are not described as daily users (Neha; Farah). |
| 6 | Drivers, including relief drivers | Inside | 520 (Farah) | Low | High | **Keep informed** | Report defects and are directly affected by the reporting process, but the case gives them no decision authority (inference). |
| 7 | Mechanics | Inside | 40 (Farah) | Low | Medium | **Keep informed** | Perform repairs and write parts chits (shadowing); FleetCare changes job information they use, though they are not decision-makers (inference). |
| 8 | KFL IT | Inside | 1 (Farah) | Medium | High | **Keep informed** | Supports a system in an organization with only one IT person and an outside Tally partner; operational/support impact is high, while authority is not specified (Farah; inference). |
| 9 | Dispatch | Inside | Not stated | Low | Medium | **Keep informed** | Repeatedly calls supervisors to ask whether a job is done; better status visibility affects its work (Rohan). Headcount and authority are not given. |
| 10 | Parts store | Inside | Not stated | Low | Low | **Monitor** | Receives mechanics' parts chits (shadowing); no decision role or direct system requirement is stated (inference). |
| 11 | Partner garages | Outside | About 25 (Farah) | Medium | High | **Keep informed** | About 40% of job cards go to garages and late payment has caused two Nagpur garages to stop accepting trucks; they need estimate/invoice coordination and a login (Farah). |
| 12 | Outside Tally partner | Outside | Not stated | High | Low | **Keep satisfied** | Controls the timing of Tally changes and accepts change requests only in April, creating a material delivery dependency (Farah). |
| 13 | GPS company | Outside | Not stated | Medium | Low | **Keep satisfied** | GPS/odometer integration may depend on an API that the provider says exists; feasibility and reliability are unverified (Farah). Power is medium, not confirmed high (inference). |
| 14 | Insurer's surveyor | Outside | Not stated | Low | Low | **Monitor** | Accident repairs pass through the surveyor and this separate process takes weeks, but no direct FleetCare decision role is described (Farah). |
| 15 | RTO (fitness certificates) | Outside | Not stated | Low | Low | **Monitor** | Valid fitness certification is a legal prerequisite for trucks to run; the RTO is a regulatory dependency, not a project participant (Farah). |
| 16 | Customers (manufacturers and distributors) | Outside | Not stated | Low | Low | **Monitor** | KFL transports their FMCG and pharmaceutical loads; they are indirectly affected by vehicle downtime, but no direct system involvement is stated (fact sheet; inference). |

**External roles:** partner garages, outside Tally partner, GPS company, insurer's surveyor, RTO and customers. This exceeds the assignment's minimum of three external stakeholders.

## 2. Power–interest grid

| | Low interest | High interest |
|---|---|---|
| **High power** | **Keep satisfied:** internal auditors, outside Tally partner | **Manage closely:** Farah, depot managers, workshop supervisors, Accounts |
| **Low / medium power** | **Monitor:** parts store, insurer's surveyor, RTO, customers | **Keep informed:** drivers, mechanics, KFL IT, Dispatch, partner garages |

**Placement note:** The grid requires high/low quadrants, while some case evidence supports only a medium assessment. I have placed those roles in the quadrant reflecting the stronger practical implication and identified uncertainty above. Accounts is treated as high power because invoice holds materially affect payments. Partner garages are placed in the high-interest/low-to-medium-power group: they are strongly affected and can refuse work individually, but the case does not establish that any one garage controls the project. The GPS company remains medium power; “keep satisfied” reflects the integration dependency, not confirmed veto authority.

## 3. Two stakeholders most likely to stop or materially delay the project

### 3.1 Outside Tally partner

**Why they could block or delay**
- The partner accepts Tally change requests only in April (Farah), while supervisors must be using FleetCare by 1 June (Farah).
- Missing the April change window could defer Tally integration; KFL does not control the partner's calendar (inference).
- Tally vendor records include an estimated 12% duplicate records (Neha), which also needs an agreed cleanup approach before migration/synchronization.

**Engagement plan**
1. Ask Farah to introduce the partner early and confirm the exact April submission window, lead time, technical prerequisites and capacity.
2. Agree a narrowly scoped change list (vendor, invoice and payment touchpoints) with Neha and the partner; avoid assuming all Tally flows are needed for the first release.
3. Ask Neha to define how duplicate vendor records should be identified and resolved before any integration (Neha; action).
4. Keep the first usable FleetCare workflow independent of Tally integration where possible, so a missed partner window does not block all operational value (recommendation/inference).
5. Record dependencies and fallback/manual reconciliation as explicit open questions until the partner confirms feasibility.

### 3.2 Depot managers (especially Rohan Kulkarni, Nagpur)

**Why they could block or undermine adoption**
- Farah's stated policy allows workshop supervisors to approve estimates up to ₹25,000 (Farah), but Rohan says he approves every estimate above ₹10,000 himself (Rohan).
- Rohan explicitly says, “I don't trust them with ₹25,000 yet.” (Rohan)
- Estimates can sit with depot managers for “a day or two” (Farah), and Rohan sees them “on WhatsApp at night” (Rohan).
- If FleetCare enforces a policy that does not reflect agreed depot practice, managers may bypass it or resist using it (inference).

**Engagement plan**
1. Shadow Rohan at Nagpur and document how estimates are actually reviewed and approved today.
2. Present the policy/practice conflict to Farah in DEC-001; do not silently choose either threshold.
3. Ask all depot managers what delegation and leave-cover rules apply; the case does not specify who approves during absence.
4. Walk depot managers through the proposed approval flow and obtain their review before implementation.
5. Confirm the agreed threshold and exception handling with Farah, then communicate the decision to supervisors and managers.

**Additional adoption watch:** Workshop supervisors are critical because Farah says they must be using FleetCare by 1 June (Farah). Two of Rohan's three supervisors joined this year (Rohan), so training and usability validation should be planned rather than assumed.
