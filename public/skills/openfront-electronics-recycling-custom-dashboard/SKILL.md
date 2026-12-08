---
name: openfront-electronics-recycling-custom-dashboard
description: Inspect the current electronics-recycling source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront electronics-recycling custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-electronics-recycling
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/electronics-recycling/external-dashboard and the product's task guides.

Start with `features/platform/lib/navigation.ts`, workspace screens, `features/keystone/access.ts` and `features/keystone/mutations/operations.ts`. The operator workspaces are grouped as Today, Sell, Collect, Process, Comply, Money, Clients and Settings.

Interview each staff role about its queue, scanning input, asset batches, evidence capture and finance handoff. Keep collection distinct from receiving, sanitisation result distinct from verification, award distinct from payment, and shipment distinct from receipt.

Custom operations take `input: JSON`; the current operation contract returns business success/error/data. Check business errors in addition to HTTP and GraphQL transport status. Do not silently fall back to raw CRUD when an authorized command refuses a transition.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
