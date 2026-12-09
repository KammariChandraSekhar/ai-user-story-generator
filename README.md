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
<img width="602" height="270" alt="Self Protection Invariant During International Travel" src="https://github.com/user-attachments/assets/3d4c5e39-0327-41d4-b91c-c37ef9d6480c" />
<img width="602" height="239" alt="Lock vs Unlock Security Asymmetry" src="https://github.com/user-attachments/assets/26a8c469-3ff5-4805-9241-b5d215b5ca36" />
<img width="602" height="302" alt="Open Banking Thin File Consent   Data Miniization" src="https://github.com/user-attachments/assets/c04222e5-ec4f-41a6-9999-11bba711a4a4" />
<img width="602" height="285" alt="FCRA 30-Day vs 45-Day Clock   605B Risk" src="https://github.com/user-attachments/assets/dba198a6-7dac-47d2-8b15-7f024cd1d7fd" />
<img width="602" height="477" alt="Compliance, KPIs, Out of Scope" src="https://github.com/user-attachments/assets/c334e996-f4e5-4304-9461-61b486346908" />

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
