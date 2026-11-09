# Mockups

Iris's design documentation covers the original low-fidelity wireframes and the **Release 1 colour mockups** developed in [SET-33 (#651)](https://github.com/B-A-D-R-SL/iris/issues/651). The original wireframes established layout, content, and task flows. The Release 1 work adds a consistent visual language, status colours, accessible component states, and screens required by the first release.

**Figma:** [Iris Wireframes and Release 1 mockups](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=0-1&m=dev)  
**Colour foundations:** [Foundations page](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=249-2)  
**Requirements:** [SET-33 / #651](https://github.com/B-A-D-R-SL/iris/issues/651) · [Forms and fields](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md) · [Business rules](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/business-rules.md) · [Design system](https://github.com/B-A-D-R-SL/iris/blob/main/docs/guides/design-system.md)

## How to read

- Each named flow follows a user task from its start to completion. Alternative states, confirmation dialogs, and error paths are placed beside or below the main path.
- The **Foundations** page documents the light-theme palette, colour shades and semantic tokens, contrast guidance, and the rule that colour is never the only way to communicate meaning.
- The original page and flow names are retained for traceability. New Release 1 flows have been added directly to their corresponding Figma pages.
- All names, codes, addresses, and household details in the mockups are fictional.
- Open the flow in Figma and select **Present** to examine any connected prototype paths. A frame's presence by itself does not prove every prototype connection has been tested.

| Figma page | Device / width | Primary language | Flows shown |
| --- | --- | --- | --- |
| Foundations | Design reference | — | Light-theme colours, tokens, contrast and status meanings |
| Components | Responsive component library | French / English | Buttons, fields, navigation, alerts, badges and other reusable elements |
| Partner | Phone, 360 px | French | P1 partner application; **P2 invitation acceptance**; **P3 not found** |
| Store | Phone, 360 px | French | **S1 publish listing; S2 confirm pickup**; S3–S5 later-release flows |
| Household | Phone, 360 px | French | **H1 find and reserve**; H2–H3 later-release flows |
| Registration | Phone, 360 px | English | R1 online registration (later release); **R2 sign-in** |
| Staff | Tablet, 1024 px | English | **W1 household search; W3 walk-in; W4 partner review; W5–W9 staff operations**; W2 later-release flow |

**Bolded flows** are the Release 1 documentation focus. This list describes what was found in Figma, not an independent sign-off on issue #651.

---

## Visual design — Release 1

Release 1 reuses the layout, typography and interaction patterns of the original wireframes while introducing colours from the B.A.D.R. palette. The restrained visual language supports beneficiaries and partner staff using phones, as well as B.A.D.R. employees using tablets for long review sessions. Statuses have **plain-language labels and icons**, not just colour. Forms keep clear labels, validation messages and confirmation dialogs for irreversible actions.

The existing Figma brand palette includes navy (`#013751`), cream (`#FAF1EC`), success green, warning orange, danger red, and information blue. The definitive shade and token mapping, accessibility notes and colour-vision checks should be read on the [Foundations page](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=249-2), rather than reproduced independently here.

The visual specifications retain **Inter**, the established 12/14/16/18/22 px type scale, 48 px buttons, 44 px inputs with 16 px text, Mantine conventions and Tabler icons. Each screen should have one prominent filled primary action. Normal text targets WCAG 2.1 AA contrast of at least 4.5:1 and interactive graphic boundaries 3:1 where applicable; verify actual final screens rather than relying only on a palette check.

### Foundations · Iris colour

<!-- Screenshot to upload: Foundations · Iris colour.png -->
<img width="100%" alt="Foundations — Iris colour palette, tokens, contrast and colour-vision checks" src="PASTE_GITHUB_URL_FOUNDATIONS" />

### Status colours

| Context | Meaning of the colours |
| --- | --- |
| Household file | Draft: neutral; submitted/awaiting visit: info; review required/renewal needed: warning; approved: success; suspended/rejected: danger |
| Listing | Published: success; sold out/closed/cancelled: neutral |
| Reservation | Reserved: info; picked up: success; cancelled: neutral; cancelled by store: warning; no-show: danger |
| Partner application | Submitted: info; approved: success; rejected: danger |
| Store or category | Active: success; deactivated/inactive: neutral |
| Pickup check | Confirmed: success; late: warning; invalid/other-store/already-used/cancelled code: danger |

---

## Release 1 — Public and partner

### P1 · Become a partner

A business enters its contact, address and donation information and submits an application. States cover an empty/filled form, field validation, a successfully submitted application, and an application already open for the same contact email. The form follows the documented [partner fields](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md).

<!-- Screenshot to upload: P1 · Become a partner ·.png -->
**Figma:** [P1 · Become a partner](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=111-614)
<img width="100%" alt="P1 · Become a partner ·" src="https://github.com/user-attachments/assets/5d95b373-dce0-4607-b224-93841d6e0840" />

### P2 · Accept an invitation (US-04)

An invited user opens the invitation link, enters and confirms a password, activates the account and proceeds to sign in. The flow includes an invalid password state, an expired invitation link and an invitation that has already been used.

**Figma:** [P2 · Accept an invitation](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=242-1388)

<!-- Screenshot to upload: P2 · Accept an invitation · US-04.png -->
<img width="100%" alt="P2 · Accept an invitation · US-04" src="https://github.com/user-attachments/assets/14671eb2-62a7-46d5-825b-3191e33ce084" />

### P3 · Page not found

A clear explanation and way back when someone visits an unknown route.

**Figma:** [P3 · Page not found](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=251-1467)

<!-- Screenshot to upload: P3 · Page not found.png -->
<img width="100%" alt="P3 · Page not found" src="https://github.com/user-attachments/assets/8cc9334d-1c0a-447d-a173-dc0d8fa16b5e" />

### R2 · Sign in (US-01)

Sign-in screens show the empty form, submission/loading, success and incorrect email or password. The navigation and visible messages must remain consistent with the implemented sign-in screen.

**Figma:** [R2 · Sign in](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=250-1332)

<!-- Screenshot to upload: R2 · Sign in · US-01.png -->
<img width="100%" alt="R2 · Sign in · US-01" src="https://github.com/user-attachments/assets/91c82d48-7aab-441c-8f29-dd0281876982" />

---

## Release 1 — Household

### H1 · Find and reserve

From the household home, a beneficiary browses listings, filters offers, opens details and reserves available goods. Cards make the store, category, pickup window and remaining units easy to find. The flow includes confirmation, no matching results, a file not yet approved, a sold-out listing, the limit of three active reservations and a suspended household. Its completion may show a My reservations end screen even though the full My reservations experience belongs to a later release.

**Figma:** [H1 · Find and reserve](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=108-954)

<!-- Screenshot to upload: H1 · Find and reserve.png -->
<img width="100%" alt="H1 · Find and reserve" src="https://github.com/user-attachments/assets/102e1397-ba99-45f4-87de-ee2f06a8aad3" />

---

## Release 1 — Store

### S1 · Post a listing

From Today, store staff complete a listing, choose a category, confirm the goods are safe and permitted, and publish it. The flow shows empty, ready and invalid forms, a category picker and a published listing. The destination My listings frame is included as the endpoint of this Release 1 flow.

**Figma:** [S1 · Post a listing](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=96-1321)

<!-- Screenshot to upload: S1 · Post a listing.png -->
<img width="100%" alt="S1 · Post a listing" src="https://github.com/user-attachments/assets/2564421e-a273-4da4-8f02-addc0749809f" />

### S2 · Confirm a pickup

Store staff open the scanner from Today, scan a QR code or enter a six-character pickup code, review the matching reservation and confirm collection. The flow includes success, nothing scheduled, late pickup, unknown code, a code belonging to another store, already picked up and cancelled cases. Success/warning/error states pair a prominent visual treatment with an icon and an unambiguous message.

**Figma:** [S2 · Confirm a pickup](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=102-2147)

<!-- Screenshot to upload: S2 · Confirm a pickup.png -->
<img width="100%" alt="S2 · Confirm a pickup" src="https://github.com/user-attachments/assets/976b57ac-da4e-4490-903d-b1d53921b424" />

---

## Release 1 — Staff

The staff area uses a 1024 px tablet layout, a 56 px top bar and 220 px side navigation. Administrative actions are role restricted; intake workers should not see controls reserved for coordinators/admins. Screens use clear statuses and confirmation dialogs rather than relying on colour alone.

### W1 · Find a household (US-63)

Staff search for households and open a record. The flow includes no results and an inaccessible document state. **Release 1 implementation requirement:** search results update as text is entered (300 ms debounce); the original Search button in the older wireframe must not be treated as the new behaviour.

**Figma:** [W1 · Find a household](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=124-395)

<!-- Screenshot to upload: W1 · Find a household (1).png -->
<img width="100%" alt="W1 · Find a household" src="https://github.com/user-attachments/assets/b2f197cb-1d99-48dd-8dff-c7d78e4e3c4e" />

### W3 · Register a household in person (US-17)

An intake worker records a household at the counter, handles a potential duplicate, saves an incomplete draft or submits for review. An additional frame now illustrates required-field validation. Use the latest [walk-in form specification](https://github.com/B-A-D-R-SL/iris/blob/main/docs/02-requirements/forms-and-fields.md) for the actual fields and validation rules.

**Figma:** [W3 · Register in person](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=127-1640)

<!-- Screenshot to upload: W3 · Register a household in person (1).png -->
<img width="100%" alt="W3 · Register a household in person" src="https://github.com/user-attachments/assets/a205f6ae-3131-4d98-aa4b-1dd5feb80f27" />

### W4 · Review a partnership application (US-13)

An admin reviews partner applications, opens the record, and approves the application with a confirmation. The current Figma flow also includes a rejection dialog and a rejected state; rejection requires a reason and confirmation. Older clarification frames are **after Release 1**.

**Figma:** [W4 · Review partnership applications](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=127-2565)

<!-- Screenshot to upload: W4 · Review a partnership application (1).png -->
<img width="100%" alt="W4 · Review a partnership application" src="https://github.com/user-attachments/assets/9fd2fa17-7da9-4aed-bd4b-f31c62b5df5f" />

### W5 · Suspend and reactivate a household (US-32)

A coordinator/admin opens a household record, enters the mandatory suspension reason and confirms. The suspended state is shown with a visible status and explanation. Reactivation is presented as a distinct confirmation flow. The warning explains that open reservations are cancelled **without a no-show strike**. A missing-reason error and role-specific record state are also included.

**Figma:** [W5 · Household suspension and reactivation](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=259-5036)

<!-- Screenshot to upload: W5 · Suspend and reactivate a household.png -->
<img width="100%" alt="W5 · Suspend and reactivate a household" src="https://github.com/user-attachments/assets/2d903281-fd68-44e7-9586-a9e857e4789a" />

### W6 · Notices and decision (US-18)

After walk-in registration, staff collect the tax notice information for each adult, including tax year and total income from line 199; the flow includes an upload failure and a did-not-file path where applicable. Decision screens cover eligible, ineligible and review-required outcomes, approval confirmation, rejection and assignment for further review. An ineligible outcome is explained in a calm error alert rather than a full red screen. Policy thresholds must come from configured business rules, not mockup assumptions.

**Figma:** [W6 · Notices and decision](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=260-6937)

<!-- Screenshot to upload: W6 · Notices and decision.png -->
<img width="100%" alt="W6 · Notices and decision" src="https://github.com/user-attachments/assets/5a93e2dc-874e-4f7d-b149-32470e770478" />

### W7 · Manage stores (US-14)

An admin views the store list, edits the documented store fields and deactivates a store with explicit confirmation. The flow shows required-field errors, saved changes, the deactivated list and a deactivated store view. The deactivation warning explains that open listings are cancelled and reservation holders notified; cancellations must not count as household strikes.

**Figma:** [W7 · Manage stores](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=261-8895)

<!-- Screenshot to upload: W7 · Manage stores.png -->
<img width="100%" alt="W7 · Manage stores" src="https://github.com/user-attachments/assets/ee84c7e4-bbd6-4bf7-aa42-79aed20b1d8e" />

### W8 · Manage categories (US-35)

An admin lists categories with code, French/English names, food classification, default value and active status; creates and edits categories; and confirms deactivation. The flow includes validation errors and a category already in use. Codes cannot change after creation; categories are deactivated rather than deleted.

**Figma:** [W8 · Manage categories](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=263-9784)

<!-- Screenshot to upload: W8 · Manage categories.png -->
<img width="100%" alt="W8 · Manage categories" src="https://github.com/user-attachments/assets/60d7b4b2-c862-4de6-ab7a-4118e0275c39" />

### W9 · Audit log (US-62)

An admin filters audit events by actor, action, date or record and opens the details drawer. Screens show a normal result table, a filtered result and no results. Audit descriptions avoid displaying sensitive household information.

**Figma:** [W9 · Audit log](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=263-11084)

<!-- Screenshot to upload: W9 · Audit log.png -->
<img width="100%" alt="W9 · Audit log" src="https://github.com/user-attachments/assets/a60bf211-ff10-47d0-a1e0-3acc97cf1060" />

---

## Wireframes for later releases

These earlier flows are retained as historical design work. They are **not part of SET-33's Release 1 screen scope**, except for end frames that connect to a Release 1 workflow. The following screenshots remain from the older wiki; every image continues to use `width="100%"`.

### S3 · Edit a listing

A store worker edits an existing listing and saves it. Also includes an empty My listings screen and an invalid quantity smaller than units already reserved.

**Figma:** [S3 · Edit a listing](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=105-3202)

<img width="100%" alt="S3 · Edit a listing" src="https://github.com/user-attachments/assets/82734a54-ee55-4794-b1ab-596ddfd5bd11" />

### S4 · Cancel a listing

A store worker confirms cancellation from My listings. The current Figma flow also contains an error state when the cancellation is not saved.

**Figma:** [S4 · Cancel a listing](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=105-3926)

<img width="100%" alt="S4 · Cancel a listing" src="https://github.com/user-attachments/assets/bb3396cb-4c05-4e9b-9ecd-7fd2c7cb2ae5" />

### S5 · Repost a listing

A store worker copies a finished listing, supplies a new pickup schedule and republishes. Includes the required missing-date/time validation branch.

**Figma:** [S5 · Repost a listing](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=105-4631)

<img width="100%" alt="S5 · Repost a listing" src="https://github.com/user-attachments/assets/2e6668ff-26e9-4817-b475-a343ed30c7d9" />

### H2 · Pick up with the code

The household displays its QR code and later sees the reservation as picked up. Includes empty reservations and a missed-pickup state.

**Figma:** [H2 · Pick up with the code](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=109-1862)

<img width="100%" alt="H2 · Pick up with the code" src="https://github.com/user-attachments/assets/a0d677dd-dca8-4da1-8d02-cbf56fd1ed88" />

### H3 · Cancel a reservation

The household cancels a reservation from its list. Includes a confirmation and a restriction when the pickup window has started.

**Figma:** [H3 · Cancel a reservation](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=109-2409)

<img width="100%" alt="H3 · Cancel a reservation" src="https://github.com/user-attachments/assets/602db124-8058-4e19-9171-cc0142e786d6" />

### R1 · Register online

A household creates an account, verifies email, enters household details and supporting documents and submits for review. Supporting states include sign-in, saving a draft, guided help, input errors, upload failure and asking for assistance. This is the registration wireframe; the Release 1 **sign-in** flow is documented separately as R2 above.

**Figma:** [R1 · Register online](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=120-395)

<img width="100%" alt="R1 · Register online" src="https://github.com/user-attachments/assets/f623cd4b-4ce5-4405-9c07-4473b26088e5" />

### W2 · Review a flagged application

An admin uses the review queue to check a flagged application, request clarification, approve or close with a reason, and handle a failed save. This complete older W2 flow is outside Release 1 for SET-33.

**Figma:** [W2 · Review a flagged application](https://www.figma.com/design/mxXyzEOGl4nuDVdYeoRNPA/Wireframes?node-id=125-713)

<img width="100%" alt="W2 · Review a flagged application" src="https://github.com/user-attachments/assets/537c55d0-cc58-4b06-84ce-09977adc394f" />

---
