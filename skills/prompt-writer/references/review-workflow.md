# Prompt Self-Review Workflow

The text review you run on your own draft (Task 3 of **prompt-writer**) before anything is written. One inline pass in the same turn: review, fix, then show the user the revised draft. Do not show the review scaffolding unless the user asks for detail. The hand test on sample prospects (Task 5) is separate and runs after `prompts.md` is written.

## Context, in priority order

1. **Conversation feedback** from this session: the latest preference, it overrides client notes.
2. **Client notes**: from the caller, or `notes.md` in the campaign workspace. They override generic guidance ("client wants industry-specific hooks").
3. **The campaign strategy's AI variables** (name, placement, short description): from the caller, or the AI variables section of the segment's `strategy.md`. The strategy defines the set: do not add or drop variables it specifies; flag a mismatch with the sequence instead.
4. **The sequence** for the segment: `emails_v2.md`. Every `{{Title Case}}` token needs a prompt.
5. **The Prompt Customization Rules** in the prompt writer playbook.

**Data source constraints are non-negotiable**, whatever the rest says: never approve a prompt that references unavailable data.

## Review scope

**Check only:**
- User prompts (`to_output: true`): what to generate, data sources, tone, constraints, fallbacks
- Variable coverage against the strategy and the sequence tokens
- The rewriting steering paragraph, if drafted: 2-10 sentences on voice, rhythm or sequence flow, no duplicated defaults, no output examples or formatting rules

**Do not review:** the system prompts (Instructions, Rules, Company Context, Email Sequence), the default rewriting rules, email copy (email-review owns it), list building, or the strategy itself.

## Critical data source validation

Prompts may reference only the sources the campaign's data gives (Data Source Constraints in the prompt writer playbook). When you cannot read which ones are on, or none is listed, assume only these:
- Company website main page
- LinkedIn company page (industry, size, description, employee count)
- LinkedIn individual profile (title, company, tenure, location, previous roles, education, skills, summary)

**REJECT prompts that reference** any of these, and replace the reference with a valid source:
- News articles, press releases, funding announcements, recent events or triggers, or any time-sensitive information
- Social media posts (LinkedIn posts only when that enrichment is on)
- Blog content
- Tech stack data (only when that enrichment is on)

## Prompt Customization Rules checklist (mandatory)

- [ ] **Examples:** none in First Line, PS Line or Subject Line prompts (unless heavily customized); allowed in other custom prompts that need a specific structure
- [ ] **PS Line:** built on the default PS template with only slight changes; format is `PS: ` (colon and space). REJECT `PS -`, `PS.` or a bare `PS`
- [ ] **Subject Line:** close to the default formula, only the campaign angle is customized; no "Quick question", typical outreach phrasing or sales clichés
- [ ] **Allowed customization only:** which LinkedIn or website fields to prioritize, tone, industry context or pain points, length. The core structure of the First Line, PS Line and Subject Line templates and the approach of the standard variables stay
- [ ] **Names:** Title Case, max 30 characters, unique after snake_case normalization, matching the sequence tokens exactly
- [ ] **One name per distinct value:** no body token reused across emails (except `{{Subject Line}}`)
- [ ] **Prompt text:** max 4096 characters, no `---` line inside, no `{leadVariable}` syntax inside

## Review notes (internal)

For each prompt: issues and the fix. Then:

```
Coverage: every strategy variable and sequence token has a prompt? [yes / missing: ...]
Data source violations: [none / list, such as "Industry Hook cites recent news -> now uses the LinkedIn company description"]
Customization rule violations: [none / list]
Client notes applied: [list, such as "casual tone"]
Fixes made: [list, such as "PS Line fallback added: if nothing stands out, reference their role"]
```
