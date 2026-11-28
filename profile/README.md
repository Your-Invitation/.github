<p align="center">
  <a href="https://github.com/Your-Invitation">
    <img src="https://github.com/Your-Invitation/Your-Invitation-Centralized-Dashboard/blob/main/public/logo/logo.png" alt="Your Invitation Logo" width="130" height="130" style="border-radius: 24px;">
  </a>
</p>

<h1 align="center">Your Invitation</h1>

<p align="center">
  <img src="https://i.pinimg.com/originals/49/23/29/492329d446c422b0483677d0318ab4fa.gif" alt="Animated Divider">
</p>

<p align="center">
  <strong>Enterprise Centralized Multi-Tenant Digital Invitation & Event Website Platform</strong>
</p>

<p align="center">
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel 13"></a>
  <a href="https://inertiajs.com"><img src="https://img.shields.io/badge/Inertia.js-v2.0-9553E9?style=for-the-badge&logo=inertia&logoColor=white" alt="Inertia.js"></a>
  <a href="https://react.dev"><img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19"></a>
  <a href="https://www.typescriptlang.org"><img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
  <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"></a>
  <a href="https://www.mysql.com"><img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"></a>
  <a href="https://pestphp.com"><img src="https://img.shields.io/badge/Pest-v4-F28D1A?style=for-the-badge&logo=pest&logoColor=white" alt="Pest PHP"></a>
  <img src="https://img.shields.io/badge/License-MIT-gray.svg?style=for-the-badge" alt="License MIT">
</p>

---

## Overview

**Your Invitation** is a centralized, multi-tenant digital invitation management ecosystem developed to design, customize, host, and monitor bespoke invitation websites across all event categories.

The platform enables our organization to manage multiple clients through a unified **Super Admin Console**. When a client requests an invitation website, our team provides an extensive catalog of pre-designed responsive templates. Once the client selects their desired design, the Super Admin provisions a dedicated tenant workspace, assigns the selected template, and provides secure credentials.

Each client receives an independent, self-service dashboard to manage and personalize their live website without any programming knowledge. Every change made within the client dashboard reflects dynamically on their public-facing invitation website in real time.

---

## Main Objective

To provide one centralized, highly scalable platform that empowers our company to create, manage, customize, and monitor unlimited digital invitation websites while providing every customer with independent control over their own website, users, and guest experience.

---

## Supported Occasions & Event Categories

Our template collection and dashboard infrastructure cater to every milestone and celebration:

| Category | Typical Features & Modules |
|---|---|
| **Wedding** | Bride & Groom profiles, parent tributes, ceremony & reception schedules, live countdown, photo gallery, love story timeline, video highlights, venue maps, and RSVP with dietary tracking. |
| **Birthday** | Milestone celebrations, theme-based designs, photo reels, party schedules, gift registry links, dress codes, and interactive guest RSVP. |
| **Baby & Family Functions** | Baby showers, gender reveals, naming ceremonies, christenings, family reunions, memory boards, and milestone galleries. |
| **Religious & Cultural** | Cultural ceremonies, traditional rituals, religious rites, multi-day itineraries, custom fonts, multilingual support, and community coordination. |
| **Corporate Functions** | Annual general meetings, award galas, product launches, corporate summits, agenda schedules, speaker profiles, badge registration, and venue logistics. |
| **Education Functions** | Graduation convocations, alumni homecomings, valedictory dinners, batch reunions, faculty tributes, and digital ticketing. |
| **Parties** | Anniversary galas, cocktail nights, themed costume parties, DJ line-ups, venue directions, and real-time announcements. |
| **Other Occasions** | Memorial services, charity galas, farewell gatherings, art exhibitions, and fully customizable event templates. |

---

## System Architecture & Capabilities

### 1. Centralized Super Admin Dashboard
- **Tenant Lifecycle Management**: Instant account provisioning, subscription status controls, website activation, and credential management.
- **Template Architecture**: Centralized repository of high-performance digital invitation templates with live previews and template switching.
- **Cross-Tenant Access & Support**: Administrative delegation to inspect, troubleshoot, and support customer websites on demand.
- **Security & User Management**: Global role definitions, permission matrix, account protection, and owner safeguards.
- **System Audit Logs & Monitoring**: Immutable site logs recording administrative actions, logins, and data modifications.
- **Automated Database Backups**: Trigger automated database backups, download snapshots, and manage storage retention.

### 2. Client Self-Service Dashboard
- **Codeless Personalization**: Update couple/host bios, parents' and organizers' details, dates, and venue information through structured forms.
- **Rich Media Management**: High-resolution image galleries, YouTube / Vimeo video embeds, and background music integration.
- **Interactive Countdown & Itinerary**: Real-time countdown timers, multi-session schedules, Google Maps venue links, and directions.
- **Guest Management & RSVP**: Track RSVPs, guest attendance, meal preferences, plus-ones, and special requests.
- **Delegated Access Control**: Invite family members, co-hosts, or event planners with custom roles and granular permission limits.

### 3. Dynamic Real-Time Synchronization
- All client invitation websites are continuously linked to the centralized engine.
- Configuration and content changes published in the client dashboard update the public website instantly without redeployment.

---

## Technical Stack & Standards

| Component | Technology | Version / Specification |
|---|---|---|
| **Backend Framework** | Laravel | 13.x (PHP 8.4) |
| **Frontend Adapter** | Inertia.js | 2.0 (Single Page Application architecture) |
| **Client UI Framework** | React | 19.x with TypeScript |
| **CSS Utility Engine** | Tailwind CSS | v4 (Responsive design, dark mode compatibility) |
| **Calendar Engine** | FullCalendar | DayGrid, TimeGrid, Interaction, and List views |
| **Database & ORM** | MySQL | 8.0+ with Eloquent ORM (Soft Deletes, Transactions) |
| **Localization (i18n)** | React-i18next | English (en), Sinhala (si), and Tamil (ta) with compile-time type safety |
| **Quality & Testing** | Pest PHP | v4 with Vitest, Laravel Pint, Oxlint, and Oxfmt |

---

## Multi-Language Localization

The platform features built-in internationalization supporting three languages:
- **English** (`en`)
- **Sinhala** (`si`)
- **Tamil** (`ta`)

All master language strings reside in standardized backend dictionary files under `lang/{en,si,ta}/` and are strictly typed into frontend TypeScript definitions via Vite automation.

---

## Security & Reliability Standards

- **Tenant Isolation**: Multi-tenant database querying guarantees complete separation between customer accounts.
- **Owner Account Protection**: Root organization owners cannot be deleted, suspended, or demoted by subordinate users.
- **CSV Injection Prevention**: Dynamic sanitization of spreadsheet formulas during data import and export operations.
- **Transactional Atomicity**: All multi-table database operations execute inside atomic database transactions (`DB::transaction`).

---

## Organization Repositories

- **`Your-Invitation-Centralized-Dashboard`**: Centralized Super Admin console and customer self-service dashboard backend and frontend.
- **`Your-Invitation-Templates`**: Curated library of responsive digital invitation templates for all event categories.

---

## License

Copyright © 2026 Your Invitation. All rights reserved. Software licensed under the [MIT License](LICENSE).
