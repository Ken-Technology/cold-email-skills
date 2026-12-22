# AI Personalization & Prompt Engineering

How to write AI personalization prompts (AI variables) for cold email campaigns.

## Beyond Basic Personalization

AI is useful for more than subject lines, first lines and PS lines. Ask yourself:
> "If I had to write this email by hand and only had the data the AI has (LinkedIn and website), what would I write?"

### Variable Types

- **Default variables:** Subject Line, First Line, PS Line, Final PS Line (last email, when the strategy uses one)
- **Custom variables:** case study comparisons, industry-specific references, role-based pain points, company stage or size, product or service hooks, target market mentions

Most campaigns need only the defaults. Over-personalizing every email is the most common complaint, so add a custom variable only when the strategy asks for it.

## Prompt Structure: System vs User Prompts

The AI sees two kinds of prompts.

### System prompts (`to_output: false`) - the supporting context

You do not write these as variables. They are the context the AI sees with every prompt; when the user runs the prompts in their own tool or LLM, they load it once, filled from `research.md` and `emails_v2.md`:

- **Instructions** - the task, plus the sender's name and company
- **Company Context** - the company context from `research.md`
- **Rules** - the default writing rules (below)
- **Email Sequence** - the segment's sequence from `emails_v2.md`

### User prompts (`to_output: true`) - what you write

One prompt per variable: Subject Line, First Line, PS Line and any custom variable.

**CRITICAL - lead data is injected for you:** the contact's first name, company, domain, title and other lead fields are already in the AI's context. **Do not put variable syntax in prompt text** (no `{firstName}` or `{company}`). Describe the data in plain words: "Use their job title from LinkedIn..." not "Use {title}...".

### What the system prompts say

**Instructions:**
```
Hey, your task is to help us write really good personalized emails on behalf of the sender, who is [position at company]. Your task is to only personalize variables inside our email templates that we send. These are cold prospects who might or might not know about our company. Your goal is to get their attention and keep them reading.
```

**Company Context:** the company context from `research.md`.

**Rules:**
```
Here are a few rules and recommendations you should follow:
- First and foremost, don't be boring. Be engaging. Make them want to read what you write. Sound like a real person using natural, everyday language. A good phrase to remember is: write like you talk.
- Do not follow sales or marketing patterns, use common clichés, or rely on vague statements such as, "I noticed you [did something]." Instead, write like an excited teammate telling you about a cool new idea.
- Use simple language, roughly at a seventh-grade reading level.
- Bring genuine new ideas, rather than simply summarizing what already exists.
- Never mention variables directly. This should feel like a one-on-one email, not a personalized template.
- Do not assume anything about the recipient or our company beyond what's already stated in the company context. Also, do not try to establish forced connections, such as, "We went to the same school."
```

**Email Sequence:** "Here's the email template you will personalize. Don't write or try to improve this email template. This is for your information and context only. Make sure your AI output fits well in this sequence." followed by the segment's subject lines and bodies.

Do not repeat any of this in your user prompts.

## Variable fields (one prompt each)

Each variable is one H3 in the segment's `prompts.md` (the **prompt-writer** skill has the file shape). Fields:

| Field | Required | Notes |
|-------|----------|-------|
| Name (the H3) | yes | Title Case plain text, max 30 characters, exactly the `{{Title Case}}` token used in the sequence (`First Line` for `{{First Line}}`). Unique after lowercase snake_case normalization. |
| Prompt | yes | The user prompt text, max 4096 characters, no `---` line inside. |
| Location, Email(s) | no | Where the token sits (subject, opener, body, PS) and which emails carry it, for the reader. |
| Rewrite | no | no keeps the output as written (Subject Line), yes sends it through rewriting once. |
| Fallback | no | Plain-text default used when the AI output is blank. No `\|`, `{` or `}`. |

Where a variable sits, and in which email, is decided by where its `{{Title Case}}` token appears in the sequence, not by a field.

## Writing Effective Prompts

Every prompt contains:

1. **Clear output instruction** - "Write a subject line that...", "Create a PS line starting with 'PS: ' that..."
2. **Specific data sources** - "From their LinkedIn profile, find...", "Based on their company website...", "Using their job title from LinkedIn..."
3. **Tone and style guidance** - "Keep it conversational and curious", "Smart, concise, and straightforward"
4. **Length constraints** - "Under 6 words", "Maximum 20 words", "1-2 sentences only"
5. **What to avoid** - "Avoid emojis and exclamation marks", "Don't summarize their profile", "No generic compliments"
6. **Fallback instructions** - "If industry isn't clear, reference their company size instead", "If no specific detail stands out, focus on their role"

## Standard templates

The Subject Line, First Line, PS Line, Role Pain Point, Industry Context and Company Size Context templates live in the **prompt-writer** skill (Standard Variable Templates). Use them as the base and change the first three only slightly.

## Creative variable examples

- **Name:** `Company Stage Context` (body of Email 3)
- **Prompt:** Based on company LinkedIn data (employee count), create a context-specific reference. For small companies (1-50): growth and scaling challenges. For mid-market (50-500): resource constraints and agility balance. For large companies (500+): complexity and integration needs. 1 sentence. Make it feel like you understand the unique challenges of companies at their stage.

## Complete example

A 3-email sequence whose strategy asked for an opener in every email. Each opener has its own name, because one prompt produces one value per lead and a reused token sends the same sentence again.

Each entry is one H3 in `prompts.md` (Rewrite no for Subject Line, yes for the rest).

```
variables = [
  {"name": "Subject Line", "order": 1, "prompt": "<the Subject Line template, with the campaign angle>"},
  {"name": "First Line", "order": 2, "prompt": "<the First Line template>"},
  {"name": "Industry Insight", "order": 3, "prompt": "Based on their company's industry, write 1 sentence connecting a common challenge in their space to the value proposition. Make it specific to their industry, not generic. Should feel like an observation from someone who understands their market."},
  {"name": "PS Line", "order": 4, "prompt": "<the PS Line template>"},
  {"name": "Bump First Line", "order": 5, "prompt": "Write a brief opener for a follow-up email that adds a new angle to the previous email's topic, tied to the challenges of their role based on their job title. Under 15 words. Conversational, like a colleague continuing a conversation. Don't mention the previous email."},
  {"name": "Final First Line", "order": 6, "prompt": "Write a brief, respectful opener for the closing email that gives one more reason this matters to them, tied to something specific from their company website or company LinkedIn page. Under 15 words. Never mention that this is the last email, and never sound desperate or guilt-tripping."}
]
```

## Common Prompt Mistakes

| Mistake | Bad | Good |
|---------|-----|------|
| Too vague | "Write something personalized" | "Write a 1-sentence hook referencing their main product from their website" |
| Impossible data source | "Reference their recent funding round" (not available) | "Reference their company size from LinkedIn" (always available) |
| Missing constraints | "Write a subject line" | "Write a 3-5 word subject line, lowercase except names, no emojis" |
| No fallback | "Reference their latest blog post" (might not exist, and blogs are not a data source) | "Reference something from their website; if nothing stands out, use their company tagline" |

Replace a source the AI does not have (funding, news, events) with one it does, such as a detail from their company's LinkedIn page or website: with the topic still in the prompt, the AI invents the fact.

## Testing Your Prompts

Before saving, run each prompt in your head: can you produce good output from only the data sources it names, does the output fit where its token sits, and what happens when a field is missing?

After writing, test them by hand on 3 to 5 sample prospects (Task 5 of **prompt-writer**).
