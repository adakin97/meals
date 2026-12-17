# Meals -- Project Context

> **Last updated:** 2026-12-17
> **Purpose:** Persistent context for Claude to read when resuming work on this project.

---

## Overview

Shared weekly meal planner for Alex and Lauren. Single-file web app hosted on GitHub Pages with Firebase Firestore backend. No login required. Penguin (Alex) and zebra (Lauren) theme.

- **Live URL:** https://adakin97.github.io/meals
- **GitHub:** https://github.com/adakin97/meals
- **Local repo:** `C:\Users\alexd\Claude_Projects\Meals\`
- **Firebase project:** `meals-app-59b5d`
- **API key restricted to:** `adakin97.github.io/*`

---

## Stack

| Component | Detail |
|---|---|
| Frontend | Vanilla HTML/CSS/JS, single file (`index.html`) |
| Database | Firebase Firestore (real-time sync, no auth) |
| Hosting | GitHub Pages |

---

## How it works now (v2, 17 Dec 2026)

Alex is the chef. Each week has a **menu** (a list of dishes, not a day-by-day plan). Lauren reads it, suggests nights, sends meal ideas and notes.

- **Identity:** first open asks "Who's this?" (Alex or Lauren), stored in localStorage `mealsWho`; changeable in Settings (avatar, top right). No login.
- **Menu tab:** week nav, 7-day strip, menu card with Alex's note for Lauren, dishes grouped by night then "Any night this week". Alex taps a day chip to set the night; Lauren tapping a day stores a *suggestion* (dashed purple), which Alex accepts per dish or with "Accept all". Mark cooked, then rate. Open notes from Lauren show under the menu.
- **Requests tab:** Lauren sends meal ideas (name, link, notes) or notes (quick chips: More veg, Something lighter...). Alex: idea to This week / Later (library) / Pass; note to Noted or Reply. Badge on the tab for Alex shows open count.
- **Library tab:** search (names and ingredients), sort Favourites / A to Z / Newest, dual ratings, add to the viewed week, edit, delete (with undo).
- **Shop tab:** ingredients from the week's menu plus extras; ticks are synced in Firestore now.
- **Settings sheet:** who you are, theme (Auto/Light/Dark, key `mealsTheme2`), Alex's gain list, app feedback.
- **Look:** warm "bistro menu" design, Fraunces serif headings, cream paper / dark ink themes, tomato (Alex) and plum (Lauren) accents, floating pill tab bar, bottom sheets, undo toasts.
- **Test mode:** `index.html?local` swaps Firestore for a localStorage stand-in seeded with sample dishes (the API key only works on adakin97.github.io). Headless test: `scratchpad` Playwright script pattern, phone viewport 390x844.

---

## Firestore Structure

Shared project `meals-app-59b5d` also holds Peripatos collections (`peripatos_*`); leave them alone.

```
menu/{weekKey}           -- NEW, the week's menu
  chefNote: string
  items: { [itemId]: { name, mealId, day: ''|'mon'..'sun', sugDay, sugBy, cooked, order, note?, fromIdea? } }
  from: 'planner'        -- set when migrated from the old planner doc
meals/{id}               -- library: name, ingredients[], source, notes, ratingAlex, ratingLauren, createdAt, updatedAt
lauren_meals/{id}        -- meal ideas: name, source, notes, createdAt, by, status: new|menu|library|declined, mealId?, doneAt?
comments/{id}            -- NEW notes: text, from, at (ms), wk, status: open|done, reply?, replyBy?, doneAt?
shop/{weekKey}           -- items: string[] (extras), checked: { [hashKey]: true }
alex_gains/{id}          -- unchanged
feedback/{id}            -- app feedback, unchanged
planner/{weekKey}        -- LEGACY, read once per week and copied into menu/{weekKey}; no longer written
```

weekKey() is unchanged from v1 so old weeks line up.

---

## File Structure

```
Meals/
├── CONTEXT.md     -- This file
├── README.md      -- GitHub-facing readme
├── index.html     -- The entire app (single file; ?local for test mode)
├── sw.js          -- Service worker (network-first PWA caching)
├── icon-180.png   -- Apple touch icon (penguin + zebra)
├── icon-32.png    -- Favicon (penguin + zebra)
└── .gitignore
```

---

## Session Log

| Date | What happened |
|---|---|
| 2026-03-22 | Added source field (text/URL), notes field (free text), 1-5 star rating system, and cook badges ("Alex is cooking" / "Lauren is cooking" / "Cooking together") in day card headers. Together pill given distinct blue colour (#6b7fb5). Created CONTEXT.md. |
| 2026-03-29 | Fixed Sunday meal week grouping: meals added on Sunday now count as the following week rather than the current week. One-line fix in getMealWeekKey() -- advance date by 1 day when getDay() === 0 before calculating week key. Deployed to GitHub Pages. |
| 2026-04-04 | Dice-style dark theme: #0a0a0a bg, #161616 cards, #c6f135 lime accent. Removed Unsplash wallpaper. Cook badges/pills redesigned to tinted glow style (Alex: lime, Lauren: purple #a78bfa, Together: orange #fb923c) -- no gradients or solid fills. Added Feedback tab with Firestore-backed submissions and playful "feedback for the (hot) developer" header. |
| 2026-03-24 | Five feature updates: (1) Meals tab now groups meals by week added using createdAt timestamp ("This Week" / previous week headers). (2) Fixed star rating bug where onSnapshot callback permanently called initial cb() instead of re-rendering; stars now update instantly. (3) Split rating into separate Alex and Lauren ratings (ratingAlex/ratingLauren fields); averaged rating shown in card header. (4) Planner dropdown uses optgroups to separate "Added this week" from "Previous weeks". (5) Source URLs clickable from Meals tab header without toggling card (stopPropagation on links). Theme overhaul: penguin (Alex) and zebra (Lauren) with animal-themed cook pills, badges, and buttons. Daily rotating wallpaper from 14 curated Unsplash mountain/landscape photos. Frosted glass header/nav with backdrop-filter blur. Semi-transparent cards. App icons (180px + 32px) with penguin+zebra emoji for iPhone home screen. Apple mobile web app meta tags added. |
| 2026-04-08 | Added Shop tab: auto-populated from planned meal ingredients + manual item entry with real-time Firestore sync (`shop/{weekKey}`). Added per-day free-text note input in planner (stored in `planner/{weekKey}` day object). Added dark/light mode toggle in header (localStorage persistence). Fixed iOS Safari zoom-on-focus: raised font-size to 16px on `.day-note-input`, `.shop-add-row input`, and `.form-input`. Fixed meal picker dropdown right-edge cut-off. Added `sw.js` service worker (network-first) so PWA home screen icon auto-updates on push. |
| 2026-04-14 | Collapsible week groups in Meals tab (previous weeks collapsed by default, current week expanded; chevron indicator). Renamed Feedback tab to "Other". Added Lauren's Secret Meal List: full-screen overlay with purple theme, add/delete meals (name, source, notes) stored in `lauren_meals` Firestore collection. Fixed nav tabs disappearing (missing closing `</div>` on `view-feedback` caused nav to be nested inside hidden view). Made cook pills toggleable: clicking active pill now deselects it. Fixed `clearDay()` to use `update()` with `FieldValue.delete()` instead of `set(merge:true)` for reliable field removal. |
| 2026-08-17 | Summer aesthetic pass: added `--sun` (yellow) and `--sea` (blue) color tokens (dark + light theme), gradient accent bar under header / above nav, gradient logo text and hero titles, subtle card shadows for depth. Added Alex's Gain List: full-screen overlay in Other tab mirroring Lauren's Secret Meal List pattern, sky-blue theme, type pills (Shake/Snack/Nuts/Meal), name, optional calories (shown as a yellow badge), notes; stored in new `alex_gains` Firestore collection. Verified locally via `python -m http.server` + browser preview before pushing. Not yet committed/pushed. |
| 2026-12-17 | v2 makeover. Alex is now in charge of meals. Replaced the day-by-day planner with a weekly menu (`menu/{weekKey}`), Lauren suggests nights and Alex accepts. Lauren's Secret Meal List became meal ideas in a new Requests tab, plus notes (`comments`) with quick chips and replies. Cook assignment and day notes dropped. Library search/sort, synced shop ticks, Settings sheet holds gain list and app feedback. New warm bistro design (Fraunces, light/dark/auto). Old planner weeks migrate on first view. Tested headless in `?local` mode (phone, light and dark, Alex and Lauren flows, no console errors). Pushed. |
