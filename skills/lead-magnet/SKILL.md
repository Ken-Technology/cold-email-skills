---
name: lead-magnet
description: Propose lead magnets a company can actually deliver, for click-based and reply-based cold-email campaigns. Use when the offer is weak or missing. Triggers on "I need a lead magnet", "what can we offer instead of a demo", "lead magnet ideas".
---

# Lead Magnet Skill

Design lead magnets that attract the client's ideal customers and make them more likely to buy the core offer, for click-based campaigns (landing pages, downloads) and reply-based ones (trials, guarantees, done-for-you).

This is the optional offer stage of the campaign workflow (**create-campaign**, also installed as **cold-email-campaign**): run it before the plan when the client has no strong offer, or when the user asks for offer ideas. This skill designs the lead magnet; the client builds it on their own site or in their own tools.

## Required inputs

- **The campaign workspace** (`./cold-email/{slug}/`, passed by the orchestrator): read `research.md` there and write `lead-magnets.md` there. Without one, work from what the user gives you and return the output in the chat.

## The rule: only real lead magnets reach copy

A concept is a recommendation until the client has built it and confirmed it is live. campaign-planning, campaign-strategy and email-copywriting reference or link a lead magnet only when it really exists. Never invent a guarantee, a price, a trial length, a result or a statistic: every one comes from the client's research or the client.

## Core Philosophy

Give away the secrets, sell the implementation: the lead magnet should be worth more than the core offer costs, before the prospect buys anything.

## Two Campaign Types

Design every lead magnet for one of these funnels:

| | Click-Based (Landing Page Funnel) | Reply-Based (Conversation Funnel) |
|---|---|---|
| **Flow** | Cold email -> click -> landing page -> download or signup -> nurture sequence | Cold email -> interested reply -> sales conversation -> close |
| **Best for** | SaaS products, digital tools, content-driven offers | Services, agencies, high-touch B2B, done-for-you offers |
| **Lead magnets** | Calculators, guides, scorecards, free tools, AI apps, templates | Free trials with guarantee, done-for-you samples, audits, strategy sessions |
| **Email goal** | Clicks | Positive replies |
| **End goal** | Sign-ups, downloads, free trial activations | Meetings booked, demos, pilot projects |

A reply-based lead magnet is the offer itself, written into the email: it needs no landing page.

## Five Qualities Scoring Framework

Score every concept 1-5 on each quality. Recommend it only at an average of 3 or more.

| Quality | 5 | 1 |
|---------|---|---|
| **Solves Narrow Problem** | A specific daily pain of the persona, with a measurable cost | Vague, nice-to-have |
| **Scalable** | Fully automated for unlimited prospects | 1:1 manual work per lead |
| **Quick to Consume** | Instant value (< 5 min) | Hours of setup |
| **Reveals Bigger Problem** | Clear "aha" moment that leads to the core offer | No connection to the product |
| **Data-Driven** | Personalized data or benchmarks | Generic advice |

## Lead Magnet Types by Tier

- **Tier 1: Problem Revealers** diagnose an issue the prospect doesn't fully see; best for problems that worsen over time. Audits, assessments, benchmarking tools, scorecards, AI-powered competitive analysis, custom report generators.
- **Tier 2: One-Step Solutions** solve one piece of a multi-step process; best for complex B2B workflows. Templates, calculators, single-purpose apps, Chrome extensions, Slack/Teams bots, workflow automation templates.
- **Tier 3: Samples & Trials** give limited access to the core offer; best for recurring problems. Free trials (14/30-day, usage-based), freemium plans, "Done For You" samples (one file or task free), done-for-you setup of one feature, AI prototype access.

## Performance Ratings Summary

From tested lead magnet performance data:

| Rating | Ideas |
|--------|-------|
| 5-star | Free public feature, Mastermind/Community, AI Advisor, "Done For You" Sample, Single-Purpose App |
| 4-star | Scorecard, Video Course, Simulation Environment, Gamified Learning, Done-for-You Setup, AI Competitive Analysis, Freemium Plan, Free Trial, Usage-Based Trial, AI Prototype Access, Limited Premium Feature Access |
| 3-star | Maturity Assessment, Custom Report Generator, Case Studies (best practices, failed implementations, general), Interactive Product Demo, Strategy Session, Developer Sandbox/API Access |
| 2-star | Calculator with Benchmarks, State of Industry Report, Trend Prediction Report, Ultimate Guide/Ebook, Curated Toolkit/Resource Library |
| 1-star | Templates, PDF Checklist, Optimization Toolkit, Expert Interview Series, Quick Start Blueprint, ROI Calculator, Process Automation Scripts, Team Productivity Audit |

Aim for 4-star or above. 3-star is acceptable when the client's constraints demand it. Below 3-star needs strong justification.

## Advanced Strategies

- **Trojan Horse**: a free tool that works alone but 10x better with the client's product.
- **Habit Builder**: a daily-use tool the prospect outgrows into the product.
- **Predictive Power Play**: AI that predicts a problem before it happens, with the product as the solution.
- **AI Employee Preview**: an AI agent that does real work; the upgrade is more agents or the full platform.
- **Network Effect Play**: gets more valuable as more people use it (benchmarks built from anonymous user data).

## Hook Formulas

For the email that promotes the lead magnet:

1. **The Shocking Stat**: "[X]% of [target] lose $[Y] annually due to [problem]"
2. **The Comparison**: "Companies using [old way] are [X]% less efficient than those using [new way]"
3. **The Hidden Cost**: "The average [persona] doesn't realize they're wasting [time/money] on [problem]"
4. **The Competitive Intelligence**: "Your competitors are already [doing X] - here's how to catch up in 5 minutes"
5. **The Compliance Urgency**: "New [regulation] means you need to [action] by [date] or face [consequence]"

Fill the brackets only with numbers and facts from the client's research or a source you can name.

## Reply-Based Design Principles

For service and agency offers, where the lead magnet sits in the cold email itself:

- **Done-For-You Samples**: a small piece of work for free as proof. Specific enough to show expertise, small enough to scale.
- **Guarantee Structures**: performance ("X results or you don't pay"), time-limited ("Results in Y days or money back") or risk reversal ("We cover setup costs, you only pay for results"). The guarantee IS the lead magnet: it removes the objection. Offer one only when the client offers it, with the client's own numbers and terms.
- **Free Trial Frameworks**: a pilot project (small scope free, full engagement if they like it), limited access (one feature or module), or time-boxed full access.
- **Risk Reversal Patterns**: move ALL risk from buyer to seller, make the worst case clearly defined and acceptable, and stack guarantees when possible (performance + timeline + satisfaction).

## Workflow

### Step 1: Understand Client

- Read `research.md` in the campaign workspace - ICP, value prop, current offers, pain points, proof
- Read `lead-magnets.md` there, when it exists - lead magnets already designed, and each one's status
- Read what the user gave you - existing lead magnets, case studies, offers tested in earlier campaigns and how they did

### Step 2: Load Reference Material

Read `references/lead-magnet-guide.md`: all 37 ideas with the campaign type each fits, ideas per industry, the strategy playbook and reply-based offer templates.

### Step 3: Assess Existing Lead Magnets

What does the client already have (case studies, tools, PDFs, free trials)? What was tested in past campaigns, and what worked? What is missing?

### Step 4: Generate Concepts

Generate 3-5 concepts, at least 1 click-based and 1 reply-based. For each:
- Score it against the Five Qualities
- Match it to the client's resources, and weigh build effort against expected impact
- Plan the build in the client's brand and voice: every page, PDF or tool a prospect sees carries the client's logo, colors and fonts, and reads like the client's own website

### Step 5: Get User Input

Show the concepts with scores and rationale. Ask which ones fit the client's capabilities, whether the client has the resources to build and deliver them, and about any preferences or constraints.

### Step 6: Detail Selected Concepts

Write each selected concept in the output format below.

## Output Format

```markdown
## Lead Magnet [N]: [Title]

**Type**: [Problem Revealer / One-Step Solution / Sample & Trial]
**Campaign Type**: [Click-based / Reply-based / Both]
**Rating Tier**: [5-star / 4-star / 3-star]
**Status**: [idea / being built / live at <link>]

### Hook
[One powerful sentence using specific data/problem that creates urgency]

### Problem Solved
[The narrow, specific problem this solves AND how it reveals the need for the broader solution]

### Quality Scores
| Quality | Score | Rationale |
|---------|-------|-----------|
| Solves Narrow Problem | X/5 | [Why] |
| Scalable | X/5 | [Why] |
| Quick to Consume | X/5 | [Why] |
| Reveals Bigger Problem | X/5 | [Why] |
| Data-Driven | X/5 | [Why] |
| **Average** | **X/5** | |

### Implementation Plan
- **Format**: [Software tool / PDF / Landing page / Email offer / etc.]
- **Build effort**: [Low / Medium / High]
- **Delivery mechanism**: [Link in email / Attached / Reply to get / Auto-delivered]
- **Steps**: [Numbered list of what needs to happen to create this]

### Email Integration
- **How it fits in the email sequence**: [Where in the sequence does this appear?]
- **CTA style**: [Click link / Reply to request / Book a call]
- **Example email hook**: [1-2 sentence example of how to reference this in the cold email]
```

## Integration with Other Skills

```
client-research -> lead-magnet -> campaign-planning -> campaign-strategy -> email-copywriting
```

- **campaign-planning**: the plan's Offer and CTA come from these recommendations, once the client agrees to the offer. It can test several lead magnets across campaigns.
- **campaign-strategy**: the selected lead magnet sets the funnel type and appears in the blueprint's CTAs.
- **email-copywriting**: the hook and the email integration notes guide the copy. A click-based email links to the landing page only once the page is live.

## Output Handling

**With a campaign workspace:** after the user confirms, write `lead-magnets.md` at the workspace root (`./cold-email/{slug}/lead-magnets.md`), one `## Lead Magnet [N]` section per recommended concept, in the output format above. Keep one file, never a duplicate: when it exists, keep the entries already there and update each one's **Status**.

**Standalone, or ideas only:** present the output in the chat.

Then tell the user which concepts you recommend and why.
