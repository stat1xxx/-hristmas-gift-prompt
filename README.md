# Christmas Gift Finder Prompt for Claude

One message that has Claude pick a gift for each person on your list, check the exact same product at real retailers, and show you where it's cheapest. It never buys anything for you.

When I ran it on December 4, 2026, the same 4 gifts came out to **$1,456.99 instead of $2,599.92**.

---

## How to use it

1. Open [Claude](https://claude.ai) and **turn on web search** (it needs to open live store pages).
2. Copy the **[full prompt from PROMPT.md](PROMPT.md)**, or the quick version below if you're in a hurry.
3. Replace the people, interests and budgets with your own family.
4. Send it, answer Claude's questions, and review the table it gives you.
5. Before you pay, open each link and confirm the final price yourself. Prices change every day.

---

## Full prompt

**[PROMPT.md](PROMPT.md)** is the complete version. On top of the quick one, it also:

- asks you questions first, then suggests 3 gift ideas per person (safe pick, personal pick, cheaper backup)
- locks the exact model number, so you compare the same product everywhere
- checks seller, stock, shipping cost and delivery date to your ZIP
- flags fake discounts and resellers, and steers you away from unknown sites
- looks for real extra savings: official coupons, price matching, member prices
- checks holiday shipping cutoffs, pickup options and gift receipts
- ends with a shopping plan: what to buy first, which alerts to set, what can wait

---

## Quick version

```
Goal: Find Christmas gifts for my family and get the lowest real price on each one.

Who I'm shopping for:
- Mom: loves coffee, budget around $150
- Brother: wants a PS5
- Wife: into hair & beauty, budget around $650
- Dad: grills every weekend, budget around $500

How to do it:
- Pick one gift per person. Then check the exact same product at Amazon, Walmart, Best Buy, Target, Costco and the brand's own site.
- Real retailers only. No unknown sites, no third-party resellers charging above list price.
- If something is sold out at list price, tell me and show me how to set a restock alert instead of buying from a reseller.
- If a "sale" price looks fake (same price as a few weeks ago), say so.

Done looks like: a table with person, gift, store, price, normal price, how much I save, and the link. Total at the bottom.

Never buy anything. Just show me.

Before you start, ask me up to 3 questions about anything unclear.
```

---

## Why it works

Most people type one line like *"find me cheap gifts"* and get a generic list back. This prompt gives Claude a real brief:

| Part | What it does |
|---|---|
| **Goal** | Says what you want and why |
| **Who I'm shopping for** | Gives context: people, interests, budgets |
| **How to do it** | Sets the rules: exact same product, real stores, no resellers |
| **Done looks like** | Says exactly what format you get back |
| **Never buy anything** | Keeps you in control of your money |
| **Ask me up to 3 questions** | Catches gaps before Claude starts searching |

---

## My result (December 4, 2026)

| Person | Gift | First price I saw | Best real price | Saved |
|---|---|---|---|---|
| Mom | De'Longhi Stilosa Espresso Machine | $149.95 (Amazon) | **$59.00** (Walmart) | $90.95 |
| Brother | PlayStation 5 Slim Digital | $1,299.99 (Walmart reseller) | **$599.99** (Best Buy list price, restock alert) | $700.00 |
| Wife | Dyson Airwrap i.d. | $649.99 (list price) | **$499.00** (Amazon) | $150.99 |
| Dad | Char-Broil Performance 5-Burner Gas Grill | $499.99 (list price) | **$299.00** (Walmart) | $200.99 |
| | | **$2,599.92** | **$1,456.99** | **$1,142.93** |

These were the prices when I checked. Holiday deals end and stock sells out, so your numbers will be different.

---

## Tips

- **Be specific about people.** "Dad, grills every weekend, hates gadgets" gets better picks than "Dad".
- **Add a budget** for each person so Claude doesn't suggest a $900 gift for a $100 slot.
- **Ask for alternatives:** add *"give me a cheaper backup option for each person"*.
- **Watch out for resellers.** Third-party sellers on big marketplaces often sell hot items like consoles far above list price.
- **Your card stays with you.** The prompt tells Claude to show you options only. You do the buying.

---

Made by [@0x_stat1x](https://x.com/0x_stat1x)
