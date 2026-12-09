# SmallBiz Connect SL

**Helps small business owners in Sierra Leone find the support they need.**
It checks eligibility, scores business readiness with clear rules, and recommends loans, training or mentorship.

> **PROG101: Principles of Programming Logic and Design | Individual Assignment 1**
> Limkokwing University of Creative Technology, Sierra Leone
> Department of Information and Communication Technology | Semester 01 (September 2026 to January 2027)

| | |
|---|---|
| **Student** | Alex Bockarie Sahr Kondor |
| **Student ID** | 905007110 |
| **Examiner** | Mr Julius Laggah |
| **Assignment title** | Designing Logical Solutions for Sierra Leone Community Challenges |

---

## 1. What is this project?

This repository contains a **logical design** (no source code) for a system called **SmallBiz Connect SL**. As the assignment requires, the solution is expressed through algorithms, pseudocode, flowcharts and modular design instead of a working program.

## 2. The problem it solves

Across Sierra Leone, market traders, tailors, bakers, hairdressers, repairers and farmers run small businesses that keep families and neighbourhoods going. Many of them work without the guidance, finance and training that could help them grow.

Common reasons (the problem: **lack of support for small businesses**):

- Information about loans, training and mentorship is scattered and hard to find.
- Many small businesses keep no records, so lenders cannot judge them fairly.
- Application steps and decision rules are unclear, so decisions can feel random or unfair.
- Processing is mostly manual, which is slow and easy to get wrong.

**Who is affected:** small business owners (especially women and youth), their families and employees, customers, and the support officers who handle applications.

## 3. How the solution works

SmallBiz Connect SL works like a friendly help desk:

1. **Ask** the owner for their details.
2. **Validate** the answers (the owner gets up to 3 attempts).
3. **Check eligibility** against three basic rules.
4. **Score readiness** against six transparent criteria (out of 100).
5. **Decide the outcome**: Approved, Referred or Declined.
6. **Recommend support**: a loan, mentorship, workshops or learning resources.
7. **Save the record** and repeat for the next applicant.
8. **Generate a summary report** at the end.

### Input, Processing, Output

| Input | Processing | Output |
|---|---|---|
| Name, age, gender, business type, valid ID, months trading, monthly profit, employees, business plan, record keeping, requested loan | Validate, check eligibility, calculate score (loop over 6 criteria), decide outcome, match support | Eligibility result and reasons, score out of 100, outcome, recommended support, summary report |

## 4. Business rules

### Eligibility (all three must be true)

| Rule | Value |
|---|---|
| Minimum age | 18 |
| Valid ID | Required |
| Minimum months of trading | 3 |

### Readiness score (total 100 points)

| # | Criterion | Points |
|---|---|---|
| 1 | Has a business plan | 20 |
| 2 | Keeps records | 20 |
| 3 | Has traded for 6 months or more | 20 |
| 4 | Has at least one employee | 10 |
| 5 | Woman-led or youth-led (35 and under) | 10 |
| 6 | Monthly profit x 3 covers the requested loan | 20 |

### Outcome

| Score | Outcome | Support offered |
|---|---|---|
| 70 to 100 | **APPROVED** | Microloan and 3-month mentorship |
| 40 to 69 | **REFERRED** | Business skills workshop, then re-apply after 3 months |
| Below 40 | **DECLINED** | Free learning resources and a community advice session |

Applicants with no records or no business plan also receive record-keeping training or a business plan clinic. The maximum loan request is NLe 10,000.

## 5. Modular design

| Module | Functions |
|---|---|
| 1. Input and Validation | `getApplicantDetails()`, `validateInput()` |
| 2. Eligibility Checking | `checkEligibility()` |
| 3. Scoring and Decision | `calculateScore()`, `decideOutcome()` |
| 4. Support Matching | `matchSupport()`, `displayResult()` |
| 5. Records and Reporting | `saveRecord()`, `generateReport()` |

![Modular design](flowcharts/Flowchart4_Modular_Design.png)

## 6. Flowcharts

**Main system**

![Main system flowchart](flowcharts/Flowchart1_Main_System.png)

**Eligibility module**

![Eligibility flowchart](flowcharts/Flowchart2_Eligibility_Module.png)

**Scoring and decision module**

![Scoring flowchart](flowcharts/Flowchart3_Scoring_and_Decision.png)

## 7. Programming logic demonstrated

- **Computational thinking:** decomposition, pattern recognition, abstraction, algorithm design
- **Variables, constants and data types:** String, Integer, Decimal, Boolean, arrays
- **Decision structures:** `IF / ELSE IF / ELSE` in eligibility, outcomes and support matching
- **Boolean logic:** `AND`, `OR`, `NOT` in validation and the woman/youth-led check
- **Repetition structures:** `REPEAT...UNTIL` (applicants), `WHILE` (input retries), `FOR` (scoring)
- **Functions and modular design:** nine functions and procedures in five modules

## 8. Sample scenarios

| Scenario | Applicant | Result |
|---|---|---|
| A | Fatmata Kamara, vegetable seller | Score 100, **APPROVED**, loan NLe 3000 |
| B | Mohamed Sesay, phone repair | Score 50, **REFERRED** to training |
| C | Aminata Bangura, aged 17 | **Not eligible** (under 18) |
| D | Kadiatu Conteh, tailor | First loan request rejected (above NLe 10,000); corrected request scores 70, **APPROVED** |

Expected summary report: 4 applicants, 2 approved, 1 referred, 0 declined, 1 not eligible, approval rate 50%, total loans approved NLe 6000. (Applicant names are fictional.)

## 9. Sustainable Development Goals

- **SDG 8: Decent Work and Economic Growth** (primary): supports small enterprise growth and access to finance
- **SDG 1: No Poverty**
- **SDG 5: Gender Equality**
- **SDG 9: Industry, Innovation and Infrastructure**

## 10. Open Source and Digital Public Good

**Why open source:** the scoring rules can be inspected by anyone, which builds trust. There are no licence fees, and councils, NGOs and universities can adapt it.

**Possible community contributions:** translations (Krio, Mende, Temne), SMS or USSD access, mobile-money integration, new criteria for farming or fishing businesses, documentation and accessibility improvements.

**Digital Public Good:** the design is intended to be released under an open licence (MIT), with clear documentation, minimal personal data, and a human officer reviewing declined applications.

## 11. Community impact and sustainability

- **Impact:** faster, clearer and fairer decisions, with every owner told why and what to improve.
- **Beneficiaries:** owners, families, employees, support organisations and local communities.
- **Sustainability:** rules are stored as constants so they are easy to update, the open licence lets the community maintain it, and the lightweight design suits low-cost devices.

## 12. Repository contents

```
PROG101_Assignment1_AlexBockarieSahrKondor_905007110/
├── README.md
├── Pseudocode.txt
├── PROG101_Assignment1_SmallBiz_Connect_SL.pdf     (report)
├── PROG101_Assignment1_SmallBiz_Connect_SL.docx    (report, editable)
└── flowcharts/
    ├── Flowchart1_Main_System.png
    ├── Flowchart2_Eligibility_Module.png
    ├── Flowchart3_Scoring_and_Decision.png
    └── Flowchart4_Modular_Design.png
```

## 13. References

- Digital Public Goods Alliance. *The DPG Standard.* https://www.digitalpublicgoods.net/standard/
- Open Source Initiative. *The Open Source Definition.* https://opensource.org/osd
- United Nations. *The 17 Sustainable Development Goals.* https://sdgs.un.org/goals
- United Nations Secretary-General. *Roadmap for Digital Cooperation.* https://www.un.org/en/content/digital-cooperation-roadmap/
- Git. *Pro Git book.* https://git-scm.com/book
