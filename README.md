# Meeting-to-Action Converter

A demo of the workflow that turns a messy client call into finished follow-through: transcript in, decisions, action items, and a ready-to-review follow-up email out. It is the public, sanitized version of a follow-up system built for real Customer Success work.

**The pitch:** "The call ends. The work doesn't have to start there: transcript in, follow-up done."

> All people, companies, and figures are fictional sample data. This is Demo 3 of 4 in a live-demo suite and shares its design system with [Demo 1](https://jermainebuilds.github.io/account-intelligence-layer/) and [Demo 2](https://jermainebuilds.github.io/book-prioritization-simulator/).

## Run it

- **Live:** https://jermainebuilds.github.io/meeting-to-action-converter/
- **Locally:** open `index.html` in a browser. There is no build step, no backend, no API keys, and no network calls.

## The workflow

**Capture, extract, structure, draft, human review, send and track.**

1. **The transcript.** A 31-line sample call between a CSM and a fictional client contact. It is written messy on purpose: small talk, a date mentioned in passing ("the 14th"), a casual commitment ("by Friday"), one decision reached mid-call, one skeptical stakeholder, and one question nobody answered.
2. **The structured record.** Four blocks: call summary, decisions, action items (item, owner, due date, source), and risks and open questions. Relative dates are resolved against the stated call date (Tuesday, Dec 8, 2026). Every field is editable.
3. **The follow-up email.** Written as the CSM to the client contact, using only what is in the record. The subject and body are editable fields, with a copy button.
4. **How this runs in production.**

### The extraction schema

| Field | Contents |
|---|---|
| Summary | 3-4 sentences, executive tone |
| Decisions | Each traceable to one or more transcript lines |
| Action items | Item, owner, due date (resolved), source lines |
| Risks | Stakeholder or delivery risks the call surfaced |
| Open questions | Questions raised and not answered, flagged as unanswered |

### Design principle: every output traces to a source line

Each decision, action item, risk, and open question carries source tags (L7, L15, and so on). Click one to see the exact transcript line. A careful reader can check the extraction against the source, and that checkability is the point: if the extraction cannot point at a line, it should not be in the record.

## The paste box (honesty over fake magic)

"Try your own text" runs a deliberately **simplified** in-browser extraction. It splits `Speaker: text` lines and surfaces lines containing commitment language ("I'll", "we will", "let's", "by Friday", and similar) as *candidate* action items, with any date phrase it can detect. It does not summarize, find decisions, or resolve dates. The page says so on screen. The production version uses a model; run the sample for the full output.

## Production version

- **Extraction:** a model reads the transcript and fills the schema above, with a required source-line citation for every item.
- **Integration:** the structured record is written to the CRM, and action items become tasks with owners and due dates.
- **Human in the loop as a hard gate:** the drafted email and the action items are reviewed and edited by the CSM. Nothing sends itself.

## Transparency

The workflow was designed by Jermaine Frazier-Collins and built with Claude, as an example of AI-assisted building. The sample run shows hard-coded output written to match the transcript line for line; it does not call a model.

## Notes

- Static HTML, CSS, and vanilla JavaScript in a single file.
- Gated accordion (each step unlocks after the previous one), with a blue progress rail on the right. Respects `prefers-reduced-motion`.
- The copy button uses the browser clipboard, which requires a secure context (the GitHub Pages link works; some preview environments block it).
