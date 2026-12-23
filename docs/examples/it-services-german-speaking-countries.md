# Example: an IT service company gets too many hardware tenders. What should it change?

This training example shows which corrections belong in the search conditions and which belong in the evaluation brief. The company is fictional. The tender counts are real and were measured in the public search on 23 December 2026, so yours will differ.

**The company:** Example IT Services GmbH in Vienna, 30 employees. It develops and maintains web applications for public bodies in Austria, Germany and Switzerland. It does not sell hardware.

**The problem:** its filter brings many tenders for laptops, servers and licences. The team has stopped reading the digest emails.

## Step 1. Look at the current filter

| Setting | Current value |
| --- | --- |
| Keywords | `IT`, `Software`, `Server` |
| Countries | Austria, Germany, Switzerland |
| CPV codes | 72000000 IT services: consulting, software development, Internet and support; 30200000 Computer equipment and supplies; 48000000 Software package and information systems |
| Evaluation brief | "We are an experienced IT company and look for interesting IT projects in the public sector." |

Then the team opens **Results** for the last month and counts hardware tenders by verdict:

- Hardware tenders that are **Unmatched** should not have been picked up. The search conditions have to change.
- Hardware tenders that are **Matched** were picked up and then judged wrongly. The brief has to change too.

This company finds both.

## Step 2. Correct the search conditions

The team tests each change in **Tender search**, which uses no evaluations:

| Change | Tenders found |
| --- | --- |
| Current conditions | 527 |
| Remove the hardware code 30200000 | 501 |
| Remove 48000000 as well, because the company does not resell software packages | 363 |
| Replace the three general keywords with `Softwareentwicklung`, `Softwarepflege`, `Webanwendung`, `Webanwendungen` and `Weiterentwicklung` | 88 |

**What this shows:** removing the codes helped, but the general keywords were the main cause. Any one keyword is enough, and `IT` and `Software` appear in all kinds of notices. The precise search also saves evaluations: 88 open tenders fit into one month of the free [Basic plan](../plans-and-billing/plans-and-limits.md), 527 do not.

The team then opens the filter, presses **Edit** in **What & where** and in **Codes**, enters the new conditions and saves.

### Why are there no English keywords?

The team also tried `software development` and `web application`. The number went up from 88 to 219. Many notices in the list carry the English name of their code in the title, for example "Germany - IT services: consulting, software development, Internet and support". The keyword finds this standard name in all of them, whatever the contract is about.

## Step 3. Correct the evaluation brief

Some mixed contracts remain, for example a web application together with new servers. No code or keyword can decide how large the hardware part may be. The brief can:

> **What we do:** Development, further development and maintenance of web applications for public bodies. 30 employees. We work in German and English.
>
> **Must have:** Software development or maintenance of custom software is the main part of the contract. The work can be done mainly from Vienna.
>
> **We prefer:** Contracts of one to four years. Open-source technology. Contracts between 80,000 and 800,000 EUR.
>
> **Not for us:** Supply, leasing or repair of hardware as the main part. Resale of licences. Network cabling. Placement of single staff at the client's office.
>
> **Mixed contracts:** A small hardware part is acceptable. Mark the tender as Matched and say that we need a partner for the hardware.
>
> **If the notice does not say:** A missing value is not a reason to reject. Name what we have to check in the documents.

## Which correction belongs where?

| Unwanted tender | Search conditions | Evaluation brief |
| --- | --- | --- |
| Pure delivery of laptops or printers | Remove the hardware code and general keywords | Exclusion as a second safety net |
| Resale of licences | Remove 48000000 | Exclusion |
| Web application with some servers | Cannot be separated | Rule for mixed contracts |
| Work only at the client's office | Cannot be separated | Condition on the place of work |
| Tender from a country you do not serve | Remove the country | Not needed |

The rule behind it: the search conditions decide what is evaluated at all and how many evaluations you use. The brief decides what is **Matched**.

## Step 4. Check the effect

1. The changes apply to new tenders from the next daily run. Old results keep their verdict and [the old filter settings](../evaluation/why-a-tender-matched.md#why-did-this-tender-match-my-previous-criteria).
2. To see how the new settings judge tenders that are already open, [duplicate the filter](../filters/manage-filters.md#copy-a-filter-to-test-a-change), activate the copy and pause the old filter. The first run of a new filter looks at every open tender and uses evaluations.
3. After one week, open **Results** and choose this filter. Look at ten **Unmatched** tenders. If one of them is a good software project, read the reasoning and loosen the sentence that caused it.

**You should see** fewer evaluations per day and hardly any pure hardware tenders under **Matched**.

## Which mistakes are likely here?

| Mistake | What happens | Correction |
| --- | --- | --- |
| Only adding precise keywords and keeping `IT` | The list gets longer, not shorter | Delete the general keywords |
| Correcting only the brief | Hardware tenders become **Unmatched**, but still use evaluations | Correct the search conditions first |
| Writing "no hardware" | Good projects with a small hardware part are rejected | Say "as the main part" |
| Searching for `Software` to find `Softwareentwicklung` | A keyword finds whole words only. A German compound is a word of its own | Add the compound as a keyword |

---

**Next:** [Reduce irrelevant tenders in your own filter](../troubleshooting/too-many-irrelevant-tenders.md).

**Sources:** counts from the [public tender search](https://tendernavigator.com/search); [Too many irrelevant tenders](https://tendernavigator.com/knowledge-base/too-many-irrelevant-tenders); [Writing the evaluation brief](https://tendernavigator.com/knowledge-base/writing-the-ai-prompt). Checked on 23 December 2026.

[All guides](../README.md)
