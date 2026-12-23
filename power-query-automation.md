# Call Log Power Query Automation

**Tools used:** Excel (Power Query / M)  
**Results of the Automation:** I narrowed a 66-column form that was created with every phone log down to 12 clean columns and cut monthly cleaning from about 3 to 4 hours down to around 15 minutes.

## Background

When staff fill out the updated call log form I created, every branching question creates its own separate column in Excel, leaving 66 columns per row for every possible type of call. On top of that, people type names, phone numbers, and languages in slightly different ways because of free-text fields that were needed to keep up with ongoing organization updates. I put this Power Query setup together as a follow-up to my main Front Desk Data Analysis project so I can refresh and clean new monthly exports in minutes instead of fixing them by hand. The result is a clean, 12-column table I can copy straight into my monthly reporting. The Data and Analysis team in my organization asked for this documentation so they can move the logic into a different system for ongoing use. Some details were changed to maintain anonymity.

## Power Query Steps

- I connected Power Query straight to the Excel form table and set column types first. Doing that up front made the later merge steps more predictable.
- Because the form asks the same 24-hour callback question down different branching paths, the export creates 15 separate columns for it even though only one gets answered per row. I filtered out nulls and combined all 15 into one `Raw_Miss` column, which seemed like the cleanest way to collapse similar columns where there is only one answer we need.
- Similarly, different departments had their own call reason field, spreading call reasons across 19 columns (`Dept_A`'s reason field, `Dept_B`'s reason field, `Dept_C`'s reason field, etc). Since one call can have more than one reason, I removed the nulls and joined all 19 into a single `Raw_Reasons` column so everything stayed viewable in one cell.
- Different departments handled call transfers in their own ways. Some only used staff names, others only used a main phone line, and one department used a mix of both depending on what the client needed. That spread transfer details across 17 columns, which I combined into `Raw_Specialist_Names` separated by semicolons. For the department that allowed both options, entries sometimes came through as `Department Phone Line;Specialist_01` when staff picked the specialist option and typed a name. In those cases, I removed the `Department Phone Line;` section of the entry so only the specialist's name was left, since the individual name is the more useful detail to track.
- Staff typed client names inconsistently (`First Name + Last Name`, `Last Name + First Name`, some in all caps and others in all lowercase), which made matching repeat callers by name time-consuming to clean up. I split `Last, First` entries using the comma as the delimiter, swapped them into `First Name + Last Name` order, capitalized the first letter of each word, fixed small errors like changing `Llc` back to `LLC`, and trimmed extra spaces to keep things consistent.
- Phone numbers came in with mixed parentheses, dashes, and spaces depending on who typed them. I stripped those characters out and formatted the digits as a phone number so entries could be compared consistently.
- Free-text entries for languages caused the same language group to split across multiple labels when counting. I removed extra semicolons, changed `+` separators to `;`, merged inconsistent labels into one standard category, and flipped bilingual pairs so English always comes first. That way, entries like `Spanish;English` wouldn't get counted separately from `English;Spanish`.
- I added a `Method` column and filled every row with `Call` so this sheet can be combined with walk-in or email logs later without losing track of where each record came from.
- The form exported both a manual time entry and an automatic timestamp. I renamed and formatted the date column, added a `Day of Week` column, and pulled the time from `Completion time` since it was more accurate than the manual field as long as staff submitted the form shortly after the call. I also checked in with staff to make sure they were logging calls right away so the timestamps stayed accurate.
- Once the combined columns were ready, I deleted over 55 unnecessary columns (start time, completion time, email, and the individual branch fields) and put the remaining 12 columns (plus the `Id` column) in an easier order to read.

## Handling Free-Text Staff Names

Because of staff turnover and shifting departments, I left specialist names as free text instead of putting them into a dropdown. To catch typos and extra spaces faster and more consistently, I trimmed and capitalized `Raw_Specialist_Names`, then matched it against a separate lookup table (`Table1`) I created that included `Incorrect Names` in one column and `Correct Names` in the next. I manually added every variation of a misspelled specialist name in the `Incorrect Names` column and put the corrected version in the `Correct Names` column right next to it. Every time I refresh the data, I check for any new misspellings and add them to `Table1` so the query stays current and gets better at catching mistakes with each pass. Updating that list by hand works fine right now, though if the team grew much larger I would look for a more standardized way to identify specialists.

### Code snippet

If there is no match in the lookup table, keep the raw entry:

```powerquery
= if [Correct Names] is null then [Raw_Specialist_Names] else [Correct Names]
```
I originally turned entries like `N/A`, `Nobody`, and `None` into `No Transfer`, then realized `null` fits better for accurate counts and averages since there are times we do not transfer to departments, so I replaced `No Transfer` with `null` after this step.

## Final 12 Columns

`Date`, `Time`, `Client_Name`, `Phone Number`, `Language`, `Question1`, `Specialist Name`, `Department`, `Raw_Reasons`, `Method`, `Raw_Miss`, `Day of Week`

The final table also keeps an `Id` column so I can check for duplicates when refreshing the data. I leave it out when pasting into the final reporting sheet because voicemails and walk-ins do not have ID numbers.

## Future Revisions

- My `Day of Week` column ended up returning numbers (0 through 6) instead of readable weekday names (Monday, Tuesday, etc.). Changing that formula to provide strings instead of integers would make it easier to read and match with the rest of the entries of the table.
- I did not strip the trailing semicolon from `Raw_Reasons` when I first built this. Adding a step to trim the rightmost semicolon right after combining those 19 columns would keep multi-reason cells cleaner.
- I reordered the columns before I finished making edits. Moving column reordering to the very end of the query would keep the Applied Steps list cleaner.
