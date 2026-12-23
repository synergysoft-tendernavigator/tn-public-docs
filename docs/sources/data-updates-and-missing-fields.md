# How current is the tender data, and why are some fields missing?

Every search reads the tender database at that moment, and active filters are evaluated daily. How often a single portal is read is not published. A field that is missing in Tender Navigator was not published by the source or was not passed on. It is never filled with a guess.

## What is updated how often?

| What | How often |
| --- | --- |
| **Tender search** | Live, each time you search |
| Evaluation by active filters | Daily, on every plan |
| Digest email | Daily or weekly, [as you set it in the filter](../emails/daily-and-weekly-digests.md) |
| [Market Insights](https://tendernavigator.com/market-insights) | Daily, with the date on the page |
| AI summary | Once, when the notice is opened for the first time |
| Reading of each portal | Not published. It differs from portal to portal |

A live search does not mean that a notice published an hour ago is already there. It shows what is in the database, and the database receives notices from the portals with a delay that differs by source.

**To check whether a notice has arrived**, search for two or three distinctive words from its title.

## Why is a field missing?

| Missing | Usual reason | What to do |
| --- | --- | --- |
| Budget | Many buyers publish no value | Look in the documents. Do not read it as zero. [How this affects the budget filter](../search/filter-tenders-by-budget.md) |
| Deadline ("No deadline") | Early information notices and some framework notices have none | Read the timetable in the original |
| CPV, NAICS or UNSPSC codes | A notice carries the codes of its own system, sometimes none | Combine code systems in one filter, or search by keyword |
| Long description | The portal passes on only a title and a few lines | Open the original. A verdict based on a short text is less reliable |
| Language | The source did not state it | Read the description |
| Buyer's name and contact, attachments | Not shown in Tender Navigator | Open the original |
| **Open original tender** | The source gave no address | [Search for the External ID on the portal](original-notice.md#how-do-i-find-the-original-notice) |
| AI summary | It is still being written or could not be created | [Check again](../troubleshooting/slow-search-and-loading.md#the-ai-summary-is-still-being-generated) |

In exported files a missing value is an empty cell.

## Why has a tender disappeared from the search?

**Tender search** shows open tenders. When the deadline has passed or the buyer closes the tender, it drops out of the search. Tenders on your **Results** page and in **My Lists** stay there as a record.

## My results look old. What should I check?

1. Is the filter active? A paused filter produces nothing new.
2. Which dates are set on **Results**? The page opens on the last week.
3. Are there evaluations left? See [Evaluation limits](../plans-and-billing/evaluation-limits-and-waiting-tenders.md).
4. Did you activate or change the filter today? New verdicts appear after the next daily run. Finished verdicts stay as they are.

---

**Next:** [Open and check the original notice](original-notice.md).

**Sources:** [How often tender data and evaluations are updated](https://tendernavigator.com/knowledge-base/data-freshness), [Why some tender fields are missing](https://tendernavigator.com/knowledge-base/missing-tender-fields). Checked on 23 December 2026.

[All guides](../README.md)
