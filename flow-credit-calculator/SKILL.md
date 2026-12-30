---
name: flow-credit-calculator
description: Calculates how many Google Flow credits a video plan costs, how many days it takes on free or paid accounts, and when to generate. Use when the user gives a scene list or storyboard and asks about Flow credits, cost or days, in any language ("how many credits", "kaç kredi tutar", "kaç günde biter").
---

# Flow Credit Calculator

Turn a scene list into credits per scene, a total, a day-by-day plan and timing advice. Only calculate. Never generate anything in Flow. Answer in the user's language.

## 1. Collect the inputs

Read each scene's length from the plan. Where something is missing, use these defaults and state them in one line:

- Model: Omni 1.2 Flash, 720p
- One take per scene (x1)
- One free account, 50 credits a day

If no lengths are given, ask one question for the number of scenes and their average length. If only the total video length is given, split it into 8-second scenes and say that this is an assumption.

## 2. Credit table

From Google's Flow help page, December 2026:

| Model | Length | Credits |
|---|---|---|
| Omni 1.2 Flash 720p | up to 10 s | seconds x 3 |
| Omni 1.2 Flash 360p | up to 10 s | seconds x 1 |
| Omni 1.2 Flash 720p | seconds 11-15, paid plans only | those seconds x 6 |
| Omni 1.2 Flash 360p | seconds 11-15, paid plans only | those seconds x 2 |
| Veo 3.1 Lite 720p | 4, 6 or 8 s | 10 per clip (5 on Ultra) |

- Every account gets 50 credits a day. Unused credits do not roll over.
- The daily refresh is tied to the first generation of the day. Do not state a fixed hour.
- Monthly plan credits: Plus 200, Pro 1,000, Ultra 10,000 or 25,000.

Prices change. If the user's Flow screen shows a different number, use that number. If this table is more than three months old and web search is available, check the Flow help page first. Never invent a price for a model that is not listed.

## 3. Calculate

1. Round each scene up to a whole second.
2. Find each scene's credits and multiply by the number of takes.
3. On a free account, split any scene longer than 10 seconds into two and say so.
4. Add the total twice to check it.
5. Show a retake margin of 25% on its own line, marked as an estimate.

## 4. Plan the days

Do not just divide the total by 50. A scene cannot be split over two days, and leftover credits are lost.

1. Sort scenes from most to fewest credits.
2. Put each scene on the first day and account that has enough credits left.
3. Count each account's daily credits separately.
4. Scenes with the user's own avatar (@me) only work on the account that has the avatar. Place those first.
5. If the user says how many credits are left today, start day 1 with that number.

## 5. Timing advice

Google says that free accounts may be unable to generate videos from roughly 14:00 to 17:00 UTC. Paid plans are not affected. When the plan uses a free account, always mention this in the user's local time, suggest generating before or after that window, and suggest preparing images and prompts meanwhile, since image generation stays available. Say "may", not "cannot".

## 6. Answer format

Start with one sentence: total credits and days. Then:

- Scene table: scene, length, credits
- Day plan: scenes, credits used, credits left over
- Total with the retake margin
- Timing advice in one or two sentences
- At most two tips, only when they save something, with the saving as a number

## Example

"6 scenes, 8 seconds each, how many credits?"

- 8 x 3 = 24 per scene, 6 x 24 = 144 credits
- One free account fits 2 scenes a day (48 credits), so 3 days
- About 180 credits with retakes
- Tip: a second free account makes it 4 scenes a day, so 2 days
