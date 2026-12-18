# BesideYou

BesideYou is a free, private browser tool for people living with cancer and for the carers helping them day to day.

It runs entirely in the browser. There is no server, no account, no tracking, and no external database.

## What this is

BesideYou is a practical companion for notes, appointments, medication lists, symptom logs, gentle check-ins, and carer handoffs.

It is not medical advice, diagnosis, treatment, therapy, crisis care, emergency support, or a replacement for a clinical record. Bring important symptoms and decisions to your care team.

## Who it helps

- a patient trying to keep track of questions and symptoms;
- a carer handing over useful notes to another carer;
- a family member who wants calmer appointment preparation;
- a community contributor who wants to adapt support resources for a local region.

## What you can do now

- log symptoms and notes;
- keep medication questions in one place;
- prepare for an appointment;
- save a good moment for a hard day;
- write a private journal note;
- make a carer handoff;
- export an encrypted backup file.

## Privacy

Your data lives in your browser local storage. You can export an encrypted `.besideyou` backup and import it on another device. The backup uses a passphrase you choose. If you clear browser data without a backup, the local data is gone.

Do not enter emergency information that someone else must receive automatically. BesideYou does not monitor you, alert anyone, or contact services.

## Safety

If you or someone nearby is in immediate danger, call your local emergency number now.

Australia:

- Emergency: 000
- Lifeline: 13 11 14
- Cancer Council: 13 11 20
- Beyond Blue: 1300 22 4636

For other countries, use local emergency services or a local crisis line. A public directory is available at `findahelpline.com`.

## Run locally

```bash
git clone https://github.com/Almost-Magic/beside-you.git
cd beside-you
```

Open `index.html` in a browser. There is no build step.

## Public demo

Public GitHub Pages evidence was checked unauthenticated on 2026-07-04:

- `https://almost-magic.github.io/beside-you/`

This confirms a reachable page, not release readiness. Review medical wording, regional resource accuracy, privacy behaviour, browser QA, and export/import proof before public promotion.

## Architecture

```text
index.html    all screens and modals
style.css     dark/light theme and responsive styles
data.js       glossary, resources, and crisis numbers
app.js        state, rendering, export/import, and encryption
```

## Contributing

Good first issues:

- check regional support numbers for a specific country;
- add clear tests or manual QA notes for encrypted export/import;
- improve glossary wording with clinician review;
- add accessibility checks for keyboard navigation and mobile layout;
- create a short contributor guide for local resource updates.

## Licence

BesideYou is **source-available for non-commercial use**. It is not an OSI open-source licence, because commercial use is not permitted.

- **Software** (HTML, CSS, JavaScript and configuration): [PolyForm Noncommercial License 1.0.0](LICENSE). Free to use, change and share for any non-commercial purpose, including personal use and use by charitable, educational, public health, and government organisations.
- **Content** (the glossary, resource descriptions, crisis-line descriptions and reflective phrases in `data.js`, and the written guides in this repository): [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE-CONTENT](LICENSE-CONTENT). Names, phone numbers and links of third-party support organisations belong to those organisations.

Commercial use of either needs a separate written licence from Almost Magic Tech Lab.

### Earlier versions

Versions of BesideYou published up to and including commit `e0096d3` were released under the MIT License. MIT grants already made for those versions cannot be withdrawn, so anyone who received those versions keeps their MIT rights to them. From this change onward, new versions are offered under the terms above.
