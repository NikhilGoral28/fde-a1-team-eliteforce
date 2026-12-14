# B5. Users and sizing

Notes on sources: fact sheet figures (420 trucks, 26 working days a month, trucks run 6 days a week) have no tag of their own, so I tag them (Farah), as they are the client's own data. The persona names and depots are fictional examples, chosen only to make the personas easy to talk about. Every fact about their work comes from the case.

---

## 1. Personas

### Persona 1: Driver

| Item | Detail |
|---|---|
| **Name** | Ramesh Jadhav (fictional) |
| **Depot** | Nashik, the head office and largest depot, with 200 of 420 trucks (Farah) |
| **Responsibilities** | Drives pharma and FMCG loads. At the depot he fills a **defect slip** on paper. On the road he calls the depot or sends photos on WhatsApp to the supervisor (Farah). When he says "breakdown" he may mean anything, even a broken mirror (Rohan). |
| **How often he uses the system** | Only when something is wrong, plus checking the status of his truck. There are 520 drivers (Farah) and about 1,100 job cards a month (Farah). If every job card began with a defect slip (assumption), that is 1,100 ÷ 520 = about 2.1 job cards per driver per month (calculation). Almost half of defect slips come between 7 and 10 in the morning when trucks leave (Farah). He is a user who is rushed and often without network (Rohan). |
| **What he needs** | 1. Report a defect in under a minute without waiting at the supervisor's desk. One driver waited 25 minutes (shadowing). 2. Attach photos to the right truck instead of a 140-member WhatsApp group (shadowing). 3. Still be able to report where there is no network, such as the Nagpur–Raipur highway, where there is none for an hour at a stretch (Rohan). 4. Know whether the truck is a defect or a **breakdown**, in the client's meaning (the truck can't move and someone must be sent (Rohan)). |

*Check on "how often":* whether every job card starts from a driver's defect slip is not stated. Service jobs (35% of trucks overdue (Farah)) may start another way. Ask Farah.

### Persona 2: Workshop supervisor

| Item | Detail |
|---|---|
| **Name** | Meera Deshmukh (fictional) |
| **Depot** | Nagpur, 130 trucks (Farah). Rohan says two of his three supervisors joined this year (Rohan), so she is one of the newer ones. |
| **Responsibilities** | Opens the **job card** in the register. Decides whether a mechanic fixes it or a **partner garage** does. Gets two quotes above ₹75,000 (Farah). Approves estimates up to ₹25,000 (Farah) (Rohan does not trust new supervisors with ₹25,000 and takes everything above ₹10,000 himself (Rohan)). Checks the truck and signs it **released**, meaning fit to drive (Rohan). Keeps the whiteboard and answers calls from dispatch asking "is the job done?" (Rohan). |
| **How often she uses the system** | Every working day, all day. The average across 9 supervisors (Farah) is 42.3 ÷ 9 = about 4.7 job cards per supervisor per day normally (calculation) and 63.5 ÷ 9 = about 7.1 in the monsoon (calculation), from the calculations below. The real load differs by depot because Nashik has more trucks. |
| **What she needs** | 1. One place for job cards instead of a paper register, with the truck's whole repair history so she can see repeat repairs (27% (Farah)). 2. Estimates sent for approval without chasing (they sit a day or two (Farah)). 3. A status everyone can see, so dispatch stops calling. 4. Photos on the job card, not on WhatsApp. 5. A record of who approved before work started (15% had none (Neha)). 6. A tool that is easy to learn, because she must be using it by 1 June (Farah). |

---

## 2. Calculations

Format: formula, substituted values, final answer with units, source tag.

### (a) Total number of named users

Formula: total = drivers + mechanics + supervisors + depot managers + accounts + auditors + Farah (+ garages)

| Role | Count |
|---|---|
| Drivers (including relief drivers) | 520 (Farah) |
| Mechanics | 40 (Farah) |
| Workshop supervisors (3 per depot × 3 depots) | 9 (Farah) |
| Depot managers | 3 (Farah) |
| Accounts | 6 (Farah) |
| Internal auditors | 2 (Farah) |
| Farah | 1 (Farah) |

Step 1: KFL users = 520 + 40 + 9 + 3 + 6 + 2 + 1 = **581 users** (Farah; calculation)
Step 2: Partner garages = about 25, one login each (Farah; assumption, Farah said "I suppose")
Step 3: Total named users = 581 + 25 = **606 users** (calculation)

Assumptions and why they might be wrong:
- Garages have one login each (assumption). Larger garages may need more than one. Check with a few garages.
- "About 25" garages is approximate and two Nagpur garages have already left, so the number may change (Farah).
- The IT person and the Tally partner are not counted because Farah did not list them as users. The IT person may need an admin login.

### (b) Job cards per working day, normally and in the monsoon

**Normal:**
Formula: job cards per day = job cards per month ÷ working days per month
Step 1: Job cards per month = 1,100 (Farah)
Step 2: Working days per month = 26 (Farah)
Step 3: 1,100 ÷ 26 = **42.3 job cards per working day** (calculation)

**Monsoon:**
Formula: monsoon job cards = normal × (1 + 50%)
Step 1: 1,100 × 1.5 = 1,650 job cards per month (Farah; calculation)
Step 2: 1,650 ÷ 26 = **63.5 job cards per working day** (calculation)

Assumptions and why they might be wrong:
- "Around 1,100" and "about 50% more" are both rounded by Farah (Farah), so the true figures may be a little higher or lower. Check with the job card registers at each depot.
- The monsoon increase is spread evenly over June to September (assumption). It may peak in July or August.
- Job cards are spread evenly over 26 days (assumption). Almost half of defect slips arrive between 07:00 and 10:00 (Farah), so within a day the load is very uneven.

### (c) Garage invoices per accounts person per day, first 5 days of a monsoon month

Formula: invoices per person per day = (monsoon garage job cards × share arriving in first 5 days) ÷ 5 days ÷ accounts people

Step 1: Monsoon job cards per month = 1,650 (Farah; calculation, from (b))
Step 2: Garage job cards = 1,650 × 40% = 660 per month (Farah; calculation)
Step 3: Garage invoices = 660 (assumption: one invoice per garage job card)
Step 4: Invoices in first 5 days = 660 × 60% = 396 (Neha; calculation)
Step 5: Per day = 396 ÷ 5 = 79.2 invoices per day (assumption: 5 working days; calculation)
Step 6: Per accounts person = 79.2 ÷ 6 = **13.2 garage invoices per accounts person per day** (Farah; calculation)

Extra context: if about 30% of these do not match (Farah), 396 × 30% = about 119 invoices (calculation) land on hold in those five days, and each takes about nine days to clear (Neha).

Assumptions and why they might be wrong:
- **One invoice per garage job card (assumption).** This is the weakest assumption. Garages bill monthly (Neha), so a garage may put many jobs on one invoice. In the extreme, 25 garages (Farah) each sending one invoice would be 25 × 60% = 15 invoices in five days, or 15 ÷ 5 ÷ 6 = 0.5 per person per day (calculation), far lower. Check with Neha: count invoices received last month, and per garage.
- The first "5 days" are 5 working days (assumption). If they include a Sunday (trucks run 6 days a week (Farah)), the daily load is higher.
- The 40% share of job cards going to garages (Farah) is the same in the monsoon (assumption).
- All 6 accounts people handle invoices equally (assumption). Some also do other work.

### (d) VOR: truck-days lost, revenue lost, and saving

**Truck-days lost per month today**
Formula: truck-days lost = repairs that take a truck off the road × average days off road
Step 1: Repairs per month = 260 (Farah)
Step 2: Average days off road = 4.5 (Farah)
Step 3: 260 × 4.5 = **1,170 truck-days per month** (calculation)

**Revenue lost per month**
Formula: revenue lost = truck-days lost × lost revenue per truck per day
Step 1: 1,170 truck-days (calculation)
Step 2: ₹18,000 per truck per day (Farah)
Step 3: 1,170 × ₹18,000 = ₹2,10,60,000 = **₹2.106 crore per month** (calculation)

**Monthly saving if Farah reaches her target**
Formula: saving = (today's truck-days − truck-days at target) × lost revenue per truck per day
Step 1: Target days off road = 2 (Farah)
Step 2: Truck-days at target = 260 × 2 = 520 (calculation)
Step 3: Truck-days saved = 1,170 − 520 = 650 (calculation)
Step 4: 650 × ₹18,000 = ₹1,17,00,000 = **₹1.17 crore per month** (calculation)

*Sanity check:* 1,170 ÷ 26 working days (Farah) = 45 trucks off road on an average working day, which is 45 ÷ 420 = about 10.7% of the fleet (calculation).

Assumptions and why they might be wrong:
- The 4.5-day average applies to all 260 repairs (assumption). Farah quoted 4.5 days "for a major repair" and 260 "take a truck off the road" (Farah). They may not be the same group.
- ₹18,000 is "roughly" (Farah). Accounts can give the exact figure. Ask Accounts.
- "Days" may be calendar days, including Sundays when trucks do not run (Farah), which would lower the lost revenue. Check how VOR is counted.
- The saving is a ceiling: Farah wants "under two days", so 2 days is the least saving. It also assumes each recovered truck-day earns full revenue, which needs a load for the truck.
- The monsoon has about 50% more job cards (Farah), so VOR volume is probably higher than 260 then (assumption).

### (e) Job cards per month in next year's monsoon, after 150 electric trucks are added

Formula: next monsoon job cards = job cards per truck per monsoon month × new fleet size

Step 1: Fleet today = 420 (Farah). New fleet = 420 + 150 = 570 trucks (Farah; calculation)
Step 2: Normal job cards per truck = 1,100 ÷ 420 = 2.62 per truck per month (calculation)
Step 3: Monsoon job cards per truck = 2.62 × 1.5 = 3.93 per truck per month (calculation)
Step 4: Next monsoon = 3.93 × 570 = **about 2,239 job cards per month** (calculation; same as 1,650 × 570 ÷ 420 = 2,239.3)
Step 5 (check): extra from electric trucks = 150 × 3.93 = about 589, and 1,650 + 589 = about 2,239 (calculation)
Step 6 (per day): 2,239 ÷ 26 = about 86 per working day (calculation), up from 63.5 (calculation)

**Assumption:** an electric truck creates the same number of job cards as a current truck, in the same ratio of normal and monsoon (assumption).

**Why it might be wrong:**
- Electric trucks have different faults: "Battery problems are a different world" (Farah). They could create fewer job cards (different parts) or more (new technology, no history).
- "Nobody here knows how to maintain them yet" (Farah), so more of their jobs may go to partner garages than the 40% today (Farah), and the garage invoice load would grow even more.
- The trucks come "from next April" (Farah) and may arrive in stages, so fewer than 150 may be running by monsoon.
- Today's 1,100 is "around" (Farah), and the rest of the fleet may also grow or age.
- Check: ask Farah for the delivery schedule, ask the electric truck supplier for the expected maintenance schedule, and compare with job cards for the first months after April.

---

## 3. Concurrency: most users online at the same time

**Estimate: about 60 users online at once at the morning peak, in the monsoon (assumption).**
(Compared with the 606 named users (calculation), this is about 10%.)

| Group | Online at peak | Basis |
|---|---|---|
| Drivers | 30 (assumption) | Monsoon job cards per day are 63.5 (calculation), and almost half of defect slips come between 7 and 10 (Farah). If about 45% (assumption, from "almost half") of 63.5 are defect slips in those 3 hours, that is about 29 slips (calculation). Round up to 30 to include drivers checking status or sending photos. |
| Workshop supervisors | 9 (assumption) | All nine are at their desks when trucks leave. |
| Mechanics | 10 (assumption) | About a quarter of 40 (Farah) look up a job card or parts at the same time. |
| Depot managers | 3 (assumption) | Each checks approvals at least once. |
| Farah | 1 (Farah) | Only one person. |
| Partner garages | 5 (assumption) | A few of about 25 (Farah) send estimates. |
| Accounts and auditors | 0 (assumption) | Not working the morning rush. Their busy time is the first 5 days of the month (Neha). |

Total = 30 + 9 + 10 + 3 + 1 + 5 + 0 = **58, about 60 users (assumption; calculation)**.

Month-start check: 6 accounts (Farah) + up to 25 garages (Farah) = at most 31 (calculation), lower than the morning peak.

**How I would verify it:**
1. Count real activity: take the time of each message in the "KFL Nashik Breakdown" group (23 photos in two hours (shadowing)) and the entries in the job card registers for one week in each depot, and find the busiest 15 minutes.
2. Ask the supervisors at Nagpur and Goa to count defect slips between 7 and 10 on a normal day and a monsoon day, since I only shadowed Nashik.
3. During the pilot, record the highest number of logged-in users each hour, and run a load test with twice this number (about 120 (assumption)) before the monsoon starts.
