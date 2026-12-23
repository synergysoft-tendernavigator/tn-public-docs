# How do I write an evaluation brief that gives useful verdicts?

Write it as if you were explaining to a new colleague which tenders to bring to you. Say what you deliver, what a tender must have, what you prefer and what rules it out. Then add what the AI should do when the notice does not say. The brief is the only description of your business the AI gets, so a vague brief gives vague verdicts.

You find the **Evaluation brief** on the **AI evaluation** step of a filter.

## A weak and an improved brief

The company in this example is fictional. It translates documents for public bodies.

**Weak**

> We are a leading translation company with excellent quality. Please find relevant translation tenders for us.

The AI learns nothing about languages, size or exclusions. "Leading" and "excellent" are not criteria.

**Improved**

> **What we do:** Written translation of official documents from German and French into English, with revision by a second translator. We hold ISO 17100 certification.
>
> **Must have:** The contract includes written translation into English from German or French. The work can be delivered remotely.
>
> **We prefer:** Framework agreements of one to four years. Buyers in justice, health or public administration. Contracts between 50,000 and 400,000 EUR.
>
> **Not for us:** On-site interpreting only. Sign language. Software localisation. Contracts that require other source languages without the option to bid for single lots.
>
> **If the notice does not say:** A missing contract value or missing certificate requirements are not a reason to reject. Mark the tender as Matched if the service fits, and name what we have to check in the documents.

## Why does the second version work better?

| Part | What it does for the verdict |
| --- | --- |
| **What we do** | Tells the AI which service counts as yours |
| **Must have** | Makes a clear reason for Unmatched |
| **We prefer** | Helps the reasoning to say how good the fit is, without rejecting other tenders |
| **Not for us** | Removes notices that contain your words but not your work |
| **If the notice does not say** | Decides borderline cases your way |

The last part is the one most people leave out. The AI reads the notice, not the attached documents. If you write "ISO 17100 must be required", a good tender can fail only because the notice does not mention the standard.

## Write your own brief

1. Open the filter, go to **AI evaluation** and press **Use a template** for a ready structure. It asks before it replaces your text.
2. Fill in your services, typical contract size, regions, certificates and the work you do not want.
3. Sort your conditions: is it a must, a preference or an exclusion? Use "must" only if you would really refuse the contract.
4. Add a sentence for missing information.
5. Replace or delete the line that starts with `TODO` if the draft came from a search.
6. Save the filter.

**Help me write this with AI** opens the assistant with a prepared request. It suggests text, and you decide what goes into the brief.

## What should I leave out?

- Advertising. "Innovative" or "best in class" gives the AI nothing to check.
- Lists of keywords. The filter's keywords already select the tenders.
- Instructions on the format of the answer. It is always a verdict with reasoning.
- Confidential information, such as minimum prices or client names. The brief is processed by AI providers. See [Your data](../account/your-data.md).

## How do I improve a brief that gives wrong verdicts?

Read the reasoning of three or four wrong results before you change anything. It shows which sentence the AI relied on.

| What you see | Likely cause | Change |
| --- | --- | --- |
| Many Matched tenders you would never bid for | An exclusion is missing | Name the unwanted work and how it appears in notices |
| Good tenders are Unmatched | A preference is written like a must | Change "only" or "must" to "we prefer" |
| Unmatched because something is "not stated" | No rule for missing information | Add what to do when the notice does not say |
| The reasoning is general and could fit any company | The brief is general | Add two or three examples of real contracts you delivered |

Change one thing at a time. The new brief applies from the next daily run. Results you already have keep their verdict.

---

**Next:** [Find the reasoning behind a verdict](why-a-tender-matched.md), or see a full brief at work in [IT services in German-speaking countries](../examples/it-services-german-speaking-countries.md).

**Sources:** [Writing the evaluation brief for a filter](https://tendernavigator.com/knowledge-base/writing-the-ai-prompt), [Limitations of AI evaluation](https://tendernavigator.com/knowledge-base/limitations-of-ai-evaluation). Checked on 23 December 2026.

[All guides](../README.md)
