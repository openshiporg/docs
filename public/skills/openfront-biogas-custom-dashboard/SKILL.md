---
name: openfront-biogas-custom-dashboard
description: Inspect the current biogas source and preserve its real workflow and ownership boundaries when adapting the dashboard.
---

# Openfront biogas custom dashboard

## Source orientation to explain first

Repository: https://github.com/openshiporg/openfront-biogas
Read the actual app routes, features/platform, features/keystone/models, access helpers, named mutations, generated schema and provider implementations. Read https://docs.openship.org/docs/openfront/biogas/external-dashboard and the product's task guides.

## Source orientation

Read `features/platform/lib/navigation.ts`, the screen for each workspace, `features/platform/actions/commands.ts`, `features/keystone/mutations/staff.ts` and the underlying domain services. Route wrappers live below `app/dashboard/(admin)/platform`.

## Preserve daily work

A complete interface needs enquiry qualification, option quotes, order fulfilment, visit dispatch, phone field work, commissioning, installed-system service, finance verification, instalments, purchasing and stock. Keep role-dependent actions and current-version inputs. A read-only view must not suggest the actor can verify payments or work an unassigned visit.

## Interview the business

Choose the landing queues, branch context, phone layout, evidence capture and finance handoff. Preserve refusal messages and refresh after stale-state errors. Use the existing commands rather than direct model updates; a dashboard access flag alone grants no financial or field authority.

## Then interview the user

Confirm the exact checkout/revision, built-in versus separate client, required jobs and roles, desired visual changes and deployment constraints. Skip questions already answered. Explain any missing server contract before designing around it.

## Implementation boundary

Trace each screen to its loader, named operation, actor/scope checks, domain command and stored evidence. Preserve current lifecycle, money/quantity units, stable retry intent, record revisions and provider recovery. Generated CRUD is not an alternative to a refused workflow. Do not copy another vertical's routes or claim unverified live behavior.

For a separate client, pin a trusted endpoint and exact schema. Keep credentials and guest capabilities private; never expose an arbitrary privileged GraphQL proxy. Verify anonymous, wrong-owner, revoked-role, stale-state, duplicate-intent and uncertain-provider cases against authorized disposable records.

## Handoff

Report source revision, implemented pages, preserved workflows, actual checks run, missing contracts and deployment evidence. Source presence alone does not establish a completed business transaction.
