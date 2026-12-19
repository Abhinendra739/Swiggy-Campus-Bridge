# Swiggy Campus-Bridge (VIT Bhopal)

Unlocking currently unserviceable highway and suburban campuses via scheduled batch drops and 24x7 on-campus cafe fulfillment.

> One campus. Three viable delivery tiers. Zero dark-store capex.

---

## The problem

Standard on-demand 1-to-1 food delivery breaks economically on peripheral highway campuses like VIT Bhopal University (Kothri Kalan, Bhopal–Indore highway, MP):

* Running a single rider 15–30 km from Ashta or Sehore (or 70 km from Bhopal) for a ₹180 student order loses roughly -₹110 per trip.
* Building a standalone Instamart dark store outside city limits carries too much fixed rent and inventory risk.
* As a result, students face "currently unserviceable" pin codes, overcrowded campus canteens with long queues, or informal WhatsApp bulk groups with zero hygiene or tracking.

---

## The solution: 3-tier delivery architecture

Instead of 1-to-1 on-demand delivery, Campus-Bridge pools student demand into three economically viable tiers under one campus-exclusive web app:

### 1. Sehore and Ashta express batch drop (sweet spot)
* Distance / ETA: 15–28 km, ~30 min
* Economics: 15 orders minimum to unlock 1 van, flat ₹20 fee
* Drop windows: 4 daily runs (1:30 pm lunch, 6:00 pm evening, 8:30 pm dinner, 11:00 pm late night)
* Coverage: 10 verified nearby restaurants across Kothri (2 km), Ashta (15 km), and Sehore (27 km)

### 2. Bhopal city mega-batch drop
* Distance / ETA: 70 km, ~2 hr
* Economics: 30 orders minimum to unlock 1 insulated highway van, flat ₹30 fee
* Drop windows: 3 daily runs (1:30 pm lunch, 8:30 pm dinner, 12:00 am exam fuel)
* Smart filter: highway travel-safe filter (prioritizes biryanis, pastas, and sweets; filters out fries and items that get soggy)
* Coverage: 4 Bhopal city brands across MP Nagar, Kolar Road, and TT Nagar

### 3. 24x7 VIT Bhopal campus cafes
* Distance / ETA: on-campus, 10–15 min hostel delivery
* Economics: ₹10 runner fee (free on orders >= ₹199 or with an active meal pass), zero highway fuel cost
* Coverage: all 5 campus cafes (Mayuri Cafe, Underbelly Food Court, AB-2 Cafe & Bistro, Food Court VIT Bhopal, Hostel Night Canteen & Bakery)
* Retention — student meal passes and reward coins:
  * Starter meal pass (₹500): 5 meals (₹100/meal), +100 instant reward coins, free delivery
  * Pro hostel meal pass (₹950): 10 meals (₹95/meal), +250 instant reward coins, free delivery, 2x future coins

> Zero-risk rule: if a batch window does not hit its order threshold before cutoff, orders auto-refund — zero wasted rider miles.

---

## Unit economics comparison

| Model | Distance / ETA | Unlock threshold | Student fee | Economics |
| :--- | :--- | :--- | :--- | :--- |
| Standard 1-to-1 highway | 15–70 km | 1 order | Prohibitive | -₹110 / trip (broken) |
| 24x7 campus cafes | On-campus, 10–15 min | Instant | ₹10 (free >= ₹199) | Zero fuel cost, high frequency |
| Sehore and Ashta express | 15–28 km, ~30 min | 15 orders | ₹20 flat | Profitable van pool |
| Bhopal mega-batch | 70 km, ~2 hr | 30 orders | ₹30 flat | High-density brand drops |

---

## Features in the live prototype (index.html)

* Single-file, zero-dependency web app: pure HTML, CSS, and vanilla JavaScript — runs immediately in any modern browser.
* Warm, human-crafted design system: paper-toned light (#FAF6F1) and dark (#14110F) themes with Georgia serif headings, Source Sans 3 body text, and smooth circular view transition dark mode wipe.
* Top sticky search and filters:
  * Forgiving fuzzy search across restaurant and dish names (handles typos like mggi, biryni, or jain).
  * Veg / non-veg toggle switch (green square for veg, red square for non-veg).
  * Under ₹150 student budget filter.
* 3 strictly separated carts (express, Bhopal, 24x7): independent delivery fees, live van unlock progress meters, coupon code support, meal pass and reward coins toggles, odometer price totals, and delete-collapse with undo toast.
* Campus-exclusive auth and payment:
  * Official @vitbhopal.ac.in email verification with a 6-box auto-advancing OTP input.
  * Student account drawer with Swiggy wallet, reward coins, meal pass status, and order history.
  * Swiggy secure pay modal supporting UPI, card, Swiggy wallet, and cash/pay at hostel gate.
* Live 4-step hostel order tracker: confirmed -> preparing -> runner -> delivered.
* 4-model pitch view modal: side-by-side unit economics view built for judges and stakeholders.
* Grounded operational micro-copy: realistic Kothri Kalan and Bhopal–Indore highway route status pills and dish prep notes (e.g., Jain available, no onion/garlic option).

---

## How to run locally

No build step or package installation is required.

1. Download or clone the repository.
2. Open index.html directly in Chrome, Edge, Safari, or Firefox.

```bash
# Optional: serve via a simple local server
python -m http.server 8000
# Then visit http://localhost:8000/index.html
```

---

## Demo codes and test credentials

| Feature | Value | Effect |
| :--- | :--- | :--- |
| Student email verification | Any *@vitbhopal.ac.in email | Passes domain validation (non-VIT emails are rejected) |
| Demo 6-digit OTP | 123456 | Verifies student account and unlocks the verified badge |
| Coupon code: VIT20 | Min order ₹100 | ₹20 flat discount |
| Coupon code: FIRST50 | Min order ₹199 | ₹50 flat discount |
| Coupon code: EXAMNIGHT | Min order ₹120 | 15% off (up to ₹60) |

---

## Project files

* index.html — primary single-file prototype (HTML/CSS/JS).

---

## Roadmap

* [ ] Persist carts, wallet, meal pass credits, and verified account using localStorage
* [ ] Add live drop cutoff countdown timers and WhatsApp hostel block group-split sharing
* [ ] Re-enable pickup and Instamart 200 sq. ft. micro-pod tab (preserved as a commented section in index.html)
* [ ] Re-enable AI craving and budget concierge (Swiggy MCP 3-tier router)
* [ ] Expand the Campus-Bridge playbook to other peripheral highway and suburban campuses across India