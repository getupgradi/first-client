---
name: first-client
description: Turns a local shop's details (name, what it sells, hours, Instagram bio, notes or screenshots) into a finished one-page demo website for that shop, plus the short message to send the owner and answers to "too expensive", "later" and "I already have Instagram". For people who want their first web client. Use whenever someone wants to sell websites, find or land a first client, make a demo or sample site for a business (gym, café, salon, bookshop, clinic, restaurant), or says "sawb lia site l had l-ma7al", "bghit awal client", "بغيت أول كليان", "وجد ليا السيت ديالهم", "شوف هاد المحل", even if they never say "demo".
---

# First Client (أول كليان)

Owners get the same message all week: "I make websites". Nothing in it is about them. A finished page with their own name and hours is easier to judge than a promise. This skill makes that page, then the message that carries it.

Output, in one folder: `index.html` (opens with a double click) and `message.md`.

## 1. Understand the shop

Work from what the user gives: notes, a bio, screenshots, a photo of the sign. If you can open a link they gave, read only what is public. If you cannot open it, say so and ask for a screenshot; never guess what a page says.

Write down, for yourself:

- What it sells, and who walks in.
- The question customers ask most (a gym: which class today; a bookshop: do you have the school list; a salon: is there a free slot). The page answers this one first.
- How people reach it: WhatsApp, phone, walking in.
- **Missing facts**: hours, prices, address, number.

If the shop's name or trade is missing, ask one question. Otherwise start.

## 2. Never invent facts

The owner knows their shop. One wrong price and the demo is dead, and if it goes online it misleads real customers. So:

- Use only facts the user gave. No made-up prices, hours, phone numbers, reviews, ratings, years or "500 happy clients".
- For a missing fact that the page needs, leave the section out, or show a clearly marked gap such as "الثمن: كيتزاد من عند المحل", with `data-missing="price"` on the element. Keep gaps to three at most.
- List every missing fact when handing over, so the user can ask the owner. That is also a good reason to talk.
- Put a small line at the bottom: this is a proposal, not the shop's official site ("اقتراح ديال سيت، ماشي السيت الرسمي"), and `<meta name="robots" content="noindex">`. Both come off when the owner agrees.

Do not copy the shop's photos or logo unless the user supplied them. Set the name in type.

## 3. Design for this shop

Cover the name: the trade should still be obvious.

- **Palette** from the shop's world: one background, one ink, one accent. Two shops made by this skill should not look related. Avoid the usual generated look (purple gradient on dark, cream with a serif and terracotta) unless the shop points there.
- **Type**: one display face with character, one quiet text face, from Google Fonts with a fallback. Real Arabic faces for Arabic (Alexandria, Reem Kufi, El Messiri, Lalezar, Rakkas, IBM Plex Sans Arabic, Tajawal).
- **One working element** that answers the main question: a barbell that gains plates as you pick a day, a school list you tick and send, a slot picker. It must do something useful, and end in a WhatsApp message with the choice already written.
- Everything around it stays calm. Separate with layout and space before reaching for cards.

Sections, only when there are real facts for them: opening with the working element, services, hours, prices, place, contact.

Copy is in the shop's language. Darija means spoken Moroccan, not formal Arabic: حجز، كوموندي، لادريسة، هضر معانا; not اطلب، العنوان، تواصل. Specific beats grand: "بوكس الثلاثاء والخميس مع 20:00", never "تجربة رياضية فريدة".

## 4. Build it

- One file, CSS and JS inline, nothing external except Google Fonts. Draw with CSS or SVG.
- `lang` set, `dir="rtl"` for Arabic letters, logical properties, `<bdi>` around phones and Latin names.
- The owner opens it on a phone: design at 360 px first, no sideways scroll, tap targets of 44 px or more, contact reachable from the first screen.
- With a number: `https://wa.me/212...?text=` plus the encoded message. With no number: `https://wa.me/?text=` works (WhatsApp asks who to send to); report the number as missing.
- Content readable without JavaScript, visible focus, `prefers-reduced-motion` respected.
- `<title>`, meta description and `og:title`, since the link will be seen in WhatsApp first.

## 5. Check it

With access to a computer, save the user's facts as `shop.txt` and run:

```
python scripts/check.py index.html --facts shop.txt --shots shots
```

It flags numbers and contacts that are not in the facts, leftover placeholders, outside files, a missing proposal line and sideways overflow, and takes phone and desktop screenshots. Look at the screenshots. Fix and run again. Without computer access, go through the same list by reading, and say no screenshots were taken.

## 6. Write the message

In `message.md`, in the owner's language, for WhatsApp or Instagram:

1. **First message**, 35 words at most. Who you are in a few words, one true detail about the shop, the page, and nothing to buy. No price, no "special offer".
2. **If they ask the price**: ask what they need first, then the user states their own price. Suggest no figure as a market fact.
3. **Answers**, two or three short sentences each, honest and easy to walk away from: "غالي", "من بعد", "عندي إنستغرام".
4. **One follow-up** for after three days. If there is no answer, stop.

Remind the user to send it one shop at a time, or to walk in and show it on the phone. Mass messages are spam and get accounts blocked. Never claim the shop asked for it.

## 7. Hand over

Short, in the user's language: the files, the missing facts to ask for, and how to show it: open it on the phone, or drag the folder to app.netlify.com/drop for a link (they create the account). Do not promise a client or an income.
