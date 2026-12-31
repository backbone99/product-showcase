# Product Showcase — Muhammad Latif Qolbi

I build software from problems I see first-hand in Indonesian schools — teachers preparing lesson documents late at night, treasurers racing report deadlines, and parents who just want to know their child arrived at school.

The source code of these products is in private repositories, because they are applications I sell or run for clients. This page shows what each product does, the technology behind it, and where it is live — without the code.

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

> A mother opens her phone this morning and knows right away: her child has arrived at school, and this month's tuition is paid.

The main school platform that replaced the school's previous JIBAS system — an all-in-one school management system for Indonesian schools and madrasahs, covering students, teachers, attendance, tuition billing, and online admissions (PPDB) in one web dashboard. Its standout feature is automatic timetable generation powered by a Google OR-Tools CP-SAT solver that respects teacher availability, subject constraints, and comfort rules. A companion mobile API powers parent and teacher apps with attendance, payment, and push-notification features, plus face-recognition attendance sync.
- **Technology:** PHP, MySQL, Alpine.js, Python (OR-Tools CP-SAT solver), Docker
- **Key features:** role-based access (admin, principal, treasurer, teacher), PPDB online admissions, tuition billing and arrears, automatic timetable generation, mobile API with push notifications
- **Status:** live platform in daily school use; companion app on Google Play (see SAMA Online App below)
- **Code:** private product repository

## SIMAS Sekolah (SAMA Online — Pengeluaran) — private product

> A teacher proposes a budget, the principal approves it, the treasurer disburses it — and every rupiah is tracked through to its receipt.

A school budget and spending management web app that digitizes the full approval workflow: teachers submit budget proposals (RAB), the principal approves, revises, or rejects them, and the treasurer disburses funds. Teachers then record actual spending with uploaded receipts, while income from tuition, BOS grants, and committees is tracked in one place.
- **Technology:** custom PHP MVC framework, MySQL, Docker
- **Key features:** role-based dashboards, per-item approval, receipt uploads, audit trail, Excel-ready CSV reports
- **Status:** private product repository

## SAMA Online App — live on Google Play, private code
A Flutter school companion app with two roles in one build: parents track daily and per-subject attendance, tuition bills and payment receipts, and receive realtime push notifications — with multiple children switchable on one device. Teachers create teaching sessions and record class attendance from their phone, including an offline queue that syncs when the network returns.
- **Technology:** Flutter/Dart, PHP backend API, Firebase Cloud Messaging
- **Key features:** parent and teacher roles, multi-child accounts, offline attendance queue with auto-sync, server-driven forced updates
- **Status:** live on Google Play as [SAMA-Online by Mulaqi Labs](https://play.google.com/store/apps/details?id=com.mulaqilabs.samaonline.app) (100+ downloads)
- **Code:** private product repository

## FaceAttend — private product

> A student just looks at the camera at the gate; attendance is recorded, and their parents know they have arrived.

An on-premise AI face-attendance system for schools, powered by InsightFace ArcFace recognition with adaptive learning that improves accuracy over time. It enrolls students and staff, recognizes multiple faces at once, applies check-in/check-out schedule windows, and syncs reliably to the school information system with automatic retry queues — biometric data stays on the school's own server.
- **Technology:** FastAPI, InsightFace, PostgreSQL, Docker, vanilla HTML/JavaScript frontend
- **Key features:** multi-face recognition, adaptive learning, schedule windows, two-way sync with retry queue, offline license activation, backup/restore
- **Status:** private product repository

## ROHUD Connect — live on Google Play, private code (legacy)
The earlier parent companion app, originally integrated with the JIBAS school information system: parents sign in with their child's student ID and a PIN to follow daily attendance, tuition bills and payment history, and school announcements, with instant push notifications. Since SAMA Online was completed, everything has moved to SAMA Online (with the SAMA Online App for parents and teachers), so ROHUD Connect is the legacy path.
- **Technology:** React Native, PHP API, MySQL, Firebase Cloud Messaging
- **Key features:** attendance and billing monitoring, announcement board, push notifications, offline cache
- **Status:** live on Google Play as [ROHUD Connect by Mulaqi Labs](https://play.google.com/store/apps/details?id=com.mulaqilabs.rohudconnect) (100+ downloads); legacy path, superseded by SAMA Online
- **Code:** private product repository

## Ar-Ridwan Tour CMS — live website, private code

> A pilgrim chooses an Umrah package, registers, and pays in installments from their phone — while the travel team sees documents and departure schedules in one place.

A Next.js website and back office for an Indonesian Umrah travel agency: public package pages with live seat availability, online pilgrim registration, and WhatsApp calls to action. The admin panel manages packages, pilgrims, installment payments with verification, document checklists, printable invoices, gallery, testimonials, and company profile content. A separate agent role lets sales agents register their own pilgrims while only seeing their own records.
- **Technology:** Next.js, TypeScript, Prisma, MySQL, NextAuth
- **Key features:** package and seat management, pilgrim CRM, installment payment verification, document checklists, agent portal, SEO with JSON-LD and sitemap
- **Status:** live at https://arridwantour.com
- **Code:** private product repository

---

📫 LinkedIn: https://www.linkedin.com/in/muhammad-latif-qolbi-448581126
