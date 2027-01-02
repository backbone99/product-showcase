# Product Showcase — Muhammad Latif Qolbi

I build software from problems I see first-hand in Indonesian schools — teachers preparing lesson documents late at night, treasurers racing report deadlines, and parents who just want to know their child arrived at school.

The source code of these products is in private repositories, because they are applications I sell or run for clients. This page shows what each product does, the technology behind it, and where it is live — without the code. The one exception is the AI Output Evaluation Workbench at the end of this page, which is public open-source.

## GuruBantu.ai — live

> It's nine in the evening, you teach tomorrow morning — and the lesson plan isn't done yet.

A web application that helps Indonesian teachers generate teaching documents (lesson plans and related administration) with AI assistance, so an evening of paperwork becomes a draft they only need to review. Access is restricted to approved users.
- **Technology:** React, Vite, Express, Firebase, Gemini API
- **Key features:** AI document generation, shared result cache, per-user daily quota, login with email allowlist
- **Status:** live at https://gurubantu.samaonline.my.id
- **Code:** private product repository

## BOS Madrasah Reporting App — live

> Already filled in e-RKAM, still retyping the accountability documents one by one?

A multi-school web application for Indonesian madrasah (Islamic school) BOS fund reporting: enter each transaction once and the app generates the full set of reports — cash books, supporting books, accountability documents, and print-ready bundles per funding stage.
- **Technology:** PHP, JavaScript, MySQL
- **Key features:** one-input reporting, multi-school accounts with data isolation, automatic cash book (BKU), procurement documents, portrait/landscape printing
- **Status:** live at https://bos.samaonline.my.id
- **Code:** private product repository

## SAMA Online — live platform, private code

> A mother opens her phone this morning and knows right away: her child has arrived at school, and the tuition invoice is already there.

The main school platform that replaced the school's previous JIBAS system — an all-in-one school management system built as a modular monolith.
- **Technology:** PHP, MySQL, Alpine.js, Python (OR-Tools CP-SAT solver), Docker
- **Key features:** role-based access (admin, principal, treasurer, teacher), PPDB online admissions, student billing with automatic late fees, automatic lesson timetabling with CP-SAT, academic reports, WhatsApp notifications
- **Status:** live at https://sim.mtsraudlatulhuda.sch.id — live deployment at MTs Raudlatul Huda, on the school's own domain, in daily school use; companion app on Google Play (see SAMA-Online Android App below)
- **Code:** private product repository

## Aplikasi Pengeluaran (SIMAS Sekolah) — live, private code

> A teacher proposes a budget, the principal approves it, the treasurer disburses it — and every rupiah leaves a trace.

A school budget and spending management web app that digitizes the full approval workflow: teachers submit budget proposals, the principal reviews and approves them, and the treasurer disburses funds with receipt uploads and a complete audit trail.
- **Technology:** custom PHP MVC framework, MySQL, Docker
- **Key features:** role-based dashboards, per-item approval, receipt uploads, audit trail, Excel-ready reports, activity and account management
- **Status:** live at https://pengeluaran.samaonline.my.id/
- **Code:** private product repository

## SAMA-Online Android App — live on Google Play, private code

A Flutter school companion app with two roles in one build: parents track daily and per-subject attendance, grades, billing, and pick-up announcements; teachers see their schedules, confirm their class is in session, and message parents directly.
- **Technology:** Flutter/Dart, PHP backend API, Firebase Cloud Messaging
- **Key features:** parent and teacher roles, multi-child accounts, offline attendance queue with automatic sync, PDF billing invoices, push notifications
- **Status:** live on Google Play as [SAMA-Online by Mulaqi Labs](https://play.google.com/store/apps/details?id=com.mulaqilabs.samaonline.app) (100+ downloads)
- **Code:** private product repository

## FaceAttend — private product

> Roll call by hand takes ten minutes. A camera at the gate takes none.

An on-premise AI face-attendance system: a gate camera detects faces in real time, recognizes students and staff against a local embedding database, and writes attendance directly into the school platform. It runs entirely on the school's own network — no cloud API, so it keeps working when the internet does not.
- **Technology:** Python, FastAPI, InsightFace (SCRFD + ArcFace), OpenCV, Docker
- **Key features:** real-time multi-face recognition, 512-dimension embeddings, live dashboard, attendance write-back, WhatsApp notification to parents
- **Status:** private product, on-premise deployment (no public link)
- **Code:** private product repository

## Ar-Ridwan Tour — live

> A travel agency's website and its back office in one place — bookings, content, and reports.

A production website and admin system for an Umrah travel agency: public landing pages with tour packages, a booking form with WhatsApp handoff, and a full back office for content, bookings, and reports.
- **Technology:** Next.js, TypeScript, MySQL, Docker, Cloudinary, Gemini API
- **Key features:** public site with tour packages and articles, booking form, admin back office, AI-assisted article writing, Excel report export
- **Status:** live at https://arridwantour.com
- **Code:** private product repository

## ROHUD Connect — live on Google Play, private code

The same kind of app as SAMA-Online, built exclusively for one school: MTs Raudlatul Huda. Parents and teachers at the school use it to follow attendance, announcements, and school information from their phones.
- **Technology:** React Native, PHP/MySQL backend
- **Key features:** parent and teacher accounts, attendance and school information for MTs Raudlatul Huda
- **Status:** live on Google Play as [ROHUD Connect by Mulaqi Labs](https://play.google.com/store/apps/details?id=com.mulaqilabs.rohudconnect) (100+ downloads)
- **Code:** private product repository

## AI Output Evaluation Workbench — public open-source

Unlike the private products above, this one's code is public: an open-source workbench for evaluating AI output quality, so AI-generated results can be checked systematically instead of by eyeballing them.
- **Technology:** Python standard library + vanilla JavaScript, Docker
- **Key features:** structured evaluation of AI outputs, 74 passing automated tests
- **Status:** public open-source (MIT) at https://github.com/backbone99/ai-output-evaluation-workbench
- **Code:** public repository

---

📫 LinkedIn: https://www.linkedin.com/in/muhammad-latif-qolbi-448581126
