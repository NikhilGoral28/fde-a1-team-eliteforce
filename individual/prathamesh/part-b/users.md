# B5 - Users and Sizing

## User Personas

The following personas are representative examples based on the roles described in the case. Their names and individual working habits are assumptions.

### Persona 1 – Driver

| Attribute | Details |
|---|---|
| Name | Suresh Patil |
| Depot | Nagpur |
| Responsibilities | Transport customer loads, identify vehicle faults and report defects. |
| Frequency | Drives on assigned working days and reports defects whenever problems occur (assumption). |
| Problems | Paper defect slips, waiting for supervisors and poor network connectivity on highways. |
| Expectations | A simple way to report vehicle faults, share photos and submit reports even when network connectivity is poor. |

### Persona 2 – Workshop Supervisor

| Attribute | Details |
|---|---|
| Name | Mahesh Shinde |
| Depot | Nashik |
| Responsibilities | Open job cards, coordinate repairs, obtain estimates, manage approvals and release trucks. |
| Frequency | Handles repair activities during working days, particularly during the morning peak (assumption). |
| Problems | Paper registers, unavailable repair history, delayed approvals and repeated follow-ups with garages. |
| Expectations | Easily accessible repair history, better tracking of pending repairs and faster estimate approvals. |

The persona assumptions can be checked through interviews with actual drivers and workshop supervisors.

## A. Total Number of Named Users

| User Role | Count |
|---|---:|
| Drivers | 520 (Farah) |
| Mechanics | 40 (Farah) |
| Workshop supervisors | 9 (Farah) |
| Depot managers | 3 (Farah) |
| Accounts employees | 6 (Farah) |
| Internal auditors | 2 (Farah) |
| Partner garage users | Approximately 25 (Farah; assumption) |
| Farah | 1 (Farah) |

Internal users = 520 + 40 + 9 + 3 + 6 + 2 + 1 (Farah)

Internal users = 581 (calculation)

External users = 25 (Farah), assuming one login per garage.

Total users = 581 + 25

**Total named users = approximately 606 (calculation)**

Assumption: Each partner garage will have one login. This needs to be confirmed with Farah and the garages.

## B. Job Cards per Working Day

### Normal Month

Monthly job cards = 1,100 (Farah)

Working days = 26 (company fact sheet)

Job cards per day = 1,100 ÷ 26

= 42.31 (calculation)

**Normal workload = approximately 42 job cards per day (calculation).**

### Monsoon Month

Increase in job cards = 50% (Farah)

Monthly job cards = 1,100 × 1.5

= 1,650 (calculation)

Daily job cards = 1,650 ÷ 26

= 63.46 (calculation)

**Monsoon workload = approximately 63–64 job cards per day (calculation).**

## C. Garage Invoices per Accounts Person per Day

Monsoon monthly job cards = 1,650 (calculation)

Job cards sent to garages = 40% (Farah)

Garage job cards = 1,650 × 0.40

= 660 (calculation)

Invoices received during the first five days = 60% (Neha)

Invoices in the first five days = 660 × 0.60

= 396 (calculation)

Invoices per day = 396 ÷ 5

= 79.2 (calculation)

Accounts employees = 6 (Farah)

Invoices per accounts person per day = 79.2 ÷ 6

**= 13.2 invoices per person per day (calculation).**

Assumption: Every garage job card generates one invoice, monthly invoice volume follows monthly repair volume, and the workload is distributed equally among accounts employees.

These assumptions can be checked using actual invoice records in Tally.

## D. VOR and Revenue Loss

### Current Truck-Days Lost

Monthly repairs causing VOR = 260 (Farah)

Average VOR = 4.5 days (Farah)

Truck-days lost = 260 × 4.5

**= 1,170 truck-days per month (calculation).**

### Current Revenue Loss

Revenue lost per truck per day = ₹18,000 (Farah)

Monthly revenue loss = 1,170 × 18,000

**= ₹2,10,60,000 per month (calculation).**

### Potential Monthly Saving

Farah wants average VOR to be under two days (Farah). For calculation purposes, I am considering two days as a conservative benchmark (assumption).

New truck-days lost = 260 × 2

= 520 (calculation)

New estimated revenue loss = 520 × 18,000

= ₹93,60,000 (calculation)

Recovered truck-days = 1,170 − 520

= 650 (calculation)

Potential monthly revenue recovered = ₹2,10,60,000 − ₹93,60,000

**= ₹1,17,00,000 (calculation).**

If VOR reduces to under two days, KFL could potentially recover more than ₹1.17 crore in monthly revenue (calculation), provided repair volume, revenue per day and freight demand remain unchanged.

This is an estimated revenue recovery, not guaranteed profit. The actual revenue figure should be confirmed with accounts.

## E. Future Monsoon Workload After Electric Truck Expansion

Existing fleet = 420 trucks (company fact sheet)

Additional electric trucks = 150 (Farah)

Future fleet = 420 + 150

= 570 trucks (calculation)

Current normal monthly job cards = 1,100 (Farah)

Projected normal monthly job cards = 1,100 × (570 ÷ 420)

= 1,492.86 (calculation)

Monsoon increase = 50% (Farah)

Projected future monsoon job cards = 1,492.86 × 1.5

= 2,239.29 (calculation)

**Expected future monsoon workload = approximately 2,239 job cards per month (calculation).**

Assumption: All electric trucks will be operational by the next monsoon and will require repairs at the same average rate as existing trucks.

This assumption might be wrong because electric trucks have different components, battery-related problems and maintenance requirements.

We can verify this by checking manufacturer maintenance schedules and collecting actual maintenance records after electric trucks are introduced.

## Concurrency Estimate

The system has approximately 606 named users (calculation), but all of them will not be using it at the same time.

I have considered the morning reporting peak, monsoon workload and accounting workload while estimating simultaneous users.

| User Role | Estimated Concurrent Users |
|---|---:|
| Drivers | 20 (assumption) |
| Mechanics | 10 (assumption) |
| Workshop supervisors | 9 (assumption) |
| Depot managers | 3 (assumption) |
| Accounts employees | 6 (assumption) |
| Internal auditors | 2 (assumption) |
| Garage users | 5 (assumption) |
| Farah | 1 (assumption) |

Total estimated concurrent users = 20 + 10 + 9 + 3 + 6 + 2 + 5 + 1

**Estimated peak concurrency = 56 users (assumption; calculation).**

I have assumed that supervisors, managers and accounts employees may all be active during a combined peak period, while only a portion of drivers, mechanics and garages will use the system simultaneously.

The morning peak is between 7 AM and 10 AM (Farah), monsoon job cards increase by 50% (Farah), and around 60% of invoices arrive in the first five days (Neha).

To verify this estimate, I would conduct a pilot, monitor the number of active sessions during peak hours and update the estimate based on actual usage.