# Day 28 — Build, Buy or Partner

> **Today's one idea:** Own what sets you apart and rent what doesn't.
> **Reading time:** ~60 min · **Prereqs:** Day 11, Day 27
> **Primary source for today:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 12, "Accumulating Power"
> **Before you start:** Without looking, name the five tests for a data moat, and say what Harbour's strongest advantage turned out to be.

## The hook (2–4 min)

A small restaurant is famous for one thing: its sauce. People cross the city for it.

The owner makes the sauce herself, at five in the morning, with the door shut. She rents the building. She buys the bread from a bakery that's better at bread than she'll ever be. The tables came from a shop that was closing.

One day her nephew, who's good with his hands, offers to build a bread oven. "We'd save 30p a loaf!" She thinks about it. He'd be building until spring. Then somebody would have to get up at three. And nobody has ever crossed the city for the bread.

A month later, a supplier offers to make the sauce in bulk. It's cheaper, and nearly as good. She doesn't even open the envelope.

She's never heard of "core competence", and she has a better sourcing strategy than most companies.

## Building the intuition (15 min)

The question "Should Harbour build or buy its AI assessment?" has no good answer, because "the assessment" isn't one thing. Take it apart:

| Part | Would customers notice if ours were special? | Can we buy a good one? | So… |
| --- | --- | --- | --- |
| Language and speech models | No | Yes, several | **Rent** |
| Identity check | No | Yes | **Buy** |
| Role-play engine (runs the conversation) | A little | Partly; young market | **?** |
| Food-safety scenarios | Yes | No | **Own** |
| Scoring standard, agreed with auditors | **Yes. It's the sauce** | No | **Own** |
| Hard cases that test the scoring | Not directly, but auditors would | No | **Own** |

Five of the six are easy. The arguments will all be about the middle one, so do the sums there. Three options (£000):

| | One-off | Fixed, each year | Each assessment |
| --- | --- | --- | --- |
| **Build** it ourselves | 300 | 220 | 40p |
| **Buy** a finished product | 40 | 30 | £2.50 |
| **Partner:** adapt a supplier's platform | 120 | 90 | £1.20 |

Plan for 60,000 assessments in year 1, 120,000 in year 2 and 240,000 in year 3. Over the three years:

| | Total |
| --- | --- |
| Build | £1,128,000 |
| Buy | £1,180,000 |
| **Partner** | **£894,000** |

Partner looks best. But now ask what happens at a steady volume, with the one-off cost spread over three years:

| Assessments a year | Build | Partner | Buy |
| --- | --- | --- | --- |
| 60,000 | £344,000 | £202,000 | **£193,000** |
| 120,000 | £368,000 | **£274,000** | £343,000 |
| 240,000 | **£416,000** | £418,000 | £643,000 |

Each option wins somewhere. Below about **67,000** a year, buy. From there to about **238,000**, partner. Above that, build. So the question was never "Which is best?" It was "**How much will we need, and how sure are we?**"

At 60,000 in year 1 with a hoped-for 240,000 in year 3, Harbour should start with the partner, *and arrange things so that it can leave.*

## The formal picture (20 min)

### Step 1: sort the parts

```mermaid
quadrantChart
    title Which parts should we own?
    x-axis "Hard to buy well" --> "Easy to buy well"
    y-axis "Customers don't care" --> "Sets us apart"
    quadrant-1 "Own for now, watch closely"
    quadrant-2 "Own and invest"
    quadrant-3 "Partner, or do without"
    quadrant-4 "Buy or rent"
    "Scoring standard": [0.12, 0.92]
    "Scenarios": [0.25, 0.78]
    "Test cases": [0.3, 0.64]
    "Role-play engine": [0.42, 0.4]
    "Identity check": [0.85, 0.14]
    "Language model": [0.92, 0.26]
```

The top right is the interesting corner. If something that sets you apart becomes easy to buy, it won't set you apart for long. Harbour's courses used to be there.

### Step 2: compare on full cost

Day 11 applies in full, and to all three options. For *buy*, people forget integration, security review, staff training and the internal person who manages the supplier. For *build*, they forget everything after launch. If somebody shows you a build cost next to a licence fee, ask for the other half of each.

The volume at which two options cost the same is:

```math
V = \frac{F_2 - F_1}{u_1 - u_2}
```

Here $F$ is an option's yearly fixed cost, including its share of the one-off cost, $u$ is its cost for each use, and option 1 is the one with the lower fixed cost.

```python
OPTIONS = {"build": (300, 220, 0.40), "partner": (120, 90, 1.20), "buy": (40, 30, 2.50)}
YEARS = 3


def fixed(name: str) -> float:
    one_off, yearly, _ = OPTIONS[name]
    return one_off / YEARS + yearly


def switch_volume(low_fixed: str, high_fixed: str) -> float:
    gap = fixed(high_fixed) - fixed(low_fixed)
    return gap / (OPTIONS[low_fixed][2] - OPTIONS[high_fixed][2])


print(f"Buy to partner: {switch_volume('buy', 'partner'):.0f} thousand a year")
print(f"Partner to build: {switch_volume('partner', 'build'):.0f} thousand a year")

plan = (60, 120, 240)
for name, (one_off, yearly, unit) in OPTIONS.items():
    print(f"{name:8}{one_off + sum(yearly + unit * v for v in plan):6.0f}")
```

### Step 3: price what isn't on the invoice

**Time.** Suppose build takes 10 months longer than partnering, and the assessment would bring in £30,000 a month. That's £300,000 of delay (Day 19), which costs more than any difference in the table.

**Dependence.** If the partner raises its price per use by 50%, to £1.80, the three-year total rises from £894,000 to £1,146,000, and building would have been cheaper after all. The whole advantage of partnering depends on one line of a contract.

**Learning.** Whoever builds it learns how it works. If you'll need that skill in several products, building may be worth more than the sum shows. If you won't, it's an expensive hobby.

**Attention.** Your best engineers can do one thing at a time. If they're building a role-play engine, they aren't improving the scoring. **The real cost of building the bread oven is the sauce.**

### Step 4: own the joins

You can rent almost anything safely if you own the places where it connects:

| Own this | So that |
| --- | --- |
| **The interface** between your product and theirs | You can replace them without rewriting everything |
| **Your test cases** | You can tell in days if another supplier is good enough |
| **Your data and corrections,** in a format you can take away | You leave with what you learned |
| **The customer relationship** | They can't go round you |
| **The final decision** | Your standard passes or fails people, not theirs |

Then ask for four things in the contract while you still have the power to: a **price limit** for renewals, **notice** before the model changes, **no training on your data** without permission, and **help with leaving**. All four are easy to get before signing, and nearly impossible afterwards.

A useful drill is to ask once a year, "If they closed tomorrow, how long until we're running again?" If nobody knows, find out before you need to.

## Where it breaks / what it is not (5 min)

**"AI is strategic, so we must build it."** AI may be strategic in the way electricity was. Few factories built power stations. What was strategic was the layout.

**"Buying is always faster."** The demo is. Then come procurement, security, integration and the 20% it can't do, which turns out to be the 20% you needed.

**"Our engineers could build that in a month."** They probably could build the first version. They'd be looking after it for five years.

**"We'll avoid lock-in by supporting every supplier."** Then you pay for all of them and can use only what they have in common. Aim to be able to *move in a reasonable time*, not to be free of everyone.

**"Partner is the safe middle."** It can combine the worst of both, with somebody else's roadmap and your own maintenance. A partnership works when each side brings something that the other can't easily get, and both would be sorry if it ended.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Are we building our own AI?" | "Yes, it's core." | "We're building the part that customers and auditors come to us for: the standard, the scenarios and the test cases. We're renting the models and adapting a partner's conversation engine. It gets us to market about 10 months sooner." |
| **CFO:** "The licence looks expensive at £1.20 each." | "It's the market rate." | "It is, above about 238,000 a year. We plan 60,000 this year. Building now would cost £142,000 a year more. I've negotiated a price limit, and I'll review the decision when we pass 150,000." |
| **CTO:** "My team could do this better." | "Trust the process." | "I think they could. What would they stop doing? If it's the scoring, that's our advantage. I'd like them to own the interface and the tests, so that we could replace this supplier within three months." |
| **Board:** "What if the supplier's bought by a competitor?" | "That's unlikely." | "We own our data, tests and interface, and the contract gives us 12 months of service after any change of owner. We estimate 10 weeks to move. We'll rehearse part of it in the autumn." |

(£142,000 is £344,000 less £202,000, from the table above.)

**Three harder trade-offs**

1. **When rented things become your weakness.** Renting is right until the supplier's roadmap and yours diverge, or until so much of your value passes through them that they can name their price. Set a *trigger* now: a volume, a price or a failure that reopens the question. Without one, the decision never gets reviewed until it's an emergency.
2. **What you no longer know how to do.** If everything's bought, will anyone in your company be able to judge the next supplier? Keep enough skill to test, to ask hard questions and to leave. That's a small team, and it's the last one to cut.
3. **The engineers' morale.** Good engineers want to build. Telling them to integrate can cost you two of them. Be honest about the reasons, and give them the hard, unusual work that you *do* own. If your company has none, you'll lose them anyway, and you may have a strategy problem.

**Your own bias.** You're an architect. You'll see how it could be built, and it'll look beautiful. That's useful to know about yourself. Before arguing for "build", write the strongest case for "buy" and show it to someone who enjoys disagreeing with you.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Why does "build or buy the assessment?" have no good answer? Then name the four things to own at the joins that you remember, and say what the restaurant owner's bread oven would really have cost.

<details>
<summary>Hint</summary>

Is it one thing or six? And what would she be too tired to make?
</details>

<details>
<summary>Worked solution</summary>

Because it's several parts with different answers: rent the models, buy the identity check, own the scoring, scenarios and tests, and do the sums only for the engine. Own the interface, your test cases, your data and corrections, the customer relationship and the final decision (any four). The oven would have cost her the attention that goes into the sauce. If you answered only in pounds, look at Step 3 again.
</details>

**Exercise 2: Direct application.** Take an AI product you know and split it into five to eight parts. For each, answer the two questions: does it set us apart, and can we buy a good one? Mark it *own*, *partner* or *rent*. Then compare with what your company actually does now. Where are you baking bread?

<details>
<summary>Hint</summary>

Include the unglamorous parts: evaluation, monitoring, user access, prompts, logging.
</details>

<details>
<summary>Worked solution</summary>

An example, for an invented firm that summarises legal documents:

| Part | Sets us apart? | Can we buy it? | Should be | Today |
| --- | --- | --- | --- | --- |
| Language model | No | Yes | Rent | Rent |
| Reading scanned pages | No | Yes | Buy | **Built, 2 engineers** |
| Clause library by country | Yes | No | Own | Own |
| Evaluation set judged by lawyers | Yes | No | Own | **Doesn't exist** |
| Monitoring | No | Yes | Buy | **Built** |
| Word add-in | A little | Partly | Partner | Own |

The pattern is typical: engineers are looking after things that could be bought, and the thing that should be owned doesn't exist. The recommendation writes itself: "Buy document reading and monitoring, and move those people to the lawyers' evaluation set."

If everything you listed came out as "own", ask a colleague from sales to do the second column.
</details>

**Exercise 3: Stretch.** Harbour's partner offers a deal: 50% off the price for three years, if Harbour gives it the right to use the anonymised assessments to improve its product for all of its customers. The saving is about £250,000 over the plan. What do you do?

<details>
<summary>Hint</summary>

What did yesterday's five tests say about those assessments? And whose are they?
</details>

<details>
<summary>Worked solution</summary>

Check the sum: 420,000 assessments × 60p = **£252,000**. It's real money, and it's an offer to buy the shoebox.

First, **rights.** The assessments may belong to customers. Harbour may have no right to grant this. Anonymising helps and may not be enough.

Second, **strategy.** Yesterday we estimated £14,400 to copy the *current* lead, so you might think that £250,000 is generous. But the partner would get a growing supply of judged cases, with outcomes, and could sell a similar assessment to every rival. You'd be paid once to remove an advantage that you're trying to build.

What isn't at risk is the auditors' acceptance, so don't treat it as the end of the world either.

A good counter-offer: "You can use the conversations to improve speech recognition and flow. The scores, reasons and outcomes stay ours. For that, 20% off." It separates what helps them from what sets you apart. If they refuse and say it's all or nothing, you've learned what they wanted.
</details>

**Exercise 4: Spaced callback (Days 23 and 14).** (a) The partner proposes changing from £1.20 per assessment to £15,000 a month for unlimited use. At what yearly volume does that become better for you, and who then carries the usage risk? (b) The Head of Sales says, "Customers need us to have our own AI model." Which of Day 14's trays is that in, and what do you ask?

<details>
<summary>Hint</summary>

(a) £180,000 a year ÷ £1.20. (b) Is it an outcome, a problem or a solution?
</details>

<details>
<summary>Worked solution</summary>

(a) £180,000 ÷ £1.20 = **150,000 a year**, if the £90,000 yearly fee stays the same. Below that, you'd pay for use you don't have. Under the flat fee, the *partner* carries the usage risk, and will protect itself with a fair-use clause, so read it. On the plan, year 1 (60,000) and year 2 (120,000) favour paying per use, and year 3 (240,000) the flat fee. Ask for the option to switch once you pass 150,000.

(b) It's a **solution** wearing the word "need". Ask: "Which customer said that, and what were they worried about?" The likely problems are where data goes, whether the product depends on a famous supplier, or what happens if prices rise. Each has a cheaper answer: a data agreement, the joins you own, a price limit. It's also possible that a rival has been saying "We have our own model" in sales meetings. Then the problem is positioning (Day 24), and still not a model.
</details>

**Transfer — apply it (all levels):**

> *"People choose us because of ______. We should own that. We're currently spending ______ (people or money) on ______, which no customer would miss if we bought it. I'd reopen the decision if ______."*

## Connect it back

Harbour has a direction, a redesigned process, an honest view of its advantages, and a plan for what to own. It has also collected at least four things to do at once, each of them uncertain. Some will fail. That's not pessimism; it's arithmetic. So the next skill isn't choosing the winner. It's funding several, and knowing how to let go of the ones that aren't.

**The question you can now answer:** when a talented team says "We could build that ourselves", what's the first thing you ask?

## Suggested readings for today

**Required if you have 15 extra minutes:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 12, "Accumulating Power". *Read it with a question in mind: in your product, which supplier is gaining power as you grow?*

**If you want the deep version:** Sculley et al., ["Hidden Technical Debt in Machine Learning Systems"](https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) (NeurIPS, 2015). *You met it on Day 11. Read it again as the case against building something you could rent.*

---

## Navigation

← **Previous:** [Day 27 — Is Your Data Really a Moat?](./day-27-is-your-data-a-moat.md)  
→ **Next:** [Day 29 — A Portfolio With Exits](./day-29-portfolio-with-exits.md)
