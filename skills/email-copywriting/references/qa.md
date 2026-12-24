## QA (Quality Assurance)

Run QA every single time.

### Email Copy QA Checklist
1. **AI Review:** grade the copy against the Scoring Criteria, then answer the Questions to Ask Yourself.
2. **Strategy Alignment:** does the copy follow the client's strategy?
3. **Spam Word Count:** count every spam word per email against `references/spam-words.md` and report it as `word (tier)`
4. **First lines:** run the four first-line checks and the bridge rule below on every static opener and on 3-5 filled samples
5. **Complete exercises** from `references/extra-info.md`

## Scoring Criteria

Grade each criterion from **1 to 5**. Answer in a table (Criteria, Score, What's good, What's bad, What to improve, with the before and after), then give the total score.

AI variables fill with details from the prospect's LinkedIn or website, and the emails go out in one reply thread, so a follow-up has the context of the earlier ones.

### Confusedness Score

1. **Clear CTA:** only 1, and the email's only goal is to move the prospect to the next step in the sequence
2. **Clear ICP**
3. **Clear value proposition**
4. **At most 1 question**

### Tone & Style

1. **Conversational tone:** like talking to a colleague
2. **Reading level:** 6th-8th grade
3. **Active voice**
4. **Specific benefit** for their business, not a feature
5. **Word choice:**
   - **Spam words are tiered and budgeted** (`references/spam-words.md`). Fail an email with any NEVER-tier word ("free", "credit card", phishing vocabulary, scam cluster), 2+ HIGH-tier words (guarantee, discount, limited time, act now, click here...; aim for zero) or 3+ MEDIUM-tier words (cost, price, offer, deal, opportunity, ROI, sales, money...; budget 1-2). Subject lines: zero tiered words, no `$`/`%`/stacked numbers
   - In the body, a single specific figure is fine ("$1,850 in value"); stacking figures with urgency or deal language is not
   - No superlatives or reactions ("impressive," "fascinating," "revolutionary," "remarkable," "inspiring," "caught my attention," "caught my eye"), no buzzwords, no AI-tell vocabulary or structures (`references/sound-human.md`)
   - **No false offer claims:** do not say "no card needed" if a card is required. Verify every offer claim, price, time and metric against the client's real offer before passing it; never invent one

### Email Formatting

1. **Has personalization variables:** every `{{Title Case}}` variable in the copy has a personalization prompt of the same name for this segment
2. **Has signature:** every email ends with `{sender_signature}` on its own line, or, when the sending tool has no signature variable, the two-line block: signoff line, then `{sender_first_name} {sender_last_name} - [Acme](https://acme.com)` with the client's real company, and the sender's job title before it (`- <their title> at [Acme](...)`) only when the context states it for the person who sends. Reject a title nothing states. In the two-line block the linked company name is the email's one link (default root domain homepage; deep link OK when it fits), plain only in an email whose CTA carries the one link. Reject a hard-coded sender name or a missing signature.
3. **Length (word bands):** static body (prose + CTA, excluding the greeting, the `{{...}}` AI-variable lines, and the signature block): Email 1 50-80 words, follow-ups 30-60. Over the band = fail, except one value-stack email per sequence (~100 words as a numbered list of real numbers). Punchy, not staccato. Separately, the lint counts the whole body (greeting through signature and PS) and needs 40-180 words.
4. **Mobile-friendly:** short lines, scannable, lots of spaces
5. **2-6 emails** in the sequence (default 3)
6. **Spelling and grammar:** names, companies, links, numbers, and offer claims must be perfect. Do NOT fail the copy for 1-2 deliberate casual imperfections per sequence (a lowercase start, a missing comma, shorthand like "btw"/"thats"): that is intended human voice (`references/sound-human.md`). Fail only misplaced or excessive ones. A copy style (`references/copy-styles.md`) sets its own limits for length, layout, signature and imperfections.

## Questions to Ask Yourself

Read each email as a cold prospect who receives it. Answer in a table (Question, Pass or No Pass, Why this answer, What to improve). Fill What to improve, with the actual rewrite, only on a No Pass the copywriter needs to fix.

- **Clarity:** Can a 12-year-old understand this, with no jargon? (Fine if 80%+ of the ICP would understand the term.) What is the ONE thing this email wants them to do, and is it crystal clear? Would I understand it knowing nothing about the company? Does it flow from line to line and from email to email?
- **Recipient focus:** Why should THEY care (not why you care)? What problem does it solve for them, and how does it make their life easier, better or more profitable? Is it more about them than about the sender?
- **Credibility:** Why should they believe it: is there proof, and can every claim be backed up? Would I respond to it? Does it sound like every other sales email they get?
- **Emotional impact:** What emotion does it trigger (curiosity, urgency, FOMO, relief)? Does it interrupt the pattern or blend into their inbox? Would they think "finally, someone gets it"?
- **Technical execution:** Is it scannable in 10 seconds, good on mobile, with a CTA that takes no thought?
- **The Ultimate Test:** If I were them, would I do the next step (click/reply) or delete? *Be brutally honest.*

### First lines: failure-to-fix pairs

A first line holds one fact the reader could verify on their own site in ten seconds. Persuasion belongs in the body. The four checks (a specific, checkable fact; no first person; no praise or reaction; no hedging) and the 8-20 word length are in **email-review**. When a line fails, subtract the opinion and keep the fact. Teach and report with pairs like these, never with a long list of passing lines: later batches fail words earlier batches let through ("unique", "seamlessly", "recently", "aligns with").

| Failure | Example | Fix |
|---|---|---|
| Praise | "Your impressive client roster stands out." | Name them: "Your client roster includes Nike and Adobe." |
| First-person pitch | "Your culture aligns with my approach to hiring." | Describe their process only: "Every hire at Acme ships code in week one." |
| Reaction | "Your new store launch caught my attention." | Delete the reaction; keep the fact: "Acme opened its fourth store, in Leeds, in March." |
| Hedging | "Acme appears to specialize in dental clinics." | State it: "Acme builds booking systems for 300 dental clinics." |
| Speculation | "Pricing is likely a key factor for your buyers." | Claim only what the source supports, or leave the line blank |
| Buzzword | "Your innovative wearables platform..." | Say what it does: "Your ring tracks sleep and heart rate overnight." |
| Filler | "You recently launched a new ERP integration now." | Cut "recently" and the trailing "now"; name the ERP |

Before you pass a line: could a stranger verify it from the company site or LinkedIn? Does it still stand with every adjective removed? Is the sender mentioned anywhere (rewrite if so)? Is it in the prospect's language (an English line built from a non-English page reads as a translation)?

**Batch signal.** Report how many samples pass. Pass rates of 30-75% are normal; under about 40%, the prompt needs tighter anchoring on concrete facts before it needs more banned words. A blank line where the source had nothing specific is correct, never a reason to force one.

### The bridge: examples

The first static sentence must follow from the opener. A true, specific line can still fail here.

- Pass: the site shows a hosting placeholder page, and the next sentence offers a small replacement site.
- Fail: a studio with a complete gallery and booking site, pitched "a small first page". The fact is true and the offer reads blind.
- Fail: a long-established multi-location brand pitched a starter package. Route it to another tier or skip it.
- Fail: a line that lists products ("offers X, Y and Z") or starts with "<Company> provides": brochure copy that sets up nothing.
- Wrong buyer, not wrong bridge: a company that sells the same service as the sender, or an in-house employee at an unrelated firm. That is a qualification fix.

### List Building QA
1. **Title Verification:** check accuracy
2. **ICP Fit:** random check ~50 leads of the segment's list (the CSV or your list tool)
3. **Preview Testing:** merge a few real leads into the copy (the sending tool's preview, or by hand from the CSV) and check that every variable fills
4. **AI Lines Review:** run the first-line checks above

### Version Control
- `emails.md` is the draft and `emails_v2.md` the reviewed copy; keep both. Fixes to a sequence that is already sending replace its steps in the sending tool
- Variants (A-D) of a step are live A/B arms that send to prospects. Add one only for an A/B test the user asked for, never to hold review fixes
