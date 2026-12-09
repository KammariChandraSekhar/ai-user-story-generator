# AI User Story Generator

An AI assistant that turns rough product ideas into sprint-ready user stories, built with Google AI Studio (Gemini).

## The problem
Product Owners spend hours turning vague feature requests into user stories, acceptance criteria and compliance checks, especially in regulated domains like consumer credit and education.

## What it does
Given a feature idea and product context, it returns:
- Problem statement and user stories
- Acceptance criteria (Given/When/Then)
- Edge cases, risks and assumptions
- Measurable success metrics (KPIs)
- Out-of-scope list
- Market-specific compliance notes (US FCRA)
  
## How I improved it
| Version | Change | Result |
|---|---|---|
| v1 | Basic story structure | Good format, but assumed a credit bureau app was a lender |
| v2 | Added market-specific regulations | Compliance sections appeared |
| v3 | Added product context, assumptions, KPIs, out-of-scope, safety rules | 

## Key learning
"AI fills gaps with confident assumptions. Domain expertise is what catches them. Explicit product context and safety rules made the output usable by engineering."

## Sample outputs
<img width="602" height="302" alt="Open Banking Thin File Consent   Data Miniization" src="https://github.com/user-attachments/assets/45065342-e326-4548-93ab-b835ae79b376" />
<img width="602" height="239" alt="Lock vs Unlock Security Asymmetry" src="https://github.com/user-attachments/assets/d90985c1-c625-4865-a32a-953b8852af77" />
<img width="602" height="285" alt="FCRA 30-Day vs 45-Day Clock   605B Risk" src="https://github.com/user-attachments/assets/90ad4602-53c9-48c1-a004-1552d8b52edf" />
<img width="602" height="477" alt="Compliance, KPIs, Out of Scope" src="https://github.com/user-attachments/assets/fd79410c-c555-4d49-ad82-7561907387ec" />
<img width="602" height="270" alt="Self Protection Invariant During International Travel" src="https://github.com/user-attachments/assets/01e510c1-5bd8-43f2-bceb-5b32c7df695d" />


## System instructions (v3)
You are an assistant to a senior Product Owner. When I give you a rough feature idea, respond with:
1. Problem statement (one line)
2. Three user stories ("As a… I want… so that…")
3. Acceptance criteria for each, in Given/When/Then format
4. Three edge cases or risks
5. Two questions I should ask stakeholders
If my idea is too vague, ask up to 2 clarifying questions first. Be concise.

For anything involving credit or personal data, add a "Compliance & privacy considerations" section.

6. State the assumptions you made about the product, so I can correct them.
7. Add 2–3 measurable success metrics (KPIs) with target numbers.
8. Add an "Out of scope" list.
For security-related features, never block a user from protecting themselves (e.g., fraud alerts, credit lock).

## Tools
Google AI Studio · Gemini · Structured output (JSON)
