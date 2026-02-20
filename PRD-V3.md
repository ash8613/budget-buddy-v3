# Budget Buddy V3 — Product Requirements Document
### Personal Edition

---

## 1. Product Overview

**Product Name:** Budget Buddy — Impulse & ADHD Friendly
**Version:** 3.0
**Type:** Progressive Web App (PWA)
**Currency:** Malaysian Ringgit (RM)
**Target Users:** Personal use — pre-populated with real financial data

Budget Buddy V3 is a mobile-first PWA designed for people with ADHD and impulse spending habits. It combines impulse purchase prevention, monthly budget tracking, savings gamification, debt countdown management, a wish list cooling-off system, and customizable spending rules — all stored locally on the device for full privacy.

V3 is the **personal edition** — it ships pre-loaded with real salary data (RM 9,584), real expenses, real debts, and personalized spending rules. It serves as the working production version and living demo.

---

## 2. Technical Architecture

### 2.1 Stack
| Component | Technology |
|-----------|-----------|
| Framework | React 18 (UMD production build via unpkg CDN) |
| JSX Compilation | Babel Standalone (in-browser) |
| Font | Nunito (Google Fonts) — weights 400, 600, 700, 800, 900 |
| Styling | Inline CSS-in-JS (no external CSS framework) |
| Persistence | localStorage (key: `budget-buddy-v3`) |
| PWA | Service Worker + Web App Manifest |
| Build Tools | None — single HTML file, no Node.js/npm required |

### 2.2 File Structure
```
budget-buddy-pwa/
├── index.html          ← Entire app (single file)
├── manifest.json       ← PWA manifest
├── sw.js              ← Service worker
├── PRD-V3.md          ← This document
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-167.png
    ├── icon-180.png
    ├── icon-192.png
    └── icon-512.png
```

### 2.3 PWA Configuration
- **Display:** Standalone (fullscreen, no browser chrome)
- **Orientation:** Portrait
- **Theme Color:** #1a1a2e (dark navy)
- **Icons:** 9 sizes (72px–512px), maskable for Android
- **iOS Support:** Apple touch icons (152, 167, 180, 192px), safe area insets, black-translucent status bar
- **Offline:** Service worker uses network-first strategy with cache fallback
- **Cache Name:** `budget-buddy-v3`

### 2.4 Data Migration
- Includes migration logic from V2 → V3
- Auto-fills missing `savingsGoalTotal` on load
- Deep merges with default data to ensure all fields exist

---

## 3. Data Structure (localStorage)

**Storage Key:** `budget-buddy-v3`

```
{
  version: "3.0",
  savingsGoalTotal: number,

  savings: [{
    id: string,
    month: string,
    target: number,
    actual: number,
    done: boolean,
    note: string
  }],

  budgets: [{
    id: string,
    month: string,
    salary: number,
    expenses: [{
      id: string,
      name: string,
      amount: number,
      category: "fixed" | "living" | "debt",
      paid: boolean
    }]
  }],

  installments: [{
    id: string,
    name: string,
    amount: number,
    endMonth: string,
    remaining: number,
    amounts?: number[],   // variable monthly amounts
    months?: string[]     // month labels for variable
  }],

  rules: [{
    id: string,
    emoji: string,
    text: string,
    important: boolean,
    active: boolean
  }],

  wishlist: [{
    id: string,
    name: string,
    price: number,
    date: string,         // ISO 8601
    bought: boolean
  }],

  impulseLog: [{
    item: string,
    price: number,
    score: number,
    passed: boolean,
    date: string          // ISO 8601
  }]
}
```

---

## 4. Pre-Loaded Default Data (V3 Only)

### 4.1 Budget Months (8 months: Mar–Sep 26)

**Sample Month — Mar 26:**
| Category | Expense | Amount (RM) |
|----------|---------|-------------|
| Fixed | Parents | 600 |
| Fixed | Rent | 900 |
| Fixed | Maxis | 1,257 |
| Fixed | Astro | 244 |
| Fixed | Insurance | 222 |
| Fixed | TNB (electricity) | 120 |
| Fixed | Hotlink | 64 |
| Fixed | MaidEasy | 260 |
| Fixed | Anytime Fitness | 199 |
| Fixed | Takaful | 124 |
| Fixed | Dinner Sub (Mejamakan) | 500 |
| Living | Makan (food) | 450 |
| Living | Grab Food Buffer | 200 |
| Debt | Shopee SPayLater | 522 |
| Debt | Grab PayLater | 312 |
| Debt | Personal Training | 1,150 |
| Debt | KRU Concert | 150 |

**Salary:** RM 9,584/month

### 4.2 Savings Goals (8 months)
| Month | Target (RM) | Note |
|-------|-------------|------|
| Feb | 3,500 | First ever savings! Transfer NOW |
| Mar | 1,500 | Salary day: transfer immediately |
| Apr | 1,500 | Stay consistent |
| May | 1,700 | Shein done! Extra RM200 |
| Jun | 2,100 | KRU done! Extra RM400 |
| Jul | 2,100 | Keep momentum |
| Aug | 3,300 | PT DONE! Freedom month! |
| Sep | 3,300 | iPhone 18 Pro money ready! |

**Total Savings Goal:** RM 19,700

### 4.3 Installments/Debts (7 items)
| Debt | Amount/mo | Remaining | End |
|------|-----------|-----------|-----|
| Shopee SPayLater | Variable (848–150) | 7 months | Sep 26 |
| Magic Mouse | RM 35.97 | 8 months | Nov 26 |
| Kindle (Fairuz) | RM 85.59 | 8 months | Nov 26 |
| Boox Palma 2 | RM 190.87 | 7 months | Dec 26 |
| Shein | RM 55.52 | 1 month | Mar 26 |
| Personal Training | RM 1,150 | 5 months | Jul 26 |
| KRU Concert | RM 150 | 2 months | Apr 26 |

### 4.4 Spending Rules (12 rules)
1. 🗑️ Delete Grab, Shopee, Shein & ALL shopping apps on weekdays
2. 📲 Re-download ONCE on the 27th to pay installments
3. ⏱️ Set 30-min timer for any shopping session
4. 🍳 Eat the food you already have. It's RIGHT THERE.
5. 🚗 Food delivery budget: RM200/month MAX
6. 📸 24-hour screenshot rule for purchases over RM50
7. 🚫 NO new BNPL/PayLater. ZERO. Not even "just this once."
8. 💸 Transfer savings FIRST on salary day
9. 🪞 You have a convenience spending problem
10. 🧘 Wait 10 seconds + 3 deep breaths before buying
11. 🔮 Ask: will future-me thank present-me?
12. 📅 Check this app on the 27th of every month

---

## 5. Feature Specifications

### 5.1 Tab 1: Need It? (Impulse Checker)

**Purpose:** 6-question quiz to evaluate purchases before buying.

**Flow:**
1. User enters item name and price
2. 6 yes/no questions with progress bar
3. Score calculated (0–6 kill answers)
4. Result displayed with recommendation

**Scoring:**
| Score | Verdict | Color | Action |
|-------|---------|-------|--------|
| 0–1 | Go ahead | Green | Purchase OK |
| 2–3 | Think twice | Yellow | Option to add to wishlist |
| 4+ | Don't buy | Red | Confetti for money saved |

**Recent Checks Log:**
- Displays last 5 impulse checks
- Each entry: item name, date, price, bought/saved status
- **Deletable** — red ✕ button (18px circular) on each entry
- Total money saved counter at bottom

### 5.2 Tab 2: Budget (Monthly Budget Tracker)

**Purpose:** Track monthly income vs categorized expenses.

**Month Management:**
- 8 pre-loaded months (Mar–Sep 26)
- Add, rename, delete months (min 1 required)
- **Drag-to-reorder** — HTML5 drag-and-drop on desktop
  - Drag source: 50% opacity
  - Drop targets: dashed blue border
- **Move Left / Move Right buttons** — for touch/mobile devices
  - Buttons disable at respective edges
  - Selected month index correctly tracks through reorders

**Expense Categories:**
| Category | Icon | Color |
|----------|------|-------|
| Fixed Bills | 🏠 | Grey #90A4AE |
| Living | 🍴 | Teal #4ECDC4 |
| Debt/Installments | 💳 | Red #FF6B6B |

**Expense Features:**
- Click amount to edit inline
- Checkbox to mark as "paid" → strikethrough + reduced opacity
- Add new expenses with name, amount, category
- Delete individual expenses
- Progress bar: total expenses vs salary

**Budget Summary Card:**
- Available to Save (salary − expenses)
- Paid expenses count (e.g., "3 of 12 expenses paid")
- Color-coded: green (positive balance) / red (negative)
- Smart prompts:
  - Balance ≥ RM 2,000: "Transfer savings NOW!"
  - Balance ≥ RM 500: "Some room to save"
  - Balance > 0: "Even RM50 helps"
  - Over budget: "Over budget! Review expenses"

### 5.3 Tab 3: Savings (Savings Tracker)

**Purpose:** Track savings progress with gamified leveling system.

**Features:**
- Multiple savings periods with name, target, actual amount, notes
- All fields editable via tap
- Mini progress bar per month when target > 0
- Cumulative total savings displayed

**Level System (7 levels):**
| Level | Title | Min Saved | Color |
|-------|-------|-----------|-------|
| 0 | 🥜 Not Started | RM 0 | Grey #BDBDBD |
| 1 | 🐣 Beginner | RM 100 | Blue #42A5F5 |
| 2 | 🌱 Seedling | RM 1,500 | Green #66BB6A |
| 3 | 🥉 Bronze Saver | RM 4,000 | Brown #A1887F |
| 4 | ⭐ Silver Saver | RM 7,000 | Silver #90A4AE |
| 5 | 🏆 Gold Saver | RM 10,000 | Gold #FFB300 |
| 6 | 💎 Diamond Saver | RM 15,000 | Purple #7C4DFF |

**Header Display:**
- Current level title and color
- Progress bar toward next milestone
- Total saved in large text

### 5.4 Tab 4: Debt (Installment Countdown)

**Purpose:** Track and countdown remaining debt payments.

**Debt Entry Fields (all editable via tap):**
- Name, monthly amount, end month, remaining months
- Supports variable monthly amounts with schedule display

**Action Buttons:**
- ✅ **Paid This Month** — decrements remaining by 1
- 🎉 **All Paid!** — marks debt complete, triggers confetti
- ✕ **Remove** — deletes debt entry

**Undo System:**
- Yellow banner appears after any payment action
- Shows "⚠️ {debt name} updated" with "↩️ Undo" button
- 8-second auto-dismiss timer
- Restores previous remaining months count on undo
- `e.stopPropagation()` prevents click-through to editable cards
- `position: relative; z-index: 10` for proper layering

**Summary Card:**
- Monthly Debt Load (sum of active debts)
- Active vs done count
- Motivational messages

### 5.5 Tab 5: Later (Wish List)

**Purpose:** 30-day cooling-off period for wanted items.

**Features:**
- Add item name and price
- Shows days since added
- 30-day highlight: teal color when item is ≥ 30 days old ("Maybe OK to buy")
- Total wishlist value displayed
- Delete items
- Items addable from impulse checker results

### 5.6 Tab 6: Rules (Spending Rules)

**Purpose:** Customizable behavioral guidelines.

**V3 ships with 12 personalized rules** (see Section 4.4)

**Rule Features:**
- Emoji icon per rule (customizable)
- Toggle active/inactive
- Importance flag (highlighted background)
- Click text to edit
- Add custom rules with emoji picker
- Delete individual rules

---

## 6. Settings & Data Management

| Feature | Description |
|---------|-------------|
| Export | Downloads all data as `.json` backup file |
| Import | Upload `.json` backup, validates before applying |
| Reset | Clears all data with double confirmation |

---

## 7. UI/UX Design System

### 7.1 Color Palette
| Color | Hex | Usage |
|-------|-----|-------|
| Background | #1a1a2e | Primary background (gradient to #16213e, #0f3460) |
| Teal | #4ECDC4 | Savings, success, living expenses |
| Blue | #42A5F5 | Budget, month tabs |
| Red | #FF6B6B | Impulse, warnings, high debt |
| Yellow | #FFE66D | Caution, rules, moderate debt, undo banner |
| Green | #66BB6A | Seedling level |
| Purple | #7C4DFF | Diamond level |
| Mint | #A8E6CF | Wishlist |
| Pink | #FF8B94 | Rules accent |

### 7.2 Typography
- **Font:** Nunito, sans-serif
- **Headings:** 17px, weight 800
- **Large numbers:** 22–34px, weight 900
- **Body:** 11–13px
- **Small/labels:** 9–10px

### 7.3 Components
- **Card:** rgba(255,255,255,0.07), 16px border-radius, subtle border
- **Buttons:** Gradient backgrounds, 10px border-radius
- **Inputs:** Semi-transparent, subtle border, 10px border-radius
- **Bottom Nav:** Fixed, 6 tabs, active = yellow top border

### 7.4 Animations
| Animation | Usage | Duration |
|-----------|-------|----------|
| slideUp | Tab content entrance | 0.3s ease |
| confettiFall | 30 colored pieces falling + rotating | 2s |
| pulse | Scale emphasis | 0.5s |
| Progress bar | Smooth width transition | 0.8s cubic-bezier |

### 7.5 Confetti System
- 30 pieces per trigger
- 6 random colors
- Random size: 4–12px
- Fixed positioning, z-index 999, pointer-events none
- Triggers on: savings milestone (≥RM 1,000), debt fully paid, debt countdown reaches 0

---

## 8. Responsive Design
- Max width: 480px (mobile-first)
- iOS safe area insets supported (`env(safe-area-inset-top/bottom)`)
- Full height: `min-height: 100dvh`
- Tap highlight disabled
- Scrollbar styling (webkit)

---

## 9. Month Index Mapping

V3 maps months 2–8 only (Mar–Sep):
```
{ 2:0, 3:1, 4:2, 5:3, 6:4, 7:5, 8:6 }
```

---

## 10. Changelog

### Initial Build
- Complete 6-tab budget tracking PWA
- Impulse checker with 6-question quiz
- Monthly budget tracker with salary and categorized expenses
- Savings tracker with 7-level gamification
- Installment countdown with progress bars
- Wish list with 30-day cooling period
- Customizable spending rules (12 pre-loaded)
- PWA setup with service worker and manifest
- Pre-populated with personal financial data

### Update: Paid/Done Expense Tracking
- Added checkbox toggle for marking expenses as "paid"
- Paid expenses show strikethrough + reduced opacity
- Budget summary card shows paid expense count

### Update: Deletable Impulse Log Entries
- Red ✕ button (18px circular) on each Recent Checks entry
- Removes entry from impulse log on click

### Update: Reorderable Budget Month Tabs
- HTML5 drag-and-drop on month buttons (desktop)
- Move Left / Move Right buttons for touch/mobile
- Buttons disable at edges
- Selected month index tracks correctly through reorders

### Update: Debt Payment Undo
- Yellow warning banner after "Paid This Month" or "All Paid" actions
- "⚠️ {name} updated" with "↩️ Undo" button
- 8-second auto-dismiss timer
- Restores previous remaining months on undo
- stopPropagation + z-index layering to prevent click-through
