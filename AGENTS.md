# Homework design standard

User instruction, 14 November 2026: for any future homework creation or edit at any level, use **A2.1 – H1 3–4. Ders** as the design and interaction reference:
https://ispanyolcacim.github.io/a2.1-tareas-ida/3-4.html

This applies to homework (ödev); do not confuse homework with classroom activities (ders içi etkinlik).

- Preserve each level's palette: A1.1 yellow, A1.2 purple, A2.1 vivid rose pink, A2.2 peach/coral, B1.1 cornflower blue.
- Follow the reference's compact centered cards, Nunito typography, rounded buttons, spacing, name dropdowns and responsive layout.
- Show student and correct/incorrect counts above the questions. Place **✔ Ödevi Teslim Et** in a separate bar above the progress indicator and question card.
- Present one question at a time. Place **← Geri**, the question counter and **İleri →** below the question card. Keep answered questions and feedback when navigating.
- For multiple choice, selecting an answer immediately locks it, marks the correct option green and the selected wrong option red, and shows the correct answer and explanation. Written answers use **Kontrol et** before showing feedback; preserve their grading rules.
- Use a collapsed section/question list for direct navigation when needed; keep its status indicators and progress updated.
- The top submission button opens a separate name-confirmation screen. Actual submission happens only on its final **✔ Ödevi Teslim Et** button; then show results and submission status. Preserve the original assignment key, score scale, endpoint and student roster.
- Preserve question content, listening assets and existing student drafts unless a user explicitly requests changes. Keep full listening transcripts locked until the relevant recording's questions are checked, unless the user specifies otherwise.
- Verify the changed interactions and submission payload without sending test student submissions to production.
- Reference implementation of the adapted layout: https://ispanyolcacim.github.io/a1.1-tareas/a11-9-10-ida.html

## Media provider restriction

User instruction, 15 November 2026: never use Fal for future work. Do not invoke Fal tools, upload to Fal, start Fal generations, suggest Fal, or resume previously prepared Fal jobs. Continue with other available methods.

## Required homework panel in every classroom activity

User instruction, 15 November 2026: every new or updated classroom activity at every level must include its lesson homework. Always add the established homework panel with a visible entry near lesson navigation. Verify the level and lesson against the current student portal and actual homework files; include every existing part and any real writing, listening or video assignment. Include the next lesson's Quizlet preparation when listed in the portal. Never invent a missing task or copy another lesson's links. Before publication, verify the panel opens and closes and that its links point to the correct live assignments. Treat a missing homework panel as unfinished work.

## Classroom activity file names

User instruction, 15 November 2026: use `DD-DD-ders-ici-ispanyolcacim-LEVEL.html` for classroom activity entry files. Both lesson numbers use two digits: `01-02`, `03-04`, `07-08`, `09-10`, `11-12`, etc. Level suffixes are `a11`, `a12`, `a21`, `a22`, `b11` and must match the page's actual level. For example, A1.1 uses `09-10-ders-ici-ispanyolcacim-a11.html` and `11-12-ders-ici-ispanyolcacim-a11.html`.

- Keep each activity in its level's existing repository. The canonical HTML entry is at the repository root; preserve its relative asset URLs.
- Preserve previously published entry URLs as small redirects to the canonical file, carrying the query string and any legacy hash for initial section selection; the canonical activity then removes the hash from the address. Keep the full activity in the canonical file only.
- Retain existing localStorage keys, lesson content, embedded resources, homework links and student data when renaming. Update maintained indexes, documentation and edited backlinks to the canonical URL.
- A compatibility redirect is a routing file, not another activity page; do not duplicate the lesson UI in it.
- This naming rule applies to classroom activities, not homework filenames. Do not invent an activity for a lesson that has not been prepared.

## Clean classroom activity URLs

User instruction, 15 November 2026: share and display classroom URLs ending in `.html`, without section fragments such as `#dictation-1`, `#estructura`, `#futuro` or `#bolum-2`, at every level. Tabs, keyboard navigation and previous/next controls must update the activity directly without adding a fragment. Honor an incoming legacy fragment for the initial section, then remove it with `history.replaceState` while preserving the path, query string, existing history state, answers and storage keys. Never append a default section on load. Use clean canonical URLs in messages, indexes and maintained activity links.

## Encrypted teacher panel

User instruction, 15 November 2026: the teacher panel must keep its password unreadable in source code. Respect the user’s explicit password choice and never change it without authorization. `ogretmen-paneli.html` contains only a login UI and an AES-256-GCM encrypted payload (PBKDF2-HMAC-SHA-256, 600,000 iterations). Never commit the teacher password, a derived key, decrypted panel HTML, or its plaintext activity catalog to this public repository, including history, comments, logs and auxiliary assets. Preserve the current password on content updates; obtain it from the user when needed, decrypt only in private temporary work, and publish only re-encrypted output with fresh random salt and IV. See README.md for the payload format. Verify wrong-password and tamper rejection, no plaintext leakage, level and lesson navigation, clean activity links, and lock/reload behavior. The public student portal may link to the encrypted login page; it must not embed the decrypted teacher catalog.

## Student portal navigation and resources

User instruction, 15 November 2026: the portal landing page has Öğretmen Portalı first and Öğrenci Ödev/Ders Takip Merkezi second. After a successful existing student-name/code verification, show the weekly study files and lesson/homework cards first, followed by the topic/review resource cards. Show the student's selected level and every earlier level in this order: A1.1, A1.2, A2.1, A2.2, B1.1. Show İspanyolca Araç Kutusu for every level. Keep these cards out of the landing page and clear them when the selected student or level changes or verification fails.

The user explicitly removed the separate passwords from all five level pages and toolbox.html. Preserve their existing content and seviye-menu.js integration; do not restore separate resource passwords unless requested. Shared course resource URLs are consequently public; student-name/code verification still protects personal homework and progress results through the existing Apps Script. The teacher dashboard remains encrypted and is excluded from the removal of resource passwords. Preserve its file and credential.

User instruction, 15 November 2026: use a purple teacher entry with a light-skinned woman at a computer and Spanish flag, and a blue student entry with dancing woman, note, dancing man. Resource cards include “İçin tıkla” and open inside the same portal page. Keep the verified tracker results in memory while showing a resource, with a persistent top bar for Portal, Ödevlerim, the selected level's Konuları and Haftalık Çalışma Dosyaları. Do not persist student names, codes, homework results or progress to browser storage or history for this navigation. The parent resource viewer and seviye-menu.js exchange only resource-section/navigation messages, validated by same origin and exact frame/parent source. Preserve existing topic content and PDF links.

## Daily word in the student portal

User instruction, 15 November 2026: maintain 365 distinct vocabulary entries targeted at A2+–B1.1, without filling the bank with beginner words or duplicate meanings of the same headword. The inline daily card belongs immediately below the student portal welcome paragraph, before the landing navigation; do not replace it with a popup. Show Spanish headword (articles for nouns), Turkish then English meaning, and one original Spanish example with matching Turkish and English translations. Provide separate user-triggered Spanish speech controls for the word and example. Use the fixed 365-entry calendar in `assets/word-of-day/words.json`, anchored 2026-11-15 and selected by `Europe/Istanbul` civil date, the same for all visitors. Preserve its published order and anchor on ordinary edits. No dictionary scraping, credentials, student data or teacher catalog belong in the word bank. See `WORD_OF_DAY.md` for maintenance and voice availability details. Preserve the current teacher/student landing navigation and existing verification flow.

User instruction, 15 November 2026: omit visible level and word-kind badges from the daily word card, including “A2+ · B1.1” and “fiil”. Keep the word bank, original calendar, examples, translations and audio controls unchanged.




## Student lesson dashboard layout

User instruction, 15 November 2026: use prominent numbered headings. Updated by user instruction, 24 December 2026: show “📚 Ders Notlarım ve Ödevlerim + Haftalık Çalışma Dosyalarım” first, then “📚 Konu ve Tekrar Alanım”. In the default all-items view, place a full-width purple weekly PDF card with rainbow accents above that week’s two lesson cards (week 1, lessons 1+2 and 3+4; week 2, lessons 5+6 and 7+8; and so on through week 8). Reuse the existing public PDF catalog in `seviye-menu.js` for all five levels. Weekly files are ungraded resources, not homework: preserve the homework-only filters and score calculations. Keep level-topic access and the existing weekly resource menu available. Each lesson card uses a compact two-column layout on desktop: week/level and lesson pair at the top of the left column with the non-stretching Ders notun link directly below; on the right, equally sized responsive tiles for homework parts, statuses, results, Quizlet sets and other resources. Stack or wrap the tiles on narrower screens. Use a consistent minimum height but allow longer content to expand without truncating results. Preserve every existing homework part, reading/PDF attachment, Quizlet preparation, score and server verification behavior. If no classroom activity exists, label the missing note clearly instead of inventing a link. The public student-note mapping is explicitly authorized and must be verified from public repository files, independently of the encrypted teacher dashboard.

Provide clickable pill breadcrumbs “Ana sayfa → Portal → Öğrenci Portalı → Level → Content” on the portal and all five level pages. Keep navigation in the same portal page when entered from a verified student dashboard, preserving the in-memory student results. Never put names, codes or homework results in breadcrumbs, URLs or history state.

## Required student and teacher portal registration

User instruction, 15 November 2026: every new classroom activity must be registered and verified in BOTH the student portal's lesson-note mapping and the encrypted teacher portal catalog. This applies at every level. Updating an existing activity at its current URL is reflected by both portals' existing links; adding a new lesson requires updating both indexes explicitly. Treat portal registration as part of completing the activity, and do not claim automatic discovery. Preserve the teacher password and encrypted catalog, merge the new lesson without removing other entries, and publish only the re-encrypted teacher panel. Verify the correct level, lesson and clean activity URL in both portals before reporting completion.


## Teacher progress dashboard and palette

User instruction, 16 November 2026: use the A1.1 homework/classroom bright yellow (`#ffdb53`, light yellow, black text) in the teacher portal; do not restore brown A1.1 labels. Keep the teacher portal's pastel rainbow background. Every level has an Öğrenci takibi yap button, a period selector, two independent descending rankings (assignment completion percentage and normalized 100-point homework average), and a student selector/open action that shows that student's existing portal inside the teacher panel.

Keep the enrollment/period/code registry inside the encrypted teacher payload only. Refresh it from the authorized tracking Sheet whenever students, codes or periods change; preserve all existing classroom catalog entries. Do not infer a student's period just from appearance in the API roster. Exclude the teacher test account from rankings. Reuse the student portal's current assignment normalization and score parser. Distinguish an ungraded result from zero and a network failure from missing homework. Keep live reads read-only and preserve all student authentication, results, assignments and grade records.

The student-view bridge may accept verified result data only from its exact same-origin parent and current request handshake; do not place student names/codes/results in navigation URLs, history or persistent browser storage. Normal top-level student login must continue requiring the student's existing name/code verification. Preserve the teacher password, AES-GCM encryption, new random salt/IV, and CSP constraints when editing the dashboard.

## Sentence-role colors in every classroom activity

User instruction, 18 November 2026: in every classroom activity at every level, color-code Spanish sentences by meaningful grammatical groups. Use consistent colors for subject, verb or predicate, direct object, agent and other complements, and distinguish the participle when it is part of the target structure. Include a visible legend and apply the colors to examples, tables, Spanish exercise prompts and individual revealed answers. Keep a phrase together when it serves a single grammatical role, and preserve existing lock/reveal and interactive reading behavior.

## Clickable Spanish vocabulary in classroom activities

User instruction, 18 November 2026: make every Spanish word in classroom lesson content clickable, including explanations, formulas, examples, tables, questions and individually revealed answers. Show its context-appropriate meaning in Turkish and English, support mouse, touch and keyboard, and preserve sentence-role colors and existing answer locks. Verify glossary coverage of all visible Spanish lesson content and revealed answers before publishing.
