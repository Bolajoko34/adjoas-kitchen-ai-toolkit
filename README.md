## Adjoa's Kitchen AI Toolkit

A connected set of AI assistants, an automation, and a front desk page for a small catering business. Built by Group 12 as a project showcase as part of my internship with ThriveAfrica

Adjoa's Kitchen is a fictional client. Every price, enquiry and record in this repository is test data.

## The problem

Adjoa is caterer who writes about 40 quotes a month by hand. Her customers message on WhatsApp in English, Pidgin and Twi, often with three questions in one line. A wrong guest count or a missed allergy slips through easily.

Design rule: the system drafts, people decide. Nothing reaches a customer without a human step.

## How each component interconnect together

```mermaid
flowchart LR
  A[Customer WhatsApp message] --> B[Intake Assistant]
  B --> C[Production Assistant]
  C --> D[Staff check and send]
  E[Customer fills Google Form] --> F[Make scenario]
  F --> G[Gemini extracts details]
  G --> H[Parse JSON]
  H --> I[Google Sheets row]
  I --> J[Gmail thank-you email]
  K[One dish or news item] --> L[Marketing Assistant]
  L --> M[Seven days of posts]
```

## What is in the toolkit

| Part | Tool | Folder |
| --- | --- | --- |
| Intake Assistant | Botpress | assistants/ |
| Production Assistant | Botpress, with a price list as its knowledge file | assistants/, knowledge/ |
| Marketing Assistant | Botpress | assistants/ |
| Intake Automation | Google Forms, Make, Gemini 3.5 Flash Lite, Google Sheets, Gmail | automation/ |
| Front Desk | Lovable | docs/handbook.md describes the cards |
| Brand Kit | Canva, plus images from Gemini, Leonardo.ai and Bing Image Creator | brand/ |
| Staff Handbook | Plain document for staff | docs/handbook.md |

## Test status

See test-data/test-plan.md for every test and its pass rule.

| Part | Status |
| --- | --- |
| Intake Assistant | Retested and passing on the sample enquiries |
| Production Assistant | Complete and incomplete records tested. Below-minimum and unpriced-item cases built in, retest pending |
| Marketing Assistant | Seven-day calendar tested. Refusal on vague input not yet tested |
| Intake Automation | Tested end to end with form submissions |
| Front Desk | First version built. Final links still to connect |

## What went wrong, and what we learned

- Hidden playbooks. Botpress wrote its own playbooks when we described an agent in its idea box. They overrode our rules until we deleted them.
- Memory and escalation switches caused extra, chatty replies. Both are off.
- Eleven fields in the AI step against twelve sheet columns shifted values into the wrong columns. We split phone and email.
- Parse JSON sat after the sheet, so its fields never appeared. We rebuilt the module order.
- Gemini model names retire often. We moved to Gemini 3.5 Flash Lite.
- Habit that fixed these: after every change, run a real input and read the real output.

## Known limitations

- All data is test data.
- The free Botpress plan shows a counter of 25 conversations. We did not confirm how often it resets.
- Staff see a Botpress chat window when they open the marketting assistant.
- Thank-you emails may land in spam at first.
- The form has no field for event time.
- Twi and Pidgin were tested on a small set of sample messages only.
- Marketing images are generated and show the brand's mood, not exact dishes.

## Not in this repository

API keys, Make connections, account emails, and team contact details. Never commit these.
