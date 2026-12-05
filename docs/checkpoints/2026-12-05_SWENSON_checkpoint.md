# SWENSON — checkpoint 2026-12-05

## Project
- Repository: `Dmitriy1105/swenson`
- Branch: `main`
- Live site: https://dmitriy1105.github.io/swenson/
- QR destination in use: https://dmitriy1105.github.io/swenson/?utm_source=chatgpt.com
- Last confirmed code commit: `76f2b1cface07b48114c4e38c537a99a12b5d36e`
- Current `index.html` blob SHA observed during checkpoint: `48103ea8bc68f378349eabcf56952c0483cc0e4d`

## Current state

### Overall guide
- Russian-language practical guide for the SWENSON square.
- Metric system is used for working calculations and tables.
- Current subtitle:
  “Кровельные конструкции и лестницы: как измерять углы и размечать пиломатериалы с помощью угольника SWENSON; как выполнять расчёты.”
- Disclaimer states that the guide is not an official Swanson Tool Co. publication, but is based on technical principles from Swanson’s Little Blue Book.
- Main horizontal area switch remains: “Кровля” / “Лестницы”.
- Desktop sidebar navigation is retained.

### Roofing section
- Existing roofing material and calculator remain in place.
- Main practical topics include COMMON, HIP-VAL, JACK, roof cuts, metric reference tables and calculator.
- Earlier agreed notation: `L COMMON`, `L HIP-VAL`, `L JACK`, `α HIP`.
- In navigation, HIP-VAL is labelled in Russian as “Накосные и ендовные стропила”.

### Stairs section
- Stair section is present and is a substantial beginner-oriented guide.
- Topics include terminology, straight-flight geometry, stringer marking, upper/lower stringer details, landings, winders, outdoor steps, stair types, tread construction, number of stringers, clearances/safety, turning stairs and common mistakes.
- Interactive straight-stair calculator is present.
- Calculator inputs: total floor-to-floor rise H, number of risers n, tread depth b.
- Outputs include riser height, number of treads, horizontal run, geometric stringer line length, angles and the three Swanson empirical checks.
- Plain-language explanation of `2h + b`, `h + b`, and `h × b` is included. Explain that `h × b` has units mm² but is an empirical product, not the physical area of a tread.
- The Swanson ranges are historical empirical guidance, not current building-code requirements or proof of safety. Local codes and structural design must be checked separately.

### Stair illustrations
Five original Russian-named PNG files are in `assets/stairs/` and referenced by `index.html`:
1. `лестницы_основные_элементы_и_разметка.png`
2. `порядок_расчёта_лестницы_инфографика.png`
3. `разметка_косоура_угольником.png`
4. `узлы_косоура_точные_резы_и_опирание.png`
5. `площадки_и_забежные_ступени_сравнение_лестниц.png`

### Mobile and print UX
- Mobile navigation menu is added, collapsed by default, and switches its links based on the selected “Кровля” / “Лестницы” area.
- Desktop sidebar remains.
- Print styles are present; navigation and floating top button are hidden for printing.
- Floating “Наверх” button is added. It appears after scrolling approximately 420 px, is positioned in the lower-right corner, and scrolls smoothly to the top.
- Important bug fixed: the button markup was moved before the script so the JavaScript can find it during initialization.
- User explicitly tested the button on their device and confirmed it works.

## Recent commits
- `76f2b1c` — Fix back-to-top initialization order (latest code commit confirmed).
- `84c1d3a` — Initial back-to-top button addition.
- `c3fa74b` — Keep mobile section navigation collapsed by default.
- `ae0d30a` — Mobile guide navigation.
- Earlier commits expanded stairs content, added the five image references and refined the subtitle.

## QR code
- Correct destination is the GitHub Pages site URL above, not the GitHub repository homepage.
- QR artwork has been generated for the Pages URL with the requested caption “Инструкция по применению”.
- Changes to site content/navigation do not require a new QR code as long as the destination URL remains unchanged.

## Verification notes
- Latest `index.html` was fetched from `main` and confirmed to contain both roof and stair sections, all five image references, mobile navigation, stair calculator and back-to-top button.
- The five referenced PNG paths were previously checked against the repository tree and confirmed present.
- User confirmed the back-to-top button works after the initialization-order fix.
- Do not claim full cross-device/browser QA beyond the checks above.

## Next session — suggested order
1. Re-fetch the latest `main` state before editing; do not assume the checkpoint SHA is still current.
2. Continue with low-risk usability improvements only; preserve the existing roofing content, stair content, navigation, calculator and QR destination.
3. Candidate improvements discussed but not yet implemented:
   - illustrated glossary of roofing/stair terms;
   - concise step-by-step practical marking examples;
   - small mm/inch conversion reference (working calculations remain metric);
   - cleaner printout of an individual calculation;
   - current-section highlighting and modest navigation refinements.
4. Avoid adding accounts, registration, many calculators or complex design features without a clear need.
5. Recheck mobile navigation and the “Наверх” button after any CSS/JS edits.

## Working rules
- Make small, isolated changes and commit them separately.
- Fetch current files before every edit and use the current blob SHA.
- Verify updated HTML and asset paths after each commit.
- Preserve the existing site architecture and do not replace working roofing/stair sections with placeholders.
