# ChargeCase Ireland

A free, source-linked companion for Irish home EV drivers. It helps organize charging history and prepare a clear service conversation; it does not diagnose equipment faults.

## Current modules

- [Session log](./index.html): local session records, average-power chart, issue flags, CSV/JSON backup and printable service report.
- [Charge planner](./planner.html): ideal charge-time estimate, cost using owner-entered tariffs, and solar/grid energy split.
- [Issue guide](./issue-guide.html): evidence checklists for slow/interrupted charging, warnings and breaker/RCD trips.
- [One-week project scope](./ONE-WEEK-PROJECT.md): zero-cost delivery plan.

## Cost and privacy

No paid APIs, account system, analytics, ads, affiliate code or payment processing. The app's session records are stored in the user's browser local storage. Prices and equipment limits are entered by the user. Nothing is sent to a server.

Cloudflare Pages is the intended free static host for a future public release, using static assets only. GitHub's Pages policy says the service is not intended for online businesses or SaaS, so it is not the planned home if the project later earns money. No website is live yet.

## Safety and scope

ChargeCase organizes observations; it does not diagnose vehicle, charger or wiring faults. If a breaker/RCD trips during charging, stop using that charging setup and contact an appropriate qualified professional. Do not follow web advice to open equipment, modify wiring or repeatedly reset protection devices.

The session average is energy added (kWh) / duration (hours). It is not instantaneous charger output and does not account for conversion losses. The time planner is idealized; the cost and solar tools use owner-entered values and omit other bill terms.

## Official sources

- SEAI, EV charging: https://www.seai.ie/plan-your-energy-journey/for-your-home/electric-vehicles/about-evs/ev-charging
- SEAI, home charger guidance: https://www.seai.ie/grants/electric-vehicle-grants/electric-vehicle-charging/electric-vehicle-home-charger-grant
- Hyundai INSTER technical guide: https://dmassets.hyundai.com/is/content/hyundaiautoever/INSTER_Tech_and_Spec_Guidepdf
- Hyundai owner manual, charging warnings: https://ownersmanual.hyundai.com/full_webhelp/AXEV/2026/en_UK/topic_kx2_55q_t5b.html

Sources checked 6 December 2026. Confirm the current manual for your exact vehicle and charger. No income is promised; the first release stays free while demand is tested.
