# B3 – Stakeholder Map

## Stakeholder roles

The power-interest grid below uses **high/low power** and **high/low interest**. The placement is a starting assessment and should be confirmed during discovery.

| Stakeholder role | Inside / outside KFL | Power | Interest | Grid position | Reason |
|---|---|---|---|---|---|
| Farah Sheikh – Head of Fleet Operations / sponsor | KFL | High | High | Manage closely | Owns the business outcome, sets fleet priorities and sponsors the project. |
| Depot managers (3) | KFL | High | High | Manage closely | Approve repairs and manage depot operations; Rohan has a different approval practice from Farah's stated policy. |
| Workshop supervisors (9) | KFL | High | High | Manage closely | Create job cards, coordinate repairs, inspect vehicles and are key daily users. |
| Accounts executives (6) | KFL | Medium–high | High | Manage closely | Control invoice matching, vendor records and payment processing. |
| Drivers (520) | KFL | Low individually | High | Keep informed | Report defects and need a simple, reliable way to submit them. |
| Mechanics (40) | KFL | Medium | High | Keep informed / involve closely | Need clear job assignments, repair history and parts information to complete work. |
| Auditors (2) | KFL | Medium–high | Medium | Keep satisfied | Need reliable approval evidence and a complete audit trail. |
| Partner garages (about 25) | Outside KFL | Medium | High | Keep informed / involve closely | Submit estimates, repair vehicles and send invoices; delays affect their willingness to accept KFL work. |
| Tally implementation partner | Outside KFL | High for Tally changes | Medium | Keep satisfied | Controls access to Tally changes and only accepts change requests in April. |
| GPS provider | Outside KFL | Medium | Medium | Keep satisfied | Provides location and odometer data through an API needed for possible integration. |
| Insurer / surveyor | Outside KFL | Medium | Low–medium | Monitor / keep satisfied when needed | Accident repairs require a separate surveyor process that can take weeks. |
| Customers / shippers, including FMCG and pharmaceutical clients | Outside KFL | Medium | Medium | Keep informed | Depend on KFL delivering loads on time; breakdowns can cause service disruption. |

## Two stakeholders most likely to stop or seriously delay the project

**1. Tally implementation partner**

The partner may block or delay Tally integration because it only accepts change requests in April. I would meet them early, confirm the exact data exchange needed, submit a small and clear change request within their window, and agree a fallback such as controlled invoice export/import for the first release. I would not make launch depend on an unconfirmed integration.

**2. Rohan / the depot managers**

Rohan's Nagpur approval practice is different from Farah's general approval policy: he says he approves estimates above ₹10,000, while Farah described a different approval ladder. If the system uses the wrong rule, managers may reject it or work around it. I would run an approval-policy workshop with Farah and all depot managers, document depot-specific limits and exact boundary values, and get written sign-off before configuring the workflow.
