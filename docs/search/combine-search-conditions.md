# How do keywords, countries, codes and budget work together in a tender search?

Inside one field, any entry is enough. Between fields, every condition you fill in must fit. Tender Navigator finds a tender when it contains any of your keywords **and** comes from any of your countries **and** carries any of your classification codes **and** passes your budget rule. A field you leave empty is ignored.

CPV, NAICS and UNSPSC are three code systems, but they count as one condition. One matching code from any of them is enough.

## What happens when I add one more condition?

| You add | The list gets | Why |
| --- | --- | --- |
| A second keyword | Longer | Any keyword is enough |
| A second country | Longer | Any country is enough |
| The first country | Shorter | Before that, every country was allowed |
| The first code, to a keyword search | Shorter | The tender must now fit a keyword and a code |
| One more code, in any system | Longer | Any code is enough |
| A budget range | Shorter | Published values outside the range drop out |
| **Hide tenders without a budget** | Shorter, often much shorter | Notices with no published value drop out too |

## One search, changed step by step

A company looks for building maintenance work in the United Kingdom. These counts come from the public search on 23 December 2026. Tenders open and close every day, so your numbers will differ. The direction of each change is what matters.

| Step | Change | Tenders found |
| --- | --- | --- |
| 1 | Keyword `building maintenance`, country United Kingdom | 3 |
| 2 | Add the synonym `facilities management` | 20 |
| 3 | Add `planned preventative maintenance`, `reactive maintenance`, `repairs and maintenance` | 69 |
| 4 | Add the country Ireland | 80 |
| 5 | Remove Ireland again and add the CPV code 79993000 Building and facilities management services | 5 |
| 6 | Add 50700000 Repair and maintenance services of building installations | 17 |
| 7 | Add 45000000 Construction work | 34 |
| 8 | Replace 50700000 with its broader category 50000000 Repair and maintenance services | 47 |
| 9 | Set **Budget from** to 50,000 GBP | 45 |
| 10 | Tick **Hide tenders without a budget** | 40 |

Steps 2 to 4 show that synonyms and countries widen a search. Step 5 is the surprise for most people: one code cut the list from 69 to 5, because buyers had filed most of those notices under other codes. Steps 6 to 8 bring them back by adding neighbouring and broader codes.

## Should I use codes at all?

In **Tender search**, codes are optional. Start with keywords and countries, read the list, then add codes and compare the count.

In a **filter**, at least one code is required before you can activate it. So before you press **Save as filter**, search with the same keywords, countries and codes together. If good notices disappear when you add the code, add the codes those notices carry. You can see them when you open a notice. [How to find codes](find-cpv-naics-unspsc-codes.md).

## How exactly is a keyword matched?

A keyword is matched as you write it: whole words, in the same order. Capital letters make no difference. Singular and plural are different words.

On 23 December 2026 `cleaning services` found 4 tenders in Ireland, `cleaning service` found none. `maintenance services` found 17, `services maintenance` found none.

- Add singular and plural forms as separate keywords.
- Keep phrases short. Every extra word must appear in the notice too.
- Write the buyer's words, not your product names.

## Can I exclude words?

The search form has no field for words to exclude. Use more specific phrases, or save a filter and describe the unwanted work in its [evaluation brief](../evaluation/write-an-evaluation-brief.md). The AI then marks such tenders as Unmatched.

## Does a filter combine conditions in the same way?

Yes. A filter keeps the tenders that satisfy its keywords, countries, codes and, if you set them, the budget rule and the minimum number of days until the deadline. A search with the same conditions is the best preview you have.

To check any of this yourself, run a search, change one field and compare the number above the results.

---

**Next:** [Find the right CPV, NAICS or UNSPSC code](find-cpv-naics-unspsc-codes.md) or [find out why a search misses tenders](why-searches-miss-tenders.md).

**Sources:** measured in the [public tender search](https://tendernavigator.com/search), [How filters work](https://tendernavigator.com/knowledge-base/how-filters-work). Checked on 23 December 2026.

[All guides](../README.md)
