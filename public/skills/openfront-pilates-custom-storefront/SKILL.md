---
name: openfront-pilates-custom-storefront
description: Inspect the current pilates source and preserve its real workflow and ownership boundaries when adapting the storefront.
---

# Openfront pilates custom storefront

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-pilates
Read the actual app routes, features/storefront, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/pilates/external-storefront and the product's task guides.

Read the current `features/storefront`, `app/(storefront)` routes, booking mutations and room/spot commands. Preserve public browse, dated class details, machine availability, membership/credit eligibility, waitlist, cancellation and private-package account journeys.

Interview the studio about machine-map presentation, intro-offer terms, cancellation explanation, access requirements and private-session selection. Do not invent a bookable spot from aggregate capacity. Keep class credit, facility membership and private-package entitlement separate.

Use the existing session and named workflow operations. Preserve expired-credit, unavailable-machine and unconfirmed-payment errors as recoverable states rather than rendering success.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
