# Part B5: Users and sizing

**Student: Siddhi Patil**  |  **Case:** FleetCare for Konkan Freight Lines (KFL)

> **Source tags:** (Farah) (Rohan) (Neha) = interview · (shadowing) = Nashik shadowing note · (calculation) = worked out, formula shown · (assumption) = a guess, with a way to check it · (case fact sheet) = Section 1.2 (420 trucks; 26 working days a month).
> **Rounding rule:** calculations keep full precision and only the final answer is rounded. Rounded figures are marked ≈.

---

## 1. Personas

The names are made up so the personas are easy to talk about. Each line says where it comes from. Anything the case does not say is marked as an assumption or an open question, and I have not given the personas details beyond that.

### Persona 1: Sanjay, driver, Nagpur depot (fictional name)

| | |
|---|---|
| **Role and depot** | Driver at the Nagpur depot (130 trucks (case fact sheet)). One of 520 drivers, including relief drivers (Farah). |
| **What he does** | Reports a problem on a paper defect slip when he is at the depot, or by phone call or WhatsApp photos to the supervisor when he is on the road (Farah). Trucks leave the depot between 07:00 and 10:00 (Farah). |
| **How often** | Trucks run 6 days a week (case fact sheet). How many days each driver works, and how often he reports a defect, are **not in the case** (open question). For context only: the workshops open about 1,100 job cards a month across 420 trucks, about 2.6 per truck per month (1,100 ÷ 420, calculation). These come from all causes, not only driver reports. |
| **What he wants** | 1. To report a problem in one step, including where a driver can have "no mobile network for an hour at a stretch" (Rohan: on the Nagpur–Raipur highway; I do not know whether Sanjay's route includes it (assumption)). 2. Not to wait at the supervisor's desk: one driver waited 25 minutes (shadowing). 3. *Inferred, not stated:* to know someone has seen his report (assumption). |

### Persona 2: Meena, workshop supervisor, Nashik depot (fictional name)

| | |
|---|---|
| **Role and depot** | One of 3 workshop supervisors at Nashik, the head office and largest depot, with 200 trucks (case fact sheet; Farah: three supervisors per depot, 9 in total). |
| **What she does** | Keeps a paper register of job cards on her desk (shadowing). Opens a job card for each reported problem, sends small jobs to the depot's own mechanics and big or skill-missing jobs to a partner garage (Farah; assumption: the supervisor makes this call, since Farah lists it straight after she opens the card). Approves estimates up to ₹25,000, must get two quotes above ₹75,000, checks the truck and releases it (Farah). Takes phone calls from garages: during shadowing the supervisor was on the phone with a garage while a driver waited (shadowing). When an invoice is held, the supervisor calls the garage (Neha). |
| **How often** | Daily, with the main rush from 07:00 to 10:00 (Farah). In the 2 hours of shadowing, 23 photos were posted in the WhatsApp group (shadowing). Job-card volume: about 6.7 per supervisor per working day at Nashik (assumption: job cards follow fleet share and the 3 supervisors share them equally; workings in section 4). |
| **What she wants** | 1. To see earlier job cards for a truck: repeat repairs are 27% (Farah) and "Nobody can see the history." (Farah). 2. Photos and details in one place rather than the 140-member WhatsApp group (shadowing). 3. Faster approvals, since estimates "sit for a day or two" with depot managers (Farah). 4. Fewer "is the job done?" calls from dispatch: Rohan reports this for **his Nagpur supervisors**; whether it also happens at Nashik is not in the case (open question). 5. A clear approved amount to give accounts and garages, to avoid the 9-day invoice-hold loop (Neha). Wants 1 to 3 and 5 follow from the pains that others reported (inference); the case does not quote a supervisor stating them. |

---

## 2. Calculations

### (a) Total number of named users

```
Drivers              = 520                                         (Farah)
Mechanics            =  40                                         (Farah)
Workshop supervisors =   9                                         (Farah)
Depot managers       =   3                                         (Farah)
Accounts             =   6                                         (Farah)
Internal auditors    =   2                                         (Farah)
Farah                =   1                                         (Farah)
KFL users            = 520 + 40 + 9 + 3 + 6 + 2 + 1 = 581          (calculation)
Partner garages      = about 25, one login each = 25               (Farah: "About 25 partner garages"; assumption: one login each, Farah said "I suppose")
Total named users    = 581 + 25 = 606                              (calculation; includes the garage assumption)
```

**Answer: about 606 named users** (581 inside KFL, confirmed by Farah's list, plus about 25 garage logins, which depend on the one-login-each assumption).

**Treat 606 as a planning floor, not a confirmed total.** It leaves out:
- **KFL's one IT person** (Farah): Farah did not list them as a user. An admin login would make it 607.
- **Dispatch and the parts store:** Rohan and the shadowing note mention them, but Farah did not list them as users and the case gives no headcount (open question).
- **Relief arrangements:** the 520 drivers already include relief drivers (Farah).

### (b) Job cards per working day

```
Normal month:    1,100 ÷ 26 = 42.31 ≈ 42 job cards per working day        (Farah; case fact sheet; calculation)
Monsoon month:   1,100 × 1.5 = 1,650 job cards per month                  (Farah "about 50% more"; calculation)
                 1,650 ÷ 26 = 63.46 ≈ 63 job cards per working day        (calculation)
```

### (c) Garage invoices per accounts person per day, first 5 days of a monsoon month

The case gives the number of garage **job cards** but not the number of garage **invoices**. Neha says garages bill monthly (Neha), so one invoice may cover many job cards. I therefore show two scenarios and do not treat either as fact.

```
Garage job cards, monsoon month = 1,650 × 40% = 660 per month               (Farah; calculation)
```

**Scenario A: one invoice per garage job card (assumption; the upper bound and my planning case)**

```
Invoices per month           = 660                                         (assumption)
Arriving in first 5 days     = 660 × 60% = 396                             (Neha; calculation)
Per day (5 working days)     = 396 ÷ 5 = 79.2                              (calculation; assumption: 5 working days)
Per accounts person (6)      = 79.2 ÷ 6 = 13.2 ≈ 13 per person per day     (Farah; calculation; assumption: all 6 handle garage invoices)
Held in that window          = 396 × 30% = 118.8 ≈ 119                     (Farah; calculation; assumption: same 30% in the monsoon)
```

**Scenario B: one consolidated monthly invoice per garage (assumption; the lower bound)**

```
Invoices per month           = about 25 garages × 1 = 25                   (Farah: about 25 garages; assumption)
Arriving in first 5 days     = 25 × 60% = 15                               (Neha; calculation)
Per day                      = 15 ÷ 5 = 3                                  (calculation)
Per accounts person (6)      = 3 ÷ 6 = 0.5 per person per day              (calculation)
```

**Answer:** between about **0.5** (Scenario B) and about **13** (Scenario A) invoices per accounts person per day. I use Scenario A to size the system and the workload, because it is the safer upper bound. The true figure is not known (open question).
For comparison, Scenario A in a normal month: 1,100 × 40% × 60% ÷ 5 ÷ 6 = 8.8 per person per day (calculation).

**Assumptions and checks:**
- *Invoices per job card.* Check: ask Neha for one month's garage invoice count in Tally, and whether a garage sends one invoice per month or one per job. In Scenario B the invoice count does not rise in the monsoon, but each invoice has many more lines to match.
- *All 6 people in accounts handle garage invoices.* If fewer do, the load per person is higher. Check: ask Neha who does the matching.
- *5 working days in the window.* If a Sunday falls in it there are 4 working days, and Scenario A becomes 396 ÷ 4 ÷ 6 = 16.5 per person per day (calculation).

### (d) VOR: truck-days lost, revenue lost, and revenue recovered at target

```
Truck-days off road per month today = 260 × 4.5 = 1,170 truck-days                    (Farah; calculation)
Revenue lost per month (gross)      = 1,170 × ₹18,000 = ₹2,10,60,000 (₹2.106 crore)   (Farah; calculation)

At target (2 days):  260 × 2 = 520 truck-days                                         (Farah; calculation)
Truck-days recovered                = 1,170 − 520 = 650                               (calculation)
Revenue recovered per month         = 650 × ₹18,000 = ₹1,17,00,000 (₹1.17 crore)      (calculation)
```

**Answer:** 1,170 truck-days and about ₹2.1 crore of revenue not earned each month today. Reaching an average of exactly 2 days would let the trucks earn about **₹1.17 crore more a month** (Farah's target is "under two days", so below 2 gives more).
This is **gross revenue, not profit or a cost saving**. It assumes each recovered day earns the full ₹18,000 (assumption). Also, the 260 off-road repairs share the 4.5-day average (assumption), and ₹18,000 is a rough figure (Farah said "Roughly ₹18,000"); accounts have the exact figure (Farah).

### (e) Job cards per month in next year's monsoon, with 150 electric trucks added

```
Job cards per truck per month today = 1,100 ÷ 420 = 2.619                          (Farah; case fact sheet; calculation)
Extra job cards from 150 electric trucks at the same rate
                                    = 150 × 1,100 ÷ 420 = 392.86                   (calculation)
Normal month                        = 1,100 + 392.86 = 1,492.86 ≈ 1,493            (calculation)
Monsoon month                       = 1,492.86 × 1.5 = 2,239.29 ≈ 2,239            (Farah "about 50% more"; calculation)
Per working day                     = 2,239.29 ÷ 26 = 86.13 ≈ 86                   (calculation)
Fleet                               = 420 + 150 = 570 trucks                       (case fact sheet; Farah)
```

**Answer: about 2,239 job cards a month** in next year's monsoon (about 86 per working day).

**Assumption made:** electric trucks need the same number of job cards per truck as today's trucks, the 50% monsoon rise applies to them too, and no existing trucks are retired (assumption).

**Why it might be wrong:**
1. Electric trucks have different faults ("Battery problems are a different world" (Farah)) and "Nobody here knows how to maintain them yet" (Farah). Early on they may need many more job cards, or more garage work.
2. They may need fewer routine jobs (assumption: fewer moving parts), or new trucks may be under warranty.
3. They arrive "from next April" (Farah), so not all 150 may be on the road by June.
4. All 150 go to Goa, which has 90 trucks today (case fact sheet), so Goa's load alone would rise sharply (90 + 150 = 240 trucks, calculation).

**Sensitivity (monsoon month, assumption):**

| If electric trucks generate | Job cards per month |
|---|---|
| half as many job cards per truck | (1,100 + 392.86 × 0.5) × 1.5 = 1,296.43 × 1.5 = 1,944.64 ≈ **1,945** |
| the same number (base case) | (1,100 + 392.86) × 1.5 = **2,239** |
| twice as many | (1,100 + 392.86 × 2) × 1.5 = 1,885.71 × 1.5 = 2,828.57 ≈ **2,829** |

**How to check:** ask the electric truck supplier for expected service intervals, track electric job cards from the first month, and re-run this each quarter.

---

## 3. Concurrency: most users online at the same time

**Peak moment:** a monsoon weekday between 07:00 and 10:00, when trucks leave the depot and "almost half" of defect slips come in (Farah). In the monsoon there are about 63 job cards a day (calculation, section 2b).

| Role | Named users | Share online in a busy 5-minute window | Online at once |
|---|---|---|---|
| Drivers | 520 (Farah) | 5% (assumption) | 26 (calculation) |
| Mechanics | 40 (Farah) | 50% (assumption) | 20 (calculation) |
| Workshop supervisors | 9 (Farah) | 100% (assumption) | 9 (calculation) |
| Depot managers | 3 (Farah) | 67% (assumption) | 2.01 ≈ 2 (calculation) |
| Farah | 1 (Farah) | 100% (assumption) | 1 |
| Accounts | 6 (Farah) | 100% (assumption: the first-5-days invoice rush can overlap the morning) | 6 |
| Partner garages | 25 (assumption) | 20% (assumption) | 5 (calculation) |
| **Total counted** | | | **69** (calculation) |

**Excluded from the count, and why:**

| Excluded | Reason |
|---|---|
| Internal auditors (2 (Farah)) | Assumed to check records periodically, not in the morning rush (assumption). Add 2 if they log in at peak. |
| KFL IT (1 (Farah)) | Not a named user in Farah's list. An admin session would add 1. |
| Dispatch and parts store | Headcount unknown and not in Farah's list of users (open question). |
| Drivers who are offline on the road | A driver with no network is not online. Their reports arrive later (see the risk below). |

```
26 + 20 + 9 + 2 + 1 + 6 + 5 = 69                                       (calculation)
69 ÷ 606 named users = 11.4% of named users online at once              (calculation)
```

**Answer: about 70 users online at the same time (assumption).** I would plan and test for **2× that, about 140**, to cover bursts (assumption).

**Cross-check on the number of reports (assumption):**

```
Defect slips in the monsoon morning window = 63.46 × 45% = 28.56 ≈ 29 in 3 hours   (calculation)
Per hour                                   = 28.56 ÷ 3 = 9.52 ≈ 9.5                (calculation)
```

Here "almost half" is taken as 45% (assumption), and every job card is assumed to start from a defect slip (assumption). The shadowing rate is similar: 23 photos in 2 hours at Nashik is 11.5 an hour (shadowing; calculation), or about 17 an hour in the monsoon (11.5 × 1.5 = 17.25, calculation). So writes are small; the online count is driven by people viewing and approving.

**Risk:** drivers on the Nagpur–Raipur highway have "no mobile network for an hour at a stretch" (Rohan). Their reports may all arrive at once when signal returns, so the system must handle bursts (risk).

**How I would check it:**
1. Count job cards per hour in the paper registers for 2 weeks of this monsoon or last (shadow a supervisor).
2. Export the WhatsApp group by hour (140 members at Nashik (shadowing)).
3. Ask each depot manager for shift rosters and the number of people at the desk 07:00–10:00.
4. After the first pilot, read the real sessions per minute from the logs.
5. Load-test with 2× the estimate (about 140) before each release.

---

## 4. Facts, assumptions, risks, open questions

| Type | Statement |
|---|---|
| **Fact** | The user counts (520, 40, 9, 3, 6, 2, 1), 1,100 job cards, 40% to garages, 60% of invoices in the first 5 days, 50% monsoon rise and 150 electric trucks are from Farah and Neha. |
| **Assumption** | The 25 garage logins (about 25 garages, one login each). Check with Farah. |
| **Assumption** | Invoices per garage job card, between 1 per job card (Scenario A) and 1 per garage per month (Scenario B). Check with Neha. |
| **Assumption** | Nashik job cards follow fleet share: 1,100 × 200 ÷ 420 = 523.81 a month; ÷ 26 = 20.15 a day; ÷ 3 supervisors = 6.72 ≈ 6.7 per supervisor a day (calculation, assumption). Check against the Nashik register. |
| **Assumption** | The concurrency percentages in section 3 are guesses and should be checked as listed there. |
| **Risk** | The invoice load per person is highest in the same week the books close on the 5th (Neha). |
| **Risk** | Electric trucks could change the job-card load in ways this model cannot predict. |
| **Question** | How many invoices does a garage send a month (one per job card or one per month)? Owner: Neha. |
| **Question** | Do dispatch and the parts store need logins, and how many people are there? Owner: Farah. |
| **Question** | How often does a driver report a defect, and how many days a week does each driver work? Owner: depot managers. |
