## Email Copywriting
_How to write email copy, block by block. On any conflict the hard rules (lint contract, word bands, CTA, signature) of **email-copywriting** win._

**0. The frame: a one-on-one favor, not a marketing email**

*   Write as one human typing to another because you found something that helps them: something on you, or a fix for a problem they have. Features and "we offer / our platform provides" framing are marketing-email tells: say what THEY get, in plain verbs.
*   Full frame, tests, and the deliberate-imperfection limits: `references/sound-human.md`.

**1. Value Proposition Compression (the core skill)**

*   Write the offer as ONE plain sentence first (deliverable + who it's for + what they get): "We'll send 3,000 personalized emails to your ideal clients on us." Everything else in the sequence supports it: proof, risk reversal, close. If you can't write it, go back to the research.
*   Kill objections in one line ("You don't need to pay anything, just sign up if you want it").
*   The bar: the two operator-written campaigns in `references/gold-standard.md`.

**2. Campaign Strategy Driven (When Strategy Provided)**

*   The segment's strategy (`## Strategy - <segment name>`) is the plan and your copy executes it: each email's **Goal**, **Hook**, **Content**, **Proof**, **CTA** and **Tone** guide the writing; its **Delay** is the step's wait days
*   Insert AI variable placeholders where the strategy specifies
*   The funnel type (click, reply or story) sets the technique, length and tone (`references/copywriting-guide.md`)

### Formatting
#### Basic Rules
*   **No markdown formatting** except links: no headings, no bold, italic or other text styles, no auto-formatted lists. Type bullets as simple dashes and numbered items as 1, 2, 3, 4
*   Email 1 to Google recipients follows the first-email rules in **email-copywriting**
*   **One link maximum per email, signature company link included.** In an email sent as plain text: the address typed as text without `https://` (`acme.com/report`), alone on its line, never a click-tracking link. In an email sent as HTML: a markdown link on a few plain words, `https` only, never a bare URL or link text that reads like a web address (`acme.com`): click tracking routes the link through a tracking domain, and a visible host that does not match reads as phishing
*   No em or en dashes; use only the simple dash from the keyboard
*   Numbers as digits: "40-50%", "3,000 emails", never "forty to fifty percent"

#### Variables
*   **AI variables:** `{{Title Case}}` in double braces, the name exactly as the strategy declares it, placed where the strategy says (`{{First Line}}`, `{{PS Line}}`, `{{Subject Line}}`, `{{Industry Hook}}`). The lint rejects `[First Line]`, lowercase and snake_case spellings; no alternate spellings like `{{Subject line}}`
*   **Lead variables:** `{camelCase}` in single braces: `{firstName}`, `{lastName}`, `{company}` (company name), `{companyDomain}` and `{title}` (job title). Never snake_case: `{first_name}` and `{company_name}` are wrong
*   Use only these five in copy. Other names on the lint contract's list of 38 are legacy names sending tools do not map, or often render blank at send: `references/lead-variables.md`

#### Subject Lines as AI Variables
*   **Default:** subject lines are AI personalization prompts, not static text. Use the `{{Subject Line}}` placeholder on every step (follow-ups included) and create a corresponding AI prompt
*   A static subject only when the user explicitly asks to test static options, it is part of a tested formula, or the strategy specifies it. When in doubt, default to the AI-generated subject

#### Layout & Readability
*   Write like a normal person, with lots of white space
*   Paragraphs of no more than three lines, one empty line between them, and an empty line after the greeting
*   Most people read on a phone: an email longer than one phone screen is probably too long, and the hook must be visible without scrolling

### Email Blocks
#### Key Principle: Flow is Everything
*   The whole sequence has to read as one email, not as sentences stitched together. A block can be one sentence, two, or the whole email
*   AI variables should blend in: they shouldn't feel like "insert personalization here"

#### One Idea Per Email
Every email drives **one idea** home: one case study, or one offer. Add a supporting element only when it reinforces that idea: a testimonial that makes the offer sound better stays, one that distracts from it goes.

### Hook
#### What Makes a Good Hook
**Most reliable:** insightful + relevant information, something they didn't know that matters to their business. Ask the client for little-known facts their audience needs.

**Example:** "HubSpot backs up your data for seven days only. After that, if you lose it, you lose it." Insightful, useful, probably unknown.

**With AI variables:** `{{First Line}}` often serves as the hook. Write the template so the body flows on from it.

#### Hook Strategies
**1. Questions (Use Carefully)**
*   Questions are marketing patterns: avoid them unless one genuinely makes sense
*   Avoid: "Did you know that this thing happened?" (too generic)

**2. Describe the Situation/Pain Point**
*   Mention the pain, don't describe it, and make it urgent

**3. Statistics (Use Sparingly)**
*   Stats are an overused marketing pattern. Be dramatic instead: not "80% of companies don't back up their data" but "Almost no one backs up their data"

**4. Be Controversial (Within Reason)**
*   Speak like this is an issue you deeply care about. If 80-90% of your audience will understand, that's good enough

**Example Hook:**
"Almost no one has someone in charge of data backups. And when something goes wrong, which does in three out of four cases, companies lose data permanently because no one else besides you are tasked to protect your data. That costs you money."

### Body
The body supports the hook. When the hook is a personalized icebreaker, the body becomes the real hook.

#### Three Primary Categories of Body Copy
**1. Information:** value proposition (most important), outcomes, bold claims, pain points, solutions, stories. Never a feature list: the mechanism gets one plain clause at most. A compelling value prop can be enough alone: "Our business saves 20% of your AWS bill".

**2. Social Proof:** case studies (all the proof elements together), testimonials, results, statistics, name dropping (customers this reader's vertical knows).
*   Generic market percentages ("80% of companies...") read like marketing: use words ("almost no one") or "4 out of 5"
*   A specific, true count from a real customer is proof, not a statistic: "7 meetings per 10k contacts" sells
*   Never a `%` or `$` in a subject line, and never stack several figures in one sentence (`references/spam-words.md`)

**3. Risk Reversal:** objection handling, guarantees, trials and samples (never the word "free" in copy, see `references/spam-words.md`). It matters less in cold email, where the goal is a reply, not a purchase. The exception is a compelling offer: "We'll create 10 LinkedIn posts on us. If they don't beat your current performance, we'll pay you $500."

### CTA (Call to Action)
#### CTA Rules
**Every** email has one CTA that tells the prospect clearly what to do.

**What NOT to do:**
*   Two CTAs, two questions, or a long multi-line CTA
*   Marketing patterns ("click here to learn more", "reply yes if interested")
*   A soft diagnostic question as the CTA ("Do you have a system for X?", "Is it worth a look?"): ask for the meeting

**What TO do:**
*   **Every email's CTA asks for the real offer** (the call, demo, walkthrough, or sample), including Email 1, which carries the strongest version of that ask
*   Vary the phrasing of the same offer across the sequence

#### Two Types of CTAs
Follow the strategy's CTA approach when it names one.

**1. Reply-based:** asking for a call, or gauging interest when the email is about the offer (after "10 LinkedIn posts on us"). Use replies to drive real sales conversations.

**2. Click-based:** sharing a lead magnet, PDF, tool, case study or video. More people click than reply, but a click is worth less: use clicks for wide distribution. A click CTA carries the email's one link, so the signature company name stays plain in that email.

### Signature

**HARD RULE: every email signs off with `{sender_signature}` on its own line, after the CTA.** The sending tool swaps it for the sending inbox's own signature. Never hand-write the closer, name and title as a literal signature.

**When the sending tool has no signature variable**, use a two-line block with only `{sender_first_name}` and `{sender_last_name}` as sender variables.

**Format:**
```markdown
Cheers,
{sender_first_name} {sender_last_name} - [Acme](https://acme.com)
```

The company name is a literal client value from context, not a sender variable. Add the sender's job title before it (`- <their title> at [Acme](https://acme.com)`) only when the plan, the sender's own profile or approved company context states it for the person who sends.

**Company name as a link (DEFAULT in the two-line block):** link the client company name in the signature. That link is the email's one link (at most 1 link per email). In an email whose CTA already carries a link, write the company name plain.

- **Default URL:** the company's root domain homepage, from the client's website in the company context; strip `www.`; always `https://`.
- **Deep links are fine when they fit** (`https://acme.com/pricing`): a product page, case study or vertical landing that is a stronger click for this campaign.

**Placement:** the signature (the `{sender_signature}` line or the block) goes after the CTA. A PS variable (`{{PS Line}}` / `{{Final PS Line}}`) goes on its own line **after** the signature. Signoff choice by audience: the Signature rules in **email-copywriting**.

**What to avoid:**
*   A hard-coded sender name, or any sender variable besides `{sender_signature}`, `{sender_first_name}` and `{sender_last_name}`
*   An unlinked company name (plain `Acme`), except in an email whose one link is the CTA
*   Extra social-proof lines, taglines, phone numbers, or a second link
*   Different signature complexity by email position

### PS Line
The PS is one of the strongest lines in a cold sequence, but everyone uses it: at most 1-2 emails of the sequence (default: Email 1 and the last email), never every email.

*   **Uses:** a personal reference (`{{PS Line}}` is made for it), a second idea that supports the main one (the body carries the offer, the PS carries quick social proof), a good joke, never a cheesy one
*   **Tone:** more casual and personal than the body, not unprofessional
*   A static PS next to `{{PS Line}}` complements the personalized line and never repeats it

## What to avoid

- All salesy and marketing language: "Quick follow-up", "Noticed that", "Just wanted to share" and the rest.
- The marketer's chair. If the email is a list of what "we" do or offer, it's a brochure: rewrite it as a note about what this one reader gets.
- A warm-up before the point. Open with the best piece of information you have: not "Quick follow-up - most advisors know retention beats acquisition" but "Retention beats acquisition".
- **In the last email, never announce it as a follow-up or last attempt.** Banned: "Last email", "Last note from me", "Just following up", "Following up", "Circling back", "Checking in", "Wanted to follow up", "Bumping this", "One last try". This rule keeps getting violated, and email-review rejects on it. The final email opens on a real idea and closes on the offer CTA.
- **Spam words over budget:** NEVER tier zero, HIGH tier aim for zero, max 1-2 MEDIUM per email, subject lines fully clean. "free" and "credit card" are hard-banned. The tiers and safe alternatives are in `references/spam-words.md`. Apply it while drafting, not just at review time.
- **A false offer claim:** no "no card needed" if a card is required. Every claim must match the client's real offer.
- **AI-tells:** the lexicon (delve, leverage, seamless, "I hope this email finds you well"...), the structures ("It's not just X, it's Y", tidy triads, metronomic sentences) and the human-voice techniques are in `references/sound-human.md`. Draft in the ICP's language per the Voice Card, and read every email aloud before handing it off.
