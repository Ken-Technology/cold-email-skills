# Copy styles

A copy style is how a cold email looks and sounds: its capitals, length, order and sign-off. The offer, the facts and the ask stay the same in every style, so a client can test one style against another. It is not the writing style a person or a company has (their voice): when both apply, keep their words and take the shape from the style.

**Use a style only when the user asks for one, picks one, or tests one.** Without one, write the usual style. When the user asks which styles exist, give the table below with a line on each.

| Style | What the reader sees | Words, greeting to sign-off, AI lines filled in | Good for |
|---|---|---|---|
| `lowercase` | The usual email with no capitals | 40-180 | Founders, software, agencies |
| `iphone` | Typed with one thumb | 20-70 | Owners and operators who live on their phone |
| `two_liner` | Two sentences and a name | 50 at most | Busy executives |
| `questions` | What a stranger would ask, answered in order | 50-110 | Skeptical buyers, unknown senders |
| `tldr` | The offer first, the longer version under it | 50-120 | An offer with something to hand over |
| `receipts` | A list of what is already done for them | 40-100 | Done-for-you offers with something to count |
| `voice_note` | A voice message, typed out | 40-100 | Founder-led sales, where the sender talks like this |
| `ps_offer` | A short body, with the ask in the PS | 40-100 | Readers who already know the sender or the problem |
| `formal` | A business letter | 60-180 | Banks, law firms, government, formal countries |

The table counts the whole email. Fixed text (no greeting, AI lines, sign-off or PS) keeps the usual ceiling in every style: 80 words in Email 1, 60 in a follow-up.

## What a style changes, and what it never changes

A style's own rules win over these house rules, and only these: the word bands, the 40-word floor, the greeting, the sign-off and signature block, where the PS goes and how many emails have one, contractions, short paragraphs against fragments, bullets, the limit on deliberate imperfections, how the first line opens and how long it is, and, in `two_liner` only, the proof.

Everything else holds in every style:
- Names, companies, numbers, prices and links are exact. No style puts a mistake in one. A name in lowercase is still exact: the same letters.
- A short style may leave something out. No style adds a fact, a promise or an ask the usual version does not have.
- Every claim is true. "I already did this" needs the work done for that lead before the email sends.
- Spam words, one link at most, merge fields, event claims and follow-up rules.
- The subject is the usual `{{Subject Line}}`. Only `lowercase` changes it.
- Every email asks for the offer, with one yes or no question.
- The signature names a job title only when the plan, the sender's own profile or approved company context states it for the person who sends.
- No fake `Re:` or `Fwd:`, no fake forwarded thread, no "sorry, wrong person".

One sequence keeps one style from the first email to the last. A follow-up in a style is that style at follow-up length, 15 words shorter or more.

## Lines the AI writes per lead

A style reaches the per-lead lines too. A lowercase email with a perfectly capitalized first line looks broken.

- **The whole sequence is in one style:** say so in each variable's prompt, in one sentence (each style below has it), and in the rewriting steering when the campaign rewrites lines.
- **A style test:** Variant B needs its own variables, because a variable holds one value per lead. Name each after the first one plus the style (`First Line iPhone`, 30 characters at most, no hyphen). Its prompt is: "Write the First Line again with the same facts and nothing added. <the style's sentence> If the First Line is blank, leave this blank." A `two_liner` has no opener, so its Variant B has no first line at all: use `{company}` in the fixed text. Put the variable after the original in run order, and turn rewriting off for both, so nothing rewrites one and not the other.
- Give the second prompt the first line's output. When your tool cannot do that, write the restyled line from the first one yourself.
- **`{firstName}`, `{company}` and the sender variables print as stored**, capitals included. Leave them. "hey Amanda," is right in a lowercase email.

## The styles

Every example is the same first email, from Northwind to a reader at Acme. The usual style:

```usual
Hey {firstName},

{{First Line}}

I found 500 more companies that look like your best customers and wrote a cold email campaign to reach them. Every one is qualified, so it's not a raw list, and the first three emails are ready to go.

You can send it yourself, or we run it and you just take the calls.

Want me to send it over?

Best,
{sender_first_name} {sender_last_name} - Northwind
```

`{{First Line}}` for this lead: "Acme tracks samples for 40 hospital labs, Mercy and St. Luke's included."

### `lowercase`

- Every capital goes: sentence starts, "i", names in the text, the subject, the sign-off, and short forms that still read ("ai", "ceo").
- Keep the capital where lowercase makes another word: US, IT.
- Nothing else changes. Same words, same punctuation, same length as the usual style.
- **Prompt sentence:** "Write it in all lowercase, company and people names included; keep US and IT in capitals."

```lowercase
hey {firstName},

{{First Line}}

i found 500 more companies that look like your best customers and wrote a cold email campaign to reach them. every one is qualified, so it's not a raw list, and the first three emails are ready to go.

you can send it yourself, or we run it and you just take the calls.

want me to send it over?

best,
{sender_first_name} {sender_last_name} - northwind
```

First line: "acme tracks samples for 40 hospital labs, mercy and st. luke's included."

### `iphone`

- No comma after the greeting, few commas after that, no full stop at the end of a paragraph, and apostrophes missing ("Its", "Ill", "thats").
- Sentences still start with a capital: a phone does that by itself.
- Drop the "I" that starts a sentence. One or two shortcuts ("lmk", "btw").
- **One misspelled word per email**, an ordinary one with a letter missing ("qualifed"), always in the fixed text and never in a line the AI writes. Two reads careless. It may sit in a sentence about the work, as long as the sentence still says the same thing.
- First name only. No title, no company, no PS.
- **Never add "Sent from my iPhone" by yourself.** It is not true: the email is sent for them. It is off until the client asks for it, so when you show the first iPhone draft, say once that the line exists and that it is their call. When they say yes, put it alone on the last line, and write that yes next to the style in the strategy.
- **Prompt sentence:** "Write it as one short line typed on a phone, 12 words or fewer: no full stop at the end and no commas, but every word spelled right."

```iphone
Hey {firstName}

{{First Line}}

Found 500 more companies like your best customers and wrote you a cold email campaign to reach them. All qualifed, first 3 emails are done

You can run it yourself or we do it and you just take the calls. Want me to send it? lmk

{sender_first_name}
```

First line: "Acme tracks samples for 40 hospital labs already"

### `two_liner`

- One sentence with what you did or have for them, one with the ask, then the name. It has to fit in a phone's notification.
- The greeting sits on the same line: `{firstName} - `. No opener, no proof, no PS.
- Put what is specific to the reader inside the first sentence, with `{company}` or one short AI variable.
- 50 words at most, counted with the AI line filled in.
- **Prompt sentence:** none with `{company}`. When the AI writes the first sentence: "Write one sentence under 25 words that says what we did for them, only from the facts given here: <the work, as the client describes it>."

```two_liner
{firstName} - I found 500 more companies that look like {company}'s best customers and wrote the cold emails to reach them.

Want me to send it over?

{sender_first_name}
```

### `questions`

- Three to five questions a stranger has when they open a cold email, each on its own line with the answer right under it: Who is this? Why me? What did you do? What's the catch?
- Answers of one or two sentences. "Why me?" is answered by the first line.
- "What's the catch?" gets the honest answer: what you want from them.
- The ask comes last, alone, as the one question left open.
- **Prompt sentence:** "Write it as the answer to the question 'Why me?', in one sentence."

```questions
Hey {firstName},

Who is this?
I'm with Northwind. We run cold email for companies.

Why me?
{{First Line}}

What did you do?
I found 500 more companies that look like your best customers and wrote a cold email campaign to reach them.

What's the catch?
I'd like to run it for you. The list is yours either way.

Want me to send it over?

{sender_first_name}
```

### `tldr`

- The first line under the greeting is `TLDR:` with the whole offer and the ask. A link goes alone on the line under it.
- Then "The longer version:" and the usual email, cut to what the first line did not say.
- A reader who stops after the first line has missed nothing they need to answer.
- **Prompt sentence:** none. The line stays as in the usual style.

```tldr
Hey {firstName},

TLDR: I wrote you a cold email campaign and found 500 companies to send it to. Want it?

The longer version:

{{First Line}}

I looked for more companies like your best customers and qualified every one, so it's not a raw list. The first three emails are ready to go.

You can send it yourself, or we run it and you just take the calls.

{sender_first_name} {sender_last_name} - Northwind
```

### `receipts`

- One sentence of context, then "Here's what I already did for you:" and three to five lines.
- Each line starts with a dash and a past-tense verb, names one finished thing, and has a number where there is one. No line is a promise or a feature.
- Use it only when the work is really done. A list of what you would do is a feature list.
- **Prompt sentence:** none, unless the AI writes the list: then "Write three to five lines, each starting with '- ' and a past-tense verb, each one thing we finished."

```receipts
Hey {firstName},

{{First Line}}

Here's what I already did for you:

- found 500 more companies that look like your best customers
- qualified every one, so it's not a raw list
- wrote the first three emails

Want me to send it over?

Best,
{sender_first_name} {sender_last_name} - Northwind
```

### `voice_note`

- Write what the sender would say out loud, in the order they would say it. Loose joins ("so", "and then", "anyway") and one afterthought.
- Sentences may start lowercase. "I", names and companies keep their capitals.
- No lists, no semicolons, no polished line. Read it aloud: a sentence nobody would say goes.
- First name only.
- **Prompt sentence:** "Write it the way someone says it in a voice message: spoken, a little loose, one sentence."

```voice_note
hey {firstName}, ok so this is a bit unusual

{{First Line}}

so I went and found 500 more companies like your best customers, and then I just wrote the whole campaign for you. like the actual emails, they're done

anyway, want me to send it? you can run it yourself or we do it, honestly either is fine

{sender_first_name}
```

First line: "you've got 40 hospital labs on Acme already, right, Mercy and St. Luke's and so on"

### `ps_offer`

- The body gives one finished thing and stops. No ask in it.
- The PS has the rest of the offer and the only ask, in 35 words or fewer. It is fixed text and takes the place of `{{PS Line}}`.
- The body has to be worth reading by itself: many readers stop at the signature.
- **Prompt sentence:** none. The line stays as in the usual style.

```ps_offer
Hey {firstName},

{{First Line}}

I found 500 more companies that look like them, and qualified every one. The list is yours either way.

Best,
{sender_first_name} {sender_last_name} - Northwind

PS: I also wrote the first three emails to them. Want me to send everything over?
```

### `formal`

- "Dear {firstName}," and "Kind regards,", then the full name and, on the next line, the company.
- Full sentences. No contractions, no jokes, no dashes, no exclamation marks.
- Polite, not stiff: "I have found", never "please be advised" or "I am writing to you regarding".
- **Prompt sentence:** "Write one full, polite sentence with no contractions."

```formal
Dear {firstName},

{{First Line}}

I have found 500 more companies that resemble your best customers, and I have written a cold email campaign to reach them. Each company has been qualified, and the first three emails are ready to send.

You are welcome to use it as it stands. If you prefer, we can run it for you and pass on the replies.

May I send it to you?

Kind regards,
{sender_first_name} {sender_last_name}
Northwind
```

## Check an email in a style

Count the words against the table above instead of the usual bands. The bridge and the first-line length do not apply to `iphone`, `two_liner`, `questions`, `tldr` and `voice_note`, but a line about the reader is still a true fact they can check, with no praise and no guessing. Every other check runs as usual.

Then read it once more for the style itself:
- [ ] Put next to the usual version, it says nothing new and asks for the same thing.
- [ ] The per-lead lines are in the style too, on 3 to 5 filled samples.
- [ ] Nothing that must be exact was roughened: names, companies, numbers, links.
- [ ] It looks like the style at first glance. If the user could not name the style without being told, it is too timid.
