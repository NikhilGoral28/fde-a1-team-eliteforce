# B5: Users and Sizing
## FleetCare for Konkan Freight Lines

Tags follow section 4.3. (fact sheet) means the company fact sheet in section 1.2 of the case pack. The two personas are made-up names for real roles. Every fact about them comes from the case pack, and wants that are my reading are marked (inference).

## 1. Personas

### 1.1 Driver: Sanjay Pawar

| Item | Detail |
|---|---|
| Depot | Nashik, the head office and largest depot, 200 trucks (fact sheet) |
| Role | Driver. KFL has 520 drivers, including relief drivers (Farah). |
| What he does | Drives a truck 6 days a week (fact sheet). At the depot he fills a defect slip on paper. On the road he calls the depot or sends photos on WhatsApp to the supervisor (Farah). |
| How often | Trucks run 6 days a week (fact sheet). 1,100 ÷ 520 = 2.1 job cards per driver per month (calculation). This assumes every job card starts with a driver's report, which is not certain, so treat it as an upper estimate (inference). |
| When | Trucks leave the depot from 7 to 10 every morning, and almost half the defect slips come in then (Farah). |
| What he wants (inference) | To hand in a defect report without waiting, because one driver waited 25 minutes (shadowing). To report a fault even where there is no mobile network, because on the Nagpur–Raipur highway there is none "for an hour at a stretch" (Rohan). |
| Words he uses | Rohan says "Drivers say "breakdown" for everything." (Rohan) |

### 1.2 Workshop supervisor: Anita Deshmukh

| Item | Detail |
|---|---|
| Depot | Nashik, one of 3 supervisors at the depot (Farah) |
| Role | Workshop supervisor. KFL has 9 (Farah). |
| What she does | Keeps the paper register of job cards. Opens each job card, decides whether our own mechanics or a partner garage repairs it, and approves estimates up to ₹25,000. Gets two quotes above ₹75,000. Checks the truck and releases it (Farah). Also watches a WhatsApp group of 140 members and a whiteboard of trucks in the workshop (shadowing). |
| How often | 1,100 ÷ 26 ÷ 9 = 4.7 job cards per supervisor per working day, and 63.5 ÷ 9 = 7.1 in the monsoon (calculation). This assumes job cards are spread evenly across the 9 supervisors. Nashik has 200 of the 420 trucks (fact sheet), so a Nashik supervisor may be busier than average (inference). |
| Busiest times | 7 to 10 every morning (Farah), and June to September (Farah). |
| What she wants (inference) | To see every past job card for a truck, because "Nobody can see the history." (Farah). To answer dispatch without phone calls, because "Dispatch keeps calling my supervisors to ask "is the job done?"" (Rohan). To stop being the bottleneck, because one driver waited 25 minutes while the supervisor was on the phone with a garage (shadowing). |

## 2. Calculations

### (a) Total number of named users

```
Drivers            = 520 (Farah)
Mechanics          = 40 (Farah)
Workshop supervisors = 9 (Farah)
Depot managers     = 3 (Farah)
Accounts           = 6 (Farah)
Internal auditors  = 2 (Farah)
Partner garages    = 25, one login each (Farah; assumption that each has exactly one login)
Farah              = 1 (Farah)

Total = 520 + 40 + 9 + 3 + 6 + 2 + 25 + 1 = 606 (Farah; calculation)
Without garages = 606 - 25 = 581 (calculation)
```

Farah says "About 25" garages and "one login each, I suppose", so the garage figure is soft. The one KFL IT person and the outside Tally partner are not in Farah's user list, so they are not counted.

### (b) Job cards per working day

```
Job cards per month, normal   = 1,100 (Farah)
Working days per month        = 26 (fact sheet)
Job cards per day, normal     = 1,100 ÷ 26 = 42.3 (Farah; calculation)

Monsoon uplift                = 50% more (Farah)
Job cards per month, monsoon  = 1,100 × 1.5 = 1,650 (Farah; calculation)
Job cards per day, monsoon    = 1,650 ÷ 26 = 63.5 (Farah; calculation)
```

### (c) Garage invoices per accounts person per day, first 5 days of a monsoon month

```
Garage share of job cards        = 40% (Farah)
Garage job cards, monsoon month  = 1,650 × 40% = 660 (Farah; calculation)
Invoices, assumed one per job card = 660 (assumption)
Share arriving in first 5 days   = 60% (Neha)
Invoices in first 5 days         = 660 × 60% = 396 (Neha; calculation)
Invoices per day                 = 396 ÷ 5 = 79.2 (calculation)
Accounts people                  = 6 (Farah)
Per accounts person per day      = 79.2 ÷ 6 = 13.2 (calculation)
```

For comparison, a normal month is 1,100 × 40% = 440 job cards, then 440 × 60% = 264 invoices, then 264 ÷ 5 = 52.8 a day, then 52.8 ÷ 6 = 8.8 per person per day (Farah; Neha; calculation).

**Assumption:** one invoice per garage job card. Neha says garages bill monthly (Neha), so they may put several job cards on one invoice, which would make the real figure lower. I would check by asking Neha for a count of last month's invoices against job cards sent to garages. I also counted the first 5 days as 5 working days.

### (d) VOR losses and the saving at Farah's target

```
Repairs that take a truck off the road per month = 260 (Farah)
Average VOR today                                = 4.5 days (Farah)
Truck-days lost per month today = 260 × 4.5 = 1,170 (Farah; calculation)

Revenue lost per truck per day   = ₹18,000, roughly (Farah)
Revenue lost per month today = 1,170 × ₹18,000 = ₹2,10,60,000 (Farah; calculation)

Target VOR                       = under 2 days (Farah)
Truck-days lost at target = 260 × 2 = 520 (Farah; calculation)
Revenue lost at target = 520 × ₹18,000 = ₹93,60,000 (Farah; calculation)

Monthly saving = ₹2,10,60,000 - ₹93,60,000 = ₹1,17,00,000 (calculation)
Check: (4.5 - 2) × 260 × ₹18,000 = 2.5 × 260 × 18,000 = ₹1,17,00,000 (calculation)
```

- The saving is **at least ₹1,17,00,000 a month**, because the target is "under two days".
- Farah says the ₹18,000 is rough and "Accounts can give you the exact figure." Ask Accounts for it.
- I assumed the 260 repairs are the same major repairs that average 4.5 days (inference).
- I assumed the days are working days, because the case says to use 26 working days a month (inference).
- The figure covers lost revenue only. It leaves out costs like the ₹42,000 paid to another transporter in the Igatpuri case (Farah).
- Sense check: 1,170 ÷ (420 × 26) = 1,170 ÷ 10,920 = 10.7% of the fleet's working truck-days (fact sheet; calculation).

### (e) Job cards per month in next year's monsoon, with 150 electric trucks

```
Fleet today                      = 420 trucks (fact sheet)
Electric trucks added            = 150 (Farah)
Fleet next year                  = 420 + 150 = 570 (calculation)
Job cards per truck per month    = 1,100 ÷ 420 = 2.62 (calculation)
Normal month with electric trucks = 1,100 × 570 ÷ 420 = 1,492.9 (calculation)
Monsoon month with electric trucks = 1,492.9 × 1.5 = 2,239 (Farah; calculation)
Per working day                  = 2,239 ÷ 26 = 86.1 (calculation)
Change from today's monsoon      = 2,239 - 1,650 = 589, which is +35.7% (calculation)
```

**Assumption:** an electric truck produces the same number of job cards per month as a truck in today's fleet, and the monsoon uplift is the same 50%.

**Why it might be wrong:**
- Farah says "Nobody here knows how to maintain them yet. Battery problems are a different world." (Farah) Nobody at KFL knows the real fault rate for electric trucks, so it could be higher or lower than 2.62.
- Electric trucks may send more work to partner garages than the 40% share today (inference), because KFL's own mechanics may not have the skill.
- The 50% monsoon uplift (Farah) is measured on today's trucks and may not apply to batteries (inference).
- The 1,100 is only "around" (Farah).

## 3. Concurrency: most users online at the same time

**(assumption)** The worst case is a monsoon morning from 07:00 to 10:00 (Farah).

| Role | Named users | Share online at the peak | Online at once |
|---|---|---|---|
| Drivers | 520 (Farah) | 10% (assumption) | 52 (calculation) |
| Mechanics | 40 (Farah) | 25% (assumption) | 10 (calculation) |
| Workshop supervisors | 9 (Farah) | 100% (assumption) | 9 (calculation) |
| Depot managers | 3 (Farah) | 100% (assumption) | 3 (calculation) |
| Farah | 1 (Farah) | 100% (assumption) | 1 (calculation) |
| Accounts | 6 (Farah) | 100% (assumption) | 6 (calculation) |
| Internal auditors | 2 (Farah) | 0% (assumption) | 0 (calculation) |
| Partner garages | 25 (Farah) | 20% (assumption) | 5 (calculation) |
| **Total** | 606 | | **86 (assumption)** |

Working: 52 + 10 + 9 + 3 + 1 + 6 + 0 + 5 = 86 (calculation). I would plan for about 90 online at once (assumption).

**Cross-check against the workload.** I assumed "almost half" the defect slips come in from 7 to 10 (Farah) means 45% (assumption, as section 4.10 of the assignment allows).

```
Monsoon defect reports per day = 63.5 (calculation, from part b, assuming one report per job card)
In the 07:00-10:00 window      = 63.5 × 45% = 28.6 (calculation)
Per hour                       = 28.6 ÷ 3 = 9.5 (calculation)
Nashik shadowing: 23 photos in 2 hours = 11.5 photos per hour (shadowing; calculation)
```

The two rates are close in size. So most of the 86 users are logged in but not submitting. Only a few submissions happen in any minute.

**Invoice peak.** In the first 5 days of a monsoon month, 6 accounts people plus at most 25 garages are online, which is at most 31 (Farah; calculation). That is fewer people than the morning peak, but each person does more work (13.2 invoices a day per accounts person, from part c).

**How I would check it:**
1. For two weeks, ask each supervisor to count defect slips per hour in the paper register at each depot.
2. Ask each depot for the number of drivers who leave between 07:00 and 10:00.
3. Count the messages per hour in the "KFL Nashik Breakdown" WhatsApp group.
4. After a pilot, compare these numbers with the sessions the system records, and change the 10%, 25% and 20% shares.
