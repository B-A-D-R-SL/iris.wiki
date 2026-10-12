# Wireframes

Low-fidelity wireframes for Iris: partner, store, household, registration and staff screens.

**Figma:** [Iris Wireframes](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=0-1&m=dev) · **Status:** draft for review · **Updated:** 2026-10-12

**Tasks:** SET-11 (#402) by Anthony Monaco · SET-10 screens by Vladimir, rebuilt in the same format

## How to read

- Each flow is one task, from the user's home screen to the end of the task. Errors and other paths sit under the main path.
- Grayscale on purpose: these show layout and content only. The visual design comes with SET-16.
- All names, codes and addresses are invented.
- In Figma, every screen has a note with the rules and open questions. The Cover page lists the open questions.
- Clickable prototype: open a page in Figma, press **Present** and pick a flow.

| Page | Device | Language | Flows |
|---|---|---|---|
| Partner | Phone, 360 px | French | P1 |
| Store | Phone, 360 px | French | S1 to S5 |
| Household | Phone, 360 px | French | H1 to H3 |
| Registration | Phone, 360 px | English | R1 |
| Staff | Tablet, 1024 px | English | W1 to W4 |

---

## Partner

### P1 · Become a partner

A business opens the partner form from the public welcome page, fills it in and sends its application. Also shows the form with errors and the "application already open" screen.

---

## Store

### S1 · Post a listing

From Today, store staff fill in the listing form, pick a category and publish, then see the new listing in My listings. Also shows the form with errors.

### S2 · Confirm a pickup

From Today, store staff scan the household's QR code, find the reservation and confirm the pickup. Also shows typing the code by hand, nothing expected today, a late pickup, and the unknown, other store, already picked up and cancelled code cases.

### S3 · Edit a listing

From Today, store staff open My listings, change a listing and save it. Also shows an empty My listings and a quantity set below the units already reserved.

### S4 · Cancel a listing

From Today, store staff open My listings, cancel a listing and confirm it in a dialog.

### S5 · Repost a listing

From Today, store staff open My listings, copy a past listing with a new pickup day and times, and publish it again.

---

## Household

### H1 · Find and reserve

From the household home, the household browses the offers, filters on today, opens a listing and reserves it, then sees it in My reservations. Also shows a file not approved yet, no results, a sold-out listing and the limit of 3 reservations.

### H2 · Pick up with the code

From the household home, the household opens My reservations, shows its QR code at the store, then sees the reservation marked as picked up. Also shows an empty My reservations.

### H3 · Cancel a reservation

From the household home, the household cancels a reservation and confirms it in a dialog. Also shows the case where the pickup window has already started.

---

## Registration

### R1 · Register online

From the welcome page, a household creates an account, verifies its email, fills in its contact details, household, resources and needs, and uploads its documents, then reviews and submits its application. Also shows signing in, a saved draft, the Iris assistant, invalid answers, a failed upload and asking for help.

---

## Staff

### W1 · Find a household

From Households, staff search for a household and open its record. Also shows no results and a document the staff member's role can't open.

### W2 · Review a flagged application

From Households, an admin opens the review queue, reviews a flagged application and asks the household for a clearer document. Also shows approving the application, closing it with a reason, and a decision that couldn't be saved.

### W3 · Register a household in person

From Households, an intake worker registers a household at the counter, checks for a possible duplicate and sends the file for review. Also shows a saved draft.

### W4 · Review a partnership application

From Households, an admin opens the partnership applications, reviews a business and approves it. Also shows asking the business for clarification.
