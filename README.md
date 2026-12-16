# JanSathi (demo prototype)

A mobile-first, single-file web app that helps people find public welfare schemes by speaking or typing in **Odia, Bengali, Hindi or English**. No build step, no dependencies, no backend.

## Run

Speech recognition needs a secure context, so use `localhost` rather than opening the file directly:

```bash
cd <folder containing index.html>
python3 -m http.server 8000
# open http://localhost:8000 in Chrome or Edge (Android or desktop)
```

Any static host (GitHub Pages, Netlify, etc.) over HTTPS also works.

## Demo journey

1. Choose **ଓଡ଼ିଆ** (or any language).
2. Tap **Speak** and say you are a farmer looking for support (or tap/type an answer).
3. Answer the state and age questions (one at a time, by voice, tap or text).
4. Review the result cards: who it may help, "why this may fit you", eligibility, benefit, checklist, source link, uncertainty note.
5. Tap **Listen to summary**, tick checklist items, **Start over** or **Change language**.

The language selector stays visible in the header throughout.

## Project layout

- `index.html` contains everything:
  - `T`: interface text for en/hi/bn/or (edit or add languages here).
  - `SCH`: the **demo scheme data**, one object per scheme (name and "who" per language; eligibility, benefit and steps in English, with a source URL).
  - `KW`: keyword lists used to understand typed or spoken answers.

## Demo data note

The three schemes (PM-KISAN, Ayushman Bharat PM-JAY, e-Shram) are **short sample summaries written from general knowledge. They are not verified, not live, and may be out of date.** Amounts, eligibility rules, exclusions and application steps differ by state and change over time. Every card is tagged DEMO and links to the official site.

Scheme names and the "who it may help" line are localized. **Eligibility, benefit and step text is English only** in this prototype, and the app says so when another language is selected. Odia/Bengali/Hindi translations should be added only after the English source text is verified.

## Browser speech limitations

- **Speech recognition** (`SpeechRecognition`) works mainly in Chrome/Edge; it is limited or absent in Firefox and some Safari versions. It usually sends audio to a cloud service. Support for **Odia (or-IN)** and **Bengali (bn-IN)** is inconsistent; Hindi and Indian English are most reliable.
- **Speech synthesis** depends on voices installed on the device. If no voice exists for the chosen language, the app says so and shows text only; it never silently switches to another language.
- If voice fails, tap an option chip or type. Everything works without voice.

## Privacy and safety behavior

- No accounts, no storage, no network calls, no analytics. Answers live in memory and disappear on refresh.
- The app never asks for Aadhaar, bank details or passwords, and refuses long digit strings typed into the answer box.
- It never claims eligibility or that anything was submitted, and performs no external actions. A future "apply" step must show the user a review-and-confirm screen first.
- Requests outside the demo list get a plain "no match" message and a link to the official myScheme portal.

## Before using real scheme information

1. Replace `SCH` with data from official sources (ministry or state portals, gazette notifications, or an official myScheme export) and record the source and last-verified date per record.
2. Have subject experts confirm eligibility rules, exclusions, amounts, documents and steps, including **state-specific variations** (for example Odisha and West Bengal run their own schemes alongside central ones).
3. Have native speakers review all translations, especially legal and eligibility wording; add translated eligibility/steps.
4. Re-test speech recognition and synthesis for each target language on real low-end Android devices and your intended browsers.
5. Add a data-freshness process and a way for users to report wrong information.
6. Complete a privacy and accessibility review (screen readers, large text, low connectivity) before any public launch.


Author- Debasmita Bose
