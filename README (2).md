# Sunrise 48-Hour AI Challenge

**Where can AI help a hospital, and where can it embarrass us? An evidence-based answer to the CEO.**

Assessment 1 activity for *Prompt Engineering, AI & ML*, MBA Healthcare, Chitkara Business School (9 December 2026).

> Sunrise Multispeciality Hospital and everyone in the case are fictional. All numbers are fictional and simplified for the exercise. No real patient names or details were entered into any AI tool.

---

## About this project

It is the third day of a Management Trainee's job at Sunrise Multispeciality Hospital, a 250-bed private hospital in Ludhiana. CEO Dr. Kavita Bedi gives the trainee 48 hours to test AI on four real problems and report back with proof, not hype. One board director says the competitor uses AI everywhere. Another says AI is dangerous because ChatGPT once gave him a study that does not exist.

This repository holds the full record of that work: every prompt tried, every AI answer, every mistake caught, and a final recommendation to the CEO.

## The four missions

| Mission | Skill tested | Question | Result |
|---|---|---|---|
| **1. The trust test** | Comparing AI tools | Can we trust AI to give real, published studies? | ChatGPT, Claude and Gemini were asked for two Indian dialysis studies. Scores were 3, 4 and 3 out of 5 (average 3.3). Claude was the most open about what it had not checked. ChatGPT's second citation changed between answers, and Gemini gave no DOI or PMID for its claims. |
| **2. The patient letter** | Zero-shot prompting | Can AI write clear fasting instructions for patients? | A lazy prompt averaged **2.8 / 5**. A strong Role-Task-Context-Format-Constraints prompt averaged **4.6 / 5**. The task did not change, only the context did. |
| **3. The complaint pile** | Few-shot prompting | Can AI sort patient complaints into five categories? | Zero-shot: 9 of 10 clear (90.0%). With 3 solved examples: 3 of 3. Combined: 12 of 13 (92.3%). Complaint #9 (a 7-hour cashless approval delay) confused the AI: Waiting time or Billing. |
| **4. The dialysis decision** | Chain-of-thought | Should Sunrise open a 10-machine dialysis unit? | **Go with conditions.** See the numbers below. |

## Mission 4 in numbers

Data pack: 10 machines, 3 sessions per machine per day, 26 working days a month, Rs 2,500 per session, variable cost 45% of the bill, fixed cost Rs 6 lakh a month, setup cost Rs 1.5 crore.

| | 70% occupancy | 55% occupancy |
|---|---|---|
| Sessions per month (capacity 780) | 546 | 429 |
| Revenue | Rs 13,65,000 | Rs 10,72,500 |
| Monthly profit | **Rs 1,50,750** | **(Rs 10,125)** |
| Break-even | 437 sessions (56.0% occupancy) | 437 sessions (56.0% occupancy) |
| Payback on Rs 1.5 crore | 99.5 months (about 8.3 years) | Never |

**The twist.** The district hospital 3 km away offers free dialysis under the Pradhan Mantri National Dialysis Programme (PMNDP), and many Sunrise patients hold PM-JAY cards. Checked on government sources:

- **Verified:** about 2.2 lakh new kidney-failure patients a year and 3.4 crore sessions of demand (pmndp.mohfw.gov.in).
- **Verified:** PMNDP dialysis is free for Below Poverty Line patients at district hospitals. It is not free for everyone.
- **Verified:** the PMNDP portal is linked with PM-JAY empanelled hospitals (Rajya Sabha answer, 4 February 2025).
- **Not proven:** that non-BPL patients get a subsidised rate (found only on a secondary website).
- **Could not prove:** the PM-JAY payment per dialysis session. The Rs 1,500 used in the scenarios is an **assumption**, not an official figure.

With that assumed rate, 30% PM-JAY patients at 70% occupancy gives a loss of about Rs 13,050 a month. A PM-JAY share above about 27.6% turns even 70% occupancy into a loss.

**Verdict: Go with conditions.** Conditions: get PM-JAY empanelment and the real session rate in writing, secure referral commitments for about 65% occupancy before ordering machines, and cap the PM-JAY share.

## Key lessons

1. AI is strong at structured calculation and drafting when the prompt is detailed and every figure is checked.
2. AI is weaker at research facts. Citations and numbers need checking against the original source.
3. Specific context turns a weak answer into a useful one (Mission 2: 2.8 to 4.6).
4. Examples help, but three examples are too few to prove accuracy gains (Mission 3).
5. A slip such as 55.9% vs 56.0% break-even matters here, because 55% occupancy sits just below break-even.

## Repository contents

| File | What it is |
|---|---|
| `README.md` | This file |
| `Note_to_Dr_Bedi.docx` | One-page note to the CEO (page 1), with an annex of evidence from Missions 1 to 4 |
| `Note_to_Dr_Bedi.xlsx` | Combined AI Diary workbook with all four missions |

### Workbook sheets (`Note_to_Dr_Bedi.xlsx`)

| Sheets | Mission |
|---|---|
| `Index` | Map of all sheets |
| `M1 AI Diary`, `M1 Score Guide` | Mission 1: tools compared, what was wrong, better prompts, scores |
| `M2 Scorecard`, `M2 Prompt Changes`, `M2 Rubric` | Mission 2: lazy vs strong prompt |
| `Comparison`, `Run 1 Zero-Shot`, `Run 2 Solved Examples` | Mission 3: complaint classification and accuracy |
| `M4 Model`, `M4 PMJAY Scenarios`, `M4 Fact Check`, `M4 Verdict & AI Log` | Mission 4: dialysis model, PM-JAY twist, fact check, verdict |

All Mission 4 figures are live formulas, so changing the blue input cells or the occupancy levers recalculates everything. Open the file in Excel, or upload it to Google Sheets.

## How to use

1. Start with `Note_to_Dr_Bedi.docx`. Page 1 is the CEO note.
2. Open `Note_to_Dr_Bedi.xlsx` and begin at the `Index` sheet.
3. To test your own assumptions, change the occupancy or PM-JAY rate cells in `M4 Model` and `M4 PMJAY Scenarios`.

## Golden rules followed

- A wrong AI answer that was caught is worth more than a right one that was not checked.
- No real patient name or detail was typed into any AI tool.
- AI output was checked, not copy-pasted.

## AI use disclosure

AI tools (ChatGPT, Claude and Gemini) were the subjects of the experiments in this project. Claude was also used to help build the spreadsheet model and format the documents. *(Edit this line to say exactly how you used AI. The brief asks for the CEO note to be in your own words, with a one-line note if AI was used only to check grammar.)*

## Author

*Your name, MBA Healthcare, Chitkara Business School*
