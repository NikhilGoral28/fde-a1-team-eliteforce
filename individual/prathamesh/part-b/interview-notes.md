# B2 - Interview Notes

After going through the interviews with Farah, Rohan and Neha, along with the Nashik workshop observation, I identified the following business problems and goals.

## Pain Points

| Pain Point | Who Feels It | How Often / How Much | Exact Quote | Source |
|---|---|---|---|---|
| Trucks remain off road for too long. | Fleet operations | Average 4.5 days per major repair (Farah) | "On average a truck that comes in for a major repair is off road four and a half days." | Farah |
| Loss of revenue due to unavailable trucks. | KFL | Approximately ₹18,000 per truck per day (Farah) | "Roughly ₹18,000 of lost revenue per truck per day." | Farah |
| Previous repair history is difficult to access. | Supervisors and mechanics | Repeat repairs account for 27% (Farah). | "Nobody can see the history." | Farah |
| Estimates take too long to get approved. | Supervisors and partner garages | One or two days (Farah) | "Estimates sit for a day or two with the depot managers because they're out in the yard." | Farah |
| Garage invoices do not match approved estimates. | Accounts and partner garages | Approximately 30% (Farah) | "Accounts says about 30% of garage invoices don't match the approved estimate: extra parts, different labour." | Farah |
| Garages receive payments late. | Partner garages | Two garages stopped accepting trucks (Farah). | "Garages get paid late, and two good garages in Nagpur have stopped taking our trucks." | Farah |
| Trucks miss their servicing schedules. | Workshop supervisors | 35% of trucks were overdue last month (Farah). | "Last month 35% of trucks were overdue for service." | Farah |
| Different approval limits at Nagpur. | Supervisors and depot manager | ₹10,000 (Rohan) instead of the stated ₹25,000 limit (Farah). | "At Nagpur I approve every estimate above ₹10,000 myself." | Rohan |
| Poor mobile network on highways. | Drivers | One hour at a stretch (Rohan) | "On the Nagpur–Raipur highway there's no mobile network for an hour at a stretch." | Rohan |
| Duplicate vendor records in Tally. | Accounts | Approximately 12% (Neha) | "I think about 12% of our vendor records are duplicates." | Neha |
| High invoice workload at the start of the month. | Accounts | Around 60% of invoices in the first five days (Neha). | "About 60% of garage invoices arrive in the first five days of the month, because garages bill monthly." | Neha |
| Resolving held invoices takes too long. | Accounts and garages | Around nine days (Neha) | "It takes about nine days to clear a held invoice." | Neha |
| Repair approvals are not always recorded before work starts. | Internal auditors | 15% of garage repairs identified last year (Neha). | "Audit asked last year why 15% of garage repairs had no approval recorded before the work started." | Neha |
| Drivers have to wait to submit defect slips. | Drivers | One observed wait of 25 minutes (shadowing). | "One driver waited 25 minutes to hand in a defect slip because the supervisor was on the phone with a garage." | Shadowing |

## Business Goals

| Goal | Current KPI | Target | Source |
|---|---|---|---|
| Reduce vehicle downtime. | 4.5 days (Farah) | Under two days (Farah) | Farah |
| Reduce repeat repairs. | 27% (Farah) | 10% (Farah) | Farah |
| Reduce overdue servicing. | 35% (Farah) | Under 5% (Farah) | Farah |

## What Was Asked For and the Actual Need

| Requested Feature | Actual Business Need |
|---|---|
| Driver application for uploading breakdown photos | Drivers need a better way to report faults without depending completely on calls, WhatsApp and paper defect slips. |
| Dashboard showing trucks on a map | Farah needs visibility into which trucks are off road so that delayed repairs can be identified and prioritized. |
| Service due-date tracking (request given in B1) | Supervisors need to keep track of upcoming and overdue servicing instead of depending on separate Excel sheets. |

## Additional Observations

- There is a difference between Farah's approval policy and Rohan's actual approval practice at Nagpur.
- Accounts follows zero invoice tolerance (Neha), while garages expect 10% tolerance (Neha).
- Repair history is maintained separately at each depot, making it difficult to identify repeat faults.
- The reliability of the GPS API needs to be checked.
- Maintenance requirements for electric trucks are not yet clear.

These points need further discussion with the respective stakeholders before finalizing the requirements.