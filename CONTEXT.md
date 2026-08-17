# Meals -- Project Context

> **Last updated:** 2026-04-14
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

## Features

- **Weekly planner** -- assign meals to each day (Mon-Sun), navigate between weeks
- **Cook assignment** -- select Alex, Lauren, or Together per day; cook badge shown in day header
- **Meals library** -- add/edit/delete meals with ingredients, source, and notes
- **Collapsible week groups** -- Meals tab groups meals by week; current week expanded by default, previous weeks collapsed; click header to toggle
- **Lauren's Secret Meal List** -- full-screen overlay in Other tab; purple theme; Lauren can add meals with name, source, and notes; stored in `lauren_meals` Firestore collection; separate from main meals library
- **Alex's Gain List** -- full-screen overlay in Other tab, mirrors Lauren's pattern; sky-blue theme; type pills (Shake/Snack/Nuts/Meal) plus name, optional calories, notes; stored in `alex_gains` Firestore collection
- **Planner dropdown grouped** -- meal picker separates "Added this week" from "Previous weeks" via optgroups
- **Dual star ratings** -- separate 1-5 star ratings for Alex and Lauren; averaged rating shown in card header
- **Source field** -- text or URL per meal; URLs are clickable directly from the Meals tab header (stopPropagation)
- **Notes field** -- free text for tips, variations, etc.
- **Ingredients** -- expandable ingredient list per day in planner view
- **Real-time sync** -- Firestore onSnapshot listeners, changes appear instantly on both devices
- **Daily wallpaper** -- rotates through 14 curated mountain/landscape Unsplash photos, one per day
- **Frosted glass UI** -- header and nav bar have backdrop-filter blur; cards are semi-transparent
- **Mobile-friendly** -- add to home screen with penguin+zebra app icon
- **Shop tab** -- auto-populated ingredient list from planned meals; manual item entry; per-item check-off (local state)
- **Day notes** -- free-text input per day in planner for reminders/context
- **Dark/light mode toggle** -- button in header; preference persisted in localStorage
- **Service worker** -- network-first caching via `sw.js`; PWA updates automatically on next open

---

## Theme

- **Alex = Penguin**: black background + orange belly text (#1e272e / #f5a623)
- **Lauren = Zebra**: black background + subtle white stripe pattern (#2d3436)
- **Together**: split gradient (half penguin, half zebra)
- **Overall palette**: cool blue-grey tones (--bg: #f0f4f8)
- **App icon**: penguin + zebra emoji on dark background (icon-180.png, icon-32.png)

---

## Firestore Structure

```
meals (collection)
  {mealId} (document)
    name: string
    ingredients: string[]
    source: string
    notes: string
    ratingAlex: number (0-5)
    ratingLauren: number (0-5)
    rating: number (legacy, migrated to ratingAlex on read)
    createdAt: timestamp
    updatedAt: timestamp

planner (collection)
  {weekKey} (document, e.g. "2026-W12")
    mon: { mealId, mealName, cook, note }
    tue: { mealId, mealName, cook, note }
    ...

shop (collection)
  {weekKey} (document, e.g. "2026-W12")
    items: string[]   -- manually added shop items

lauren_meals (collection)
  {docId} (document)
    name: string
    source: string
    notes: string
    createdAt: timestamp

alex_gains (collection)
  {docId} (document)
    type: string   -- 'Shake' | 'Snack' | 'Nuts' | 'Meal'
    name: string
    kcal: number | null
    notes: string
    createdAt: timestamp
```

Cook values: `'alex'`, `'partner'`, `'together'` -- cook pills are toggleable (click active pill to deselect)

---

## File Structure

```
Meals/
├── CONTEXT.md     -- This file
├── README.md      -- GitHub-facing readme
├── index.html     -- The entire app (single file)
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
