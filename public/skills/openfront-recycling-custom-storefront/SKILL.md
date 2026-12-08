---
name: openfront-recycling-custom-storefront
description: Inspect the current recycling source and preserve its real workflow and ownership boundaries when adapting the storefront.
---

# Openfront recycling custom storefront

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-recycling
Read the actual app routes, features/storefront, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/recycling/external-storefront and the product's task guides.

Begin with `features/storefront`, `app/(storefront)` and `docs/STOREFRONT-OPERATIONS.md`. Reproduce public price visibility, current yard rules, seller identity, visits and receipt proof, plus the active-account-contact boundary for commercial portals.

Interview the business about yard selection, material units, fee explanation, identity capture and company-role navigation. Preserve closed-day, expired-ID, held-payout and unavailable-market states. Do not show a requested service as dispatched or a submitted payment as cleared.

Use the existing storefront GraphQL commands. Do not expose private identity files through public asset URLs or grant dashboard access to customers to simplify queries.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
