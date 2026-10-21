Iris is a phone-first web app in French (default) and English. Its screens are designed in [Figma](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes); the wireframes for every flow are on [[Mockups]].

## Four areas

| Area | For | Main screens |
| --- | --- | --- |
| Public | Anyone | Become a partner |
| Household | Households | Register online, find and reserve, pick up with a code, cancel a reservation |
| Store | Partner store staff and managers | Post, edit, cancel and repost listings; confirm pickups |
| Staff | B.A.D.R. intake workers and admins | Find a household, register in person, review flagged and partner applications |

The screen decides nothing that matters: eligibility, ownership and stock are always decided by the backend (review rule 8).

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

## Built so far

The home page, which shows whether the backend is available.
