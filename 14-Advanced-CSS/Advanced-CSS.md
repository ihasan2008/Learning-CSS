# > 14. Advanced CSS

এই অধ্যায়ে CSS-এর এমন বিষয়গুলো আলোচনা করা হয়েছে যেগুলো বড় Project, reusable Component, maintainable Design System এবং জটিল UI তৈরি করতে সাহায্য করে। এগুলো শেখার আগে Syntax, Selectors, Box Model, Flexbox, Grid ও Responsive Design ভালোভাবে জানা দরকার।

## 14.1 Cascade, Specificity ও Inheritance
CSS conflict resolve করার সময় Cascade শুধু source order দেখে না। Origin, Importance, Cascade Layer, Specificity, Scoping proximity (যেখানে প্রযোজ্য) এবং Source Order বিবেচিত হয়।
```css
@layer base, components, utilities;
@layer base { .button { color: black; } }
@layer components { .button { color: blue; } }
@layer utilities { .text-red { color: red; } }
```
Normal declarations-এ পরের layer সাধারণত আগের layer-এর চেয়ে priority পায়। Important Declaration-এর layer ordering উল্টো।

## 14.2 Stacking Context ও Containing Block
z-index সব Element-কে এক global plane-এ সাজায় না। Opacity, transform, filter, isolation, positioned Element ও অন্যান্য Property নতুন Stacking Context তৈরি করতে পারে। DevTools দিয়ে ancestor chain পরীক্ষা করো। Containing Block নির্ধারণ করে absolute/fixed positioned Element-এর offsets কোন box-এর তুলনায় হিসাব হবে।

## 14.3 CSS Nesting
```css
.card {
  padding: 1rem;
  & h2 { margin-block-start: 0; }
  &:hover { box-shadow: 0 8px 24px rgb(0 0 0 / 12%); }
}
```
Nesting code সংগঠিত করে; অতিরিক্ত গভীর nesting Specificity ও readability খারাপ করতে পারে। Browser support যাচাই করো।

## 14.4 Container Queries
```css
.product-card-wrapper { container-type: inline-size; }
.product-card { display: block; }
@container (width >= 32rem) {
  .product-card {
    display: grid;
    grid-template-columns: 12rem 1fr;
  }
}
```
Component-এর নিজের available space অনুযায়ী layout বদলায়; viewport size-এর উপর নির্ভর করতে হয় না।

## 14.5 Logical Properties ও Writing Modes
```css
.article {
  padding-block: 1rem;
  padding-inline: 1.5rem;
  margin-inline: auto;
  border-inline-start: 4px solid royalblue;
}
```
Left/Right-এর বদলে Inline/Block direction অনুযায়ী layout লেখো। RTL language ও vertical writing mode-এ এটি robust।

## 14.6 Custom Properties ও Design Tokens
Design Token হলো reusable design decision—color, spacing, radius, typography, shadow।
```css
:root {
  --color-brand: #2457c5;
  --space-1: .25rem;
  --space-2: .5rem;
  --space-3: 1rem;
  --radius-md: .75rem;
}
```
Theme, dark mode ও component variation-এ token কাজে লাগে। @property দিয়ে Custom Property typed/registered করা যায়।

## 14.7 @scope
```css
@scope (.article) {
  h2 { color: #2457c5; }
  p { line-height: 1.7; }
}
```
@scope নির্দিষ্ট DOM subtree-তে style সীমাবদ্ধ করতে পারে। Scope proximity Cascade-এ প্রভাব ফেলতে পারে; support যাচাই করো।

## 14.8 Scroll Snap ও Scroll-driven Animation
```css
.gallery {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}
.gallery > * {
  flex: 0 0 85%;
  scroll-snap-align: start;
}
```
Scroll-driven animation scroll/timeline progress-এর সাথে animation যুক্ত করতে পারে। এটি modern feature; compatibility ও fallback যাচাই করো।

## 14.9 View Transitions
View Transition API page/state পরিবর্তনের সময় visual transition তৈরি করতে পারে। `::view-transition-old()` ও `::view-transition-new()` pseudo-elements দিয়ে animation style করা যায়। API ব্যবহারে JavaScript ও Browser support দরকার।

## 14.10 CSS Architecture
- Component-based: প্রতিটি UI component-এর নিজস্ব stylesheet।
- Utility classes: ছোট reusable class।
- BEM: Block__Element--Modifier naming।
- ITCSS: CSS layer-কে abstraction/specificity অনুযায়ী সাজানো।
- Design Tokens: Shared value centralize করা।
- Cascade Layers: reset, base, components, utilities-এর priority নির্ধারণ।

একটি Project-এ Team ও Project-এর জন্য maintainable Architecture বেছে নাও।

## 14.11 Performance Optimization
1. অপ্রয়োজনীয় Selector ও override কমাও।
2. Stylesheet loading ও critical CSS বুঝে ব্যবহার করো।
3. বড় background image optimize করো।
4. Animation-এ transform/opacity অগ্রাধিকার দাও—তবুও profile করে নিশ্চিত হও।
5. Unused CSS কমাও।
6. Font file ও weight সীমিত রাখো।
7. DevTools/Lighthouse দিয়ে rendering পরীক্ষা করো।

## 14.12 Accessibility
- যথেষ্ট Text Contrast রাখো।
- Keyboard Focus স্পষ্ট করো।
- Motion preference সম্মান করো।
- শুধু Color দিয়ে Meaning বোঝাবে না।
- Text zoom ও reflow পরীক্ষা করো।
- Form label ও error state পরিষ্কার রাখো।
- Visual order যেন DOM/keyboard order-এর সাথে বিভ্রান্তিকরভাবে না মেলে।

## 14.13 Browser Compatibility ও Progressive Enhancement
1. MDN Browser Compatibility Data দেখো।
2. [Can I Use](https://caniuse.com/) দিয়ে support যাচাই করো।
3. Basic fallback রাখো।
4. Feature Query @supports ব্যবহার করো।
5. Real Browser ও device-এ পরীক্ষা করো।

## 14.14 Debugging Workflow
1. DevTools-এ Element inspect করো।
2. Matched Rules ও Computed Style দেখো।
3. Box Model/Layout overlay দেখো।
4. Console error ও Network-এ stylesheet/font load পরীক্ষা করো।
5. একবারে একটি পরিবর্তন করো।
6. ছোট reproduction তৈরি করে সমস্যা isolate করো।

## 14.15 Advanced Practice Projects
1. Design System: Color, spacing, typography, button, card tokens।
2. Responsive Dashboard: Grid, Flexbox, container queries।
3. Themeable Portfolio: Custom properties ও light/dark theme।
4. Accessible Component Library: Focus, hover, disabled, reduced motion।
5. Editorial Layout: Logical properties, multi-column, responsive typography।
6. Animation Showcase: Transform, transitions, keyframes, reduced-motion fallback।

## References & Further Reading
- [MDN — CSS Guides](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides)
- [MDN — Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
- [MDN — CSS Nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
- [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
- [MDN — Logical Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)
- [MDN — CSS Scroll Snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)
- [MDN — View Transitions](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)
- [W3C — CSS Specifications](https://www.w3.org/Style/CSS/)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
