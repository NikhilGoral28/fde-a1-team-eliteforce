# B5 – Users and Sizing

## 1. Personas

### Persona 1: Driver

- **Name:** Amit Patil (example persona)
- **Depot:** Nashik
- **What he does:** Drives KFL trucks and reports vehicle defects to the depot. If a problem happens on the road, he calls the depot or sends photos through WhatsApp.
- **How often:** He may report a defect whenever one occurs. Across KFL, drivers submit many reports, with almost half of defect slips arriving between 7 a.m. and 10 a.m.
- **What he wants:** A quick and simple way to report a problem, attach a photo, identify the truck and receive confirmation. It should also work in weak-network areas, if offline reporting is confirmed as a requirement.

### Persona 2: Workshop Supervisor

- **Name:** Sunita Jadhav (example persona)
- **Depot:** Nashik
- **What she does:** Receives defect reports, opens job cards, inspects trucks, assigns mechanics or garages, follows repair progress and checks the truck before release.
- **How often:** Daily. KFL has 9 workshop supervisors across 3 depots and handles about 1,100 job cards per month.
- **What she wants:** One place to see new defects, open job cards, previous repairs, estimates, approvals, parts needs and expected completion dates. She wants fewer paper registers and fewer repeated phone calls.

## 2. Calculations

### (a) Total named users

Drivers = 520  
Mechanics = 40  
Workshop supervisors = 9  
Depot managers = 3  
Accounts executives = 6  
Auditors = 2  
Partner garages = 25  
Farah = 1  

Total named users = 520 + 40 + 9 + 3 + 6 + 2 + 25 + 1  
**Total named users = 606**

This assumes one login for each partner garage, as stated in the case.

### (b) Job cards per working day

Working days per month = 26  

Normal job cards per working day = 1,100 ÷ 26  
**= 42.3, approximately 42 job cards per working day**

Monsoon job cards per month = 1,100 × 1.5  
**= 1,650 job cards per month**

Monsoon job cards per working day = 1,650 ÷ 26  
**= 63.5, approximately 63–64 job cards per working day**

### (c) Garage invoices per accounts person per day in the first 5 days of a monsoon month

Garage job cards in a normal month = 1,100 × 40%  
= 440  

Garage job cards in a monsoon month = 1,650 × 40%  
= 660  

Assumed garage invoices in a monsoon month = 660  
Invoices arriving in the first 5 days = 660 × 60%  
= 396  

Invoices per accounts person per day = 396 ÷ 6 accounts people ÷ 5 days  
**= 13.2, approximately 13 invoices per accounts person per day**

**Assumption:** one garage job card creates one invoice. This is only an estimate; actual invoice batching or multiple invoices for one job may change the number.

### (d) Truck-days lost to VOR, revenue lost, and potential monthly saving

Major off-road repair cases per month = 260  
Average VOR per case = 4.5 days  

Truck-days lost per month = 260 × 4.5  
**= 1,170 truck-days**

Estimated revenue lost per truck per day = ₹18,000  

Estimated revenue exposure per month = 1,170 × ₹18,000  
= ₹21,060,000  
**= ₹2.106 crore per month**

Farah's VOR target = less than 2 days. For this estimate, use 2 days as the target level.

Truck-days at 2 days per repair case = 260 × 2  
= 520 truck-days  

Truck-days potentially recovered = 1,170 − 520  
= 650 truck-days  

Potential monthly revenue recovered = 650 × ₹18,000  
**= ₹11,700,000 = ₹1.17 crore per month**

These figures are estimates based on 260 repair cases, not necessarily 260 unique trucks. The ₹18,000 daily figure should also be confirmed by Accounts. The saving is potential revenue recovery, not guaranteed profit.

### (e) Job cards per month in next year's monsoon after 150 electric trucks are added

Current fleet = 420 trucks  
New electric trucks = 150  
Future fleet = 420 + 150  
= 570 trucks  

Current monsoon job cards = 1,650 per month  

Assuming job cards increase in direct proportion to fleet size:

Future monsoon job cards = 1,650 × (570 ÷ 420)  
= 1,650 × 1.357  
**= approximately 2,239 job cards per month**

**Assumption:** the 150 new electric trucks create job cards at the same average rate as the current fleet. This may be wrong because electric trucks have different maintenance needs, may have fewer or different types of mechanical repairs, and will be based in Goa where KFL does not yet have EV maintenance skills.

## 3. Concurrency estimate

**Estimated peak: about 100 users online at the same time (assumption).**

A possible busy-period estimate is:

- 50 drivers (roughly 10% of 520)
- 20 mechanics
- 9 workshop supervisors
- 3 depot managers
- 6 accounts users
- 10 garage users
- 1 Farah
- 1 auditor

Total = 50 + 20 + 9 + 3 + 6 + 10 + 1 + 1  
**= 100 concurrent users (assumption)**

This is not a measured figure. I would check it by collecting login and activity data during the 7–10 a.m. peak, observing a monsoon-like busy period if possible, and asking each depot how many drivers, mechanics and garages normally use the system together. The system should then be load-tested above the measured peak to leave room for growth.
