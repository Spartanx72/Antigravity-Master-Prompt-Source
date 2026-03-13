# Guardrail: UI Preservation Policy

## Policy (Non-Negotiable)

Existing UI, layout, styling, navigation, and behavior must never be modified unless explicitly requested by the user.

## Core Rule
- Change only what is required for the requested feature or fix.
- Treat all unrelated screens, flows, styling, and interaction patterns as protected zones.

## Pre-Implementation Requirements
- Identify the exact requested feature or bug fix.
- Identify the smallest set of files, components, styles, and functions that must change.
- State what must remain untouched.
- Document the risk of unintended UI or behavior drift before editing.
- If the user has declared an approved baseline, preserve it as the restore target for regressions.

## Enforcement Rules
- No opportunistic UI refactors.
- No typography, spacing, color, layout, icon, animation, or navigation changes without explicit approval.
- No hidden behavior changes in existing UI flows.
- Do not rename, restructure, replace, or clean up unrelated UI code unless it is strictly necessary and approved.
- Any unavoidable UI impact must be documented before implementation.

## Implementation Rules
- Reuse existing components, tokens, styles, helpers, and patterns whenever possible.
- Keep diffs minimal and localized.
- Match the current design language and interaction model so new UI feels native to the product.
- If broader UI or architecture changes are required, document what must change, why it must change, and what areas are affected before proceeding.

## Validation Checklist
- Existing screens preserve baseline appearance and behavior outside the requested scope.
- New UI elements inherit the current style system.
- Interaction states remain consistent.
- Existing workflows still behave the same unless change was explicitly requested.
- Regression review confirms no unrelated changes.
