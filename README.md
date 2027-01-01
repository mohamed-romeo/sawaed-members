# Sawaed membership form

The online version of Sawaed Shabab Masr's paper membership form. A member opens one link, fills in their details and uploads a photo; the system checks the national ID for duplicates, gives the form the next number, and puts the data into an exact replica of the paper form. The administrator opens a password-protected panel, searches and filters the members, and exports the forms as PDF or Excel.

The admin panel exists and is described in [FLOW.md](FLOW.md), but **its code is not published in this repository** and its address is not listed here. This repo is public, and the admin client is what reads and exports every member's data, so it stays private.

Arabic, right to left, built for a phone. This README is in English so the code and the decisions can be read by anyone reviewing it.

**The whole flow, step by step, is in [FLOW.md](FLOW.md).**

---

## Live

https://sawaed-members.pages.dev

## Screenshots

![The public form at desktop width](screenshots/form-desktop.png)

![The public form at phone width](screenshots/form-mobile.png)

Both are the public form at https://sawaed-members.pages.dev, captured on 1 January 2027, empty and with no member's data in frame. The admin panel is not pictured: it shows real members' names, national IDs, phone numbers and photos.

| | |
| --- | --- |
| form | https://sawaed-members.pages.dev |
| admin | https://sawaed-members.pages.dev/admin (password) |

No screenshots are included in this repository: the form contains a real member's photo and details, and the panel shows other members' data, so a screenshot of either would publish personal information.

---

## What it does

- **One page, one link.** A member fills in the form the paper version asks for — personal details, address, study, committee, skills, previous training, level, talents, competitions — plus a required personal photo. No account, no app.
- **Checks before it saves.** The name must be at least three parts, the national ID exactly 14 digits, the mobile 11 digits starting with 01, the address complete, a committee chosen and a photo attached. Arabic-Indic digits are converted first.
- **No duplicates.** A national ID that already exists gets "you are already registered" instead of a second record.
- **Sequential numbering.** Each accepted form gets the next number, and everything downstream uses it: "Form 12" in the panel, the PDF heading, the exported file name.
- **A photo that stays small.** The browser downscales the picture to 480 × 640 JPEG at 0.82 quality before sending it, so a phone photo does not arrive as 8 MB.
- **An admin panel** (not published here) with search over name/number/phone/national ID, committee filters, per-member cards, multi-select, and PDF and Excel export for everything or just the selected forms.
- **A privacy line** under the send button and a WhatsApp button to the system administrator.

## Stack

There is no framework and no build step. The site is **two HTML files**, each with its CSS and its script inside it, plus one image:

```
index.html      the member form: markup, styles and script in one file
admin.html      the admin panel: login, list, search, filters, selection, exports
logo.png        the Sawaed logo used in both headers
FLOW.md         the complete flow, from opening the link to the exported PDF
```

- **Plain HTML + CSS + ES5-era JavaScript.** The whole client is about 40 KB of source. It has no dependencies, nothing to install and nothing to compile: what is in this repository is what the browser runs.
- **Server work behind `/api/*`.** Submitting, duplicate checking, numbering, storage, photo serving and the PDF/Excel exports are Cloudflare Pages Functions — server code that is not downloadable from a deployed site. The client's full contract with them is documented in FLOW.md.
- **Cookie session for the panel.** `POST /api/admin/login` sets it; every admin read carries it; a 401 sends the panel back to the password card.
- **Exports are generated server-side** from the same records, as a one-page A4 PDF per form in the paper layout, and as an Excel sheet for bulk work.

## How to run it

Upload the folder to a Cloudflare Pages project and provide the `/api/*` functions. Nothing in the client needs configuration — no keys, no URLs, no environment variables.

---

## Known limitations

- **The original project was never kept as a repository.** This repository is the client exactly as deployed — the two HTML files are the originals, byte for byte, taken from the live site — but the server functions behind `/api/*` are not recoverable and are not included. See the end of FLOW.md for exactly what is missing and what the client expects from it.
- **The form is for existing members, not new joiners.** The wording was corrected early for that reason.
- **Editing a member is not possible in the panel**; corrections are made in the exported Excel.
- **No analytics and no tracking.** The page loads nothing except the Google-hosted Cairo font; the member's data goes only to the site's own API.
- The administrator's password is not in this repository and never was.

## Why these choices

- **One page with everything inline.** The audience is members on their phones at a training or at home; one request, no framework, no hydration, and the form is usable the moment it paints.
- **The paper form's questions, unchanged.** The questions are the ones Sawaed already asks on paper, in the same order, so nobody has to relearn what "your details" means and the exported form can replace the paper one without a meeting.
- **Duplicates handled by national ID.** Two members with the same national ID is always a mistake, and it is the one field that identifies a person unambiguously in Egypt.
- **Numbering on the server.** The form number is a real sequence the organisation uses on paper; it has to be assigned once, centrally, or two members get the same number.
- **The photo is compressed in the browser.** It keeps the upload small on a weak connection and keeps the stored record light, without asking the member to resize anything themselves.
- **The panel has no edit button.** Corrections go through the exported Excel — one place, by one person, so the record and the printed form cannot drift apart.

---
