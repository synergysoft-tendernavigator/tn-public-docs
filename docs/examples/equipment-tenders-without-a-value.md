# Example: an equipment supplier misses tenders because no value is published. How can it find them?

This training example goes from a missing tender to a checked and shared result. The company and the tender are fictional. The tender counts are real and were measured in the public search on 23 December 2026, so yours will differ.

**The company:** Example Medical Equipment SA in Lausanne, 25 employees. It supplies and services X-ray and magnetic resonance imaging systems for hospitals in Switzerland, France, Belgium and Luxembourg.

**The problem:** a sales manager sees a tender for an X-ray system on the buyer's portal. Tender Navigator has not shown it, although the company has an active filter for exactly this work.

## Step 1. Was the tender rejected or never picked up?

1. Open **Results** and choose **Last 3 months**, this filter and all verdicts.
2. Look for the tender.

| Result | Meaning | Continue with |
| --- | --- | --- |
| It is there as **Unmatched** | The brief rejected it | [Correct the brief](../evaluation/write-an-evaluation-brief.md#how-do-i-improve-a-brief-that-gives-wrong-verdicts) |
| It is not there | The search conditions never picked it up | Step 2 |

In this case it is not there.

## Step 2. Find the condition that excludes it

The filter has these conditions: CPV 33111000 X-ray devices and 33113000 Magnetic resonance imaging equipment, the four countries, a minimum budget of 100,000 EUR, and tenders without a stated budget are excluded. The team repeats them in **Tender search**, one after the other:

| Conditions | Tenders found |
| --- | --- |
| Two codes, four countries | 14 |
| With **Budget from** 100,000 EUR | 14 |
| With **Hide tenders without a budget** as well | 0 |

**What this shows:** none of the 14 notices states a value. The minimum of 100,000 EUR excludes nothing, because notices without a value are kept. The second option removes everything. The filter could not find a single tender.

## Step 3. Correct the budget rule in the filter

1. Open the filter, press **Edit** in **AI evaluation** and open **Advanced**.
2. Under **Tenders without a stated budget**, choose to include them.
3. Keep the **Minimum** of 100,000 EUR if you want. It now excludes only notices that state a lower value.
4. Press **Save changes**.

[All budget rules in detail](../search/filter-tenders-by-budget.md).

## Step 4. Move the wish into the brief

The company does not want very small orders. It writes this into the **Evaluation brief**:

> If the notice states a value below 100,000 EUR, mark it as Unmatched. If no value is stated, do not reject the tender for that reason. Look for signs of size, such as the number of systems or a service period of several years, and say that we have to check the value.

The new rules apply to new tenders from the next daily run. For tenders that are already open, the company does not wait. It opens them from **Tender search**, or it [activates a copy of the filter](../filters/manage-filters.md#copy-a-filter-to-test-a-change), whose first run looks at all open tenders.

## Step 5. Check the mandatory requirements in the original

Suppose a tender for two X-ray systems with service now appears as **Matched**, and the reasoning says that no value is stated. The team presses **Open original tender** and reads the documents on the portal. Fictional findings:

| Requirement in the documents | Does the company meet it? | What it does |
| --- | --- | --- |
| Three hospital references from the last three years | Yes | Collects the evidence |
| Yearly turnover of at least 2 million EUR in this field | Yes | Asks finance for confirmation |
| Service engineer on site within 24 hours | Unclear for one location | [Asks the buyer](../bidding/clarification-questions.md) before the deadline for questions |
| Estimated value | Stated in an annex: 640,000 EUR | Notes it for the decision |
| Deadline | One week later than in Tender Navigator, because the buyer extended it | Uses the date from the portal |

None of these points could be seen in the verdict. More: [Mandatory requirements](../bidding/mandatory-requirements.md).

## Step 6. Share the result with a colleague

1. Open the tender in **Results** and read the reasoning again. If it mentions your limit of 100,000 EUR, that is fine for a colleague, but not for a competitor or a possible partner.
2. Press **Share**. The link is copied.
3. Send it with the deadline from the portal and the open question about the 24 hours.
4. After the decision, open the tender again and press **Delete link**.

Everyone with the link can see the verdict and the reasoning without an account. [What exactly they see](../results/share-a-tender.md#who-can-see-the-evaluation-if-i-share-a-tender).

For the external partner, the company sends the address of the original notice instead.

**The result:** one changed setting brings back all 14 tenders. The team has checked one of them in the original and shared it with a colleague through one link.

## Which mistakes are likely here?

| Mistake | What happens | Correction |
| --- | --- | --- |
| Hiding tenders without a value to avoid small orders | Most or all good tenders disappear | Include them and put the limit into the brief |
| Reading "no value" as "small contract" | Large contracts are dropped | Look in the documents or ask |
| Trusting **Matched** without reading the documents | A missed requirement ends the bid | Check the original first |
| Forwarding the share link outside the company | Internal criteria become visible | Send the original notice |

---

**Next:** [Decide whether the tender is worth discussing](../results/decide-whether-to-bid.md).

**Sources:** counts from the [public tender search](https://tendernavigator.com/search); [Filtering tenders by budget](https://tendernavigator.com/knowledge-base/budget-filter); [Sharing a tender with a public link](https://tendernavigator.com/knowledge-base/sharing-a-tender). Checked on 23 December 2026.

[All guides](../README.md)
