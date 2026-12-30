# Flow Credit Calculator

A Claude skill that tells you what your Google Flow video will cost **before** you generate it.

Paste your scene list and get:

- credits per scene and in total
- a day-by-day plan for the 50 free daily credits
- which scenes go to which account, avatar scenes included
- when free accounts may be blocked, in your own time zone

## Example

```
Calculate the Flow credits. Omni 1.2 Flash, 720p. I have two free accounts, one with my avatar.

1. Sitting at the desk, 8 seconds, @me
2. Tea glass close-up, 4 seconds
3. City at night, 8 seconds
4. Looking at the screen, 6 seconds, @me
5. Walking out the door, 8 seconds, @me
6. Empty desk, 4 seconds
```

Result: **114 credits, 2 days.**

## Install

**Claude Code:** copy the `flow-credit-calculator` folder into `~/.claude/skills/`.

**Claude app:** zip the `flow-credit-calculator` folder and upload it as a skill in your settings.

## Why not just divide by 50?

A scene can't be split over two days, and unused credits expire. Two 8-second scenes use 48 credits, so the last 2 are lost. This skill packs scenes into days instead.

## Prices

Taken from [Google's Flow help page](https://support.google.com/flow/answer/16526234) in December 2026. If the price on your screen differs, trust your screen and open an issue.

Not affiliated with Google or Anthropic.

---

## Türkçe

Google Flow videonun kaç kredi tutacağını, üretmeden **önce** söyleyen bir Claude skill'i. Sahne listeni yapıştır; toplam krediyi, gün planını ve saat tavsiyesini al. Türkçe sorarsan Türkçe cevap verir.
