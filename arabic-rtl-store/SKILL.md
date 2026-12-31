---
name: arabic-rtl-store
description: Build a single-page Arabic right-to-left store or landing page that takes orders without a payment gateway: product cards, an order form, cash-on-delivery pricing by governorate and a WhatsApp order handoff, as deploy-ready static files. Use when a small business needs a page that turns ad clicks into orders with no monthly platform fee.
license: Commercial use by the buyer. Resale or redistribution of this file is not permitted.
---

# Arabic RTL store page

One page, Arabic, right to left, fast on a phone, that turns an ad click into a confirmed order without a payment gateway. Plain HTML, CSS and JavaScript, no build step, no server, no monthly bill.

This Skill builds the page and the order flow. It does not process card payments. Say that plainly to the buyer before starting.

## 1. Inputs to collect

| Input | Notes |
| --- | --- |
| Product or service | Name, one clear photo per product, the one benefit |
| Price | In the local currency, Western digits |
| Delivery fee by governorate | Or a flat fee plus a free-delivery threshold |
| Payment on delivery? | Yes or no. If no, the order still needs a confirmation step |
| Contact | WhatsApp number that a human answers, and the hours |
| Returns and delivery time | One line each, in plain words |

If a price or a delivery fee is missing, stop and ask. Never publish a placeholder price.

## 2. Page skeleton

1. Header: store name, one line on what is sold, and a WhatsApp button.
2. Hero: the product, the price, the offer, and a single primary button that jumps to the order form.
3. Product cards: photo, name, price, one benefit line, and an add button.
4. Order form: the only form on the page.
5. Trust block: delivery time, payment on delivery, returns line, contact.
6. Footer: store name, phone, and a link to the order form again.

One primary action per screen. If two buttons compete, the page does not convert.

## 3. Right-to-left rules

- `<html lang="ar" dir="rtl">`.
- Use logical CSS properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`) so the layout mirrors without duplicated rules.
- Arabic font with a Latin fallback. Body text at least 16 px; never lighter than 400 weight on a phone.
- Latin product codes, model numbers and phone numbers stay left to right: wrap them in a `dir="ltr"` span.
- Numbers in prices use Western digits: 550, not ٥٥٠.
- Never justify Arabic text; it tears the letter joins.

## 4. Order form

Fields, in this order: name, phone, governorate (select), address, quantity, notes.

- Phone is the only required contact field. Validate the local mobile pattern and show the error in Arabic next to the field, not in an alert.
- Governorate drives the delivery fee, shown before the buyer submits.
- Total = price x quantity + delivery fee. Show it as it changes, never after submission.
- Submit button carries the total: "أكد الطلب — ٦٠٠ جنيه" style, with the figure.
- On submit: save the order locally, then open WhatsApp with a prefilled message containing name, phone, governorate, address, items, quantity and total.

## 5. WhatsApp handoff

Build the link as `https://wa.me/<number>?text=<encoded message>` with the number in international form and no plus sign. Encode the message; never concatenate raw Arabic into the URL. Keep the message short enough to read in the chat preview: store name, items, total, then the buyer's details.

If the buyer's browser blocks the redirect, show the same text on screen with a copy button. An order must never disappear because a popup was blocked.

## 6. Search and sharing

- Title: product and city, 60 characters or fewer.
- Description: the offer in one sentence, the delivery promise, the phone.
- Open Graph tags with the product photo, so the link previews properly when shared.
- One `h1` on the page, and it is the offer.

## 7. Performance and QA budget

- Total page weight under 400 KB with photos compressed to WebP.
- First render under 1.5 s on a mid-range phone over 4G.
- Test at 360 px and 390 px wide: no horizontal scroll, nothing cut off, the order button reachable with a thumb.
- Keyboard open: the form still usable, no field hidden behind the keyboard.
- Every price on the page matches the total calculation.

## 8. Delivery

- Files: `index.html`, `styles.css`, `app.js`, `assets/`.
- Deploy target: any static host. Cloudflare Pages or GitHub Pages are free and need no card.
- Hand over the live URL and a one-page note for the owner: how to change a price, how to change the WhatsApp number, where orders arrive.

## Failure rules

- No card payments without a gateway. If the buyer wants cards, that is a separate integration and a separate quote.
- No stock claims, no invented reviews, no fake countdown timers.
- No phone number or address on the page that the owner did not give you.
