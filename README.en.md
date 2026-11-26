# Broto

![Breno Fiusa Lopes — IA, automação e software](assets/portfolio-identity.png)


Technical case study. [Português](README.md) · [English](README.en.md)

Commercial project developed with AI assistance. This repository contains a limited public presentation, not the commercial implementation.

## Problem

Make food information, recipes and feeding records accessible across languages and devices.

## Solution and goals

A React Native, Expo and TypeScript application with a catalog, search, planning and feeding records. The project also includes a PWA, Supabase/PostgreSQL services and Stripe and Cloudflare integration components.

Technologies: TypeScript, React Native, Expo, Supabase, PostgreSQL, Stripe, Cloudflare, Jest, Playwright.

## Verified in source or artifacts

- Food and meal catalogs, search and favorites.
- Meal planning, feeding records and history.
- Dictionaries and locale handling for Portuguese, English, Spanish and French.
- Separate UI, domain, state and service layers.
- Authentication, persistence, synchronization and access-control implementations.
- PWA, web billing and Cloudflare Worker code and tests.

## Simplified architecture

![Simplified architecture](docs/architecture-en.svg)

This is a conceptual responsibility diagram. It omits internal routes, operational settings and proprietary decision rules.

## Technical challenge

Keep language, state and permissions consistent across interfaces and services while distinguishing fixture-based tests from real integration validation.

## Learning in progress

Internationalization, UI and service organization, API contracts, persistence and interpreting tests.

My role is that of a student organizing and developing projects with AI assistance. This case study does not establish independent mastery or sole authorship of all code.

## Current status and limits

Under development and validation. Mobile/web implementations and historical local/integration test records exist. Recent code includes a private commercial mode; this does not establish public availability, validated billing or store publication.

Commercial release and full billing lifecycles were not revalidated in this audit. The documented priority is the PWA; complete Android validation ended unfinished after a priority change. No clinical validation or legal compliance is claimed.

## Evidence scope

Reviewed on 25 November 2026 using local source, dependencies, tests and documentation. Historical test records are tied to their original versions. No new commercial API operations or business metrics are claimed. Tests performed during this portfolio preparation are documented in VALIDATION.md.

## Images and demonstration

Home captured on 22 November 2026, with Broto Chef and a fictional automated-test profile. It shows the recent interface, not public service availability.

![Broto](assets/broto-screen.png)

## Intellectual property

No commercial source code, credentials, internal prompts, production configuration, customer data or original Git history is included. No open-source license is granted for the commercial product. Small generic code samples were omitted because they would not prove a product feature.

[Breno Fiusa Lopes](https://github.com/brenofiusa123) · [LinkedIn](https://www.linkedin.com/in/breno-fiusa-lopes-1513762bb/)

[Interactive case study](https://brenofiusa123.github.io/en/cases/broto.html)
