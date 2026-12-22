# Lead Variables Reference

Lead variables fill from contact data when an email sends. The copy lint (**email-copywriting**'s lint contract) accepts the 38 names on this page (35 lead variables and 3 sender variables) and nothing else in single braces. Accepted is not the same as safe: the tables say which to use.

## Variable Syntax

| Type | Syntax | Example | Source |
|------|--------|---------|--------|
| Lead variable | `{variableName}` (single braces, camelCase), optional fallback after a bar | `{firstName}`, `{company}` | Contact data |
| Sender variable | `{sender_snake_case}` (single braces) | `{sender_first_name}` | Sending inbox |
| AI variable | `{{Variable Name}}` (double braces, Title Case, max 30 characters) | `{{First Line}}`, `{{PS Line}}` | AI personalization prompts |
| Tracking link | never written in copy; the sending tool may add click tracking to real URLs in an email sent as HTML, and a plain text email carries none | - | Sending tool |

## Safe to use in copy

These fill reliably. Stick to them:

| Variable | Holds |
|----------|-------|
| `{firstName}` | First name: "Hey {firstName}," |
| `{lastName}` | Last name |
| `{company}` | Company name in the short form a person would write (trademark signs, taglines and tails like "Technologies" removed): "how {company} handles..." |
| `{companyDomain}` | Company domain |
| `{title}` | Job title. Use sparingly: mirroring a title back reads like a template |

## Every other lead variable

| Status | Variables |
|---|---|
| **Fills, rarely belongs in a cold email** | `{linkedInUrl}` (never the alias `{linkedinUrl}`), `{profileUrl}` (the same LinkedIn profile URL), `{email}` (the verified address), `{companyTechnologies}` |
| **Often empty** | `{fullName}`, `{location}`, `{headline}` (LinkedIn), `{industry}`, `{summary}` (profile bio), `{companyLinkedInUrl}`, `{companyLocation}` (headquarters), `{companyDescription}`, `{companyEmployeeCountRange}` |
| **Never use** | `{lastJobTitle}`, `{lastJobDescription}`, `{employmentType}`, `{employmentLocation}`, `{skills}`, `{education}`, `{companyEmployeeCount}`, `{companySpecialities}`, `{companyCrunchbaseUrl}`, `{city}`, `{state}`, `{country}`, and the legacy aliases `{name}` (use `{firstName}`), `{companyName}` (use `{company}`), `{role}` (use `{title}`), `{website}` (use `{companyDomain}`) |

**Never use**: most lists do not carry the field, or sending tools do not map the name, so the email sends with a broken merge. **Often empty**: most contacts lack the field, so the merge comes out blank and leaves a broken sentence ("In the  space"); **email-review** flags it.

Put that kind of detail, location included, into an AI-variable prompt instead (**prompt-writer**), which reads the profile and company data and can skip a lead that lacks it.

## Fallbacks

- A safe lead variable may carry one short plain fallback after `|`, used when the contact has no value: `{firstName|there}`, `{company|your team}`. Write the exact name with no spaces inside the braces (`{ firstName | there }` renders as literal text), never an empty fallback, and no `|`, `{` or `}` inside it.
- Sender variables take no fallback: never write `{sender_first_name|...}`.
- A fallback is not spintax. Sending tools read `{a|b}` as a lead variable `a` with fallback `b`, so any `{option a|option b}` breaks.

## Campaign custom variables

Contacts imported from a CSV can carry extra columns as custom variables in the sending tool. The copy lint does not know them. Use one only when the user asks for it and the column is filled for every contact, write it in the same `{camelCase}` form, and give it a fallback.

## Sender Variables

Sender variables resolve to the **sending mailbox**, not the contact, and are filled per sender because inboxes rotate.

| Variable | Description |
|----------|-------------|
| `{sender_signature}` | The sending inbox's own signature. Every email ends with it on its own line, after the CTA. Map it to the sending tool's signature tag, or delete the line when the tool appends the inbox signature by itself. |
| `{sender_first_name}`, `{sender_last_name}` | The sending mailbox's names, used in the two-line signature block. |

When the sending tool has no signature variable, use the explicit two-line formula instead, never a hard-coded sender name:

```markdown
Best,
{sender_first_name} {sender_last_name} - Founder at [Acme](https://acme.com)
```

**Company name link (DEFAULT in the two-line block):** link the client company name to its root domain homepage, or a deep link when it fits the campaign better. It is the email's one link; in an email whose CTA already carries a link, write the company name plain.

## Common Mistakes

| Wrong | Correct | Why |
|-------|---------|-----|
| `{first_name}`, `{linkedin_url}` | `{firstName}`, `{linkedInUrl}` | Lead variables use camelCase, not snake_case |
| `{company_name}`, `{website_url}`, `{job_title}` | `{company}`, `{companyDomain}`, `{title}` | Not lead variables |
| Lead variable in double braces | `{firstName}` | Double braces are only for AI variables |
| `[Company]`, `[First Name]` | `{company}`, `{firstName}` | Square-bracket stand-ins fail the lint as unresolved placeholders |
| `{{tracking_link:ID}}` or any tracking token | a markdown link on plain words; in an email sent as plain text, the address typed as text (`acme.com/report`) | Write the real URL; a plain text email never carries a click-tracking link |

Anything in single braces that is neither a name above nor a custom variable the user asked for fails the lint.

## Compatibility Notes

Sending tools spell merge tags their own way. Write only the camelCase syntax above; when the copy moves into the tool, map each tag to the tool's own field in one find-and-replace pass, and check one preview.
