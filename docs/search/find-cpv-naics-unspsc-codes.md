# How do I find public tenders by CPV, NAICS or UNSPSC code?

Click the code field in **Tender search** or in a filter, type a word from the name of the work or the first digits of a code, and pick an entry from the list. Tender Navigator then finds notices to which the buyer attached that code. You do not need to know any number by heart.

## Which code system do I need?

| System | Full name | Mostly used by | Example |
| --- | --- | --- | --- |
| CPV | Common Procurement Vocabulary | Buyers in the European Union and the United Kingdom | 72000000 IT services: consulting, software development, Internet and support |
| NAICS | North American Industry Classification System | Buyers in the United States and Canada | 541512 Computer Systems Design Services |
| UNSPSC | United Nations Standard Products and Services Code | International bodies and many buyers elsewhere | 81110000 Computer services |

Use the system your buyers use. If you sell in several regions, add codes from more than one system. One matching code from any system is enough, so a second system adds tenders.

## Find a code by name

1. Open the [public search](https://tendernavigator.com/search), which needs no account, or **Tender search** in the dashboard. Click **CPV**, **NAICS** or **UNSPSC**.
2. Type a word such as `maintenance`, or several words. Every word must appear in the name of the code. The names are in English.
3. Read the whole name, not just the first words.
4. Click the entry you want. It appears as a chip in the field. Repeat for more codes.

You can also type digits. `7999` lists the codes that start with 7999.

**Do not press Enter too early.** Enter adds the highlighted entry, which is the first one. If you type `facilities management` in the CPV field, the list starts with 48420000, a code for software packages. The services you probably mean stand further down: 79993100 Facilities management services and 79993000 Building and facilities management services.

The field accepts only codes from its list. Digits that are not in the list are refused, so check for a typing mistake or search by name.

## Should I choose a broad code or an exact one?

Start with the exact code, then add its broader category and its neighbours. In CPV, more zeros at the end usually mean a broader category:

| Code | Name |
| --- | --- |
| 50000000 | Repair and maintenance services |
| 50700000 | Repair and maintenance services of building installations |
| 50710000 | Repair and maintenance services of electrical and mechanical building installations |

A broad code also finds notices filed under the codes below it. Buyers often pick a broader or a neighbouring code for the work you do, so an exact code alone misses part of the market.

## How do I find out which codes buyers really use?

1. Search with keywords and countries only.
2. Open a few notices you would have liked to find.
3. Look at the **CPV**, **NAICS** and **UNSPSC** codes shown in each notice.
4. Codes that appear again and again belong in your search and in your filter, even if you would have chosen another one.

In a filter you can also press **Ask AI to find my codes** on the **Codes** step. Tick the suggestions that fit and press **Add selected codes**. Nothing is added until you do.

## Examples of codes by type of work

These names come from the code lists in Tender Navigator. They are starting points, not a recommendation for your company.

| Work | Codes to look at |
| --- | --- |
| Building maintenance | CPV 79993000 Building and facilities management services; 50700000 Repair and maintenance services of building installations; 90911200 Building-cleaning services; NAICS 561210 Facilities Support Services; UNSPSC 72101500 Building maintenance and repair services |
| IT services | CPV 72200000 Software programming and consultancy services; 72250000 System and support services; 72600000 Computer support and consultancy services; NAICS 541511 Custom Computer Programming Services |
| IT hardware | CPV 30200000 Computer equipment and supplies; 30213000 Personal computers; 32420000 Network equipment; UNSPSC 43210000 Computer Equipment and Accessories |
| Medical and laboratory equipment | CPV 33100000 Medical equipments; 33111000 X-ray devices; 38000000 Laboratory, optical and precision equipments (excl. glasses) |

## Why did my list get shorter after I added a code?

Because a tender must now fit your keywords and carry one of your codes. Add neighbouring codes, or remove the code from the search. [See an example with real counts](combine-search-conditions.md#one-search-changed-step-by-step).

A filter needs at least one code before you can activate it. How many codes fit into one filter is on [Plans and limits](../plans-and-billing/plans-and-limits.md#limits-of-single-features).

---

**Next:** [Save your search as a filter](../filters/save-a-search-as-a-filter.md).

**Sources:** [CPV, NAICS and UNSPSC codes in Tender Navigator](https://tendernavigator.com/knowledge-base/classification-codes), code lists in the [public tender search](https://tendernavigator.com/search). Official pages: [CPV on TED](https://ted.europa.eu/en/simap/cpv), [NAICS at the US Census Bureau](https://www.census.gov/naics/). Checked on 23 December 2026.

[All guides](../README.md)
