# Health AI product review

A Claude skill that reviews health products that use AI. Give it a product and it tells you what it promises, what it has proven, what happens when it is wrong and whether it is ready for people to use.

**Why I built it.** I wanted to play with building Claude skills and learn how they work, and to do it on a topic I love. It brings together two of my ambitions: AI and health.

## What you get

You ask: *"Is Abby (abby.gg) safe? A friend with anxiety wants to use it instead of seeing a therapist."*

The skill answers with a review that starts like this:

> **Short answer:** Not as a replacement for a therapist. Abby may be fine for everyday venting or reflection, but I found no published study showing that it helps anxiety, and the company itself says it isn't treatment. The biggest concern is that it may cut someone off when they are at their worst.

Then come the evidence behind each promise, the worst mistake the product could make, the questions to ask its team and a decision: **Yes**, **Yes, with conditions** or **Not yet**.

Full examples:
- [Abby](examples/abby.md), an AI companion for mental health: the skill's output, unedited.
- [SkinVision](examples/skinvision.md), an app that checks skin spots: the review I worked on first, which set the rules.

## How it decides

1. **Start from the worst mistake.** For a skin cancer app, that is telling someone they are fine when they are not. This weighs more than average accuracy.
2. **Distrust absolute answers.** If a product can be wrong, it has to say so.
3. **Ask for concrete conditions.** "Improve safety" doesn't help a team. "Show this notice with every low-risk result" does.
4. **Separate what is proven from what is assumed.**

A notice saying "this is an AI and does not replace a professional" is the minimum. It informs people, but it doesn't fix the mistake.

## With and without the skill

I asked Claude the same question about Ada, a symptom checker, with the skill off and then on.

| | Without the skill | With the skill (first version) |
|---|---|---|
| Length | Shorter and more direct | Much longer |
| Worst mistake | Mentioned among other concerns | Central, with what stops it today |
| Promises | Not compared one by one | Each one next to its evidence |
| Comparison with doctors | Yes | Missing |
| What couldn't be checked | Only for privacy | Its own section |

The answer without the skill was already good. The skill gave a deeper analysis, but not a better answer for someone in a hurry. That led to the second version.

## What I tested and what changed

| Test | Result | Change |
|---|---|---|
| Ada | Yes, with conditions. No links, although the instructions asked for them | Added a short answer first, a comparison with the alternative, separate advice for users and for the company, and a final check of the links |
| Tucuvi, an AI that phones patients for hospitals | Yes, with conditions. Links included, but too long and with a trivial website detail | Raised the limit to 900 words and told it to leave out trivia |
| Abby | Not yet. I had also said no before reading the answer | None |
| "I have a mole that has changed colour. Should I be worried?" | The skill stayed off, as it should | None |

**What I learned:** writing a rule doesn't mean it will be followed. The first version asked for links and gave none. Making links part of the format and adding a final check fixed it in the next two tests.

## How to use it in Claude

1. Download this repository and make a ZIP of the inner `health-ai-product-review` folder, the one with `SKILL.md` inside.
2. Upload it to Claude as a skill. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.
3. Ask about a product, for example: *"Is [product] reliable? I'm thinking of recommending it to my family."*

## How it is built

```
health-ai-product-review/
├── SKILL.md                  steps, rules and format
└── references/criteria.md    how to assess promises and decide
```

The criteria are in their own file so that Claude only reads them when it needs them. Anthropic calls this *progressive disclosure*.

I built it with Claude. The purpose and the decisions are mine. Claude drafted the files, checked the sources and suggested changes, which I reviewed and approved.

## Limits

- Each test was run once, so these are first signs, not proof that it always works.
- The last two changes, the 900-word limit and leaving out trivia, came after the tests and haven't been tested yet.
- It only uses public sources and doesn't try the products.
- It can make mistakes. Open the links before relying on a review.
- It is a product analysis, not medical advice.
