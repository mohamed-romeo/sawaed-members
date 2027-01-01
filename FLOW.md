# How the membership form works, end to end

This is the whole path a member takes, and everything that happens to their data after they press send. It is written from the code in this repository (the two pages that run in the browser) plus what the live site demonstrably does. Where something happens on the server, this document says so and says what is known about it — the server code is not in this repository, because it cannot be downloaded from a deployed site (see [What is not in this repository](#what-is-not-in-this-repository)).

The system has three surfaces:

| surface | file | who uses it |
| --- | --- | --- |
| the form | `index.html` | a member, on their phone |
| the admin panel | `admin.html` | the system administrator, alone |
| the API | `/api/*` (server) | both of the above |

---

## 1. The member opens the link

`https://sawaed-members.pages.dev` is the only link that is shared. It opens a single page, in Arabic, right to left, in the Cairo font, with the Sawaed logo at the top and the title **"Sawaed Shabab Masr - member data form"**.

The page is aimed at **existing members**, not new joiners: the wording throughout says "your details" and the intro asks them to complete their data and upload a personal photo.

Nothing is required to open it: no account, no login, no app. The page is one HTML file with its CSS and its script inside it, so it loads in one request; only the font comes from Google Fonts.

## 2. What the member fills in

The form is one column of labelled fields, grouped by the paper form's own sections. The order on the page is the order below.

**Photo (required).** A square picker with a camera icon and the hint "tap to choose". Choosing a file does not upload it: the browser reads the image, draws it into a canvas scaled to fit 480 × 640, and keeps it as a JPEG data URL at 0.82 quality. A HEIC file or a corrupt image shows "We could not read this image. Try another one as JPG or PNG." and clears the picker. The photo never leaves the device until the form is submitted.

**Personal details.** Full name (four parts as on the national ID card, three accepted), national ID (14 digits), mobile, alternate mobile (optional), and the join date, which is pre-filled with today's date and can be changed.

**Address.** Governorate (pre-filled "Menoufia"), city or markaz, and street or village. All three are required.

**Study.** College and department/year — free text, e.g. "Faculty of Commerce - Menoufia University" and "second year - accounting".

**Committee (required, one of five).** Human resources, public relations, organisation, media, training.

**Skills.** Current skills (free text, with examples in the placeholder) and the skills the member wants to learn with the organisation.

**Talent.** One free-text field for a talent the member has, e.g. drawing, photography, presenting.

**Previous training.** A yes/no pair; choosing "yes" reveals a details field for the training's name and provider. Choosing "no" hides it again.

**Level.** Beginner / intermediate / advanced.

**Can you train others?** Yes / no.

**Competitions.** A yes/no pair; "yes" reveals a field for the result, e.g. "first place nationwide".

Every required field is enforced in the browser before anything is sent, with a specific message (shown here in English):

| rule | message |
| --- | --- |
| at least three name parts | "Please write at least a three-part name." |
| national ID is exactly 14 digits | "The national ID must be exactly 14 digits." |
| mobile is 11 digits and starts with 01 | "The mobile number must be 11 digits and start with 01." |
| alternate mobile, if filled, same rule | "The alternate number must be 11 digits and start with 01." |
| governorate, city and street all filled | "Please complete the whole address (governorate / markaz / street or village)." |
| a committee chosen | "Please choose the committee you belong to." |
| a photo chosen | "A personal photo is required - please upload yours." |

Digits typed in Arabic-Indic form (012...) are converted to Latin digits before checking, so a member typing on an Arabic keyboard is not rejected.

Under the send button sits the privacy line: "your details and photo are kept private and only the system administrator sees them", and next to it a "contact the system administrator" button that opens the administrator's WhatsApp.

## 3. What happens on submit

1. The member presses **"Send the form"**. The button is disabled and reads "Sending..." so it cannot be pressed twice.
2. The page sends one JSON object to `POST /api/submit`: `full_name`, `national_id`, `phone`, `phone_alt`, `governorate`, `city`, `street`, `join_date`, `college`, `dept`, `committee`, `skills_current`, `skills_wanted`, `talent_type`, `trained`, `trained_details`, `level`, `can_teach`, `competed`, `competition_result`, and `photo` (the data URL).
3. **Duplicate check.** The server looks the national ID up. If a record already exists, it answers `{ok: true, duplicate: true}` and the page shows "you are already registered" with "your details are already with the committee, you do not need to register again" instead of a new form. Nothing is written twice.
4. **Form number.** A new record gets the next sequential form number (`form_number`). The admin panel prints it as "Form 7" and the exported file is named after it. The first form ever submitted was the owner's own (#1); the two test forms were deleted and the counter reset, so the next real member got #2.
5. **Storage.** The record and the photo are stored by the server; the browser holds nothing afterwards — no cookie, no local storage.
6. **Confirmation.** The form is hidden and a thank-you card is shown in its place, scrolled into view. The member can close the page; there is no account to return to.

If the request fails (no connection, server error), the button comes back and the error is shown in red above the form; nothing is half-saved from the browser's point of view.

## 4. Where the data goes, and who can see it

All reads go through the same API, and every one of them except `POST /api/submit` requires the administrator's session cookie:

| endpoint | method | what it does |
| --- | --- | --- |
| `/api/submit` | POST | validate, duplicate-check, number and store a new form |
| `/api/admin/login` | POST | password → session cookie |
| `/api/admin/session` | GET | is this session still valid |
| `/api/admin/list` | GET | every submitted form, as rows |
| `/api/admin/photo?id=…` | GET | one member's photo |
| `/api/admin/export` | POST | PDF or Excel, all or selected |
| `/api/admin/logout` | POST | drop the session |

A member never sees another member's data: the form page has no read endpoint at all.

## 5. The admin panel

`https://sawaed-members.pages.dev/admin` opens a password card: one field, a show/hide eye, "Sign in". A wrong password shows "wrong password, try again"; an unreachable server shows "could not reach the server, try again". There is no username — the password is the whole credential, and only the administrator has it.

Once in, the panel shows:

- **Search** across full name, form number, phone and national ID, filtered as you type.
- **Committee chips**: All plus the five committees; each shows the committee's colour when active.
- **Select all / select**, and an export bar: "Export PDF" and "Export Excel" for everything, and "selected PDF" / "selected Excel" for the ticked ones (disabled until something is ticked, with a running count).
- **The list**: one card per member — photo thumbnail, full name, "Form N", committee, phone, and the date the form was received, with a "select" checkbox and "open" to open the full form.
- An empty state "no matching results" when a filter matches nothing.
- "Sign out" at the bottom.

Opening a member renders their form in the fixed paper layout — the same one the paper form uses, with the sections one / two / three / four, the checkboxes aligned to their words, the photo in its box, and the heading "membership form No. (N)" — and from there it can be exported as a one-page A4 PDF.

Editing inside the panel is deliberately not offered: corrections are made in the exported Excel and applied by the administrator.

## 6. What is not in this repository

The `/api/*` endpoints are **Cloudflare Pages Functions**: server code that runs behind the deployed site and is not part of what a browser can download. This repository therefore contains the whole client (form, admin panel, styles, scripts) and the complete contract with the server, but not the server itself.

What is known about the server from its behaviour: it validates the same rules again, rejects a national ID it already holds (`duplicate: true`), assigns the next form number, stores the photo separately (served back through `/api/admin/photo`), and produces the PDF and Excel exports. The exact storage, the numbering implementation and the export code cannot be recovered from the live site.

Anyone re-hosting this system would have to write those endpoints; the shapes above are everything the client expects.
