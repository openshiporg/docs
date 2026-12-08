---
name: openfront-tutoring-custom-dashboard
description: Inspect the current tutoring source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront tutoring custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-tutoring
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/tutoring/external-dashboard and the product's task guides.

Start with `features/platform/lib/navigation.ts`, FamilyPage, SessionPage, EnrolmentPage and MatchingPage, then their actions and named mutations. Verify a route wrapper exists before treating a navigation hint as a usable screen.

Interview managers, tutors, front desk and finance about centre selection, attendance, family contact, matching, credit explanation and invoice recovery. Keep permission-sensitive pay rates and family money separate from ordinary teaching views.

Preserve current command receipts, stable intent keys, expected record state and scope. Use family billing where implemented; do not fabricate Payroll or Billing page routes from sidebar labels. A replacement can compose existing supported operations but must not invent an unimplemented financial action.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
