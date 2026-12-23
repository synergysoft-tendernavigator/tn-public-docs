# Example: how does a UK building maintenance company get its first evaluated tender?

This training example follows one company from the first search to the check of the first result. You can copy the settings and replace them with your own. The company is fictional. The tender counts are real and were measured in the public search on 23 December 2026, so yours will differ.

**The company:** Example Building Care Ltd in Birmingham, 60 employees. It maintains heating, ventilation and electrical systems and does small building repairs for public buildings in England and Wales. It holds an ISO 9001 certificate. Nobody there has used Tender Navigator before.

**The goal:** a filter that runs every day and brings only contracts the company could really take.

## Step 1. Find the buyers' words

In the [public search](https://tendernavigator.com/search), the company starts with one phrase and one country, then adds other ways to say the same.

| Search | Tenders found |
| --- | --- |
| Keyword `building maintenance`, country United Kingdom | 3 |
| With `facilities management` added | 20 |
| With `planned preventative maintenance`, `reactive maintenance` and `repairs and maintenance` added | 69 |

**What this shows:** the first phrase alone would have hidden most of the market. No account was needed for this step.

## Step 2. Add codes without losing the list

A filter needs at least one classification code. The company tests the codes in the search before it saves anything.

| Codes added to the five phrases | Tenders found |
| --- | --- |
| CPV 79993000 Building and facilities management services | 5 |
| Also 50000000 Repair and maintenance services and 45000000 Construction work | 47 |

**What this shows:** one exact code would have cut the list from 69 to 5. Many buyers file maintenance under repair or construction. The two broad codes bring these notices back, and the keywords still make sure that the notice mentions maintenance or facilities management.

## Step 3. Save the search as a filter

1. Press **Start free**, create an account on **Basic** and confirm the email address. [Help](../getting-started/create-an-account.md).
2. Open **Tender search** in the dashboard, enter the five phrases, United Kingdom and the three codes, and press **Search**.
3. Press **Save as filter**, enter the name `UK building maintenance` and press **Continue to review**.

## Step 4. Describe the company

On **Review**, press **Edit** next to AI evaluation. The draft contains only the search and a line that starts with `TODO`. The company replaces it with this text:

> **What we do:** Planned and reactive maintenance of public buildings: heating, ventilation, electrical systems and small building repairs. We have 60 employees and an ISO 9001 certificate.
>
> **Must have:** The contract includes maintenance or repair of buildings or building systems. The work is in England or Wales.
>
> **We prefer:** Contracts of two to five years for schools, hospitals and councils, with a yearly value between 100,000 and 2,000,000 GBP.
>
> **Not for us:** New buildings. Lift maintenance. Only cleaning or only security. Software.
>
> **If the notice does not say:** If the place of work or the value is missing, mark the tender as Matched if the service fits, and name what we have to check.

"England or Wales" stands in the brief because the search can only select the United Kingdom as a whole.

## Step 5. Set the schedule and activate

1. In **Preferences**, set **Minimum days until the deadline** to `14`. The company needs two weeks for a bid.
2. Leave **Frequency** on **Daily** and enter the email subject `UK maintenance tenders`.
3. Return to **Review**. When it says "Ready to activate", press **Create and activate**.

**You should see** "Your filter is active", and on the **Filters** page the filter in the Active group. If it stands under Paused, open it and use the switch next to its name.

## Step 6. Check the first results

The next day the company opens **Results**. If the page still says "Your first evaluations are on the way", the first run has not finished.

For each of the first ten results, somebody compares the reasoning with the brief:

| What you may find | What it means | What to do |
| --- | --- | --- |
| **Matched**, and the reasoning names maintenance work in England | The brief works | Go to step 7 |
| **Matched**, but the main part is lift maintenance | The exclusion was not clear enough | Write "Mark as Unmatched if lift maintenance is the main part of the contract" |
| **Unmatched**, because it is a new building | Correct. The code 45000000 also brings in construction | Nothing |
| **Unmatched**, because the value is not stated | The rule for missing information is not working | Check that the last paragraph of the brief is there and clear |

## Step 7. Decide whether to discuss it

1. Press **Open original tender** in the **Tender info** panel.
2. Confirm the deadline with time and time zone, the place of work and the mandatory requirements in the original.
3. Answer the [seven questions](../results/decide-whether-to-bid.md#step-2-answer-seven-questions-from-the-original).
4. If the first four are a yes, press **Save to list** and set the stage to **Reviewing**.

**The result:** the company has an active filter, knows why the first tenders were matched or not, and discusses only those it has checked in the original. Everything in this example works on the free [Basic plan](../plans-and-billing/plans-and-limits.md). [Try step 1 with your own words](https://tendernavigator.com/search).

## Which mistakes are likely here?

| Mistake | What happens | Correction |
| --- | --- | --- |
| Typing `facilities management` in the CPV field and pressing Enter | The first entry is added: 48420000, a code for software. The search then finds nothing | Remove the chip and click 79993000 or 79993100 further down the list |
| Saving with only one exact code | The filter evaluates very few tenders | Test the codes in **Tender search** as in step 2 |
| Leaving the `TODO` line in the brief | Verdicts do not refer to the company | Replace the draft before you activate |
| Pressing **Create as paused** | No results, no emails | Switch the filter on |

---

**Next:** [Improve the brief after the first week](../evaluation/write-an-evaluation-brief.md#how-do-i-improve-a-brief-that-gives-wrong-verdicts) or [read how search conditions combine](../search/combine-search-conditions.md).

**Sources:** counts from the [public tender search](https://tendernavigator.com/search); [Turning a search into a filter](https://tendernavigator.com/knowledge-base/save-search-as-filter); [Writing the evaluation brief](https://tendernavigator.com/knowledge-base/writing-the-ai-prompt). Checked on 23 December 2026.

[All guides](../README.md)
