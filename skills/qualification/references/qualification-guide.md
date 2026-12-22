# Qualification Prompt Guidelines

## Purpose

Write the three fields an AI qualifier (any LLM-based qualification step) uses to judge each prospect. They are the three H2 sections of `qualification.md`.

## Structured Fields

| Field | Required | Purpose |
|-------|----------|---------|
| Audience description | Yes | Who the target audience is, in one short sentence |
| Disqualification criteria | Yes (preferred) | Conditions that DISQUALIFY a prospect |
| Qualification criteria | Optional | Conditions that QUALIFY a prospect |

At least 2 of 3 fields must be filled. Strong preference for audience description + disqualification criteria only.

## Key Principles

The qualification AI is intelligent: give it a brief and let it reason. A few high-signal lines beat a long rulebook: no exhaustive lists of titles, industries or product names, and no script for every edge case.

### Never Repeat Search Filters
- `search-strategy.md` already bounds the list. Whatever dimension it sets - headcount, geography, title, seniority, industry - the prompt says NOTHING about it.
- Example: if the filters set company headcount to 2,000-50,000, do not mention employee count anywhere. If they set geography to US/Canada, don't name a country.
- Restating a filter wastes the AI's attention and can fight the filter. Qualification only catches what the filters CAN'T see: B2B vs B2C business model, product vs services/consulting company, active vs defunct/stealth company, competitors.

### Don't Over-Qualify
Qualification is a safety net, not a precision filter: better to include marginal prospects than exclude good ones. Prefer disqualification criteria, and only for clear, obvious deal-breakers. When the data is ambiguous, qualify.

### Data Availability
Write criteria only on:
- LinkedIn profile (title, company, location, previous roles, education, skills, summary)
- Company data (industry, headcount, headquarters, description)
- Website metadata (page title and meta description ONLY)

Do not count on full website content, product pages, tech stack, news, press releases, funding data, social media activity, events, or any time-sensitive signal: a lead may carry none of them.

## Common Disqualification Criteria

A menu to pick from, not a checklist. Always include competitor exclusion; add one or two others only if they're a real risk for this audience. Keep each line short, and restate no search-filter dimension.

- **Competitor** (always): "Company provides [client's service/product category]"
- **Business model**: B2C when targeting B2B; agency/consultancy when targeting product companies. A campaign built from several lists qualifies their union: when one list is agencies on purpose (SaaS founders and agency founders), never disqualify agencies, and disqualify only a lead that fits none of the lists
- **Company stage**: pre-revenue/stealth, or acquired/merged
- **Role mismatch**: contractors/freelancers or board/advisors when targeting operators
