# Jira Agile Test Case Generator

## Overview
This repository contains a GPT-powered prompt to generate high-quality, structured test cases in CSV format specifically for **Jira Agile**. The output follows QA standards and supports both Persian and English languages, ready for direct import into Jira.

The generator uses a single line of **Settings** and a full **Application Description** to produce test cases including Happy, Negative, Edge, Exceptional, and optionally Security, Usability, and Performance tests.

---

## Input Settings Format

&lt;Assignee&gt;|&lt;Reporter&gt;|&lt;Priority&gt;|&lt;CTF_Start At&gt;|&lt;Language&gt;|&lt;Test Types&gt;


### Field Explanations
- **Assignee:** Name of the person assigned to the test case. Use `-` if empty.
- **Reporter:** Name of the reporter. Use `-` if empty.
- **Priority:** Low / Medium / High / Auto. `Auto` lets GPT assign priority based on test severity.
- **CTF_Start At:** `-`, `today`, or a number indicating days after today (e.g., `12` means today + 12 days). Appears only in step rows.
- **Language:** `'fa'` for Persian, `'en'` for English. If Persian, GPT preserves technical English terms (Login, Button, HR, Excel, Payment, etc.)
- **Test Types:** Comma-separated list of test types: Happy, Negative, Edge, Exceptional, Security, Usability, Performance, or `All`.

---

## Rules and Standards

1. Each test case has its own number (`No`).
2. Each step of the test case repeats the same `No`.
3. `Summary`, `Assignee`, `Priority`, `Reporter` appear only in the first row of each test case.
4. `Data`, `Action`, and `Expected result` are filled for each step starting from the second row.
5. `CTF_Start At` only appears in step rows and must be formatted as `YYYY/MM/DD`.
6. Pre-conditions should be written in the `Data` column with the prefix `پیش‌شرط:` if the language is Persian.
7. Steps must be reproducible, concise, measurable, and clear.
8. Priority assignment when `Auto`:
   - High: Negative, Exceptional, Security-critical tests
   - Medium: Happy, Edge, Functional tests
   - Low: Minor UI/Usability tests
9. Preserve technical English terms when language is Persian.
10. Use `|` as the column separator; output must be directly compatible for Jira import.
11. GPT will not ask any additional questions; all necessary information comes from Settings and Application Description.

---

## Placeholders

- **Settings:** `<Assignee>|<Reporter>|<Priority>|<CTF_Start At>|<Language>|<Test Types>`
- **Application Description:** `<Paste full app description here>`

---

## Instructions

1. Replace placeholders with actual values.
2. Provide a full application description containing all workflows, forms, buttons, messages, and conditions for testing.
3. GPT generates all relevant test cases according to the Settings.
4. The output CSV includes at minimum Happy, Negative, Edge, and Exceptional tests. Security, Usability, and Performance tests are included if requested in Settings.
5. The output is ready for Jira Agile import.

---

## Output Format

No&#124;Summary&#124;Assignee&#124;Priority&#124;Reporter&#124;Data&#124;Action&#124;Expected result&#124;CTF_Start At


- **Step 1 (summary row):** Summary, Assignee, Priority, Reporter filled; Data, Action, Expected result, CTF_Start At empty.
- **Step 2+ (steps):** Data, Action, Expected result, CTF_Start At filled; Summary, Assignee, Priority, Reporter empty.

---

## Notes

- Ensure the application description is clear and includes English terms if they are part of technical names.
- Steps should be concise and measurable.
- Each step must correspond to a single action/result pair.
- GPT will produce output without any further questions.
- Ideal for Agile QA teams using Jira.


