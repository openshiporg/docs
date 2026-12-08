---
name: openfront-electronics-recycling-custom-storefront
description: Inspect the current electronics-recycling source and preserve its real workflow and ownership boundaries when adapting the storefront.
---

# Openfront electronics-recycling custom storefront

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-electronics-recycling
Read the actual app routes, features/storefront, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/electronics-recycling/external-storefront and the product's task guides.

Read `features/storefront`, `docs/STOREFRONT-MATRIX.md` and the current custom GraphQL operations before designing a replacement. Preserve public lot teasers, approved-buyer access, organization-owned client records and protected downloads.

Interview the business about pickup form fields, accepted-item fees, lot manifest presentation, bid basis, payment explanation and collection instructions. Render actual refused/awaiting-review states; do not call a pickup scheduled immediately after request submission or call a transfer paid before confirmation.

Use the supported operations and cookie session. Never grant public access to internal asset, settlement or customer lists to simplify the front end.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
