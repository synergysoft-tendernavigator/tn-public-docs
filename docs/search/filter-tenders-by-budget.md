# How do I filter tenders by budget, and what happens when no value is published?

In **Tender search**, fill in **Budget from**, **Budget to** or both. In a filter, open **Advanced** on the **AI evaluation** step and switch on **Filter by budget**. In both places Tender Navigator keeps tenders without a published value unless you tell it to leave them out. Most notices publish no value, so be careful with that option.

## How is budget in a search different from budget in a filter?

| | Tender search | Filter |
| --- | --- | --- |
| Where | **Budget from**, **Budget to**, **Currency** on the form | **Advanced** on the **AI evaluation** step |
| At the start | Empty, no budget rule | **Filter by budget** is off, no budget rule |
| What it needs | Nothing. One bound is enough | At least one bound once it is switched on |
| Notices without a value | Kept, unless you tick **Hide tenders without a budget** | Kept, unless you exclude them under **Tenders without a stated budget** |
| Carried over by **Save as filter** | No | Set it again in the filter |

## What happens to a tender in each case?

Example: you set a minimum of 100,000 EUR and no maximum.

| Published value | Notices without a value kept | Notices without a value excluded |
| --- | --- | --- |
| 250,000 EUR | Found | Found |
| 60,000 EUR | Not found | Not found |
| The same amount in another currency | Converted, then compared | Converted, then compared |
| No value published | **Found** | **Not found** |

- One bound is enough. "100,000 and above" and "up to 500,000" both work.
- A minimum of 0 is a real bound. It means "any stated value".
- The minimum cannot be higher than the maximum.
- A tender always shows its own currency. The converted amount is not displayed.

## How many tenders do I lose if I hide notices without a value?

It depends on the market. On 23 December 2026 a search for CPV 50000000 Repair and maintenance services in Ireland with a minimum of 100,000 EUR found 88 tenders. After ticking **Hide tenders without a budget**, 19 were left. In the [United Kingdom example](combine-search-conditions.md#one-search-changed-step-by-step) the same step removed only 5 of 45.

Check your own case: run the search twice, with and without the option, and compare the counts.

## Set a budget rule in a filter

1. Open the filter and go to **AI evaluation**, then **Advanced**.
2. Switch on **Filter by budget**.
3. Enter a **Minimum**, a **Maximum** or both and choose the **Currency**.
4. Under **Tenders without a stated budget**, keep them included unless you have a clear reason.
5. Save the filter.

**You should see** the rule in plain words next to the closed **Advanced** heading, for example "Budget: €100,000 and above". If the form says "Enter a minimum or a maximum, or switch off Filter by budget", one bound is missing.

When you switch **Filter by budget** off and save, neither the range nor the rule for missing values has any effect. The change applies from the next daily run.

## Why are good tenders missing from my filter?

A budget rule is a common reason:

1. Open the filter and look at **Advanced**. If it shows a budget, check whether tenders without a stated budget are excluded.
2. Include them again, or press **Include tenders without a budget** if the form offers it.
3. If you want to rule out small contracts, write it in the brief instead: "Mark as Unmatched if the stated value is below 100,000 EUR. If the notice states no value, do not reject it for that reason." See [Write an evaluation brief](../evaluation/write-an-evaluation-brief.md).

To see which budget rule applied to a past result, open it in **Results** and look at **Budget range** and **Tenders without a budget** under **Filter info**.

---

**Next:** follow the case in [Equipment supplier: do not lose tenders without a published value](../examples/equipment-tenders-without-a-value.md).

**Sources:** [Filtering tenders by budget](https://tendernavigator.com/knowledge-base/budget-filter), [release notes 2.20](https://tendernavigator.com/release-notes), counts from the [public tender search](https://tendernavigator.com/search). Checked on 23 December 2026.

[All guides](../README.md)
