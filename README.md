# Campus Services & Marketplace Management Platform

> **Full-stack development case study.** The eight interface images below are actual captures of the supplied Vue administration frontend running locally in an isolated copy. They use **Illustrative Demo Data** supplied by a **Local Data Adapter**; they are not production screenshots.

**Actual Vue UI · Illustrative Demo Data · Local Data Adapter.** These are native-browser captures of the original Vue frontend running locally in an isolated copy. A locally authored fixture adapter supplied synthetic data. The original backend and production database were not run for these captures. The interface remains in Chinese; English titles and captions are provided for international portfolio readers.

## Project Overview

A multi-module campus services platform covering administrative operations, merchant management, booking configuration, marketplace orders, after-sales workflows, benefits points and assisted verification.

The developer reports that the broader platform has been deployed and is in active use. This public case study does not expose its production environment, original product identity or source code.

## My Role

**System Architect & Full-Stack Developer**

The developer confirms responsibility for:
- Independently designing the system architecture.
- Developing the supplied frontend and backend application code.
- Participating in product requirements analysis and UI design.
- Participating in deployment, without being the primary deployment owner.

These are developer-confirmed responsibilities, not an independent authorship or employment audit.

## Real Administration UI

The screenshots preserve the original Vue page layouts, components, tables and Chinese interface labels. English titles and captions explain each page; the application itself has not been localized into English.

### 1. Operations Dashboard

![Operations Dashboard — actual Vue UI, illustrative demo data](assets/real-ui/01_dashboard.jpg)

### 2. Administrator Accounts

![Administrator Accounts — actual Vue UI, illustrative demo data](assets/real-ui/02_admin_accounts.jpg)

### 3. Merchant Management

![Merchant Management — actual Vue UI, illustrative demo data](assets/real-ui/03_merchants.jpg)

### 4. Booking Rule Configuration

![Booking Rule Configuration — actual Vue UI, illustrative demo data](assets/real-ui/04_booking_settings.jpg)

### 5. Marketplace Order Inquiry

![Marketplace Order Inquiry — actual Vue UI, illustrative demo data](assets/real-ui/05_orders.jpg)

### 6. Refund & After-Sales Management

![Refund and After-Sales — actual Vue UI, illustrative demo data](assets/real-ui/06_refunds.jpg)

### 7. Benefits Points Administration

![Benefits Points Administration — actual Vue UI, illustrative demo data](assets/real-ui/07_points_accounts.jpg)

### 8. Assisted Verification Records

![Assisted Verification — actual Vue UI, illustrative demo data](assets/real-ui/08_assisted_verification.jpg)

## High-Level Architecture & Workflows

These generic diagrams explain the broad application structure and user-facing business flows. They are not infrastructure diagrams or detailed internal implementation specifications.

- [System Overview](diagrams/system-overview.svg)
- [Administration Workflow](diagrams/administration-workflow.svg)
- [Booking Workflow](diagrams/booking-workflow.svg)
- [Order Workflow](diagrams/order-workflow.svg)

## Technology Overview

- **Frontend:** Vue 3, JavaScript, Vite, Vue Router, Pinia, Element Plus, Axios, Sass
- **Backend codebase:** Node.js, Express, TypeScript
- **Data layer in the supplied project:** MySQL

The frontend screenshots were rendered locally using the original Vue pages and a separate fixture adapter. The original backend, MySQL database, authentication services, payment integrations and background workers were **not** run for this screenshot session.

## Scope & Verification Boundaries

- The eight images prove that the selected original Vue pages were mounted and rendered locally; they do not prove full production-system operation.
- The fixture adapter supplied synthetic data. No real user, merchant, order, points, refund or verification records were used.
- Selected read-oriented UI checks were performed. No permission changes, booking saves, refunds, payments or real verification actions were submitted.
- The original backend and MySQL were not started for this capture.
- No complete end-to-end regression or backend acceptance test is claimed.
- The dashboard and permission-editor fixture coverage is incomplete. One optional posts endpoint fixture is missing.
- The screenshots retain Chinese UI text. This is not an English-localized application.

## Confidentiality

The original company and product identities are withheld. This repository contains no original application source code, production data, credentials, internal reports, private inspection screenshots or compiled application bundle. All visible records and metrics are fictional and must not be interpreted as actual business results.

## Repository Purpose

This is a source-free portfolio case study intended to demonstrate project scope, frontend implementation and full-stack development experience. It is not a runnable application or deployment package.
