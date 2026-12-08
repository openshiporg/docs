---
name: openfront-pilates-custom-dashboard
description: Inspect the current pilates source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront pilates custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-pilates
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/pilates/external-dashboard and the product's task guides.

Start with `features/platform/lib/navigation.ts`, roster detail, PrivatesWorkspace, billing actions and the tenant access policy. Dedicated workspaces include Scheduling, Rosters, Check-in, Members, Plans, Instructors, Locations, Retail, Imports, Billing and Operations follow-up.

Interview the front desk and instructors about the daily schedule, attendance correction, machine availability, package balance and money-recovery queues. Keep organization scope and the server's role checks. A teacher must not inherit unrestricted billing authority from dashboard visibility.

Preserve pending staff intents and provider evidence. For an uncertain response, reconcile the existing intent before offering a fresh payment or booking action. Do not replace protected model writes with raw generic CRUD.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
