# ADR-0018: Task management

**Status:** Accepted
**Date:** 2026-12-10

## Context

GitHub is already used for the repositories; introducing a separate planning tool would mean keeping it in sync with GitHub issues/PRs by hand.

## Decision

GitHub Projects (Kanban view: backlog, in progress, review, done), linked directly to issues and PRs. No formal sprints for now.

## Consequences

This avoids adding another tool (Notion, Trello) that would need manual syncing with GitHub and would drift from it over time. Skipping formal sprints (velocity tracking, ceremonies) avoids a coordination layer the team doesn't need yet, at the cost of not having sprint-based forecasting if that becomes useful later.

## Alternatives considered

- Notion — rejected: a second source of truth to keep in sync with GitHub issues/PRs by hand.
- Formal sprints from the start — rejected: adds process overhead the team doesn't need at this stage.
