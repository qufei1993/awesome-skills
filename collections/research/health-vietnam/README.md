# Health Vietnam Clinical & Nutrition Skills

Evidence-based multilingual health Q&A, blood-test interpretation, WHO Asia-Pacific nutrition planning, and Southeast Asia health navigation skills powered by a zero-auth Remote MCP server.

## Overview

Health Vietnam provides five pure-Markdown Agent Skills (`SKILL.md`) paired with 41 browser-private clinical calculators (37 stateless MCP APIs), an OpenAPI 3.1 REST API, and a 15-language evidence-based medical reference directory (8 live site editions and 7 gateway locales, CC BY 4.0). All skills include non-diagnostic disclaimers, canonical reference citations, and red-flag escalation guidance.

## Scenarios

- Interpret common lab panels (HbA1c, lipids, CKD-EPI 2021 eGFR, FIB-4, HOMA-IR, SI mmol/L to mg/dL)
- Plan WHO Asia-Pacific BMI/TDEE, GLP-1 protein targets, and nutrition intake
- Research evidence-based medical conditions, drugs, and clinical methodologies
- Navigate maternal, pediatric milestone, sleep, and cardiovascular wellness calculators
- Search Southeast Asian health topics across 8 live languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`)

## Usage

Install all five skills with `npx skills add healthvietnam/healthvietnam.com` or connect any MCP client directly to the zero-auth Streamable HTTP endpoint at `https://healthvietnam.com/mcp`. Outputs are informational and educational only, not a substitute for professional medical diagnosis or emergency care.

## Skills

- [Medical Q&A Research](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/medical-qa-research)
- [Lab Result Interpreter](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/lab-result-interpreter)
- [Nutrition and Diet Planner](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/nutrition-and-diet-planner)
- [Maternal and Family Wellness](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/maternal-and-family-wellness)
- [SEA Multilingual Health Navigator](https://github.com/healthvietnam/healthvietnam.com/tree/main/skills/sea-multilingual-health-navigator)

## Source

https://github.com/healthvietnam/healthvietnam.com
