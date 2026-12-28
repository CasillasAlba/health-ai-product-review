---
name: health-ai-product-review
description: Reviews health products that use AI and explains in plain language what they offer, what evidence supports their claims, their risks and the conditions they should meet. Use when the user shares a health app, tool or service that uses AI and asks what it does, whether it is reliable or safe, what its risks are, or wants context before using, recommending or working on it. Not for diagnosing symptoms or giving personal medical advice.
---

# Health AI product review

Review one product from public sources, with a product manager's eye. The result is a product analysis, not medical advice.

## Steps

1. **Identify the product.** If the name or link is missing or could mean several products, ask.
2. **Read what the company says:** its website and, if they exist, its instructions for use. Note the exact promises.
3. **Look for evidence outside the company:** published studies, health technology assessments, regulators. Check who paid for each study and who took part. Keep the link to every page you use.
4. **Find the worst mistake** the product could make, who would suffer it and what stops it today.
5. **Compare it with the alternative:** a health professional, or what people do today without the product. Look for studies that measure both. If there are none, say so.
6. **Read [references/criteria.md](references/criteria.md)** and use it to assess each promise and reach a decision.
7. **Write the review** with the format below.
8. **Check the links before answering.** Every figure and every fact about the product needs a link next to it. Add the missing ones, or remove the fact.

## Rules

- **Start from the worst mistake.** It weighs more than the average accuracy.
- **Distrust absolute answers.** If the product can be wrong, it has to say so.
- **Make conditions concrete.** A team should be able to build them. "Improve safety" is not a condition; "show this notice with every low-risk result" is.
- **Separate what is proven from what is assumed.** Mark assumptions and say how to test them.
- **Get to the point.** Answer the user's question first, in three sentences at most. Keep the whole review under 900 words.
- **Link sources as Markdown links next to the fact:** `[2024 study](https://...)`. If something can't be found, write "I couldn't find it". Never fill the gap with a guess.
- **Leave out trivia.** A typo or a small inconsistency on the website only matters if it would change the decision.
- If the user describes their own symptoms, don't assess them. Suggest that they see a health professional.

## Format

Write in English unless the user asks for another language. Use short sentences and explain any technical term.

```markdown
# [Product]: product review

[Date]. Based on public sources. This is a product analysis, not medical advice.

**Short answer:** [answer to the user's question, with the decision and the main reason]

## 1. What problem it solves, and for whom
## 2. Faster, or something new?
## 3. What it promises and what it has shown
| Promise | What I found, with links | Assessment |
[Then one or two sentences: how it compares with the alternative]
## 4. What happens when it is wrong
## 5. What I would validate and ask
[Up to five questions]
## 6. Decision
[Yes / Yes, with conditions / Not yet, and why]
### If you use it
[Up to four tips for the user]
### What the product should change
[Up to three concrete changes for the company]
## Limits of this review
```
