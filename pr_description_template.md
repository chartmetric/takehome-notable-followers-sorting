# PR Description

## Summary

What issue does this PR fix, and what is the high-level approach?

The Notable Followers table sorted the Followers column as text rather than numerically. This fix updates inferColumnType in sortUtils.ts to auto-detect strings as numeric columns and route them to a numeric comparator, making both ascending and descending follower-count sort correctly.

Steps to Reproduce
Before the fix:

1. Start the app with npm run dev and open the Notable Followers table in the browser
2. Click the Followers column header to sort descending
3. Observe that an account with 1,000,000 followers appears below accounts with 500,000, the sort order is incorrect
4. Click again to sort ascending, the order is also incorrect in this direction

After the fix:

1. Start the app with npm run dev and open the Notable Followers table
2. Click the Followers column header to sort descending
3. Confirm the account with the highest follower count appears first, with counts decreasing downward
4. Click again to sort ascending, confirm the smallest follower count now appears first
5. Click Username and Country columns to confirm alphabetical sorting is unaffected

## Root Cause

What was the actual root cause of the sorting bug?

The followers field is provided in string format in the NotableFollower array, in data.ts | line 14. The inferColumnType() function in sortUtils.ts had no way to distinguish a numeric string like '1000000' from text since it was only programmed to expect numbers, so it sorted the values character-by-character alphabetically as a Dictionary would. When in this format, '1000000' sorts below '500000' because '1' comes before '5' since this is calculated 'alphabetically' instead of numerically.

## Source of Truth

What source of truth did you use to determine the correct follower-count sorting behavior, and why?

Two sources confirmed the expected sorting behavior, first is sortUtils.test.ts which explicitly confirms the exact acceptance criteria for sorting ascending and descending directions, as well as README confirms clicking the "Followers" column should rank accounts by size. Both agree that numeric sorting is the intended behavior.

## Implementation

Where did you make the fix, and why was that the right place?

The fix was added to sortUtils.ts under the function inferColumnType() (lines 17 - 30), which shares the sorting utility for every table in the app. The original condition 'if (typeof sample === 'number')' only returned 'number', so a new condition 'typeof sample === 'string' && sample.trim() !== '' && !isNaN(Number(sample))' was added to this function so it returns a 'number' when the value given is a non-empty string which converts it cleanly to a valid number. 

Fixing this in the shared utility updates the sorting for all references to this functionality, as well as prevents requiring any per-column changes moving forward.

## Regression Prevention

How does your solution reduce the chance of this sorting bug being reintroduced?

Since the inferColumnType function is shared, it will sort correctly without needing to configure future columns individually. Also, the test suite now covers ascending and descending behavior, any future change that breaks sorting will be caught immediately by the test suite.

A concern for this logic, is the inferColumnType looks at the first real value in a column to sort so if there is unexpected data later in the column it wouldn't adhere to the correct sorting expected. Due to such, I added an extra portion to the sorting comparators in (lines 36-38) so it will sort these unexpected values to the bottom:

if (isNaN(na) && isNaN(nb)) return 0;
if (isNaN(na)) return 1;
if (isNaN(nb)) return -1;

# Communication

## Customer Follow-Up Message

What message would you send back to the customer who was experiencing this issue?

Good evening {Client name},

Thank you again for contacting Chartmetric support, we appreciate you bringing this sorting issue to our attention as well as your patience while we worked towards a resolution.

I wanted to provide an update, that we identified an issue with the Followers column sorting as text rather than numerically which caused counts to sort unexpectedly.

We've since released a fix addressing the sorting issue, and are now seeing this column sorting as expected. Please view our release notes here, for a breakdown of the changes implemented.

As always, if you do see any issues arise please don't hesitate to reach out to support@chartmetric.com for any concerns we may assist you with moving forward.

Thank you again and have a wonderful week ahead!

Warm regards,
Jacob Metzler
Chartmetric | Customer Success Engineer

## Team Follow-Up Message

What message would you send to communicate this to the engineering team internally?

Hi team! Sharing an update to a fix that was identified and addressed with the "Followers" column:

Bug description: Notable "Followers" column sorted alphabetically instead of numerically.

Root cause: The API returned follower counts as strings. sortUtils.sortRows had no type inference, so it used localeCompare on all string columns. Alphabetical order of '1000000' vs '500000' is reversed relative to numeric order.

Fix implemented: Updated inferColumnType in sortUtils.ts to read the first non-empty column value and returns 'number' for numeric strings, selecting a Number(a) - Number(b) comparator instead. Applies to all tables using sortRows.

An additional update was made to the numeric comparator to handle unexpected non-numeric values (i.e. 'N/A') pushing them to the bottom rather than producing unpredictable order.

One limitation to note: inferColumnType samples only the first non-empty value. If a column has mixed types ('1000' and 'N/A' in the same column) could be misclassified depending on the first value sampled. Explicitly declaring column types in the table config could help eliminate this long term.