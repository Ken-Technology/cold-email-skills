# Campaign Plan Skill

Plan one campaign: **1 broad ICP** + **1 offer** + **multiple segments**, sub-ICP groups that each get more relevant messaging. After the user approves the plan in chat, write it to `plan.md` at the root of the campaign workspace, `./cold-email/{slug}/`: one plan per workspace.

The plan keeps a single top-level `# {Campaign Name}` H1. That name is the campaign's name.

## Segmentation Modes

A plan uses exactly one mode:

| Mode | What it is | Use when |
|------|------------|----------|
| **`ai`** (default) | Segments are sub-ICP groups (industry, title, stage, signal), each with tailored messaging. AI assigns leads by segment description. | The broad ICP splits into groups that need judgment to tell apart |
| **`manual`** | Same idea, but leads are assigned by hard filters (industry, title, size, geo). Free. | The split is filterable. Prefer it over `ai`; use `ai` only when filters cannot express the split |
| **`percentage`** | A sequence A/B test: segments are random arms with weights, each running a totally different sequence. | Testing whole sequences, structures, or offers on one audience |

- In `percentage` mode the arms get weights, not criteria. All weights, Default included, are integers summing to exactly 100, and Default is the control arm.
- Testing one step (its subject, hook, CTA, or PS) needs no mode: campaign-strategy and email-copywriting add step variants inside any mode.

## Required Context

Load everything available before planning:

1. **Workspace** - the campaign workspace `./cold-email/{slug}/`. Create it when it does not exist.
2. **Research** - `research.md` in the workspace (from **client-research**), and the company folder from **knowledge-setup** when the user keeps one.
3. **Offers** - `lead-magnets.md` in the workspace, when **lead-magnet** wrote one; otherwise the offers the research or the user names.
4. **Files the user provided** - briefs, transcripts, case studies.

If there is no `research.md` and the user gave no context, offer to run **client-research** first. When the client has no strong offer, run **lead-magnet** first.

**When the offer or audience is unclear**, ask the user at most 3 questions, all in one message. Otherwise draft the plan with sensible defaults and state your assumptions.

## Planning Principles

### 1. Campaign Size
When the user or the calling agent sets a lead target, size the plan to it. Otherwise each campaign targets at least 5,000 contacts: combine small audiences or broaden targeting rather than creating tiny campaigns.

### 2. Segments Are Sub-ICP Groups, Not A/B Tests
Outside `percentage` mode, segments never test messaging angles against each other.

**Split by:** sub-industry ("Healthcare SaaS founders" vs "FinTech SaaS founders"), title ("CEOs" vs "VP Marketing"), company stage ("Seed" vs "Series A-B"), or behavior ("hiring SDRs" vs "using a competitor"). A funding round is not a buying event: plan to what the money pays for (hiring, a launch, a new market), never to the raise itself.

**Each segment gets** messaging tailored to its pains and language, proof that matches its context (a case study, similar companies), and CTAs that fit its buying process.

**Not segments:** "Guarantee hook", "Pain agitation", "Social proof". Test a hook with step variants inside a segment, a whole angle with `percentage` mode arms, so segment analytics stay clean (you learn which sub-ICP responds).

### 3. Separate Campaigns
- **A separate campaign**: a fundamentally different person (title, buying process), a different offer (another product or lead magnet), or a vertical that needs its own offer, value prop or buying process (Healthcare vs Insurance; DTC vs B2B SaaS; Enterprise vs SMB).
- **A segment**: the same type of person in a different context (B2B SaaS founders by vertical).

### 4. Default Segment
Every campaign has a Default segment, and its folder is always `0 - default/`. Plan it like any other segment: it catches every qualified lead that fits no numbered segment, and gets its own angle and sequence. Never leave it without a sequence: leads that fall through still need email.

### 5. Designing Segments for AI Assignment
Assignment is one choice question per lead over the segment descriptions. Make it easy:
- 1-5 audience segments plus Default, with mutually exclusive, self-contained descriptions. Each names its own observable signals (titles, company type, industry cues, size, geo) and never refers to another segment.
- Default is a genuine catch-all: a lead that only partly fits a named segment, or has too little data to tell, lands there too.
- Use the same audience description, word for word, in `qualification.md` and `segmentation.md`.

### 6. Multi-list Targeting and Manual Segments
A campaign can draw on several lists. When the broad ICP spans groups that should stay separable (e.g. SaaS founders + agency founders):
1. Plan separate filters per group in **search-strategy**, not one OR of every industry, unless the user wants one blended list.
2. Pull each list separately for the same campaign; split volume half/half by default or by the user's weights.
3. Qualification still covers the union (SaaS **or** agency); it does not replace the list split.
4. Record in the plan: `Import mode: multi_list`, the list shares, and the segmentation mode.

### 7. Campaign Goals
Every plan names an **Email Goal** (positive replies, clicks, or both) and an **End Goal** (meetings, trials, sign-ups, demos). E.g. positive replies -> meetings booked; clicks -> free-trial sign-ups. Opens are never a goal or a metric.

### 8. Copy & CTA Conventions (carry into every segment)
State these in the plan so they flow to campaign-strategy, email-copywriting, and email-review:
- **The offer drives every email.** Every email closes by asking for the actual offer (demo, walkthrough, call, sample), **including Email 1**. Never open with a soft diagnostic question as a fake CTA.
- **Short and punchy.** Email 1 is 50-80 static words, follow-ups 30-60 (one value-stack email may reach about 100), and the whole body 40-180 words.
- **No salesy follow-up endings.** The final email never announces itself ("Last note from me", "just following up").
- **Variable + signature format.** AI variables use double braces around a Title Case name. Every email signs off with `{sender_signature}` on its own line, or the two-line sender-name block when the user's sending tool has no signature variable.

## Plan Contents

The plan covers: campaign name, date, executive summary, client context, Email and End goals, the offer and the exact CTA, the broad ICP, the audience (key search filters, estimated lead count, import mode), qualify and disqualify rules (short; never restating filters), the copy conventions, the segmentation mode, and the segments. Each segment (Default first) has a sub-ICP, an angle, relevant proof, and a 2-6 step sequence outline. Percentage-mode arms carry a weight and a sequence hypothesis instead.

Every offer, price, guarantee, case study and metric in the plan comes from the research or the user. Never invent one; a lead magnet goes in the plan only when it exists or the client agreed to build it.

Full templates (AI mode, percentage mode, improvement-driven) and the plan file's layout: `references/plan-template.md`.

## Workflow

1. **Gather context** (above).
2. **Identify opportunities** - what hasn't been tested, what might work better.
3. **Size the market** - the user runs the draft filters in their list tool (Apollo, Sales Navigator, Clay) and reads the total, or you estimate it from public numbers and say it is an estimate. Adjust the ICP until it fits the target.
4. **Draft the plan in chat**, with segments (or arms) for the mode.
5. **Get explicit approval** before you write the file.
6. **Write `plan.md`** (below).
7. **Hand off** to the next stage (Handoff below).

## Write the Plan

After the yes, write the plan to `./cold-email/{slug}/plan.md`, laid out as `references/plan-template.md` shows, and tell the user where it is. When `plan.md` already exists, update it in place and keep the parts the user did not ask to change, never start a second plan. The later stages write their own files.

## Handoff

The campaign is built stage by stage, each a skill of its own, each reading and writing files in the same workspace:

1. **search-strategy** - portable filters in `search-strategy.md`
2. **qualification** - who is in and who is out, in `qualification.md`
3. **segmentation** - `segmentation.md` and one folder per segment (AI, manual, or percentage arms)
4. **Per segment, Default included**: **campaign-strategy** (`strategy.md`) -> **email-copywriting** (`emails.md`) -> **email-review** (`emails_v2.md`) -> **prompt-writer** (`prompts.md`)

No stage sends email, pushes to a platform or asks for an account. The user loads the finished files into their own tools.

## Improvement Context

When the user brings results from an earlier campaign (which angles, segments and offers got positive replies, which did not), build the new plan on them: lead the summary with what worked and failed, refine or expand sub-ICP segments or test a new offer, never repeat a failed angle unmodified, and use the improvement-driven template in `references/plan-template.md`. Before you call an angle a failure, check that its numbers count positive replies from distinct contacts, not bounces or out-of-office answers.

## Recruiting campaigns

A recruiting campaign fills one role. Take the role from the user: the title, the hiring company, the place and remote policy, the pay range when there is one, the must-haves and the nice-to-haves. The plan has the same shape, with these changes:

- Offer: the role pitch. The title, the hiring company, the place and remote policy, the pay range when the role has one, and one concrete reason the job is good (scope, team, stack). Never invent pay or perks.
- Call to action: a reply, or a short call with the recruiter. Never a demo, a trial or a meeting about buying.
- Audience: the people who could do the job, described by what a profile shows. Write the filters for them with **search-strategy**.
- Qualification: the role's must-haves, written with **qualification**. Nice-to-haves never disqualify.
- Segments: angles for why someone would move, as in the segmentation stage's Recruiting campaigns section.
- Channels: by default LinkedIn first (a connection request with a short note, then a message once they connect), then work email only when LinkedIn did not reach them. Plan the email steps as that fallback: every email must make sense to someone who never saw the LinkedIn messages. When the user asks for one channel, plan that channel only: email only means work email steps and no LinkedIn steps, LinkedIn only means the LinkedIn steps and no email.
- Size: a candidate count the user gives ("up to 25 candidates") caps what is sourced, so an audience larger than the count is fine: never narrow the audience, or a place the user named, to fit it.
- Never plan on age, gender, race, religion, disability, family status or nationality.
- Never plan a sales campaign for a role.
