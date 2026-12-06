# Cognitive test battery

A browser-based battery of 18 classic cognitive tests (attention, memory, reaction time, planning and decision-making), with a data dashboard.

## Files

- `cognitive_battery.html`: the battery. Open it in Chrome, Edge, Firefox or Safari on a laptop or desktop computer with a keyboard (and a mouse if possible). It works offline.
- `battery_dashboard.html`: the results dashboard. Open it and load one or more data files saved by the battery.

## Data

Nothing is uploaded. Each session saves one data file (`CTB_<participant>_<session>.csv`) to the computer's Downloads folder. The file holds every trial plus session details, eligibility result (eligible yes/no only), questionnaire answers and researcher notes.

Do not add participant data files to this repository.

## Starting a session

- **Short demo** (about 30 min) and **Long demo** (about 106 min) start straight away.
- **Advanced** opens the researcher setup: participant ID, tests and their order (including Latin square counterbalancing), breaks, eligibility screen (on by default), questionnaire and pointing device. A participant who is not eligible sees a polite thank-you screen and the session ends.

Press Shift+Esc during a session to stop it early; the data collected so far is still saved. Esc on its own only leaves full screen: the session carries on.
