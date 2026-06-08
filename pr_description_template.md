# PR Description

## Summary

The Notable Followers table was sorting follower counts as text instead of numbers, causing an account with 1,000,000 followers to appear below one with 500,000 followers (`'1' < '5'` alphabetically). I added one condition to `inferColumnType()` in `sortUtils.ts`: if the sampled column value is a non-empty string that converts to a valid number, the function returns `'number'` so the numeric comparator is used instead.

## Root Cause

The `followers` field arrives from the API as a string (e.g. `'1000000'`). `inferColumnType()` only checked `typeof sample === 'number'`, so string-encoded numbers fell through to the `'string'` branch. That caused `sortRows()` to use the `localeCompare` comparator, producing alphabetical ordering where `'1000000' < '500000'` because `'1' < '5'`.

## Source of Truth

The test file (`src/__tests__/sortUtils.test.ts`) converts follower counts with `Number(r.followers)` when asserting sort order, and verifies both descending (largest first) and ascending (smallest first) numeric order. The customer report and the README both confirm that numeric sorting is the intended behavior.

## Implementation

The fix is in `inferColumnType()` in `src/sortUtils.ts`. This is the single place in the app where column type is determined for every table, so fixing it here covers all numeric-string columns without touching the comparators, `sortRows()`, or any data files. The existing `typeof sample === 'number'` path is unchanged. Other string columns such as usernames and country codes are not affected because `!isNaN(Number('US'))` is `false`.

## Regression Prevention

The test suite now explicitly covers numeric-string sorting in both directions, so a future regression would be caught right away. Fixing this in `inferColumnType()` also means any future API column returning numeric strings will sort correctly without extra work.

## Robustness as Data Grows

A few things are worth noting as data scales up. `inferColumnType()` currently uses `.map().find()`, which always builds a full intermediate array across all rows even though only the first valid value is needed. Using `.find()` directly on rows stops at the first match. `sortRows()` also re-infers column type on every call, so memoizing the result would avoid redundant work on repeated sorts. Finally, `sorted.reverse()` makes an extra O(n) pass after sorting, which folding direction into the comparator would eliminate.

The longer-term trade-off is that auto-inferring type from data becomes less reliable as the codebase grows. Explicitly declaring column types in `App.tsx` would remove the inference overhead entirely and make behavior predictable regardless of data shape, at the cost of a bit of extra boilerplate per column:

```ts
const columns = [
  { key: 'username',  label: 'Username',  type: 'string' },
  { key: 'followers', label: 'Followers', type: 'number' },
  { key: 'country',   label: 'Country',   type: 'string' },
];
```

`sortRows()` would then receive `type` directly instead of calling `inferColumnType()` at all.

# Communication

## Customer Follow-Up Message

Hi [Customer Name],

Thank you for contacting Chartmetric Support. This is Ella Choi.

We looked into the issue you reported and shipped a fix: follower counts were being treated as text internally, which caused 1M to sort below 500K. They're now recognized as numbers, so sorting by Followers should work correctly in both directions.

Please give it a try and let us know if anything still looks off. You can always reach us at support@chartmetric.com.

Ella Choi

## Team Follow-Up Message

Hi team,

Quick summary of a bug we just fixed, sharing for visibility and in case a similar pattern comes up elsewhere.

A customer reported that sorting Notable Followers by follower count wasn't working: a 1M-follower account was appearing below a 500K one. Here's the before and after:

![Followers sort: before (broken) and after (fixed)](assets/screenshots.jpeg)

Here's what was going on and what I changed:

- **Root cause:** `inferColumnType()` in `sortUtils.ts` only checked for the JS primitive `number`. The `followers` field comes from the API as a string (`'1000000'`), so it fell through to the `localeCompare` comparator and sorted alphabetically.
- **Fix:** Added a check that returns `'number'` for non-empty strings where `!isNaN(Number(sample))` is true. Applies at the type detection logic level, so it covers all tables generically, not just the followers column.
- **Tests:** Unit tests (`sortUtils.test.ts`) are all passing. This was also verified manually in the local dev environment. Recommend a quick sanity check in staging before the next release to confirm end-to-end behavior.
- **Trade-off to watch:** As data grows, the cost of `inferColumnType()` scanning rows on every sort call adds up. Explicitly declaring column types in column definitions (e.g. `{ key: 'followers', type: 'number' }`) would eliminate this overhead entirely long-term.

Let me know if you have any questions.
