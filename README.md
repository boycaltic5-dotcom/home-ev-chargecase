# ChargeCase - Home EV Charge Log

A free, browser-only tool for recording home EV charging sessions and preparing an evidence summary for a dealer, charger provider or electrician.

## Features
- Add, edit and delete charge sessions.
- Calculate session average power from energy added and elapsed time.
- View an at-a-glance chart and history summary.
- Mark interruption, breaker/RCD trip, warning and unusually slow charging events.
- Export CSV or a JSON backup; import a JSON backup.
- Create a printable service report draft.
- Store records in browser local storage. No account, external API or server-side record storage.

## Run
Open `index.html` in a current desktop or mobile browser. The app is standalone and has no external dependencies.

## Safety and scope
ChargeCase organizes observations; it does not diagnose vehicle, charger or wiring faults. A trip of a breaker/RCD is a reason to stop using that charging setup and contact an appropriate qualified professional. Do not use the report as a substitute for advice from the vehicle manufacturer, charger provider or a Safe Electric Registered Electrical Contractor.

The calculated value is the whole-session average `energy added (kWh) / duration (hours)`. It is not instantaneous charger output and does not account for energy conversion losses.

## Official reading
- SEAI, EV charging: https://www.seai.ie/plan-your-energy-journey/for-your-home/electric-vehicles/about-evs/ev-charging
- SEAI, home charger guidance: https://www.seai.ie/grants/electric-vehicle-grants/electric-vehicle-charging/electric-vehicle-home-charger-grant
- Hyundai INSTER technical data: https://www.hyundai.com/eu/en/models/inster/technical-data-downloads.html
- Hyundai owner manual, charging warnings: https://ownersmanual.hyundai.com/full_webhelp/AXEV/2026/en_UK/topic_kx2_55q_t5b.html

No sponsorship or affiliate links are included. The initial version remains free while demand is being tested.

