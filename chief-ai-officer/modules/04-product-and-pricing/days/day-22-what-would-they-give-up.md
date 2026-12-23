# Day 22 — What Would They Give Up?

> **Today's one idea:** Willingness to pay should shape the product before it's built.
> **Reading time:** ~60 min · **Prereqs:** Day 13, Day 16
> **Primary source for today:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 4, on having the willingness-to-pay talk early
> **Before you start:** Without looking, name the three gates every AI error passes through, and say why "check everything" failed.

## The hook (2–4 min)

At a car-boot sale, a man is selling an old lamp. "How much?" you ask. "What would you give me for it?" he says.

You feel a small jolt. A moment ago you were admiring the lamp. Now you're thinking about your money, your sitting room, and whether you like it £5 or £25. **The question about price made you find out what you want.**

Companies avoid that jolt. They ask customers whether they like the product, build it for a year, and mention the price at the end. That's when the customer thinks properly for the first time, and by then it's too late to change the lamp.

## Building the intuition (10–15 min)

An invented company is planning an AI tool for care homes. It turns spoken notes at the end of a shift into a written handover. Managers love the idea.

The team asks 100 homes a structured question: "At this price per month, would you buy it?"

| Monthly price | Homes that say yes |
| --- | --- |
| £100 | 60 |
| £200 | 45 |
| £300 | 30 |
| £400 | 15 |

Serving a home costs £40 a month. What should the price be?

The sales team says £100, for the most customers. The finance team multiplies price by homes and finds a tie: £200 and £300 both bring in £9,000. Now take off the cost of serving them:

| Price | Homes | Revenue | Contribution |
| --- | --- | --- | --- |
| £100 | 60 | £6,000 | £3,600 |
| £200 | 45 | £9,000 | £7,200 |
| **£300** | **30** | **£9,000** | **£7,800** |
| £400 | 15 | £6,000 | £5,400 |

£300 wins, because each extra customer has a meter attached. In software with almost no cost to serve, £200 and £300 would be equal. **With AI, the cost per customer pushes the best price up.**

Now something more interesting. Split the same answers by the size of the home:

| Price | 60 small homes | 40 large homes |
| --- | --- | --- |
| £100 | 30 | 30 |
| £200 | 16 | 29 |
| £300 | 5 | 25 |
| £400 | 1 | 14 |

There was never one market. There were two. Large homes barely notice the difference between £100 and £300. Small homes drop away quickly: nearly half are gone at £200, and most at £300.

Charge small homes £200 and large ones £300, and contribution becomes £2,560 + £6,500 = **£9,060**, which is 16% more than the best single price.

And here's the part that affects the *product*. Ask the large homes why it's worth £300. They say, "Because we run three sites and I can't be at every handover." So multi-site reporting is what large homes are paying for. Small homes don't need it. You've just learned what to build, for whom, and what to leave out, **from a conversation about price.**

## The formal picture (20 min)

**Willingness to pay (WTP)** is the most a customer would give up to have something. It's bounded above by the value they'd gain (Day 16), and it's usually much less, because of risk, effort, alternatives and habit.

### Five ways to learn it, weakest to strongest

| Method | What you ask or do | Strength |
| --- | --- | --- |
| **1. Direct opinion** | "Would you pay for this?" | Worthless: rung 0 |
| **2. A range** | "What price would be acceptable? Expensive? So expensive that you'd refuse?" | Fair: finds the zone |
| **3. Likelihood at a price** | "At £300, how likely are you to buy, from 1 to 5?" | Fair, if you count only the 5s and some of the 4s |
| **4. A trade-off** | "A at £200 without reporting, or B at £300 with it?" | Good: reveals what matters |
| **5. A real offer** | "Here's the order form. £300 a month, starting in June." | Best: a commitment |

Two rules apply to all of them:

- **Talk about value first.** "You told me missed handovers cost you two agency shifts a month, about £500. If we halved that…" Now £300 has something to stand against.
- **Discount what people say.** Stated interest always beats real purchases. By how much, you'll learn only by comparing your own survey with your own sales. Until then, assume that far fewer will buy, and check that the plan survives it.

### Anchors: what they'd give up *instead*

Nobody judges a price alone. They compare it with something. You should choose the comparison:

| If they compare it with… | They expect to pay… |
| --- | --- |
| Another app | £10 to £30 a user |
| Two agency shifts | Around £500 a month |
| A part-time administrator | £1,200 a month |
| Doing nothing | Nothing |

The last is your real competitor. "What happens if you don't buy anything?" is the most revealing pricing question there is.

### Price decides what goes in

Sort each feature by what it does to the sale:

| Kind | Effect | Here | What to do |
| --- | --- | --- | --- |
| **Leader** | People buy because of it | Reliable handover notes | Build first, and put it in every version |
| **Filler** | Nice, but adds little | Choice of voice | Include cheaply, or skip |
| **Killer** | *Lowers* what some people will pay | Compulsory video recording | Leave out, or sell separately |

Killers surprise technical teams. To an engineer, an extra feature is at worst neutral. To a care-home manager, "It also records video" means a privacy argument with every family, and she walks away from the whole product.

### If your customers are colleagues

Much CAIO work serves internal users who never see a price. They still pay: with staff time, budget, changes to how they work, and political risk. So ask for a **commitment in their currency**:

- "Will you take £3,000 a month out of your agency budget if this works?"
- "Will you give me two of your best people for six weeks?"
- "Will you switch off the old process on 1 June?"

A director who says "We'd love it" and refuses all three has told you their willingness to pay. It's zero.

```python
PRICES = (100, 200, 300, 400)
SMALL = (30, 16, 5, 1)
LARGE = (30, 29, 25, 14)


def best(buyers: tuple[int, ...], cost: float) -> tuple[float, int]:
    return max(((p - cost) * n, p) for p, n in zip(PRICES, buyers))


everyone = tuple(s + l for s, l in zip(SMALL, LARGE))
one_price, price = best(everyone, cost=40)
small, small_price = best(SMALL, cost=40)
large, large_price = best(LARGE, cost=40)
print(f"One price: {price}, contribution {one_price:,.0f}")
print(f"Two prices: {small_price} and {large_price}, contribution {small + large:,.0f}")
```

## Where it breaks / what it is not (5 min)

**"We can't discuss price until we know what it costs."** Cost tells you whether to bother. It doesn't tell you what it's worth. If the price they'd accept is below your cost, you want to find out *before* spending the money.

**"Talking about price will scare them off."** It ends some conversations. Those people were never going to buy, and now you know in week 2 and not in month 12.

**"We'll start low and raise it later."** Raising a price on existing customers is far harder than lowering it for new ones. A low launch price also tells people what kind of product it is. If you must start low, call it a launch offer with an end date.

**"Everyone said yes at £300!"** Then you're probably too cheap, or they're being polite. If nobody hesitates, go higher with the next five.

**"Different prices for different customers is unfair."** It can be. It's normal when the difference rests on something real, such as size, features or support, that customers can see and choose. It's unwise when it depends on secrecy, and it may be unlawful if it turns on a protected characteristic.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "What should we charge?" | "Competitors charge £150." | "£300 for multi-site homes and £200 for single sites. Large homes compare us with agency shifts costing £500, and 25 out of 40 accepted £300. I'd like to confirm it with ten signed orders before launch." |
| **CFO:** "Why not go for volume?" | "We could consider it." | "At £100 we'd win twice as many homes and make half the contribution, because each costs us £40 to serve. We'd also need to support 60 and not 30." |
| **Sales director:** "I could close more at £200." | "Please hold the line." | "For small homes, yes, that's the price. For large ones, 29 would buy at £200 and 25 at £300. We'd give up about £1,900 a month to win four more. What's making the four hesitate?" |
| **Board:** "Should we give it away to win the market?" | "Growth first, revenue later." | "Every free user costs us £40 a month, so 1,000 homes would cost £480,000 a year. I'd do it only if usage created something rivals couldn't copy, and I can't show that yet." |

**Three harder trade-offs**

1. **The most money now, or more customers?** The price that earns most today may leave room for a rival underneath. If each new customer improves the product, or raises the cost of switching, a lower price can be right. But that's a claim to prove (Day 27), not an excuse.
2. **Charging for AI, or folding it in?** Selling the AI separately shows you what it's worth, and lets customers refuse. Including it in the main product raises usage and hides the cost. One way to decide: sell it separately until you know who values it, then bundle it for them.
3. **The customer who'd pay most may not be the one you want.** A large home might pay £600 for a special version. Then you're a consultancy. Price for the customer you want a hundred of.

**Killing a product early.** The best use of a pricing conversation may be to stop something. Suppose you talk to 15 customers about value, and none would accept a price that covers the cost. You've spent two weeks and saved a year. Report it exactly like that. It's among the most valuable things a product leader does, and it seldom appears on anyone's CV.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Why did £300 beat £200 when both brought in the same revenue? And what did the price conversation reveal about the product?

<details>
<summary>Hint</summary>

Thirty homes against 45: what does each extra one cost?
</details>

<details>
<summary>Worked solution</summary>

Both bring in £9,000, but at £200 you serve 45 homes and at £300 only 30. Each costs £40, so £300 keeps £600 more. The conversation showed that there were two markets, and that large homes were paying for oversight of several sites. That's a feature to build for them and leave out for small homes. Willingness to pay shaped the product before it existed.
</details>

**Exercise 2: Direct application.** A reminder service is offered to 100 dental clinics. At £75 a month, 50 would buy; at £150, 38; at £250, 18. (a) Find the best price if serving a clinic costs £30. (b) And if it costs £90, because calls use an expensive voice model. (c) Prepare the opening two sentences of a price conversation with a clinic that loses £3,400 a month to empty slots. If you can, have this conversation this week about your own product.

<details>
<summary>Hint</summary>

Contribution = (price − cost) × buyers. For (c), start with their number and not yours.
</details>

<details>
<summary>Worked solution</summary>

| Price | Buyers | (a) Cost £30 | (b) Cost £90 |
| --- | --- | --- | --- |
| £75 | 50 | £2,250 | −£750 |
| £150 | 38 | **£4,560** | £2,280 |
| £250 | 18 | £3,960 | **£2,880** |

(a) **£150.** (b) **£250.** A more expensive model changed the best price *and* the type of clinic you'd be selling to. An architecture decision has chosen your market. (In (b), also ask whether a cheaper voice model would do. £150 at £30 beats everything in the last column.)

(c) *"You told me that empty slots cost you about £3,400 a month, and in our test, reminder calls cut no-shows by roughly a third. If we saved you £1,100 a month, what price would feel reasonable, and at what price would you say 'not worth it'?"* Then stop talking.
</details>

**Exercise 3: Stretch.** You run AI inside a hospital group. The head of surgery "really wants" an AI scheduling assistant that would cost your team £150,000. No money will change hands. How do you find out what it's worth to them, and what would make you decline?

<details>
<summary>Hint</summary>

What could they give up that would hurt a little?
</details>

<details>
<summary>Worked solution</summary>

Use the anchors. "What do you do about scheduling now, and what does it cost?" Perhaps two coordinators and £20,000 a month of cancelled operating time. Then ask for commitments in their currency:

- **Money:** "Will you put a cut in cancelled sessions into your budget for next year?"
- **People:** "Will a senior surgeon spend three hours a week on it for two months?"
- **Change:** "Will all theatres use it from September, with the old spreadsheet closed?"

If they agree to two or more, the demand is real. If each answer is "Let's see how it goes", decline, or offer something small: "Then let's spend £5,000 finding out why sessions are cancelled."

Do it without bad feeling: "I've got three departments asking, and I'll go first where there's most commitment." You haven't refused. You've introduced a price.
</details>

**Exercise 4: Spaced callback (Day 8).** Two pricing mistakes are possible for large care homes: charging £200 when £300 was right, or £400 when £300 was right. (a) What does each cost in monthly contribution? (b) Which mistake is easier to notice, and which is easier to correct? (c) What does that suggest about your first price?

<details>
<summary>Hint</summary>

Different errors have different costs, *and* different chances of being detected.
</details>

<details>
<summary>Worked solution</summary>

(a) At £300: 25 × £260 = £6,500. At £200: 29 × £160 = £4,640, so it costs you **£1,860**. At £400: 14 × £360 = £5,040, costing **£1,460**. They're about the same size.

(b) Too high is **loud**: customers refuse, and sales complains the same week. Too low is **silent**: everyone's happy and nobody mentions it. As with yesterday's design A, the error you can't see runs on. Too high is also easier to correct, because everybody accepts a price cut.

(c) If you're unsure, start a little high, watch closely, and come down if you must. Beware of drawing conclusions from three refusals, though: check whether the price was the reason, or the reason people give when they're being polite.
</details>

**Transfer — apply it (all levels):**

> For a product you work on: *"Without it, they'd ______, which costs them about ______. I believe they'd pay ______, because someone has already ______."* If the last blank is "said so", your next conversation should include an order form.

## Connect it back

Yesterday the product became safe to rely on. Today you found out what it's worth to someone, and saw that the answer shapes what you build. But "£300 a month" hides a choice. Per home? Per user? Per handover? Remember the runner at the lemonade stand, whose £10 covered all she could drink. Tomorrow she comes back.

**The question you can now answer:** why should the first conversation about price take place before there's anything to sell?

## Suggested readings for today

**Required if you have 15 extra minutes:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 4, on having the willingness-to-pay talk early. *It makes the case that you can't prioritise features without knowing what people would pay for them. Chapter numbers may differ between editions.*

**If you want the deep version:** the same book, Chapters 5 and 6, on segmentation and on packaging. *They develop the two-market discovery and the leader, filler and killer sorting that you met today.*

---

## Navigation

← **Previous:** [Day 21 — Designing for the Wrong Answer](./day-21-designing-for-the-wrong-answer.md)  
→ **Next:** [Day 23 — Who Pays for the Heavy User?](./day-23-who-pays-for-the-heavy-user.md)
