# Vaccination Policy Analysis Using CDC VAERS Data

Course final project by Manohar Nachu. Interactive pages for the four audiences of Meridian Regional Medical Center (a fictional hospital), built from the CDC WONDER VAERS export (1,940,254 reports, data processed October 30, 2026).

| File | Audience | Page |
|---|---|---|
| `staff.html` | Healthcare workers | VAERS Quick Lookup |
| `public.html` | Patients and families (English/Spanish) | Vaccine Safety Reports |
| `analyst.html` | Analysts at other hospitals | VAERS Analyst Workbook (`analyst-data.json` holds the 2,826 cleaned rows) |

A VAERS report shows that something happened after vaccination, not that the vaccine caused it.

## Adding the feedback form links

Open `config.js`, click the pencil icon, paste each form's share link between the quotes, and click **Commit changes**. The pages pick up the links within a minute or two.

### Staff form: "Did this page help?"
1. Did this page answer the family's question? (Yes / Partly / No)
2. What was missing? (optional; no patient names or details)
3. Which vaccine did you look up? (optional)

### Public form: "Was this page helpful? / ¿Fue útil esta página?"
1. Was this page easy to understand? / ¿Fue fácil de entender esta página? (Yes / No · Sí / No)
2. What was confusing? / ¿Qué fue confuso? (optional; no personal health information)
3. Language you read / Idioma (English / Español)

### Analyst form: "Workbook feedback"
Questions 1–10 are the System Usability Scale (Brooke, 1996), each rated 1 (strongly disagree) to 5 (strongly agree):
1. I think that I would like to use this workbook frequently.
2. I found the workbook unnecessarily complex.
3. I thought the workbook was easy to use.
4. I think that I would need the support of a technical person to be able to use this workbook.
5. I found the various functions in this workbook were well integrated.
6. I thought there was too much inconsistency in this workbook.
7. I would imagine that most people would learn to use this workbook very quickly.
8. I found the workbook very cumbersome to use.
9. I felt very confident using the workbook.
10. I needed to learn a lot of things before I could get going with this workbook.
11. In one sentence, what is the main limitation of these data?
12. Report an issue or a mismatch you found when reproducing a chart (optional).
