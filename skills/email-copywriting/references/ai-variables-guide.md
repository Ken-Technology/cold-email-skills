# AI Personalization Variables Guide

How to write the prompts that generate custom content for each prospect from their website and LinkedIn data.

## JSON Structure

```json
[
  {
    "prompt_name": "First Line",
    "prompt_location": "first_line",
    "prompt_description": "Write the opening line, connecting their role to the pain point we address. Use their job title and what their company does. Under 20 words. No greeting, no question. Example: 'Running sales at a [company type] means [relevant challenge] is probably constant.'"
  }
]
```

- `prompt_name` is the variable name: Title Case with spaces, 30 characters or fewer, used verbatim as the double-brace token in the copy (`{{First Line}}`) and as the prompt-writer variable name. When a slot recurs, name each instance uniquely (`PS Line`, `Final PS Line`) so each gets its own prompt.
- `prompt_location` is where it goes in the email(s).
- `prompt_description` is the detailed instruction for generating it.

## Data Sources (ONLY these available)

- **LinkedIn individual profile:** job title, current company, location, previous roles and companies, education, skills, profile summary and headline
- **LinkedIn company page:** industry, company size (headcount), headquarters location, company description
- **Company website (main page):** products and services, target customers and market, value proposition, company description

**NOT available:** news articles, funding announcements (a funding round is not a buying event anyway), recent events or triggers, social media posts, blog content, tech stack, growth signals, any time-sensitive information.

## Standard Variable Types

| `prompt_name` | `prompt_location` | `prompt_description` |
|---|---|---|
| Subject Line | `subject_line` | Write a very short subject line (3-4 words, max 6) on one specific detail from their profile or company: their role, industry, the product they sell, or the market they serve. Make it intriguing without being clickbait. No emojis or ending punctuation. Lowercase except the first letter and proper nouns. Examples: 'Scaling the sales team', 'Enterprise healthcare sales'. |
| First Line | `first_line` | Write the opening line (no greeting). Hook attention with a personalized observation about their role, company, or industry that leads into the email body. Under 20 words. No questions or emojis. Show insight about their situation based on what their company does or who they serve. |
| PS Line | `last_line_email_1` | Write a PS line starting with 'PS: '. Keep it short (1-2 sentences), human and casual. Reference a specific detail from their profile - their background, school, location, or something unique about their company. Don't invent connections or offer things you can't deliver. Example: 'PS: Saw you came from [previous company], interesting move.' |

## Additional Variable Types

Job title, industry and headcount come from LinkedIn: name that source in the description you write.

| `prompt_name` | `prompt_location` | `prompt_description` |
|---|---|---|
| Role Pain Point | `email_2_hook` | Based on their job title, reference a pain point typical to that role. VPs/Directors: scaling, team efficiency, cross-functional alignment. C-suite: strategy, competitive positioning, board concerns. Managers: execution, reporting, resource constraints. Make it specific to their actual title. 1 sentence. |
| Product Hook | `email_1_body` | From the company website, identify their main product or service and reference it specifically to show you understand their business. Example: 'Helping [their target market] with [their product/service] means [relevant challenge].' Use exact product names or service descriptions from their website. |
| Target Market | `email_2_body` | From the website's description of their customers or market, show you understand who they serve. Example: 'Selling to [their customer type], you probably deal with [relevant challenge].' Use their actual target market from the website. 1 sentence. |
| Industry Context | `email_1_body` | Based on the company's industry, reference a common challenge or priority in that industry. Not news or events: evergreen industry dynamics. Example for healthcare: 'In healthcare, compliance and patient data security are always top of mind.' |
| Company Size | `email_body` | Based on the company's headcount, reference challenges typical to that size. 10-50: wearing multiple hats, limited resources. 50-200: scaling pains, process gaps. 200-1000: coordination complexity, tool sprawl. 1000+: enterprise complexity, change management. 1 sentence that shows you understand their scale. |
| Background Hook | `ps_line` or `first_line` | From the LinkedIn profile, reference their professional background: previous company, role transition, education, or career path. Example: 'Coming from [previous company/industry], you probably have a different perspective on...' Only use if genuinely relevant. Keep natural. |

## Prompt Description Requirements

Every description must specify:

1. **What to generate** - "Create a subject line that...", "Generate a 1-sentence reference..."
2. **Data source** - "From LinkedIn profile...", "Based on company website..."
3. **Tone/style** - "Conversational", "Professional but friendly"
4. **Constraints** - "Under 50 characters", "1 sentence", "No questions"
5. **Fallback** - "If [data] not available, skip this variable"

## Personalization Depth

- **Level 1: Minimum** - subject line, first line, `{firstName}` and `{company}`
- **Level 2: Standard (recommended)** - Level 1 + role-specific reference, product/service mention, PS line for Email 1
- **Level 3: Deep** - Level 2 + multiple variables per email, target market references, background/career references, industry context
