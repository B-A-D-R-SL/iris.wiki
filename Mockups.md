# Wireframes

Low-fidelity wireframes for Iris: partner, store, household, registration and staff screens.

**Figma:** [Iris Wireframes](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=0-1&m=dev) 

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

<img width="100%" alt="Partner - Become a partner" src="https://github.com/user-attachments/assets/15b7f03c-6adc-4b5d-8413-9f0cf5e01e8d" />

---

## Store

### S1 · Post a listing

From Today, store staff fill in the listing form, pick a category and publish, then see the new listing in My listings. Also shows the form with errors.

<img width="100%" alt="Store - Post a listing" src="https://github.com/user-attachments/assets/206358b7-4951-4c42-a912-5932b46c188e" />


### S2 · Confirm a pickup

From Today, store staff scan the household's QR code, find the reservation and confirm the pickup. Also shows typing the code by hand, nothing expected today, a late pickup, and the unknown, other store, already picked up and cancelled code cases.

<img width="100%" alt="Store - Confirm a pickup" src="https://github.com/user-attachments/assets/fa56b843-ab30-4c20-860c-a4ba67a138b7" />

### S3 · Edit a listing

From Today, store staff open My listings, change a listing and save it. Also shows an empty My listings and a quantity set below the units already reserved.

<img width="100%" alt="Store - Edit a listing" src="https://github.com/user-attachments/assets/ff5533b7-2b8c-483a-880a-329a2b96c6bc" />

### S4 · Cancel a listing

From Today, store staff open My listings, cancel a listing and confirm it in a dialog.

<img width="100%" alt="Store - Cancel a listing" src="https://github.com/user-attachments/assets/43d567b0-c630-4353-ba9d-06c16684d7c0" />

### S5 · Repost a listing

From Today, store staff open My listings, copy a past listing with a new pickup day and times, and publish it again.

<img width="100%" alt="Store - Repost a listing" src="https://github.com/user-attachments/assets/95c799d7-0e0e-49e5-8bb7-a00a6264c3b9" />

---

## Household

### H1 · Find and reserve

From the household home, the household browses the offers, filters on today, opens a listing and reserves it, then sees it in My reservations. Also shows a file not approved yet, no results, a sold-out listing and the limit of 3 reservations.

<img width="100%" alt="Household - Find and reserve" src="https://github.com/user-attachments/assets/4c53f6e7-4673-4f85-9b27-eba0e6ace5a8" />

### H2 · Pick up with the code

From the household home, the household opens My reservations, shows its QR code at the store, then sees the reservation marked as picked up. Also shows an empty My reservations.

<img width="100%" alt="Household - Pick up with the code" src="https://github.com/user-attachments/assets/f7be177a-0dd6-4885-97f6-d375fa158a70" />

### H3 · Cancel a reservation

From the household home, the household cancels a reservation and confirms it in a dialog. Also shows the case where the pickup window has already started.

<img width="100%" alt="Household - Cancel a reservation" src="https://github.com/user-attachments/assets/cea21286-f559-4377-84ba-93c007b1cf72" />

---

## Registration

### R1 · Register online

From the welcome page, a household creates an account, verifies its email, fills in its contact details, household, resources and needs, and uploads its documents, then reviews and submits its application. Also shows signing in, a saved draft, the Iris assistant, invalid answers, a failed upload and asking for help.

<img width="4620" height="2787" alt="Registration" src="https://github.com/user-attachments/assets/b6004dc0-cd53-4b1d-9645-cd332ba16c93" />

---

## Staff

### W1 · Find a household

From Households, staff search for a household and open its record. Also shows no results and a document the staff member's role can't open.

<img width="2308" height="2537" alt="Staff household" src="https://github.com/user-attachments/assets/9a5c61d9-af2c-4fbe-832c-503d6b99abfa" />

### W2 · Review a flagged application

From Households, an admin opens the review queue, reviews a flagged application and asks the household for a clearer document. Also shows approving the application, closing it with a reason, and a decision that couldn't be saved.

<img width="1631" height="857" alt="image" src="https://github.com/user-attachments/assets/398acbe1-8114-412b-b4c6-336cb2f62a1d" />
<img width="1625" height="932" alt="image" src="https://github.com/user-attachments/assets/9fb97d4f-efc1-401c-8b69-6713ff8715ba" />
<img width="1518" height="822" alt="image" src="https://github.com/user-attachments/assets/a3b9b5c6-05e1-484c-a0be-6b48a80cc76b" />
<img width="1066" height="797" alt="image" src="https://github.com/user-attachments/assets/c05c6fcc-609a-496d-b309-778a760ccce6" />
<img width="1480" height="715" alt="image" src="https://github.com/user-attachments/assets/03fc9842-4f75-45e6-a527-6cb09014bc2f" />
<img width="747" height="695" alt="image" src="https://github.com/user-attachments/assets/bbfe0b9a-0b8e-41e6-96c2-37efe11fd98d" />

### W3 · Register a household in person

From Households, an intake worker registers a household at the counter, checks for a possible duplicate and sends the file for review. Also shows a saved draft.

<img width="992" height="917" alt="image" src="https://github.com/user-attachments/assets/17e52015-d2ad-4df5-9db8-75cd10887917" />
<img width="691" height="925" alt="image" src="https://github.com/user-attachments/assets/48287b38-a8a4-402e-a3ad-fffa372ab70b" />
<img width="852" height="828" alt="image" src="https://github.com/user-attachments/assets/4ed7ddc8-38f7-4427-acd4-5cc5987e2c73" />
<img width="1090" height="932" alt="image" src="https://github.com/user-attachments/assets/e66a0418-510d-424c-9a01-bc121709afaa" />

### W4 · Review a partnership application

From Households, an admin opens the partnership applications, reviews a business and approves it. Also shows asking the business for clarification.

<img width="1795" height="947" alt="image" src="https://github.com/user-attachments/assets/96851ee4-d9a5-456c-94b2-39bfe1f7fc59" />
<img width="1407" height="922" alt="image" src="https://github.com/user-attachments/assets/7e1219f4-4af2-4d47-8892-51504691b90f" />


