---
name: openfront-tutoring-custom-storefront
description: Inspect the current tutoring source and preserve its real workflow and ownership boundaries when adapting the storefront.
---

# Openfront tutoring custom storefront

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-tutoring
Read the actual app routes, features/storefront, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/tutoring/external-storefront and the product's task guides.

Read the current Tutoring source, not Openfront Tutor. Start with `features/storefront`, `features/keystone/queries/storefront.ts` and the current assessment, family, membership and schedule mutations.

Interview the centre about programme presentation, child/guardian capture, assessment fees, tutor trial/rematch explanation, funding and cancellation policies. Keep pending-payment enrolments, unavailable sessions and expired/insufficient credits visible as real states.

Use guardian sessions and family-owned queries. Do not expose student medical/learning notes publicly, bypass invoice confirmation to activate funding, or give customers generated-list CRUD access to simplify the front end.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
