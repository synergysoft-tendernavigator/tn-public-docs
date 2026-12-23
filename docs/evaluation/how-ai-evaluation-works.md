# How does Tender Navigator evaluate tenders with AI?

Once a day, an AI model reads each new tender that an active filter picks up and compares it with the filter's **evaluation brief**, your description of what fits your company. It returns a verdict, **Matched** or **Unmatched**, and a short reasoning. You find both on the **Results** page.

A search never triggers an evaluation. There is no button to evaluate one tender on request.

## What does the AI read?

| The AI receives | The AI does not receive |
| --- | --- |
| The notice as Tender Navigator holds it: title, description, buyer country, dates, codes and other fields | Documents attached to the notice |
| The evaluation brief of this filter | Later changes on the buyer's portal |
| | Your other filters, your account details or earlier verdicts |

This has a practical consequence. Requirements such as turnover, insurance or references are often only in the attached documents, so the verdict cannot take them into account. [Check them in the original](../results/decide-whether-to-bid.md).

## What does Matched mean, exactly?

**Matched** means that the notice text fits the criteria in your brief. It does not mean that you are eligible or likely to win. **Unmatched** means that the AI found a conflict with your brief or too little in common. Both are kept, so you can check whether the brief is too strict.

There is no percentage and no ranking. The reasoning tells you which of your criteria counted.

## Why can two filters disagree on one tender?

Each filter has its own brief. A tender for school heating systems can be Matched by a filter for maintenance and Unmatched by a filter for cleaning. Look at the filter name on the result to see which brief was used.

## When does a tender get its verdict?

With the next daily run, on every plan. Three things can delay it:

- The filter is paused.
- The evaluations of your plan are used up for this period.
- The filter has reached its own evaluation cap.

In all three cases the tender waits. [Why tenders wait for evaluation](../plans-and-billing/evaluation-limits-and-waiting-tenders.md).

## Which AI model is used, and should I change it?

Each filter has an **AI model** setting under **Advanced** on the **AI evaluation** step. The list shows the models on offer and marks the default. The default is a good choice for most filters, and the wording of the brief usually matters more than the model.

If the reasoning stays shallow although the brief is precise, test another model on a copy of the filter. [How to copy a filter](../filters/manage-filters.md#copy-a-filter-to-test-a-change).

When a model is retired, a filter that uses it shows "No longer offered". Choose a current one and save. Until then a paused filter cannot be activated, and changes to an active filter cannot be saved. Past results keep the model they were judged with.

## Does this have anything to do with how the buyer scores bids?

No. Tender Navigator helps you choose tenders before you bid. The buyer later compares the submitted bids under its own published criteria. See [How buyers score bids](../bidding/how-buyers-score-bids.md).

---

**Next:** [Write an evaluation brief](write-an-evaluation-brief.md) or [see how far you can rely on a verdict](can-i-rely-on-the-verdict.md).

**Sources:** [How AI tender evaluation works](https://tendernavigator.com/knowledge-base/how-ai-tender-evaluation-works), [Choosing the AI model for a filter](https://tendernavigator.com/knowledge-base/ai-models), [AI Transparency Notice](https://tendernavigator.com/legal?v=ai). Checked on 23 December 2026.

[All guides](../README.md)
