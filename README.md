# 🧪 Jetsnack QA Automation Suite

> **Interview Assignment – Round 2**  
> App: **Jetsnack – Food Delivery App** (Android)  
> Framework: **Appium + WebdriverIO + Mocha + Chai**  
> Author: QA Automation Engineer · 3.5 Years Experience

---

## 📁 Project Structure

```
jetsnack-qa/
├── config/
│   └── wdio.config.js                 ← WebdriverIO + Appium config
├── pages/                             ← Page Object Model (POM)
│   ├── BasePage.js                    ← Common Appium helpers
│   ├── HomePage.js                    ← Home screen
│   ├── FilterPage.js                  ← Filter modal
│   ├── ProductDetailPage.js           ← Product detail
│   ├── CartPage.js                    ← My Cart
│   └── SearchPage.js                  ← Search/Browse
├── tests/
│   ├── high-priority/
│   │   └── TC_H_HomeNavProductCart.test.js   ← 15 TCs + BUG-001→005
│   ├── medium-priority/
│   │   └── TC_M_SearchAndFilters.test.js     ← 12 TCs + BUG-006→010
│   └── low-priority/
│       └── TC_L_UIAndEdgeCases.test.js       ← 8 TCs  + BUG-011→015
├── reports/
│   ├── allure-results/                ← Allure report output
│   └── screenshots/                   ← Auto-captured on failure
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── .env.example
├── .gitignore
├── package.json
├── Jetsnack_QA_Report_Final.xlsx      ← Full test cases + bug report
└── README.md
```

---

## 🐛 Bugs Found — 15 Total

### 🔴 High (5) — Blockers

| ID | Title | Status |
|----|-------|--------|
| BUG-001 | **Add to Cart does nothing** – cart always 0 items | Open |
| BUG-002 | **Checkout button does nothing** – no navigation | Open |
| BUG-003 | **Empty cart shows $3.69 total** – shipping hardcoded | Open |
| BUG-004 | **Category sub-list products unclickable** | Open |
| BUG-005 | **Cart badge missing** after Add to Cart | Open |

### 🟠 Medium (5) — Major

| ID | Title | Status |
|----|-------|--------|
| BUG-006 | Price filter shows no selected state | Open |
| BUG-007 | Category filter single-select only | Open |
| BUG-008 | 'Desserts' tile wraps as "Dessert\ns" | Open |
| BUG-009 | Section arrow ← wrong direction | Open |
| BUG-010 | Hero image cropped in circular frame | Open |

### 🔵 Low (5) — Minor/Cosmetic

| ID | Title | Status |
|----|-------|--------|
| BUG-011 | Profile is WIP placeholder | Open |
| BUG-012 | All products show "A tag line" | Open |
| BUG-013 | Inconsistent card gradients | Open |
| BUG-014 | Lifestyle labels unreadable | Open |
| BUG-015 | "Inspired by cart" on empty cart | Open |

---

## ✅ Working Features (Confirmed on Device)

| Feature | Status |
|---------|--------|
| Home screen — all 5 sections | ✅ |
| Bottom nav (Home, Search, Cart, Profile) | ✅ |
| Product detail opens from Home | ✅ |
| Qty +/- selector (min = 1) | ✅ |
| Filter modal (Sort, Category, X close) | ✅ |
| Sort → Alphabetical checkmark | ✅ |
| Search screen (Categories + Lifestyles) | ✅ |
| Category tile → sub-list navigation | ✅ |
| Horizontal carousels scroll | ✅ |
| Back navigation from product detail | ✅ |
| Cart screen loads | ✅ |
| Profile WIP loads without crash | ✅ |

---

## 🚀 Setup & Run

### Prerequisites
```
Node.js >= 18
Appium 2.x installed globally
Android device connected (adb devices) OR emulator running
UiAutomator2 driver installed: appium driver install uiautomator2
```

### 1. Install
```bash
npm install
```

### 2. Configure
```bash
cp .env.example .env
# Edit .env with your device name, APK path, package name
```

### 3. Start Appium
```bash
npx appium
# or: appium  (if installed globally)
```

### 4. Run Tests
```bash
# All tests
npm test

# By priority
npm run test:high
npm run test:medium
npm run test:low

# Smoke tests only
npm run test:smoke

# Bug tests only
npm run test:bug
```

---

## 🏗️ Architecture

```
Appium (UiAutomator2)
        │
        ▼
WebdriverIO (test runner + browser object)
        │
        ├── BasePage.js      ← byText, byId, tap, getText, swipe, scroll, screenshot
        ├── HomePage.js      ← deliveryAddress, sections, navTabs, filterBtn
        ├── FilterPage.js    ← sort, price, category locators + selection helpers
        ├── ProductDetailPage.js ← title, price, qty, addToCart, back
        ├── CartPage.js      ← orderTitle, subtotal, total, checkout
        └── SearchPage.js    ← searchBar, categories, lifestyles
                │
                ▼
        Mocha Test Suites
        ├── [smoke]  → Critical path — run before every build
        ├── [bug]    → Intentionally FAIL — prove confirmed device bugs
        ├── high     → 15 high priority TCs
        ├── medium   → 12 medium priority TCs
        └── low      → 8 low priority TCs
```

---

## 📊 Test Results

| Priority | Total | Pass | Fail | Rate |
|----------|-------|------|------|------|
| 🔴 High | 15 | 10 | 5 | 67% |
| 🟠 Medium | 12 | 7 | 5 | 58% |
| 🔵 Low | 8 | 3 | 5 | 37% |
| **Total** | **35** | **20** | **15** | **57%** |

> ⚠️ **Critical:** Entire purchase flow broken — Add to Cart → Cart → Checkout all non-functional.
