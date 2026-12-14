# Part B1: Outcome statements

**Student: Siddhi Patil**  |  **Case:** FleetCare for Konkan Freight Lines (KFL)

> **Source tags:** (Farah) (Rohan) (Neha) = interview · (shadowing) = Nashik shadowing note · (calculation) = worked out, working shown · (assumption) = a guess, with a way to check it · (case fact sheet) = Section 1.2 of the assignment.

---

## 1. Requests rewritten as outcome statements

Format: **[who] can [do what] so that [KPI moves from X to Y]**

| | Original request | Outcome statement |
|---|---|---|
| (a) | "Build us an app so drivers can upload breakdown photos." | **Drivers** can send breakdown photos and details with their report, so that the **workshop supervisor** opens the job card with the evidence already attached, so that **average VOR for a major repair moves from 4.5 days (Farah) to under 2 days (Farah)**. |
| (b) | "A dashboard with every truck on a map, with the ones off road in red." | **Farah and the 3 depot managers (Farah)** can see every truck that is off road, which job card step it is waiting at and its expected-out date, without phoning the workshop, so that **average VOR moves from 4.5 days (Farah) to under 2 days (Farah)**. |
| (c) | "Put the service due dates in the system." | **Workshop supervisors** can see which trucks at their depot are due or overdue for service and book them in before the due date, so that **trucks overdue for service move from 35% (Farah) to under 5% (Farah)**. |

**Notes on each statement:**

- **(a)** Photos speed up only the first step (the report). The larger waits are in approval and invoices (see `process-as-is.md`). Photos alone will not take VOR from 4.5 to under 2 days. This outcome is one contribution to that KPI.
  - Design risk: "On the Nagpur–Raipur highway there's no mobile network for an hour at a stretch." (Rohan). The report has to be saved on the phone and sent later.
- **(b)** The need is job-card status and expected-out date for each truck. Location on a map is secondary. Trucks in the workshop are at a depot, not on the road. The shadowing whiteboard already shows who is in the workshop, and 3 of its trucks were past their expected-out dates (shadowing). The GPS company "say they have an API" (Farah). This is unproven.
- **(c)** Farah did not ask for this directly. The assignment lists it as a request, and the interviews give the reason. Service dates are in "an Excel sheet at each depot" (Farah), and "Overdue service is half the reason we break down." (Farah).

---

## 2. Which of Farah's KPIs matters most?

**Farah's three KPIs:**

| KPI | Today | Target |
|---|---|---|
| VOR (days off road per major repair) | 4.5 days (Farah) | under 2 days (Farah) |
| Repeat repairs (same fault, same truck, within 30 days) | 27% (Farah) | 10% (Farah) |
| Trucks overdue for service | 35% (Farah) | under 5% (Farah) |

**Answer:** **VOR** matters most. It is the only KPI that converts straight into money, and the other two feed it.

- Today it takes 260 × 4.5 = **1,170 truck-days a month** off the road (calculation). At Farah's rate of ₹18,000 of lost revenue per truck per day (Farah), that is about **₹2.1 crore a month of revenue the trucks are not earning** (calculation, below). This is gross revenue, not profit, and it assumes each off-road day loses the full rate (assumption).
- It excludes costs on top of the lost revenue, such as the ₹42,000 paid to another transporter for one pharma load (Farah) and the repair bills themselves.
- 1,170 truck-days is **10.7%** of the 10,920 truck-days a month the fleet could work (calculation, assumption: VOR counted in working days).
- Overdue service is "half the reason we break down" (Farah), and every repeat repair is another trip off the road. So fixing VOR depends on fixing the other two.

---

## 3. Workings

**VOR cost today:**

```
Repairs that take a truck off the road   = 260 per month           (Farah)
Average days off road per repair         = 4.5 days                (Farah)
Truck-days lost per month                = 260 × 4.5 = 1,170       (calculation)
Lost revenue per truck-day               = ₹18,000 (rough figure)   (Farah)
Revenue lost per month (gross)           = 1,170 × ₹18,000
                                         = ₹2,10,60,000 (₹2.106 crore)   (calculation)
```

**VOR at the target of 2 days:**

```
Truck-days lost at target   = 260 × 2 = 520                        (calculation)
Truck-days recovered        = 1,170 − 520 = 650                    (calculation)
Revenue recovered per month = 650 × ₹18,000 = ₹1,17,00,000 (₹1.17 crore)   (calculation)
```

This is the revenue trucks could earn again if the average reaches exactly 2 days. Farah's target is "under two days", so an average below 2 recovers more.
It is **gross revenue, not a cost saving or profit**. It also assumes that every recovered day is a day the truck can be loaded and earn the full ₹18,000 (assumption). Check: ask accounts how the ₹18,000 is calculated and whether a truck back on the road always has a load.

**Share of fleet capacity lost:**

```
Truck-days available per month = 420 trucks × 26 working days = 10,920   (case fact sheet; calculation)
Share lost to VOR              = 1,170 ÷ 10,920 = 0.107 = 10.7%          (calculation)
```

---

## 4. Facts, assumptions, risks, open questions

| Type | Statement |
|---|---|
| **Fact** | Farah's 3 KPIs and targets are as quoted above. |
| **Assumption** | The 260 repairs that "take a truck off the road" (Farah) are the same group as the "major repair" with the 4.5-day average (Farah). Check: ask Farah or workshop supervisors for the job-card counts behind both numbers. |
| **Assumption** | VOR days are working days (so 26 per month). Check: ask Farah whether the 4.5 days is counted in calendar days. |
| **Assumption** | Every recovered truck-day earns the full ₹18,000. Check: ask accounts how the figure is built and whether loads are always available. |
| **Risk** | ₹18,000 is a rough figure: Farah said "Roughly ₹18,000 of lost revenue per truck per day." If the real figure differs, every rupee figure above changes in proportion. |
| **Question** | What is the exact revenue lost per truck per day? Farah said "Accounts can give you the exact figure." Owner: accounts. |
| **Question** | What is the 27% measured against: all job cards or only the 260 off-road repairs? Owner: Farah. |
