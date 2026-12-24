# FlipBob — Bulk Procurement & IMEI Inventory Platform

**Category:** Supply Chain & Inventory SaaS  
**Visibility:** Public Project Showcase (Documentation Only)  
**Maintainer:** Alok Kumar · [github.com/kumaralok00071-bit](https://github.com/kumaralok00071-bit)

---

## Overview

A bulk procurement and serialized IMEI inventory platform covering product launches, supplier quotes, approvals, purchase/channel orders, receiving, and GST invoicing.

## Problem Solved

Electronics distributors managing high-value serialized devices need end-to-end IMEI traceability from supplier quote through final channel dispatch.

## Key Capabilities

- Supplier quote management, stock alerts, and multi-stage approval workflows.
- Purchase and channel order processing with IMEI-level receiving/scanning.
- GST invoicing, input tax credit (ITC) tracking, and operational reporting.
- Playwright end-to-end test suite across API and web apps.

## Technology Stack

`Turborepo` · `NestJS` · `Next.js` · `TypeScript` · `PostgreSQL` · `Drizzle ORM` · `Playwright`

## Architecture Summary

Monorepo separating the NestJS REST API (`apps/api`), Next.js web application (`apps/web`), and automated browser tests (`apps/e2e`), with Drizzle migrations on Postgres.

## Role & Contribution Focus

Monorepo setup, API and database modeling, inventory workflows, and E2E verification.

---

## Confidentiality & Source Code Notice

This repository contains **only public-safe project documentation** intended for recruiters, hiring managers, and engineering leaders.

- Proprietary source code, .env configurations, API keys, database dumps, deployment scripts, and client-specific information are **intentionally withheld**.
- High-level architecture walkthroughs and technical discussions are available upon request during interviews.
