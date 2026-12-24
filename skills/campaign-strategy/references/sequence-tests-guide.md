# Email Sequence A/B Testing Guide

Small tests inside one campaign that refine HOW it is executed: subject format, body length and structure, PS line, CTA phrasing, timing. The campaign plan (`plan.md`) owns WHAT is tested, so never duplicate it here:
- ICP testing (different personas)
- Messaging Angle testing (different hooks/pain points)
- Lead Magnet testing (different offers)

**Every test is judged on** reply rate, positive (interested) reply rate or click rate. Count replies as distinct contacts and leave out out-of-office. Opens are never reported or used as a goal or a primary metric.

## Testable Variables

| Element | Test | Variant A | Variant B |
|---|------|-----------|-----------|
| **Subject line** | Personalization | AI-generated `{{Subject Line}}` | Static curiosity hook |
| | Length | Short (2-3 words): "outbound at {company}" | Longer (5-6 words, the top of the limit): "more demos for {company} this quarter" |
| | Format | Question: "Struggling with X?" | Statement: "Most CTOs miss this" |
| | Specificity | Company reference: "{company} growth" | Role reference: "For CTOs scaling teams" |
| **Opening hook** | AI first line | Include `{{First Line}}` | Direct value statement (no personalization) |
| | Style | Question: "Have you noticed..." | Observation: "Scaling sales at {company}..." |
| | Personalization source | Role-based: "As a VP of Sales..." | Company-based: "Saw {company}'s growth..." |
| **Body** | Length | Short (3-4 lines, the bottom of the band: about 50 static words in Email 1, about 35 in a follow-up) | Long (5-7 lines, the top of the band: about 75 in Email 1, 55 in a follow-up) |
| | Format | Paragraph (flowing prose) | Bullets (scannable list) |
| | Points | One focused benefit | 2-3 quick benefits |
| **PS line** | Inclusion | Include AI-generated `{{PS Line}}` | No PS line |
| | Content type | Personal (location/school reference) | Professional (role observation) |
| | Placement | Email 1 only | Email 1 and the last email (never the middle emails) |
| **CTA** | Commitment level | Lighter ask for the offer: "Want me to send the sample?" | Heavier ask: "Want me to walk you through it this week?" |
| | Format | Yes/no: "Want me to walk you through it?" | Either/or: "Want the walkthrough by email, or on a call?" |
| | Specificity | Open: "Want a walkthrough?" | Specific: "Can I walk you through it Tuesday?" |
| **Tone** | Formality | Casual: "Hey", conversational | Professional: "Hi", polished |
| | Confidence | Humble: "We might be able to help..." | Assertive: "We've helped 30 companies..." |
| | Personality | Matter-of-fact: standard copy | Playful: humor, creative elements |
| **Copy style** | The whole look (see Copy style tests) | The usual style | The same emails, all lowercase, iPhone or two-liner |
| **Timing** | Delay pattern | Short: 2-2-3 days between emails | Long: 3-4-5 days between emails |
| | Sequence length | 4 emails | 5 emails |

- **Body length:** both variants stay inside the lint's bands (Email 1 50-80 static words, follow-ups 30-60). A variant over its band fails review, and a shorter close with no PS falls under the 40-word body floor.
- **CTA:** every variant asks for the offer, Email 1 included, and none names a time commitment ("15 min"). A diagnostic question ("Curious if relevant?", "Thoughts?", "Worth a look?") is not a CTA, so it is never a variant.
- **Timing** tests change the whole sequence: run one only with a clear hypothesis about timing.

## Section Format

The test sits under `### Sequence Tests` in the segment's strategy section, so its parts are `####` headings:

```markdown
### Sequence Tests

#### Test Context
**Plan Test Variable**: [the plan's macro test, e.g. Messaging Angle (guarantee vs ROI)]
**Supporting Hypothesis**: [how this micro-test supports the macro test]

#### Active Test
**Test Name**: [e.g. PS Line Inclusion Test]
**Variable**: [what is being tested]
- **Variant A (Control)**: [the default approach, e.g. AI-personalized PS line after the signature]
- **Variant B (Test)**: [the alternative, e.g. no PS line, the email ends after the signature]
- **Hypothesis**: [why B might outperform A, e.g. the guarantee message is already strong; a PS may dilute it]
- **Primary Metric**: [Reply rate / Positive reply rate / Click rate]
- **Affected Emails**: [e.g. "Email 1 only", "All emails", "Emails 2-3"]
- **Sample**: [baseline rate, smallest lift worth acting on, replies and sends each variant needs (see Sample Size)]

**Implementation for email-copywriting:**
[Clear instructions for writing each variant, e.g.
- Email 1: two versions, one with {{PS Line}}, one without
- Email 4: two versions, one with {{Final PS Line}}, one without
- Emails 2-3: no variants]
```

### Alignment with the plan's macro test

| Plan tests | Compatible sequence tests | Why compatible |
|------------|---------------------------|----------------|
| Messaging Angle | Subject format, PS line, body length, proof placement (case study in Email 1 or built up to in Email 3) | Same audience, same offer, different delivery |
| ICP | None | Keep execution identical to isolate the ICP |
| Lead Magnet | CTA phrasing ("Want me to send the PDF?" vs "Want me to walk you through it on a call?"), proof placement | Same audience, refines how the offer is delivered |

## Decision Framework

Propose **1 test** only when every answer is yes; otherwise skip tests:

1. **The campaign has a plan.** Read its testing hypothesis. No plan: establish the baseline first.
2. **The plan's macro test is not ICP.** With an ICP test, skip sequence tests and keep execution identical, to isolate the ICP. Messaging Angle and Lead Magnet tests allow a sequence test.
3. **It is not the client's first campaign,** which sets the baseline.
4. **The segment reaches the sample** (see Sample Size): contacts at least 2 × the sends per variant the test needs. Fewer: skip tests, because the test can only come back inconclusive, or crown noise.
5. **There is a clear hypothesis with reasoning.** "Let's just try something" is not one.

## Copy style tests

The same emails in two styles (`references/copy-styles.md`): the offer, facts and ask do not change, only how the email looks. The style is the one variable of this test, so the length, tone, sign-off and PS a style changes count as one change, and so do the restyled per-lead lines. That replaces "What Stays Constant" and "More than one variable" below for this test only.

- **Variant A is the usual style. Variant B is one of three:** `lowercase`, `iphone` or `two_liner`. Pick the one closest to how this reader's peers write, and say why.
- **Write B on every email of the sequence.** A lead keeps one variant from the first email to the last only when every email has the same number of variants.
- **B's per-lead lines are A's, rewritten in the style,** never new ones, in variables of their own: "Lines the AI writes per lead" in `references/copy-styles.md`. The subject too, in `lowercase`.
- **Name the steps exactly** `{title} - Usual` for A and `{title} - Lowercase`, `{title} - iPhone` or `{title} - Two-liner` for B (25 characters at most, so keep the title short).
- **The sample can come from several campaigns:** one segment does not have to reach it. Compare A and B inside each segment, add up the differences of all your campaigns that test the same style, by those step names, and read them when the total reaches the sample.

## Integration with Downstream Skills

1. **campaign-strategy** defines the test under `### Sequence Tests` in the segment's `strategy.md`.
2. **email-copywriting** reads that strategy and writes Variant B as a `### Variant B ({desc})` section under the same `## Email N` heading as Variant A in the segment's `emails.md`.

### Before sending vs while sending

Variants are A/B arms: every variant sends to its share of the segment. Plan a test before the first send. Once the sequence is sending, a structural copy change replaces the steps in the sending tool, never a new Variant B; add a variant then only when the user asks for a new A/B test. Any sequence change on a client's sending campaign needs a yes that names that client.

### What Stays Constant Across Variants

- ICP targeting (the search filters in `search-strategy.md`)
- AI personalization variables (their definitions)
- Messaging angle (the strategy's core positioning)
- Offer/Lead magnet (the strategy's funnel type)

Only one delivery element of the tested emails varies: subject format, opening hook, body structure or length, PS line, CTA phrasing, proof placement, tone or timing.

## Anti-Patterns (What NOT to Do)

- **A test that conflicts with the macro test.** The plan tests guarantee vs ROI messaging, and the sequence test compares a playful with a professional tone: that changes the message too.
- **More than one variable.** Short body, PS line and casual tone against long body, no PS line and professional tone: which caused the difference?
- **A test without a hypothesis.** "Let's just test different subject lines to see what happens": no expected outcome, and no reason why one might win.
- **A test below the sample.** 5,000 contacts split 50/50 is 2,500 per variant, about 25 replies each at a 1% reply rate: enough to see a doubling and nothing smaller. A +30% lift needs about 20,000 sends per variant at that rate, so noise will overwhelm the signal.

## Sample Size

Size a test by replies, not sends. At cold email reply rates a few hundred sends per variant hold a reply or two, and any gap between two variants that small is noise. "Replies" here means the primary metric's events, counted as distinct contacts: replies, interested replies or clicks.

1. **Baseline rate**: the primary metric's rate on the client's earlier campaigns to a similar audience. With no earlier campaign there is no baseline: skip the test.
2. **Smallest lift worth acting on**: choose it before launch, and plan for the lift you honestly expect. One copy change rarely doubles replies.
3. **Replies the control variant needs** to show that lift (80% power, 5% two-sided), and the sends that takes: **sends per variant = replies needed / baseline rate**.

| Lift to detect | Control replies needed | Sends per variant at a 1% rate | At a 0.2% rate |
|----------------|------------------------|--------------------------------|----------------|
| 2x (+100%) | 25 | 2,500 | 12,500 |
| +50% | 80 | 8,000 | 40,000 |
| +30% | 200 | 20,000 | 100,000 |
| +20% | 430 | 43,000 | 215,000 |

For another lift L (0.3 for +30%), replies needed ≈ 8 × (2 + L) / L².

4. **Minimum**: 25 replies expected in the control variant, whatever the lift. Below that not even a doubling can show.
5. **Write it down** in the test's `**Sample**` line before launch: baseline rate, lift, replies and sends per variant. The segment needs at least twice those sends.

Interested replies run far below all replies, so a test judged on positive reply rate needs several times the sends of one judged on reply rate.

## Evaluation Guidelines

Read the test once, when it reaches its planned sample:

1. **Wait for the planned sample** - both variants sent their planned sends and the sequence finished for those contacts, so late replies count. Do not stop early because one variant looks ahead, and do not extend a test that came back inconclusive: reading as you go turns noise into winners.
2. **Check the replies first** - read their classification (interested replies filed wrong skew the result) and check bounces (a variant whose sends bounced did not get a fair test)
3. **Compare primary metric** between variants, with the counts next to each rate: "B: 31 replies of 2,540 sends, A: 24 of 2,515"
4. **Check significance** - with an even split, the gap is real (5% two-sided) only when the difference in replies is at least 2 × the square root of their sum. 40 against 62 holds: 22 is more than 2 × √102 ≈ 20. 24 against 31 does not: 7 is less than 2 × √55 ≈ 15, though B has 29% more replies. A relative gap alone proves nothing.
5. **Call it inconclusive when it does not hold** - a valid result, not a failure: no difference big enough to see at this size. Keep the control.
6. **Document learnings** in `improvement-log.md` in the campaign folder
7. **Apply a winner** to future campaigns only when it held; after an inconclusive test, test a bolder change instead

### Success Criteria Template

```markdown
**Test Results: [Test Name]**
- Variant A: [rate] ([replies] of [sends])
- Variant B: [rate] ([replies] of [sends])
- Difference: [+/-X%], [holds / does not hold] (difference in replies against 2 × the square root of their sum)
- Winner: [A/B/Inconclusive]
- Sample: [planned replies and sends per variant; both reached it: yes/no]
- Learning: [What we now know]
- Next action: [Apply winner / Keep the control and test a bolder change]
```
