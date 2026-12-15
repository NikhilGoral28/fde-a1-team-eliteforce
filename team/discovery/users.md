# Team B5: Users and sizing (merged)

**Case:** FleetCare for Konkan Freight Lines (KFL). **Merged from:** the six individual `users.md` files (see `merge-log.md`, items 1, 9 to 11 and 16).

**Source tags:** (Farah) (Rohan) (Neha) (shadowing) (case fact sheet) = Section 1.2 (420 trucks; 26 working days a month) (calculation) (assumption). Rounding rule: workings keep full precision, only the final answer is rounded (≈).

---

## 1. Personas

Names are made up so the personas are easy to talk about (assumption). Every fact about their work comes from the case. Wants marked (inference) are our reading of other people's pains.

### Persona 1: Sanjay, driver, Nagpur depot

| | |
|---|---|
| **Depot** | Nagpur, 130 trucks (case fact sheet). One of 520 drivers, including relief drivers (Farah). |
| **What he does** | At the depot he fills a paper defect slip. On the road he calls the depot or sends photos on WhatsApp to the supervisor (Farah). Trucks leave the depot from 07:00 to 10:00 (Farah). He says "breakdown" for everything (Rohan). |
| **How often** | Only when something is wrong, on up to 6 working days a week (case fact sheet). How often a driver reports is not in the case (Q-11). For context: 1,100 ÷ 520 = about 2.1 job cards per driver per month (calculation), assuming every job card starts with a driver's report (assumption). |
| **What he wants** | 1. Report a problem in one step, even where there is "no mobile network for an hour at a stretch" on the Nagpur–Raipur highway (Rohan). 2. Not wait at the supervisor's desk: one driver waited 25 minutes (shadowing). 3. (inference) Know someone has seen his report. |

### Persona 2: Meena, workshop supervisor, Nashik depot

| | |
|---|---|
| **Depot** | Nashik, the head office and largest depot, 200 trucks (case fact sheet). One of 3 supervisors there, 9 in all (Farah). |
| **What she does** | Keeps a paper register of job cards (shadowing). Opens a job card, sends small jobs to the depot's mechanics and big or skill-missing jobs to a partner garage (Farah). Approves estimates up to ₹25,000 and gets two quotes above ₹75,000 (Farah). Checks the truck and releases it, meaning signed fit to drive (Rohan). Watches a 140-member WhatsApp group and a whiteboard (shadowing). Calls the garage about held invoices (Neha). |
| **How often** | Every working day, with the rush from 07:00 to 10:00 (Farah). About 4.7 job cards per supervisor per working day on average, 7.1 in the monsoon (calculation, section 2b). About 6.7 at Nashik (assumption, section 4). |
| **What she wants** | 1. See every earlier job card for a truck: repeats are 27% (Farah) and "Nobody can see the history." (Farah). 2. Photos and details in one place, not the WhatsApp group (shadowing). 3. Faster approvals: estimates sit "for a day or two" (Farah). 4. A recorded approval before work starts: 15% had none (Neha). 5. Fewer "is the job done?" calls from dispatch (Rohan). (Wants 1 to 5 are inference from reported pains, not a supervisor's own words.) |

---

## 2. Calculations

### (a) Total named users

```
Drivers              = 520                                  (Farah)
Mechanics            =  40                                  (Farah)
Workshop supervisors =   9                                  (Farah)
Depot managers       =   3                                  (Farah)
Accounts             =   6                                  (Farah)
Internal auditors    =   2                                  (Farah)
Farah                =   1                                  (Farah)
KFL users            = 520 + 40 + 9 + 3 + 6 + 2 + 1 = 581   (calculation)
Partner garages      = about 25, one login each = 25        (Farah; assumption: one login each, Farah said "I suppose")
Total named users    = 581 + 25 = 606                       (calculation)
```

**Answer: about 606 named users** (581 inside KFL, plus about 25 garage logins).
Treat 606 as a planning floor. It leaves out KFL's one IT person (an admin login would make 607), dispatch and the parts store (no headcount in the case, Q-11), and any garage that needs more than one login (A-01).

### (b) Job cards per working day

```
Normal:   1,100 ÷ 26 = 42.31 ≈ 42 job cards per working day        (Farah; case fact sheet; calculation)
Monsoon:  1,100 × 1.5 = 1,650 job cards per month                  (Farah, "about 50% more"; calculation)
          1,650 ÷ 26 = 63.46 ≈ 63.5 job cards per working day      (calculation)
```

**Assumptions:** the monsoon rise is spread evenly over June to September, and job cards are spread evenly over 26 days (assumption). Both are wrong in detail: almost half of defect slips arrive from 07:00 to 10:00 (Farah). Check: count job cards per month and per hour in each depot's register.

### (c) Garage invoices per accounts person per day, first 5 days of a monsoon month

The case gives garage **job cards**, not garage **invoices**. Garages bill monthly (Neha), so one invoice may cover many job cards. We show both ends and plan on the upper one.

```
Garage job cards, monsoon month = 1,650 × 40% = 660                          (Farah; calculation)

Scenario A: one invoice per garage job card (assumption; upper bound; our planning case)
  Invoices in first 5 days = 660 × 60% = 396                                 (Neha; calculation)
  Per day                  = 396 ÷ 5 = 79.2                                  (calculation; assumption: 5 working days)
  Per accounts person      = 79.2 ÷ 6 = 13.2 ≈ 13 per person per day         (Farah; calculation)
  Held in that window      = 396 × 30% = 118.8 ≈ 119                         (Farah; calculation)

Scenario B: one consolidated monthly invoice per garage (assumption; lower bound)
  Invoices in first 5 days = 25 garages × 1 × 60% = 15                       (Farah; Neha; calculation)
  Per accounts person      = 15 ÷ 5 ÷ 6 = 0.5 per person per day             (calculation)
```

**Answer: between about 0.5 (B) and 13.2 (A) invoices per accounts person per day. We size on 13.2.**
For comparison, Scenario A in a normal month: 1,100 × 40% × 60% ÷ 5 ÷ 6 = 8.8 per person per day (calculation).
**Checks (A-04):** ask Neha for last month's garage invoice count in Tally and whether a garage sends one invoice per job or one per month. If the first 5 days include a Sunday (trucks run 6 days a week (case fact sheet)), A becomes 396 ÷ 4 ÷ 6 = 16.5 (calculation).

### (d) VOR: truck-days lost, revenue lost, saving at target

```
Truck-days lost per month today = 260 × 4.5 = 1,170                          (Farah; calculation)
Revenue lost per month          = 1,170 × ₹18,000 = ₹2,10,60,000 = ₹2.106 crore   (Farah; calculation)

At target (2 days): 260 × 2 = 520 truck-days                                 (Farah; calculation)
Truck-days recovered            = 1,170 − 520 = 650                          (calculation)
Monthly saving                  = 650 × ₹18,000 = ₹1,17,00,000 = ₹1.17 crore       (calculation)
Check: (4.5 − 2) × 260 × ₹18,000 = ₹1,17,00,000                              (calculation)
Sense check: 1,170 ÷ 26 working days = 45 trucks off road on an average day = 45 ÷ 420 = 10.7% of the fleet   (calculation)
```

**Answer:** 1,170 truck-days and about ₹2.1 crore of revenue not earned each month today. Reaching an average of exactly 2 days earns about **₹1.17 crore more a month**. Farah's target is "under two days", so this is the floor.

**Assumptions (A-05):** the 260 repairs share the 4.5-day average (Farah quoted 4.5 days for "a major repair" and 260 as repairs that "take a truck off the road"); ₹18,000 is a rough figure (Farah) and Accounts have the exact figure (ask Accounts); a recovered day earns the full ₹18,000, which needs a load for the truck; days are working days. This is lost **revenue**, not profit or a cost saving, and it leaves out costs like the ₹42,000 paid to another transporter (Farah).

### (e) Job cards per month in next year's monsoon, with 150 electric trucks

```
Fleet today                          = 420                                    (case fact sheet)
Fleet next year                      = 420 + 150 = 570                        (Farah; calculation)
Job cards per truck per month        = 1,100 ÷ 420 = 2.619                    (calculation)
Normal month with electric trucks    = 1,100 × 570 ÷ 420 = 1,492.86           (calculation)
Monsoon month with electric trucks   = 1,492.86 × 1.5 = 2,239.29 ≈ 2,239      (Farah, "about 50% more"; calculation)
Per working day                      = 2,239.29 ÷ 26 = 86.1                   (calculation)
Change from today's monsoon          = 2,239 − 1,650 = 589 more, +35.7%       (calculation)
```

**Answer: about 2,239 job cards a month** (about 86 per working day).

**Assumption made:** an electric truck creates the same number of job cards as today's trucks, the 50% monsoon rise applies to it too, and no existing truck is retired (assumption).

**Why it might be wrong:**
1. "Battery problems are a different world" (Farah) and "Nobody here knows how to maintain them yet" (Farah), so the real rate could be much higher early on, or lower later.
2. More of their work may go to partner garages than today's 40% (Farah), which would raise the invoice load too.
3. They arrive "from next April" (Farah), so fewer than 150 may be running by June.
4. All 150 go to Goa, which has 90 trucks today (case fact sheet), so Goa goes to 240 (calculation).

**Sensitivity (monsoon month, assumption):**

| If electric trucks create | Job cards per month |
|---|---|
| half as many per truck | (1,100 + 392.86 × 0.5) × 1.5 = 1,944.64 ≈ **1,945** |
| the same number (base case) | (1,100 + 392.86) × 1.5 = **2,239** |
| twice as many | (1,100 + 392.86 × 2) × 1.5 = 2,828.57 ≈ **2,829** |

**How to check:** ask Farah for the delivery schedule, ask the supplier for service intervals, and re-run this from the first months of electric job cards.

---

## 3. Concurrency: most users online at the same time

**Peak moment:** a monsoon weekday from 07:00 to 10:00, when trucks leave and almost half of defect slips come in (Farah).

| Role | Named users | Share online in a busy window | Online at once |
|---|---|---|---|
| Drivers | 520 (Farah) | 5% (assumption) | 26 |
| Mechanics | 40 (Farah) | 25% (assumption) | 10 |
| Workshop supervisors | 9 (Farah) | 100% (assumption) | 9 |
| Depot managers | 3 (Farah) | 100% (assumption) | 3 |
| Farah | 1 (Farah) | 100% (assumption) | 1 |
| Accounts | 6 (Farah) | 100% (assumption: the first-5-days invoice rush can overlap the morning) | 6 |
| Partner garages | 25 (assumption) | 20% (assumption) | 5 |
| Internal auditors | 2 (Farah) | 0% (assumption: periodic checks, not the rush) | 0 |
| **Total** | 606 (calculation) | | **60** (calculation) |

```
26 + 10 + 9 + 3 + 1 + 6 + 5 + 0 = 60 users online at once       (assumption; calculation)
60 ÷ 606 = 9.9% of named users                                    (calculation)
Load-test target = 2 × 60 = 120, rounded up to 125 to cover the highest of our six individual estimates (122)   (assumption)
```

**Cross-check on workload (writes are small):**
```
Monsoon defect reports per day            = 63.46                                  (calculation, 2b; assumption: one report per job card)
In the 07:00–10:00 window                 = 63.46 × 45% = 28.6 in 3 hours = 9.5 per hour   (calculation; assumption: "almost half" = 45%, A-03)
Shadowing: 23 photos in 2 hours           = 11.5 per hour; × 1.5 monsoon = 17.3 per hour    (shadowing; calculation)
```
Only about 10 to 17 reports arrive per hour, so most of the 60 are viewing and approving, not submitting.

**Risk (R-05):** drivers on the Nagpur–Raipur highway have no network for an hour at a stretch (Rohan). Their reports can arrive in a burst when signal returns, so the system must handle bursts.

**How we would check it:**
1. Count job cards per hour in each depot's paper register for two weeks, and export the WhatsApp group by hour (140 members (shadowing)).
2. Ask each depot manager how many people are at the desk from 07:00 to 10:00.
3. After the pilot, read sessions per minute from the logs and replace the shares above.
4. Load-test at the target above before each release.

---

## 4. Facts, assumptions, risks, open questions

| Type | Statement |
|---|---|
| Fact | Counts (520, 40, 9, 3, 6, 2, 1), 1,100 job cards, 40% to garages, 60% of invoices in first 5 days, 50% monsoon rise and 150 electric trucks are from Farah and Neha. |
| Assumption | Nashik job cards follow fleet share: 1,100 × 200 ÷ 420 = 523.81 a month; ÷ 26 = 20.15 a day; ÷ 3 supervisors = 6.72 ≈ 6.7 per supervisor per day (calculation). Check against the Nashik register. |
| Assumption | Concurrency shares in section 3 are guesses (checks above). |
| Risk | The invoice load per person peaks in the same week the books close on the 5th (Neha). |
| Question | How many invoices does a garage send a month? Owner: Accounts Executive (Neha). |
| Question | Do dispatch and the parts store need logins, how many people are there, and how often does a driver report a defect? Owner: Farah and depot managers (Q-11). |
