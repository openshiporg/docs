---
name: openfront-venue-custom-dashboard
description: Inspect the current venue source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront venue custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-venue
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/venue/external-dashboard and the product's task guides.

Start with `features/platform/lib/navigation.ts`, EventDetailPage, VenueDealDetailPage and InsurancePage, then the named mutations and access helpers. Venue-specific work includes Rooms, Inquiries, Venue deals, Bar, Advance, Staffing, Insurance and Connections in addition to ticket operations.

Interview booking, production, door, box-office and finance staff. Preserve room time zones, one-night context, inventory locks, token transfer, refund approvals, current advance revision and insurance/staffing warnings. Keep financial readers separate from ordinary admission roles.

Do not replace a failed opening check with a direct event-status update. Preserve the supported manager approval and its evidence. Keep artist settlement and promoter statement as separate financial parties.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
