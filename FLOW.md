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

`https://sawaed-members.pages.dev` is the only link that is shared. It opens a single page, in Arabic, right to left, in the Cairo font, with the Sawaed logo at the top and the title **«استمارة بيانات الأعضاء — سواعد شباب مصر»**.

The page is aimed at **existing members**, not new joiners: the wording throughout says "بياناتك" (your details) and the intro asks them to complete their data and upload a personal photo.

Nothing is required to open it: no account, no login, no app. The page is one HTML file with its CSS and its script inside it, so it loads in one request; only the font comes from Google Fonts.

## 2. What the member fills in

The form is one column of labelled fields, grouped by the paper form's own sections. The order on the page is the order below.

**Photo (required).** A square picker with a camera icon and the hint "اضغط للاختيار". Choosing a file does not upload it: the browser reads the image, draws it into a canvas scaled to fit 480 × 640, and keeps it as a JPEG data URL at 0.82 quality. A HEIC file or a corrupt image shows «مقدرناش نقرأ الصورة دي. جرب صورة تانية بصيغة JPG أو PNG.» and clears the picker. The photo never leaves the device until the form is submitted.

**Personal details.** Full name (four parts as on the national ID card, three accepted), national ID (14 digits), mobile, alternate mobile (optional), and the join date, which is pre-filled with today's date and can be changed.

**Address.** Governorate (pre-filled «المنوفية»), city or markaz, and street or village. All three are required.

**Study.** College and department/year — free text, e.g. «كلية التجارة — جامعة المنوفية» and «الفرقة الثانية — محاسبة».

**Committee (required, one of five).** الموارد البشرية، العلاقات العامة، التنظيم، الميديا، التدريب.

**Skills.** Current skills (free text, with examples in the placeholder) and the skills the member wants to learn with the organisation.

**Talent.** One free-text field for a talent the member has, e.g. drawing, photography, presenting.

**Previous training.** A yes/no pair; choosing «نعم» reveals a details field for the training's name and provider. Choosing «لا» hides it again.

**Level.** مبتدئ / متوسط / متقدم.

**Can you train others?** Yes / no.

**Competitions.** A yes/no pair; «نعم» reveals a field for the result, e.g. «المركز الأول على الجمهورية».

Every required field is enforced in the browser before anything is sent, with a specific Arabic message:

| rule | message |
| --- | --- |
| at least three name parts | من فضلك اكتب الاسم ثلاثي على الأقل. |
| national ID is exactly 14 digits | الرقم القومي لازم يكون 14 رقم بالظبط. |
| mobile is 11 digits and starts with 01 | رقم الهاتف لازم يكون 11 رقم ويبدأ بـ 01. |
| alternate mobile, if filled, same rule | رقم الهاتف البديل لازم يكون 11 رقم ويبدأ بـ 01. |
| governorate, city and street all filled | من فضلك أكمل العنوان بالكامل (محافظة / مركز / شارع أو قرية). |
| a committee chosen | من فضلك اختر اللجنة التابع لها. |
| a photo chosen | الصورة الشخصية مطلوبة — ارفع صورتك من فضلك. |

Digits typed in Arabic-Indic form (٠١٢…) are converted to Latin digits before checking, so a member typing on an Arabic keyboard is not rejected.

Under the send button sits the privacy line: «بياناتك وصورتك محفوظة بشكل خاص ولا يطّلع عليها غير مسؤول النظام», and next to it a "contact the system administrator" button that opens the administrator's WhatsApp.

## 3. What happens on submit

1. The member presses **«إرسال الاستمارة»**. The button is disabled and reads «جارٍ الإرسال…» so it cannot be pressed twice.
2. The page sends one JSON object to `POST /api/submit`: `full_name`, `national_id`, `phone`, `phone_alt`, `governorate`, `city`, `street`, `join_date`, `college`, `dept`, `committee`, `skills_current`, `skills_wanted`, `talent_type`, `trained`, `trained_details`, `level`, `can_teach`, `competed`, `competition_result`, and `photo` (the data URL).
3. **Duplicate check.** The server looks the national ID up. If a record already exists, it answers `{ok: true, duplicate: true}` and the page shows «انت مسجل بياناتك من قبل» with «بياناتك موجودة بالفعل عند اللجنة، مش محتاج تسجل تاني.» instead of a new form. Nothing is written twice.
4. **Form number.** A new record gets the next sequential form number (`form_number`). The admin panel prints it as «استمارة 7» and the exported file is named after it. The first form ever submitted was the owner's own (#1); the two test forms were deleted and the counter reset, so the next real member got #2.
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

`https://sawaed-members.pages.dev/admin` opens a password card: one field, a show/hide eye, «دخول». A wrong password shows «كلمة المرور غير صحيحة، حاول مرة أخرى»; an unreachable server shows «تعذر الاتصال بالخادم، حاول مرة أخرى». There is no username — the password is the whole credential, and only the administrator has it.

Once in, the panel shows:

- **Search** across full name, form number, phone and national ID, filtered as you type.
- **Committee chips**: الكل plus the five committees; each shows the committee's colour when active.
- **Select all / select**, and an export bar: «تصدير PDF», «تصدير Excel» for everything, and «PDF المحدد» / «Excel المحدد» for the ticked ones (disabled until something is ticked, with a running count).
- **The list**: one card per member — photo thumbnail, full name, «استمارة N», committee, phone, and the date the form was received, with a «تحديد» checkbox and «فتح» to open the full form.
- An empty state «لا توجد نتائج مطابقة» when a filter matches nothing.
- «تسجيل الخروج» at the bottom.

Opening a member renders their form in the fixed paper layout — the same one the paper form uses, with the sections أولاً / ثانياً / ثالثاً / رابعاً, the checkboxes aligned to their words, the photo in its box, and the heading «استمارة عضوية رقم (N)» — and from there it can be exported as a one-page A4 PDF.

Editing inside the panel is deliberately not offered: corrections are made in the exported Excel and applied by the administrator.

## 6. What is not in this repository

The `/api/*` endpoints are **Cloudflare Pages Functions**: server code that runs behind the deployed site and is not part of what a browser can download. This repository therefore contains the whole client (form, admin panel, styles, scripts) and the complete contract with the server, but not the server itself.

What is known about the server from its behaviour: it validates the same rules again, rejects a national ID it already holds (`duplicate: true`), assigns the next form number, stores the photo separately (served back through `/api/admin/photo`), and produces the PDF and Excel exports. The exact storage, the numbering implementation and the export code cannot be recovered from the live site.

Anyone re-hosting this system would have to write those endpoints; the shapes above are everything the client expects.
