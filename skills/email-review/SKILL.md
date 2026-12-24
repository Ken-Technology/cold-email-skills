---
name: email-review
description: Review cold-email copy against hard rules, score it 1-5 and list every fix, iterating until it clears 4.5. Use after drafting a sequence and before sending it. Triggers on "review my cold email", "score this sequence", "check this copy".
---

# Email Review Skill

Review a segment's `emails.md` against the lint contract, the critical copy rules, the QA checklists and client preferences. Score it 1-5. **Pass = score >= 4.5 and zero HARD/REJECT violations.** On pass, write the fixed copy to `emails_v2.md` in the segment folder. On fail, write nothing and hand revision instructions back to **email-copywriting**. When you review your own fresh draft (self-review before handing copy back), apply the same checklist and fix every violation before returning the copy.

Loop with **email-copywriting** until the copy passes, at most 3 rounds; after the third failed round, show the last review and let the user decide (accept the open issues, or change the strategy). You only read and write files: sending and launch happen in the user's own tools.

## Inputs

- **Segment folder:** `./cold-email/{slug}/{n} - {segment-slug}/` (`0 - default/` for the Default segment). Ask when the user has more than one.
- **The copy:** the segment's `emails.md` from **email-copywriting**, or a draft the user pastes.
- **The offer and ICP to check claims against:** `research.md` in the campaign folder, `notes.md` when it exists, the company files from **knowledge-setup** when the user keeps them, and any research the user provides.
- **Strategy and ICP Voice Card:** the segment's `strategy.md`, and the Voice Card in the `## Notes` section of `emails.md`.
- **The segment's AI variables:** the `###` headings of the segment's `prompts.md` when **prompt-writer** has run; otherwise the AI variable list in `strategy.md`.

## Reference material

- [`references/qa.md`](references/qa.md) - scoring criteria, self-review questions, first-line failure-to-fix pairs
- [`references/extra-info.md`](references/extra-info.md) - exercises, tips, common mistakes
- [`references/spam-words.md`](references/spam-words.md) - NEVER/HIGH/MEDIUM tiers, budget rule, safe alternatives
- [`references/sound-human.md`](references/sound-human.md) - AI-tell lexicon and structures, Voice Card spec
- [`references/copy-styles.md`](references/copy-styles.md) - the copy styles, when the strategy or a variant's name has one
- [`references/gold-standard.md`](references/gold-standard.md) - the 9/10 bar
- [`references/copy-craft.md`](references/copy-craft.md) - start-with-them, pain math, so-what chain, proof lines
- [`references/lead-variables.md`](references/lead-variables.md) - every lead variable, and which ones are safe in copy
- [`references/review-template.md`](references/review-template.md) - review layout for a conversation

## Copy style (read before the checklists)

An email in a copy style (`**Copy style:**` in the strategy, or a variant named after one, such as `Offer - iPhone`) is judged against that style in [`references/copy-styles.md`](references/copy-styles.md). The style's rules replace the ones below for the word bands, the 40-word floor, the greeting, the signature block, the PS (where, and on how many emails), contractions, paragraphs, bullets, staccato lines, imperfections, how the first line opens and how long it is, and the proof in a two-liner. Do not reject, flag, score down or "correct" what the style asks for. Everything else below holds in every style: truth, the offer and its ask, spam words, links, variables, events, and exact names, companies, numbers, prices and links. REJECT an email that is not in its style, a per-lead line that is not, and "Sent from my iPhone" without the client's yes in the strategy.

In a copy style test, REJECT a Variant B that says, promises or asks for something Variant A does not. A short style may leave things out.

## Checklist 1: Lint contract (HARD - the same list email-copywriting checks)

No code checks this copy for you: count words, links and spam words, and check first lines and merge fields by reading. Any failure is a REJECT. Check each email:
- [ ] **Variables:** every single-brace `{name}` is one of the 38 lead variables in email-copywriting's lint contract (`firstName`, `company`, `title`, ... `sender_first_name`, `sender_last_name`). `{first_name}`, `{company_name}`, `{job_title}` fail. Safe in copy: `{firstName}`, `{lastName}`, `{company}`, `{companyDomain}`, `{title}`. FLAG names that often render blank at send (`{fullName}`, `{industry}`, `{location}`, `{headline}`, ...).
  REJECT listed names sending tools do not map (`{companyName}`, `{role}`, `{name}`, `{website}`, `{city}`, `{state}`, `{country}`, `{lastJobTitle}`, `{skills}`, `{education}`, ...); the full split is in `lead-variables.md`.
- [ ] **Spintax:** REJECT any: sending tools read `{a|b}` as a lead variable with a fallback. Only a listed lead variable with a plain fallback (`{firstName|there}`) may use `|`, and every brace closes.
- [ ] **No em-dashes** (and no en-dashes) in subject or body (simple `-` only).
- [ ] **Subject 1-60 characters** on every step, follow-ups included (`{{Subject Line}}` is fine).
- [ ] **Body 40-180 words**, counted on the whole body (greeting through signature and PS).
- [ ] **At most 1 link per email**, counting raw URLs, markdown links, `<a>` tags, tracking tokens, an address typed as text and the signature company link.
- [ ] **No unresolved placeholders:** no `[Company]` / `[Name]` / `[First Line]` square brackets, no `TODO` / `TBD`, no double-brace token other than a declared `{{Title Case}}` AI variable (a tracking token is a REJECT: the copy carries real URLs).
- [ ] **No unsourced events:** the static copy names no event about the prospect (a raise, a hire, a launch, a promotion) unless the segment itself is defined by it; a per-lead event belongs in an AI variable. A funding round is not a buying event: write to what the money pays for, never "congrats on the raise".

## Checklist 2: Critical copy rules

#### First lines and the bridge (CRITICAL - top failure mode)
Run the four checks on every static opener, and on 3-5 filled `{{First Line}}` samples when they exist: **prompt-writer**'s test outputs on sample prospects, or lines the user ran in their own tool. Without samples, check the strategy's First Line description against the same four checks and say no samples were checked.
- [ ] **(a) Specific, checkable fact:** named people or customers, years, counts, places, product mechanisms. A stranger could verify it on the company site or LinkedIn in ten seconds.
- [ ] **(b) No first person:** no I, me, my, we, our, us; no "aligns with my interest" or "aligns with our expertise".
- [ ] **(c) No praise or reaction:** no impressive, unique, innovative, beautiful, remarkable, game-changer, "caught my attention", "came across", "impressed me".
- [ ] **(d) Certainty:** no hedging (appears to, seems, likely, apparently, suggests).
- [ ] **Length:** 8-20 words, aim for 12-16.
- [ ] **Bridge:** the first static sentence continues the opener's thought, and the opener gives the offer a reason to exist. FLAG any jump to a generic statement ("Scaling a SaaS company...") and any true fact the offer ignores (a complete booking site pitched a booking page).

A static opener that fails (a)-(d) is a REJECT. A failing sample is fixed in its variable's prompt (prompt-writer), not in the copy: report it as a failure-to-fix pair (subtract the opinion, keep the fact) and say how many samples passed. A blank sample is right when the source had no specific detail. Separate a wrong buyer (qualification) from a wrong bridge (copy).

#### Language to avoid (REJECT)
- [ ] No "Quick followup", "quick question", "touching base", "Quick insight:", apologetic lines ("No worries if timing isn't right"), cold-email cliches.
- [ ] **Final email (REJECT):** never announces itself - "Last note from me", "Last email", "Last one", "Just following up", "Following up", "Circling back", "Checking in", "Wanted to follow up", "Bumping this", "One last try". Check the final email every time.

#### Spam words (budgeted - count and report per email - HARD)
- [ ] Report every spam word as `word (tier)`, with its safe alternative.
- [ ] **NEVER tier = REJECT:** "free", "credit card", phishing vocabulary, fake `Re:`/`Fwd:`, the scam cluster.
- [ ] **HIGH:** 2+ in one email = REJECT; one = FLAG.
- [ ] **MEDIUM:** 3+ in one email = REJECT; two from one cluster in a sentence = FLAG.
- [ ] **Subjects:** any tiered word, `$`, `%` or stacked numbers = REJECT.
- [ ] **Structural:** ALL CAPS, more than one `!`, URL shorteners, attachments = REJECT.
- [ ] **No false or unverifiable claims:** cross-check every offer claim, price, time, case study and metric against the company context; nothing invented. FLAG what you cannot verify.

#### Value-prop compression (the 9/10 bar - HARD)
- [ ] **One-breath test:** Email 1 has one plain sentence carrying the whole offer (deliverable + who + what they get). REJECT a smeared offer, with the compressed rewrite.
- [ ] **Repeatability:** could the prospect repeat the deal to a colleague after one skim?
- [ ] **Dead sentences:** FLAG every sentence whose removal changes nothing.
- [ ] **Concrete over abstract:** FLAG hype adjectives and abstract benefits; numbers must be real.
- [ ] **Shown, not claimed:** a specific consequence beats "guarantee"; a true reason beats "limited spots".

#### One-on-one favor framing (HARD)
- [ ] **List test:** REJECT an email that would read the same sent to 500 people.
- [ ] **Favor test:** delete every sentence about the sender's product; if nothing is left for the reader, REJECT.
- [ ] REJECT feature lists and "we offer / our platform provides" framing. FLAG sender-heavy emails.
- [ ] **Sentence starts:** REJECT "I wanted", "I think", "I was reaching out". The offer line may start with "I" or "we" once. FLAG a body where most sentences start with "I".

#### Sound human / AI-tells (REJECT)
- [ ] No AI-tell vocabulary (delve, leverage, streamline, seamless, robust, unlock, elevate, empower, transform, journey, landscape, game-changer, tailored solution, actionable insights...).
- [ ] No AI-tell structures: "not just X, it's Y", tidy triads, three same-length sentences in a row, "serves as"/"boasts", hedge chains, compliment-then-pitch seams.
- [ ] No dead phrases ("I hope this email finds you well", "I came across", "I couldn't help but notice", "I was impressed by", formulaic funding congratulations, "As a [title], you know...", "In today's fast-paced world", "Let's dive in").
- [ ] Read-aloud test; contractions and varied rhythm present; one personality flourish per email max.
- [ ] **Do not flag deliberate small imperfections** (a lowercase start, "btw", up to ~2 per sequence) and do not "correct" them in fixes. DO reject any imperfection in names, companies, links, numbers or claims; FLAG fake typos ("teh").

#### ICP voice match
- [ ] A Voice Card exists for the segment (REJECT if missing) and comes from client context.
- [ ] The copy uses the ICP's daily vocabulary, none of the card's outsider phrases, and their peer formality.
- [ ] FLAG copy that differs from a sibling segment only by an industry-noun swap.
- [ ] The proof type is the kind this reader believes.

#### Greetings (every email)
- [ ] Every email opens with a greeting and an empty line. Email 1 `Hey {firstName},`; follow-ups `Hey {firstName},` or the bare `{firstName},` (both valid). FLAG a follow-up with no greeting.

#### Variables and signature (REJECT)
- [ ] AI variables are double-brace `{{Title Case}}` names declared for this segment. REJECT square-bracket or lowercase spellings.
- [ ] **Every AI variable has a prompt:** each AI variable in a subject or body matches by name a `###` heading in the segment's `prompts.md`, or, before **prompt-writer** has run, a variable in the strategy's AI variable list (then name the prompts it must write). REJECT a variable with neither: it sends blank.
- [ ] **One value per lead:** REJECT the same body AI variable in several emails (the identical sentence sends each time). Each email's opener has its own name. `{{Subject Line}}` on every subject is correct. In a preview, a variable filled on Email 1 but blank later means reused, not missing.
- [ ] Default layout respected: openers and PS lines not on every email.
- [ ] **Signature:** every email ends with `{sender_signature}` on its own line, or, when the user's sending tool has no signature variable, a signoff then `{sender_first_name} {sender_last_name} - <Client Company>`, with the sender's job title before the company (`- <their title> at <Client Company>`) only when the plan, the sender's own profile or approved company context states it for the person who sends. REJECT a hard-coded sender name, a title nothing states, or a missing signature. In the two-line block the company name is a link to the client site, except in an email whose one link is the CTA link, where it stays plain.
- [ ] A PS variable sits on its own line after the signature.
- [ ] **Follow-up references:** REJECT a follow-up that refers to "the campaign" or to any earlier email the prospect cannot place; it names the thing that was sent.

#### Formatting
- [ ] Paragraphs of 1-3 sentences with spacing; no ALL CAPS; no bold or other styling; no calendar link in Email 1.
- [ ] **Email 1 to Google recipients:** the one link alone on its own line, short, on the sender's own domain; the proof in the text, not only behind the link; no bold, HTML signature, logo, image, video, handwritten letter or designed email. REJECT each miss, unless the user said every lead is on Microsoft.
- [ ] **Email 1 LinkedIn line, every provider:** a LinkedIn line in the sign-off counts as a link, so REJECT an Email 1 that carries another link and a LinkedIn line. Follow-ups keep theirs.

#### Brevity and punch (HARD - the #1 operator complaint)
- [ ] **Word bands**, on the static body words (prose + CTA; not the greeting, AI-variable lines, signature or a static PS): **Email 1 50-80 words, follow-ups 30-60.** REJECT an email over its band, except one value-stack email per sequence (~100 words, numbered lines with real numbers). FLAG an email under its band. Cap a static PS at ~35 words, in at most 1-2 emails. Report each count.
- [ ] Run the "cut 30%" pass: if it loses 30% without losing meaning, REJECT with the tighter version.
- [ ] FLAG long multi-clause sentences and staccato one-line fragments.

#### Sequence length
- [ ] Default 3 emails. FLAG any 4th+ email that restates an earlier one.

#### First email (Email 1 only)
- [ ] Mentions the solution, states problem and solution together, states the UVP, doesn't ask if they have the problem.

#### CTA (every email - HARD)
- [ ] REJECT any close that does not ask for the real offer (call, demo, walkthrough, sample), Email 1 included.
- [ ] REJECT diagnostic questions used as the CTA ("Do you have a system for X?", "Where do your clients come from?", "Is it worth a look?", "a quick look", "Curious if...?", "Worth exploring...?").
- [ ] No "Should I close the loop?", no complex rhetorical CTA, no time commitment in the CTA line, no keyword-trigger CTA ("Reply 'X' and I'll send Y").
- [ ] A short question with the link on its own line, on a short phrase, is PREFERRED; flag only a weak question or a buried link.
- [ ] In an email sent as plain text, the link is its address typed as text without `https://` (`acme.com/report`), alone on its line: a plain text email never carries a click-tracking link. REJECT a click-tracking URL typed in the copy.
- [ ] In an email sent as HTML, REJECT a bare URL, link text that reads like a web address (`acme.com`), or a non-`https` link: click tracking routes every link through a tracking domain, and a visible host that does not match reads as phishing.

#### Rhetorical questions, offer, proof
- [ ] A rhetorical question is answered in the next sentence.
- [ ] Sells the product, not an audit (an analysis is proof or demo only).
- [ ] Proof matches the prospect's vertical; no B2C names for B2B; no relevant case study means a metric without the name.

#### Subject threading
- [ ] Every step carries `{{Subject Line}}`, or the static subject the strategy or a test asks for. Never flag a follow-up for `{{Subject Line}}`, and never leave a follow-up subject empty.

## Checklist 3: QA scoring and exercises

- [ ] Score each email with the criteria in [`references/qa.md`](references/qa.md); run the self-review questions as a cold prospect; check strategy alignment.
- [ ] "So what?" test on every line; cut what you can't justify.
- [ ] **So-what chain:** the main claim goes three levels down to money or emotion, and the email is written from the bottom. FLAG a draft that stops at the product benefit.
- [ ] **Pain math:** FLAG a vague problem when a real number was available. Invented math is a false claim.
- [ ] **Proof shape:** before + action + specific outcome + timeframe. FLAG adjective-only proof.
- [ ] **Feature to story:** a dry feature line reads better as a short true scene.

## Score decision

**Hard gate:** any HARD or REJECT violation fails the review regardless of score: a lint failure, an unsourced event, a static opener failing a first-line check, an email over its word band (outside the one value-stack exception), a missing or weak offer CTA, a salesy final-email ending, a square-bracket AI variable or an AI variable with no prompt, a hard-coded, missing or malformed signature, a NEVER-tier word or blown spam budget, an Email 1 that fails the one-breath test, an AI-tell, a failed list or favor test, or a missing Voice Card.

Before deciding, prepare the corrected copy (mechanical fixes where possible: variable syntax, signature, trimming to the band, plain wording for flagged words, removing a second link) and re-check it against every HARD/REJECT rule and the lint.

**Pass (score >= 4.5 and no HARD/REJECT left after fixes):**
1. Write the corrected sequence to `{segment folder}/emails_v2.md` in the same shape as `emails.md` (headings, wait days, variants, `## Notes` with the Voice Card), replacing the file when it exists. Leave `emails.md` as it is: it is the draft of record.
2. Report: "Email review passed with score [X]. emails_v2.md written.", with the fixes applied.

Without a segment folder (the user pasted a draft), return the review and the fixed copy inline instead of writing a file.

Fixes change the copy in place. Never express review fixes as a new variant: variants A-D are A/B arms that send to prospects. Add a variant only for an A/B test the strategy or the user asked for.

**Fail (score < 4.5 or any HARD/REJECT left):** do not write `emails_v2.md`. Output the review with specific, per-email revision instructions for **email-copywriting** (and failing first-line samples for **prompt-writer**). In the workflow, run **email-copywriting** with those instructions and review the new `emails.md`. After the third failed round, stop: show the last review and let the user decide.

## Priority and scope

Priority: feedback in this conversation (the latest preference) > client notes > campaign strategy > the QA checklist and generic guidelines.

Review only subject lines, bodies, CTAs, formatting, tone and the filled first lines. Report a failing sample, never rewrite its prompt; list building and the strategy itself are out of scope.

## Recruiting campaigns

A recruiting campaign is reviewed against email-copywriting's Recruiting campaigns section, with the same lint, bands and gate. REJECT copy that mentions or guesses age, gender, race, religion, disability, family status or nationality, or says the candidate looks open to work; REJECT invented pay or perks, and any ask bigger than a reply or a short call.
