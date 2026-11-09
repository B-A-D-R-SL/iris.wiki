Iris is a phone-first web app in French (default) and English. Its screens are designed in [Figma](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes); the wireframes for every flow are on [[Mockups]].

## Four areas

| Area | For | Main screens |
| --- | --- | --- |
| Public | Anyone | Become a partner |
| Household | Households | Register online, find and reserve, pick up with a code, cancel a reservation |
| Store | Partner store staff and managers | Post, edit, cancel and repost listings; confirm pickups |
| Staff | B.A.D.R. intake workers and admins | Find a household, register in person, review flagged and partner applications |

The screen decides nothing that matters: eligibility, ownership and stock are always decided by the backend (review rule 8).

## Visual design

Release 1 uses a light-theme palette taken from the B.A.D.R. logo: green for actions and success, navy for text, cream for raised surfaces, and orange / red / blue for warning, danger and info. Screens use semantic tokens (`primary`, `text`, `surface`, status strong/light), not shade numbers. Colour is never the only signal: every status keeps an icon and a plain-language label, and links stay underlined.

Full token table, contrast checks and colour-vision notes: [Foundations · Iris colour](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=249-2). Coloured screens: [[Mockups]]. Applying the palette in code is SET-34.

## Forms

Every form follows the same rules ([forms and fields](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md)):

- All fields are required unless marked « (facultatif) / (optional) », and a line at the top says so.
- Long text fields show a character counter.
- Errors appear under each field after the user taps the main button; an alert at the top counts them and takes the focus, and typed values are kept.
- Error messages are short and say how to fix the value.
- Validation runs in the browser for quick feedback and on the backend, which has the final say.
- Phone numbers, postal codes, dates and money follow one shared format each, for example `(514) 555-0123`, `A1A 1A1` and `0,00 $` in French.

## Words on screen

Every visible text comes from a translation key with French and English entries (review rule 7). Screen terms follow the [glossary](https://github.com/B-A-D-R-SL/iris/blob/main/docs/01-project/glossary.md); key names are on [[Naming Conventions]]. Accessibility and language checks are on [[Accessibility]].

## Built so far (Release 1)

| Area | Screens |
| --- | --- |
| Public | Welcome, sign in, page not found, accept an invitation, become a partner |
| Household | Browse listings, listing detail and reserve |
| Store | Post a listing, confirm a pickup |
| Staff | Find a household, household page (suspend/reactivate), walk-in registration, notices and decision, partner applications, stores, categories, audit log |

Wireframes for later releases (edit/cancel/repost listing, pick up with the code, cancel a reservation, online registration, review queue) stay on [[Mockups]] under “Wireframes for later releases”.

## Design decision (SET-33)

The SET-10 / SET-11 wireframes were grayscale on purpose: layout and content only. SET-16 kept those greys as the app theme (`primaryColor: "gray"`), so the running app still has no colour design. SET-33 adds the Release 1 colour prototypes and the Foundations tokens; SET-34 will copy them into the Mantine theme. Layout, type scale, button sizes and icons stay the same — only colour and the missing Release 1 screens were added.
