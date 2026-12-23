# Why do I get so many tenders that do not fit?

Look at the verdicts first. If most unsuitable tenders are **Unmatched**, the search part of the filter is too wide. If they are **Matched**, the evaluation brief is too general. The two problems need different corrections.

| You see on **Results** | The cause is | Correct |
| --- | --- | --- |
| Many **Unmatched**, few **Matched** | Keywords, countries or codes pick up too much | The search conditions |
| Many **Matched** that you would never bid for | The brief does not say what rules a tender out | The evaluation brief |
| Both | Both | The search conditions first, because every evaluated tender uses an evaluation |

## The search conditions are too wide

Test every change in **Tender search**, which uses no evaluations. Then copy it to the filter.

1. **Remove general keywords.** One general word such as `cloud` or `services` brings in everything that contains it. Adding a precise keyword next to it does not help, because any one keyword is enough.
2. **Choose more precise codes.** `72000000` covers all IT services, `72260000` only software-related services. [Find codes](../search/find-cpv-naics-unspsc-codes.md).
3. **Combine keywords with codes.** A tender then has to fit both.
4. **Keep only countries where you can deliver.**
5. **Raise Minimum days until the deadline** so that tenders you can no longer answer are left out.
6. **Split the filter** if it covers two different kinds of work. Give each its own keywords, codes and brief.

Be careful with the budget. A range together with the rule to leave out tenders without a value also removes good tenders. See [Filter by budget](../search/filter-tenders-by-budget.md).

## The evaluation brief is too general

1. Open three wrong **Matched** results and read the reasoning. It shows which sentence of the brief was decisive.
2. Add what is missing. Usually this is an exclusion:
   - "Mark as Unmatched if the contract is only for the supply of hardware."
   - "Mark as Unmatched if the work must be done on site outside Switzerland."
3. Say how to treat unclear notices, for example "If the notice does not clearly ask for software development, mark it Unmatched."
4. Save. New tenders are judged by the new brief from the next daily run. Finished verdicts do not change.

A complete before-and-after text is in [Write an evaluation brief](../evaluation/write-an-evaluation-brief.md).

## I only want to see less

- On **Results**, set **Verdict** to Matched.
- In the filter, set the digest email to **Weekly**. The filter is still evaluated daily.
- Pause filters you no longer read.

## How do I know that the correction worked?

Compare one week before with one week after the change: the number of evaluations of the filter, the share of **Matched**, and whether you would discuss the matched ones. Also look through some **Unmatched** tenders to see that nothing good was lost.

---

**Next:** follow a worked case in [IT services in German-speaking countries: too many hardware tenders](../examples/it-services-german-speaking-countries.md).

**Sources:** [Too many irrelevant tenders](https://tendernavigator.com/knowledge-base/too-many-irrelevant-tenders), [Writing the evaluation brief](https://tendernavigator.com/knowledge-base/writing-the-ai-prompt). Checked on 23 December 2026.

[All guides](../README.md)
