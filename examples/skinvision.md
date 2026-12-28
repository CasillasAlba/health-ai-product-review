# SkinVision: product review

27 December 2026. Written before the skill existed, working with Claude from public sources. My decisions here became the skill's rules. This is a product analysis, not medical advice.

## 1. What problem it solves, and for whom

Someone notices an odd spot on their skin and doesn't know whether to see a doctor. They take a photo with their phone, and the app tells them whether the risk is high or low.

It is for adults with no medical training. [The instructions for use][ifu] say it does not diagnose: it suggests whether to see a doctor or keep monitoring.

## 2. Faster, or something new?

**Something new.** Without the app, the alternative at home is to look at the spot and guess. It doesn't speed up the doctor's work; it adds a step before reaching the doctor.

## 3. What it promises and what it has shown

| Promise ([website][web]) | What I found | Assessment |
|---|---|---|
| It is clinically validated | There are studies. In [the main one][study], it caught 87% of malignant or premalignant lesions and correctly cleared 70% of benign ones | True, with limits |
| Accurate detection | It would miss about 13 of every 100 malignant or premalignant lesions. In that study it rated 3 of 12 melanomas as low risk, too few cases to give a reliable percentage | Overstated |
| You just take a photo | In the study, trained researchers took the photos, in clinics, with two phone models | Not shown at home |
| A panel of dermatologists provides oversight | The website says they "may" review a photo when extra certainty is needed. I couldn't find when that happens | Unclear |

**Who says so:** SkinVision funded the main study, and two of the authors hold shares in the company. The paper says the company had no part in the design or the analysis.

**What is missing, according to [NICE][nice]:** no study measured outcomes that matter to patients, and the main one included nobody with the two darkest skin types.

## 4. What happens when it is wrong

- **False negative, the main risk:** the app says "low risk", the person feels reassured and doesn't see a doctor. If it was cancer, treatment is delayed.
- **False positive:** the app says "high risk" and it was nothing. The cost is a scare and an unnecessary appointment.
- **What stops it:** under the instructions, a low-risk result means repeating the photo within 3 months. If the person reports symptoms such as bleeding or changes, they are told to see a doctor. I found nothing saying that a dermatologist reviews every low-risk result.

## 5. What I would validate and ask

1. Of the people told "low risk", how many later turned out to have cancer? How do you find out?
2. How accurate is it with photos taken at home by users themselves?
3. How sure does the model need to be to say "low risk", and what does it do when it isn't sure?
4. When you change the algorithm, how do you check that it hasn't got worse?
5. Does it work equally well on all skin tones? Do you warn people who shouldn't use it?

## 6. Decision

**Yes, with conditions.**

1. Every result clearly says that it comes from an AI and cannot replace a professional's assessment.
2. The app never gives a flat "you have nothing".
3. It keeps the reminder to repeat the photo within 3 months.

**Where the app stands today:** the instructions cover the third condition, and they say the app does not replace a healthcare professional. I haven't checked what the result screen itself says, so the first two are still open.

**Assumption to test:** many people may use the app to learn about their spots, not to decide on their own whether to see a doctor. The website, however, offers advice on whether to see one and when. I would ask users what they did after a low-risk result.

## Limits of this review

- The instructions consulted are version 2.8, from February 2023. There may be a newer one.
- The app itself has not been tested.

[web]: https://www.skinvision.com
[ifu]: https://static-content.production.skinvision.com/website/eifu/2.8/Instructions_for_Use_SkinVision_Service_6.0_-_EN_-_v2.8.pdf
[study]: https://pmc.ncbi.nlm.nih.gov/articles/PMC9393821/
[nice]: https://www.nice.org.uk/advice/mib311/chapter/Clinical-and-technical-evidence
