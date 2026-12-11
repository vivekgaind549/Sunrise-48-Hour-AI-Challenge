# 🏥 Sunrise 48-Hour AI Challenge
### 🤖 Where Can AI Help a Hospital, and Where Can It Embarrass Us?
**An Evidence-Based Answer to the CEO**


🎓 **MBA Healthcare Management** | Chitkara Business School  
📅 **Assessment 1 – Prompt Engineering, AI & ML**  
📍 **Sunrise Multispeciality Hospital, Ludhiana**

## 🌟 1. Project Overview

Imagine joining a 250-bed multispeciality hospital as a Management Trainee. On your third day, the CEO challenges you to investigate how Artificial Intelligence (AI) can improve hospital management.
---

## 🎯 2. The Four Missions

This project explores four practical applications of AI in healthcare management.

### 🔍 Mission 1: The Trust Test
**Skill: Comparing AI Tools**

**Objective:** Evaluate whether AI tools can identify genuine published Indian dialysis research studies.

**Tools Tested:** ChatGPT, Claude and Gemini.

| AI Tool | Score (Out of 5) |
|---|---:|
| ChatGPT | 3/5 |
| Claude | 4/5 |
| Gemini | 3/5 |
| **Average** | **3.3/5** |

💡 **Key Findings:**
- Claude was more transparent about information it had not verified.
- ChatGPT's second research citation changed between answers.
- Gemini did not provide DOI or PMID identifiers for its claims.

**Learning:** AI-generated research references must always be verified against original publications.

---

### 📝 Mission 2: The Patient Letter
**Skill: Zero-Shot Prompting**

**Objective:** Generate clear preoperative fasting instructions for patients in English, Hindi and Punjabi.

The task involved comparing a basic prompt with a structured prompt using the Role-Task-Context-Format-Constraints approach.

| Prompt Type | Average Score |
|---|---:|
| 😴 Lazy Prompt | 2.8/5 |
| 🚀 Strong Prompt | 4.6/5 |

📈 **Key Learning:**

A well-structured prompt significantly improved the quality and usefulness of the response.

The task remained the same. The difference was the quality of instructions and context provided to AI.

---

### 📂 Mission 3: The Complaint Pile
**Skill: Few-Shot Prompting**

**Objective:** Test whether AI can classify hospital complaints into appropriate administrative categories.

The experiment compared zero-shot prompting with few-shot prompting using solved examples.

| Evaluation | Correct Classification |
|---|---:|
| Zero-Shot | 9/10 (90.0%) |
| Few-Shot | 3/3 (100%) |
| Combined | 12/13 (92.3%) |

🔎 **Important Observation:**

Complaint #9 involved a seven-hour delay in cashless approval.

AI struggled to distinguish between:
- ⏳ Waiting Time
- 💳 Billing and Insurance

**Learning:** Examples help AI understand classification patterns, but ambiguous healthcare complaints still require human judgment.

---

### 💰 Mission 4: The Dialysis Decision
**Skill: Chain-of-Thought Prompting and Financial Analysis**

**Objective:** Evaluate whether Sunrise Multispeciality Hospital should establish a 10-machine dialysis unit.

#### 📊 Financial Assumptions

| Parameter | Value |
|---|---:|
| Dialysis Machines | 10 |
| Sessions per Machine per Day | 3 |
| Working Days per Month | 26 |
| Charge per Session | ₹2,500 |
| Variable Cost | 45% |
| Monthly Fixed Cost | ₹6,00,000 |
| Initial Setup Cost | ₹1.5 Crore |
| Total Monthly Capacity | 780 Sessions |

#### 📈 Financial Scenario Comparison

| Parameter | 70% Occupancy | 55% Occupancy |
|---|---:|---:|
| Monthly Sessions | 546 | 429 |
| Revenue | ₹13,65,000 | ₹10,72,500 |
| Monthly Profit/Loss | ₹1,50,750 | -₹10,125 |
| Break-Even Occupancy | 56.0% | 56.0% |
| Payback Period | 8.3 Years | Not Achieved |

#### ⚠️ The PM-JAY Challenge

The analysis identified an important external factor: the availability of free dialysis services through the Pradhan Mantri National Dialysis Programme (PMNDP) at district hospitals for eligible Below Poverty Line patients.

**Fact-Checking Results:**

- ✅ Approximately 2.2 lakh new kidney-failure patients annually and 3.4 crore sessions of demand were reported on the PMNDP portal.
- ✅ Free PMNDP dialysis is available to eligible BPL patients at district hospitals.
- ✅ The PMNDP portal is linked with PM-JAY empanelled hospitals, as referenced in a Rajya Sabha answer dated 4 February 2025.
- ⚠️ Subsidised rates for non-BPL patients could not be established from a reliable primary source.
- ⚠️ The official PM-JAY payment per dialysis session could not be verified. ₹1,500 was used only as a financial modelling assumption.

#### 📉 Additional Financial Risk

Using the assumed PM-JAY reimbursement rate:

- At 70% occupancy with 30% PM-JAY patients, the estimated monthly loss is approximately ₹13,050.
- A PM-JAY patient share above approximately 27.6% can turn the 70% occupancy scenario into a loss.

#### 🏆 Final Recommendation: GO WITH CONDITIONS

Sunrise should consider establishing the dialysis unit only after meeting these conditions:

1. Obtain PM-JAY empanelment and written confirmation of the actual reimbursement rate.
2. Secure referral commitments to support approximately 65% occupancy before purchasing machines.
3. Establish a controlled PM-JAY patient mix based on verified reimbursement economics.

**Learning:** Healthcare investment decisions require more than financial calculations. Government schemes, reimbursement structures, competition and patient affordability can significantly influence profitability.

---

## 🧠 3. Major Learnings from the Challenge

| Learning Area | Key Takeaway |
|---|---|
| 🔍 AI Research | Always verify citations and published evidence. |
| ✍️ Prompt Engineering | Detailed prompts produce more useful responses. |
| 📚 Few-Shot Learning | Examples help AI understand expected outputs. |
| 📊 Financial Analysis | AI can support structured calculations, but assumptions must be checked. |
| 🏥 Healthcare Management | Human judgment remains essential in operational decisions. |

### 💡 Five Key Takeaways

1. AI performs better when instructions, context and output requirements are clearly defined.
2. AI-generated research should never be accepted without source verification.
3. Prompt engineering can improve patient communication and administrative workflows.
4. Financial assumptions and calculations must be independently checked.
5. AI should support healthcare professionals and managers, not replace their judgment.

---

## 📁 4. Repository Structure

The repository contains the following deliverables:

| File Name | Description |
|---|---|
| 📄 `README.md` | Project overview and complete summary |
| 📝 `Note_to_Dr_Bedi.docx` | One-page CEO recommendation with supporting evidence annex |
| 📊 `Note_to_Dr_Bedi.xlsx` | Combined AI Diary workbook covering all four missions |

### 📊 Excel Workbook – Sheet Guide

| Worksheet | Mission |
|---|---|
| `Index` | Overview of all workbook sheets |
| `M1 AI Diary` | AI tools, responses, errors and evaluation |
| `M1 Score Guide` | Mission 1 scoring criteria |
| `M2 Scorecard` | Lazy vs. strong prompt comparison |
| `M2 Prompt Changes` | Prompt improvement analysis |
| `M2 Rubric` | Evaluation criteria |
| `Comparison` | Mission 3 accuracy comparison |
| `Run 1 Zero-Shot` | Initial complaint classification |
| `Run 2 Solved Examples` | Few-shot classification |
| `M4 Model` | Dialysis financial calculations |
| `M4 PMJAY Scenarios` | PM-JAY financial scenarios |
| `M4 Fact Check` | Verification of government-related claims |
| `M4 Verdict & AI Log` | Final recommendation and AI usage record |

📌 **Interactive Excel Feature:** Mission 4 contains live formulas. Changing blue input cells and occupancy assumptions recalculates the financial results.

---

## 🚀 5. How to Explore This Repository

Follow these steps to understand the project:

1. 📖 Start with `Note_to_Dr_Bedi.docx` to read the final recommendation to the CEO.
2. 📊 Open `Note_to_Dr_Bedi.xlsx` and begin with the `Index` worksheet.
3. 🔍 Explore the individual mission worksheets to understand the experiments.
4. 🧮 Modify occupancy and PM-JAY assumptions in the Mission 4 sheets to explore different financial scenarios.

---

## 🛡️ 6. Responsible AI Principles

This project follows three important principles:

- 🔎 **Verify Before Trusting:** An incorrect AI answer that is identified and corrected is more valuable than an unchecked answer that appears correct.
- 🔐 **Protect Patient Privacy:** No real patient names or personal details were entered into AI tools.
- 👨‍⚕️ **Human Oversight:** AI-generated information was reviewed and evaluated rather than blindly copied.

---

## 🤖 7. AI Tools & Usage Disclosure

The following AI tools were used during the experiments:

- ChatGPT
- Claude
- Gemini

Claude was additionally used to assist with spreadsheet modelling and document formatting.

AI-generated outputs were evaluated, checked and reviewed as part of the learning process.

*The final disclosure should accurately reflect the actual contribution of each AI tool and any human review.*

---

## 👨‍🎓 8. Project Author

**Vivek**  
🎓 MBA Healthcare Management  
🏛️ Chitkara Business School, Chitkara University

**Course:** Prompt Engineering, AI & ML  
**Project:** Sunrise 48-Hour AI Challenge  
**Assessment:** Assessment 1

---

<p align="center">

### 🌍 Bridging Artificial Intelligence and Healthcare Management

**AI is not about replacing healthcare professionals. It is about helping them make better-informed decisions, improve hospital operations and deliver better patient experiences.**

⭐ *Evidence over hype. Verification over assumptions. Better decisions through responsible AI.*

</p>
