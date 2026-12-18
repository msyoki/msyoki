# Musyoki Mutua

**Full-Stack Developer** · Nairobi, Kenya

I build secure, reliable software that Kenyan businesses run on: e-signature and document platforms, health systems, M-Pesa payment systems, offline-first mobile apps, and online stores and websites.

[![Portfolio](https://img.shields.io/badge/Portfolio-View_my_work-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://msyoki.github.io/profile-portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Musyoki_Mutua-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/musyoki-mutua-948670134)
[![Email](https://img.shields.io/badge/Email-msyokimutua@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:msyokimutua@gmail.com)
[![CV](https://img.shields.io/badge/CV-Download_PDF-555555?style=flat-square&logo=readdotcv&logoColor=white)](https://msyoki.github.io/profile-portfolio/assets/Musyoki_Mutua_Full_Stack_Developer_CV.pdf)

---

## About

- **6+ years** building with Python, Django, FastAPI and React
- **Consultant, Full-Stack Developer at Techedge Africa** since 2020: I build the company's Digital Signing System and work on its multi-tenant document management platform
- **Delivered for 8 organisations**, including IGAD, the University of Nairobi, Java House Africa, CARGEN, EARE, Mhasibu SACCO, Banki Kuu SACCO and WAICARE, with on-site deployment and training in Djibouti
- **Freelance** web apps, dashboards, payment integrations and WordPress sites for local businesses

---

## Featured Work

### Digital Signing System
A multi-tenant e-signature platform that replaced paper approvals for client organisations.

- Drag-and-drop signature fields, signing order, and internal and external signers
- SMS one-time code for every signer, and an audit trail that records every view, signature and void with the signer's IP address
- Per-company plans, branding, reusable workflows and notification settings, with single sign-on shared with the document management system

`React` `Vite` `Material UI` `PDF.js` `pdf-lib` `Django REST Framework` `PostgreSQL` `Twilio` `Docker` `Nginx`

[Live demo](https://dss.alignsys.tech)

<img src="assets/dss-placed.jpg" alt="Digital Signing System: signature placed on a document" width="720" />

### Enterprise Document Management
A web client and services that extend an established document management platform for many organisations.

- Search, workflows, file handling and in-browser preview, with dynamic metadata forms shared across client deployments
- Central JWT sign-in service in Django: one login and role-based permissions across this system and the signing platform
- Cloud and on-premise editions from the same Docker images, with signed licence files and an admin console for seats, users and repositories

`React` `Vite` `Material UI` `Django 5` `Django REST Framework` `PostgreSQL` `JWT` `Docker Compose` `M-Files`

[Live demo](https://edms.alignsys.tech)

<img src="assets/edms-dashboard.jpg" alt="Document management dashboard" width="720" />

### Kiini Health: health management information system
A modular HMIS for Kenyan health facilities: one product configured per facility, deployable as hosted software or on-premises. *(In development)*

- Covers the patient journey from registration and triage through consultation, orders and results, pharmacy, billing and claims, admission, discharge and reporting
- Built against the Kenya Digital Health Agency (DHA) certification framework and standards, with every applicable requirement tracked line by line from implementation to tests and evidence
- Platform foundation in place: multi-tenancy with PostgreSQL row-level security, a tamper-evident audit trail, sign-in with MFA for every user, roles and permissions, staff administration, OpenAPI and CI
- FHIR R4 interoperability layer and Kenya-resident hosting planned

`Django` `Django REST Framework` `PostgreSQL` `React` `TypeScript` `Vite` `Material UI` `FHIR R4` `OpenAPI` `pnpm`

<p>
  <img src="assets/kiini-consultation.jpg" alt="Kiini Health consultation screen with allergy alert" width="360" />
  <img src="assets/kiini-today.jpg" alt="Kiini Health clinician queue" width="360" />
</p>
<sub>Design mockups with synthetic patient data. The web app is being built from these screens.</sub>

### Kodibox: rent and property management
Tenants pay straight into the landlord's own M-Pesa paybill or bank account, and Kodibox reconciles every payment. *(In development)*

- Matches M-Pesa and bank statements to the right unit and invoice, with a review queue for payments with a wrong account number
- Double-entry ledger where mistakes are corrected with reversals, never deleted
- Built for Kenya's Data Protection Act 2019: consent records, encrypted ID and KRA PIN numbers, audit logs, and PostgreSQL row-level security per organisation
- One Expo app with tenant, caretaker and manager views

`Next.js 15` `React 19` `TypeScript` `PostgreSQL 16` `Drizzle ORM` `BullMQ` `Redis` `Expo` `Turborepo` `GitHub Actions`

<p>
  <img src="assets/kodibox-tenant-home.jpg" alt="Kodibox tenant app: amount due" width="200" />
  <img src="assets/kodibox-manager.jpg" alt="Kodibox manager app: rent collected" width="200" />
  <img src="assets/kodibox-approvals.jpg" alt="Kodibox manager app: approving payment claims" width="200" />
</p>

---

## Mobile Apps

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shuleplan-home.jpg" alt="ShulePlan home screen" width="180" /><br />
      <b>ShulePlan</b><br />
      <sub>A school organiser for Kenyan parents: homework, exams and fees on one calendar shared by both parents, offline-first, in English and Kiswahili.</sub><br />
      <sub><code>React Native</code> <code>Expo</code> <code>SQLite</code> <code>Supabase</code></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/dukoo-home.jpg" alt="Dukoo POS home screen" width="180" /><br />
      <b>Dukoo POS</b><br />
      <sub>An offline daybook for dukas, boutiques, chemists and mama mbogas: a sale in about three taps, with Google Drive backup and Play subscriptions.</sub><br />
      <sub><code>React Native</code> <code>Expo</code> <code>SQLite</code> <code>RevenueCat</code></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/f8-card-live.jpg" alt="F8 business card approved" width="180" /><br />
      <b>F8</b><br />
      <sub>Business card and spend-management fintech prototype. Lead contributor: onboarding, KYB and KYC checks, card, M-Pesa and bank payments.</sub><br />
      <sub><code>React Native Web</code> <code>TypeScript</code> <code>Zustand</code> <code>Zod</code></sub>
    </td>
  </tr>
</table>

---

## More Projects

| Project | What it does | Stack |
|---|---|---|
| **University of Nairobi Procurement Portal** | Staff create requisitions, attach documents and send them for signature, signing in with university accounts through LDAP | React · Django REST Framework · LDAP · JWT |
| **IGAD E-Library** | Public library of IGAD documents and publications, searchable by collection, with in-browser preview | React · Material UI · REST APIs |
| **Chama MGS** | Contribution management for savings groups, with M-Pesa C2B payments matched to members, late fees, reconciliation and 65 automated tests | Django REST Framework · React · TypeScript · Daraja API |
| [**Kenya Ebola Live Tracker**](https://msyoki.github.io/kenya-ebola-live/) | Checks Ministry of Health, WHO and Africa CDC sources every 30 minutes and publishes only what a reviewer has verified | Python · GitHub Actions · GitHub Pages |
| **Auth Service** | Standalone authentication service with JWT access and refresh tokens, email verification, role-based access control and OpenAPI docs | Django REST Framework · PostgreSQL · Docker |
| **Counselling Booking App** | Appointment booking for counselling psychologists with embedded Cal.com scheduling | JavaScript · Cal.com · Playwright |

<a href="https://msyoki.github.io/kenya-ebola-live/"><img src="assets/ebola-tracker.jpg" alt="Kenya Ebola Live Tracker map with case counts" width="520" /></a>

### Client Websites

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://shopthenestora.com/"><img src="assets/nestora-home.jpg" alt="Nestora online store home page" /></a><br />
      <b><a href="https://shopthenestora.com/">Nestora</a></b>: online store for smart everyday finds across home, kitchen, tech, pets and fitness, with free tracked shipping in the US<br />
      <sub><code>WordPress</code> <code>WooCommerce</code> <code>Paystack</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://stevekenyansafarisandtreks.tours/"><img src="assets/steve-safaris-home.jpg" alt="Steve Kenyan Safaris and Treks home page" /></a><br />
      <b><a href="https://stevekenyansafarisandtreks.tours/">Steve Kenyan Safaris &amp; Treks</a></b>: booking site for Mount Kenya, Kilimanjaro and safari trips, with WhatsApp booking from every page<br />
      <sub><code>HTML</code> <code>CSS</code> <code>JavaScript</code> <code>Netlify</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://techedge.co.ke/"><img src="assets/techedge-home.jpg" alt="Techedge Africa home page" /></a><br />
      <b><a href="https://techedge.co.ke/">Techedge Africa</a></b>: company site for document management, digitisation and e-signature services (maintained)<br />
      <sub><code>WordPress</code> <code>Divi</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://designmotives.co.ke/"><img src="assets/designmotives-home.jpg" alt="Design Motives home page" /></a><br />
      <b><a href="https://designmotives.co.ke/">Design Motives</a></b>: website for a Nairobi interior design studio (maintained)<br />
      <sub><code>WordPress</code> <code>Astra</code> <code>Elementor</code></sub>
    </td>
  </tr>
</table>

Also: **Hiram Safaris**, a React website for a tour operator at the base of Mount Kenya.

> Most client and company repositories are private. I'm happy to walk you through the code. See every project in detail on my [portfolio](https://msyoki.github.io/profile-portfolio/).

---

## Technical Skills

**Front End**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

**Mobile**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)

**Back End & APIs**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Django REST](https://img.shields.io/badge/Django_REST-A30000?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![M-Pesa Daraja](https://img.shields.io/badge/M--Pesa_Daraja-4CAF50?style=flat-square)
![PayPal](https://img.shields.io/badge/PayPal-003087?style=flat-square&logo=paypal&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_%26_SSO-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Enterprise & CMS**

![M-Files](https://img.shields.io/badge/M--Files-0058A3?style=flat-square)
![ERPNext](https://img.shields.io/badge/ERPNext-0089FF?style=flat-square&logo=erpnext&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![WooCommerce](https://img.shields.io/badge/WooCommerce-96588A?style=flat-square&logo=woocommerce&logoColor=white)

---

## Education

- **Certificate in Software Development**, Moringa School (2020)
- **Bachelor of Commerce**, Business Administration and Management Science, Strathmore University (2010–2014)

---

## Contact

Available for new projects, contract work and full-time roles. Email is the fastest way to reach me.

📧 [msyokimutua@gmail.com](mailto:msyokimutua@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/musyoki-mutua-948670134) · 🌐 [Portfolio](https://msyoki.github.io/profile-portfolio/)
