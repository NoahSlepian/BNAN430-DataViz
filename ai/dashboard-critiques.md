# AI Critiques of My Explanatory Dashboards

**Tool:** Claude (Anthropic, Claude Opus 5.5) · **Date:** December 9, 2026

**What I asked:** For each piece, I gave the AI a screenshot of the published explanatory dashboard and the prompt from the assignment: *"You are reviewing a business dashboard before it goes to [decision maker's title] at [company]. They need to decide [the decision]. Using the Storytelling with Data framework (context, visual selection, clutter, focus, aesthetics and accessibility, and storytelling), critique the attached screenshot. List the five changes that would most help this person make the decision, ranked by impact, and say why each one matters. Do not change my numbers or invent data."*

**How I used it:** The AI suggests; I decide. For each piece I record one suggestion I accepted and one I rejected, with my reasons, in my portfolio outline. Every number on my dashboards comes from my own analysis.

---

## Pt. 1: Southwest Office Solutions, Tables margin recovery

**For:** VP of Merchandising · **Decision:** which one subcategory goes on a margin-recovery plan

1. **Make the title a recommendation, not an observation (storytelling).** "Tables are being discounted at a high rate while losing money!" describes a problem; it doesn't tell her what to do. Something like "Put Tables on the margin-recovery plan: they lose $55 per item at above-average discounts" gives her the decision and the evidence in one line.
2. **Give the focus color to Tables only (focus).** Copiers is the darkest, most saturated bar on the chart, so the eye goes there first, even though Copiers isn't the recommendation. Mute every bar except Tables.
3. **Fix the color legend (clutter, accessibility).** The profit legend sits far below the chart and is easy to miss; your instructor also had to work out what the color meant. Either move a compact legend next to the title, or drop the color scale and label the two or three bars that matter directly.
4. **State the audience and decision (context).** Add a subtitle such as "For: VP of Merchandising · Decision: which subcategory gets the one margin-recovery plan."
5. **Remove leftover interface clutter (clutter).** Hide the sort icons next to "Subcategory" and "Avg. Discount (%)", and tighten the empty space below the chart so the chart and its legend read as one unit.

*Also considered:* switching to a scatter plot of average discount vs. average profit by subcategory, which would show the relationship between the two directly.

---

## Pt. 2: Southwest Office Solutions, account service tiers

**For:** VP of Sales · **Decision:** which one change to make to the FY2026 account service policy: tiers, cost to serve, or discounting

1. **Commit to one recommendation in a shorter title (storytelling).** The title says the accounts "need reworking or less investment," which hedges across two options, and it contains a typo ("investement"). The VP can fund only one change, so the title should name it.
2. **Put the focus color on Inside Sales (focus).** The darkest, longest bar is Managed profit, so the eye lands on the tier that is doing fine. Mute the other tiers and give Inside Sales' negative net contribution the only strong color.
3. **Use plain-language labels (aesthetics).** "Avg. Sum of Profit," "Avg. Net Contributions" and the axis title "Value" are Tableau field names. Rename them (for example "Average profit per account" and "Average net contribution after cost to serve") and drop "Value."
4. **Label the key numbers directly (clutter).** The gradient legend asks the reader to decode color; direct labels on the Inside Sales bars (the negative net contribution) make the case without a legend.
5. **Remove the gray background bands and gridlines (clutter).** They add visual weight without adding information.

*Also considered:* simplifying to a single diverging bar chart of net contribution only, dropping profit.

---

## Pt. 3: Bear Down Bank, contactless card replacement

**For:** Director of Card Operations · **Decision:** which non-contactless cards go in this quarter's one early-replacement batch, and what it costs

1. **Make the bin labels match the title (context, accuracy).** The title says "expiring >7 months from now," but the x-axis uses 2-month groups (6, 8, 10 …), so the reader can't see where "7" falls. Label the red group as "8+ months" (or adjust the bins) and confirm the batch count.
2. **Rename the y-axis (aesthetics).** "Count of Card Details" is a default field name; "Cards" is what the director needs to read.
3. **Fix the data labels' contrast (accessibility).** Dark labels on the gray bars and small labels on the short red bars (16 and 18 months) are hard or impossible to read. Use one high-contrast label color, or label only the batch total.
4. **Add a short annotation explaining the gray bars (storytelling).** One line such as "Cards expiring within 7 months will be reissued automatically" explains why they are excluded without the director needing the Design Justification.
5. **Move the x-axis title to the bottom and remove gridlines (clutter).** "Months until expiration" sits above the chart, where it reads like a subtitle.

*Also considered:* removing the gray (0–6 month) bars entirely so only the recommended batch is shown.

---

## Pt. 4: Bear Down Bank, Wildcat Rewards pilot

**For:** VP of Card Growth · **Decision:** which customer group gets the Wildcat Rewards Card pilot mailing, and how many qualify

1. **Make the title's claim match the chart (storytelling, accuracy).** The title says Texas has "the highest qualifying rate of any state," but the chart shows only 16 states. If other states are excluded, the claim isn't supported. Say how the states were chosen (for example "among our largest markets") or show them all.
2. **Mute the comparison bars (focus).** The other 15 bars are a heavy dark gray that competes with Texas. A light gray lets the red Texas bar carry the message.
3. **State the audience and decision (context).** Add a subtitle naming the VP of Card Growth and the pilot decision, and keep the 670 FICO cutoff visible so it's clear which rule the rates use.
4. **Clean up the axis (clutter, aesthetics).** The y-axis title includes a sort icon and reads like a field name; with percentage labels on every bar, the axis can be removed entirely.
5. **Show the eligible count alongside the rate (context).** The title mentions 68 eligible customers, but the chart only shows rates. A label like "43% · 68 customers" on the Texas bar connects the two numbers.

*Also considered:* replacing the bar chart with a filled map of qualifying rate by state.
