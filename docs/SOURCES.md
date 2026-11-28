# Sources, read 2026-11-28

| Fact on the page | Source | How verified |
|---|---|---|
| SAMHSA 800-662-4357 (HELP), TTY 800-487-4889, free, confidential, 24/7/365, English and Spanish | https://www.samhsa.gov/find-help/helplines/national-helpline | curl 200, page text contains the numbers and wording |
| FindTreatment.gov link | https://findtreatment.gov/ | curl 200; SAMHSA's page links to it (the site itself is script-driven, so we only link it) |
| 988 call, text, 24/7, text and chat in Spanish | https://988lifeline.org/ and /es/inicio/ | curl 200; page says dial or text 988 and 24/7/365. The page does not say "press 2", so we do not either |
| First 2 or 3 results may be paid ads; do not assume a number in results is legitimate; go to the organization's own site | FTC consumer alert, 2025-06 | curl 200 with a browser Accept header (404 without it) and text contains all three tips |
| Callers demand electronic payment for bond; "bond payments are set in court and must be made in person" | KJZZ, 2026-01-14 | curl 200, text read with the fetch tool |
| Bond and Fine room at Fourth Avenue Jail; exact amount only; accepted payment types; SIMS 602-876-0322; immigration or other holds | https://www.mcso.org/InmateInfo/InformationforFamilies (and /InformationforFamiliesEspanol) | curl 200, text contains each item |
| Find an Inmate link | https://www.mcso.org/InmateInfo | curl 200 |
| ReportFraud.ftc.gov | https://reportfraud.ftc.gov/ | curl 200 |
| AHCCCS sober living fraud page | https://azahcccs.gov/soberlivingfraud | curl 200 |

Not verified yet: the link to the sister site https://brianallengit.github.io/verifica-vivienda-sobria-az/ returns 404 until that site is shipped.
Our own words, labeled as ours on the page: the 3 questions to ask a helpline.
