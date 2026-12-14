# B5. Users and Sizing

## 1. User Personas

| Attribute | Driver | Workshop Supervisor |
|---|---|---|
| Name | Amit Patil | Suresh Shinde |
| Depot | Nashik | Nagpur |
| Responsibility | Drive trucks and report defects. | Manage job cards, approvals and repairs. |
| Frequency | Whenever a defect occurs. | Daily. |
| Expectation | Report defects quickly without unnecessary waiting. | Track repairs, access repair history and reduce downtime. |

Persona names are fictional (assumption).

## 2. Calculations

### A. Total Named Users

Drivers = 520 (Farah)

Mechanics = 40 (Farah)

Workshop supervisors = 9 (Farah)

Depot managers = 3 (Farah)

Accounts staff = 6 (Farah)

Internal auditors = 2 (Farah)

Partner garage logins = 25 (Farah; assumption: one login per garage)

Farah = 1

Total = 520 + 40 + 9 + 3 + 6 + 2 + 25 + 1

Total = 606 users (calculation)

### B. Job Cards per Working Day

Monthly job cards = 1,100 (Farah)

Working days = 26 (case fact sheet)

Normal daily job cards = 1,100 / 26 = 42.31

Monsoon monthly job cards = 1,100 × 1.5 = 1,650

Monsoon daily job cards = 1,650 / 26 = 63.46

Approximately 42 normally and 63 during monsoon (calculation).

### C. Garage Invoices per Accounts Person

Monsoon job cards = 1,650 (calculation)

Garage job cards = 1,650 × 40% = 660 (Farah; calculation)

Invoices in first 5 days = 660 × 60% = 396 (Neha; calculation)

Invoices per day = 396 / 5 = 79.2

Invoices per accounts person = 79.2 / 6 = 13.2

Approximately 13–14 invoices per person per day.

Assumption: Each garage job card generates one invoice, and the workload is distributed equally.

### D. VOR and Revenue Loss

Off-road repairs per month = 260 (Farah)

Average VOR = 4.5 days (Farah)

Truck-days lost = 260 × 4.5 = 1,170 days

Monthly revenue lost = 1,170 × ₹18,000

Monthly revenue lost = ₹2,10,60,000

Truck-days lost at 2-day VOR = 260 × 2 = 520

Truck-days recovered = 1,170 - 520 = 650

Potential monthly revenue recovered = 650 × ₹18,000

Potential monthly revenue recovered = ₹1,17,00,000 (calculation)

This uses 2 days as the benchmark, although Farah's target is under 2 days. The recovered amount represents potential revenue, not profit.

### E. Next Year's Monsoon Job Cards

Current fleet = 420 trucks (case fact sheet)

Additional electric trucks = 150 (Farah)

Future fleet = 420 + 150 = 570 trucks

Monthly job cards per truck = 1,100 / 420

Future monsoon job cards = (1,100 / 420) × 570 × 1.5

Expected job cards = Approximately 2,239 per month (calculation)

Assumption: Electric trucks generate job cards at the same rate as existing trucks. This may be inaccurate because electric trucks have different maintenance and repair requirements.

## 3. Concurrency

Assume 20% of named users are online simultaneously, particularly during morning peak hours.

Concurrent users = 606 × 20% = 121.2

Estimated peak concurrency = 122 users (assumption; rounded up).

I would validate this estimate using depot activity patterns, pilot usage data and system access logs.
