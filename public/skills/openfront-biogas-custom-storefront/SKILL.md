---
name: openfront-biogas-custom-storefront
description: Inspect the current biogas source and preserve its real workflow and ownership boundaries when adapting the storefront.
---

# Openfront biogas custom storefront

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-biogas
Read the actual app routes, features/storefront, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/biogas/external-storefront and the product's task guides.

A replacement storefront should reproduce the supported journeys, not expose internal Keystone lists. Start with `features/storefront`, `app/(storefront)` and `docs/storefront-operations.md` in the Biogas repository.

## Required boundaries

- Use public catalogue queries for published products and `storefrontInfo` for company policies and payment capabilities.
- Keep the guest cart cookie or supported cart-token header; do not share one cart across customers.
- Use `submitQuoteRequest`, `acceptQuote`, `completeCart` and the payment-session operations instead of raw writes.
- Retain the same idempotency key for a retry of the same intent. A changed input under an old key is rejected.
- Keep `my*` queries behind the customer's authenticated session. A public code is record-specific access, not an unrestricted customer ID.

## Design interview

Agree the catalogue presentation, enquiry steps, quote-option comparison, instalment explanation and support contact with the business. Preserve service-area failures, unavailable slots, submitted-reference states, expired quotes and unknown card outcomes. Never replace those states with a success screen.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
