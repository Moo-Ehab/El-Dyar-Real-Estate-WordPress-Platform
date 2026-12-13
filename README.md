# El-Dyar — Dark-Luxury Real Estate WordPress Platform

A bespoke **Arabic RTL real estate brokerage and asset-management platform** built on **WordPress**, **Breakdance Builder**, and the **AqarCore** real estate engine—delivering a dark-luxury visual identity with instant multi-filter property search, compound portfolios, interactive unit comparison, and protected viewing-appointment booking.

> **Portfolio Showcase Notice:** This repository documents the platform architecture and visual UI through full-page screenshots only. Live site URLs and proprietary plugin source code are intentionally excluded.

![WordPress](https://img.shields.io/badge/WordPress-Real%20Estate%20Portal-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Breakdance](https://img.shields.io/badge/Breakdance-Visual%20Builder-6D28D9?style=for-the-badge)
![AqarCore](https://img.shields.io/badge/AqarCore-Classic%20Dark%20UI-C29B61?style=for-the-badge)
![RTL Arabic](https://img.shields.io/badge/Design-Dark%20Luxury%20RTL-0F172A?style=for-the-badge)

---

## Visual UI Showcase

### 1. Homepage — Dark-Luxury Hero, Instant Search & Featured Units
![El-Dyar Homepage](./assets/01-homepage-dark-luxury.png)

### 2. Compounds & Projects Directory
![Projects Directory](./assets/02-projects-directory.png)

### 3. Compound Detail Page — Masterplan, Amenities & Linked Units
![Project Detail Page](./assets/03-project-detail.png)

### 4. Property Unit Detail Page — Specs, Payment Plan & Direct Advisor Actions
![Unit Detail Page](./assets/04-unit-detail.png)

### 5. Interactive Viewing Appointment Modal
![Viewing Booking Modal](./assets/05-viewing-booking-modal.png)

### 6. Side-by-Side Technical & Financial Unit Comparison Table
![Unit Comparison Table](./assets/06-unit-comparison-table.png)

---

## Key Features & Experience

- **Dark-Luxury Arabic RTL Aesthetic:** High-contrast obsidian and warm gold visual hierarchy tailored for high-value residential and commercial real estate assets across New Cairo, Sheikh Zayed, the New Administrative Capital, and the North Coast.
- **Multi-Criteria Instant Property Search:** Filter live inventory by geographic destination, unit category, availability status, and preset budget tiers (`< 5M`, `5–10M`, `10–20M`, `20M+ EGP`) with shareable search state links.
- **Compound & Unit Architecture:** Dedicated compound pages showcasing construction progress bars, payment/installment terms, masterplan imagery, nearby landmarks, and dynamically linked unit grids.
- **Side-by-Side Financial Comparison:** Interactive modal comparing up to 5 units across total price, price per m², built-up area, bedrooms/bathrooms, compound, finishing level, and delivery phase.
- **Direct Conversion Flows:** Consultant-first WhatsApp routing, direct phone action, favorites persistence, and modal viewing-booking requests synced directly into the WordPress CRM.

---

## Platform Architecture

```mermaid
flowchart LR
    subgraph THEME["Presentation Layer (Breakdance + Classic Dark)"]
        HERO["Hero & Instant Search Bar"]
        CAT["Featured Units & Destinations"]
        PROJ["Compound & Unit Templates"]
    end

    subgraph ENGINE["AqarCore Real Estate Engine"]
        FILTER["AJAX Search & Filter Engine"]
        CMP["Favorites & 5-Unit Comparison"]
        BOOK["Viewing Modal & Quota Validation"]
    end

    subgraph OPS["Operations & Leads"]
        CRM["WordPress Leads CRM"]
        WA["Consultant WhatsApp / Phone Routing"]
    end

    HERO --> FILTER --> CAT
    PROJ --> CMP
    PROJ --> BOOK --> CRM
    PROJ --> WA
```

---

## Integrations & Tech Stack

| Component | Role in Platform |
| :--- | :--- |
| **WordPress** | Core CMS, custom post types, media library, and role-based administration |
| **Breakdance Builder** | Global dark-luxury header/footer, editorial homepage sections, and archive templates |
| **AqarCore Engine** | Property/compound data model, Classic Dark cards/detail views, comparison table, and CRM |
| **Performance & SEO Stack** | Caching, WebP media optimization, and technical SEO metadata integration |

---

## Project Structure

```text
.
├── assets/
│   ├── 01-homepage-dark-luxury.png
│   ├── 02-projects-directory.png
│   ├── 03-project-detail.png
│   ├── 04-unit-detail.png
│   ├── 05-viewing-booking-modal.png
│   └── 06-unit-comparison-table.png
├── .gitignore
└── README.md
```
