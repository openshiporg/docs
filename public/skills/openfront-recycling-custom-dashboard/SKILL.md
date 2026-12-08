---
name: openfront-recycling-custom-dashboard
description: Inspect the current recycling source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront recycling custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-recycling
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/recycling/external-dashboard and the product's task guides.

Read `features/platform/lib/navigation.ts`, the scale-house and cashier components, `features/keystone/commands/staff-boards.ts` and the command runner. Current dedicated navigation is Scale house, Cashier, Pricing, Materials, Sellers and Accounts.

Interview operators about the arrival queue, scale input, missing-evidence display, payout methods, drawer count and account finance handoff. Preserve yard assignment and capability checks on the server. Use `scaleHouseBoard`, `payoutQueue`, `drawerState`, `priceBoardGrid` and `collectQueue` instead of unrestricted list reads where the current dashboard uses scoped projections.

Keep stable money-operation intents and serializable command behavior. Do not add a direct status setter to get around a hold, checklist or variance approval.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
