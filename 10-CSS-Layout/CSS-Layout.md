# > 10. CSS Layout

## 10.1 Layout কী?
CSS Layout নির্ধারণ করে Element কীভাবে Page-এ অবস্থান নেবে, কত জায়গা নেবে এবং অন্য Element-এর সাথে কীভাবে সম্পর্ক রাখবে। Layout শেখার আগে Box Model, Display ও Normal Flow বুঝতে হবে।

## 10.2 Normal Flow
Normal Flow হলো Browser-এর default layout behavior। Block Element সাধারণত নতুন লাইনে শুরু হয়; Inline Element text flow-এর মধ্যে থাকে। CSS Display ও Positioning দিয়ে behavior বদলানো যায়।

## 10.3 Display
```css
.block { display: block; }
.inline { display: inline; }
.inline-box { display: inline-block; }
.flex { display: flex; }
.grid { display: grid; }
.hidden { display: none; }
```
display Element-এর outer ও inner display behavior নির্ধারণ করে।

## 10.4 Position
| Value | কাজ |
|---|---|
| static | Default normal flow |
| relative | নিজের normal position থেকে offset; containing block তৈরি করতে পারে |
| absolute | Normal flow থেকে বের হয়; positioned containing block অনুযায়ী |
| fixed | সাধারণত viewport-এর সাথে fixed |
| sticky | Scroll container-এর মধ্যে threshold-এ sticky |

```css
.card { position: relative; }
.card__label {
  position: absolute;
  inset-block-start: 1rem;
  inset-inline-end: 1rem;
}
.site-header { position: sticky; top: 0; z-index: 10; }
```

## 10.5 z-index ও Stacking Context
z-index overlapping Element-এর stacking order নিয়ন্ত্রণ করে, কিন্তু বড় সংখ্যা দিলেই সবসময় সামনে আসে না। Transform, opacity, filter, isolation, positioned Element ও অন্যান্য Property নতুন Stacking Context তৈরি করতে পারে। Nested stacking context-এর ভেতরের Element বাইরের context-এর Element-কে সহজে অতিক্রম করতে পারে না।

## 10.6 Float ও Clear
Float মূলত Text-এর পাশে Image/Content wrap করার জন্য।
```css
.article-image {
  float: inline-start;
  margin-inline-end: 1rem;
}
```
Page-এর প্রধান columns/navigation layout বানাতে Float-এর বদলে Flexbox/Grid ব্যবহার করো।

## 10.7 Flexbox — One-dimensional Layout
Flexbox একসাথে একটি প্রধান axis বরাবর Item সাজায়—row বা column।
```css
.nav {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
```
Container Properties: flex-direction, flex-wrap, flex-flow, justify-content, align-items, align-content, gap।
Item Properties: flex-grow, flex-shrink, flex-basis, flex, align-self, order।
Main Axis ও Cross Axis flex-direction অনুযায়ী বদলে যায়।
Practice: [Flexbox Froggy](https://flexboxfroggy.com/)

## 10.8 CSS Grid — Two-dimensional Layout
Grid Row ও Column—দুই dimension-এ Layout তৈরি করে।
```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
```
গুরুত্বপূর্ণ Properties: grid-template-columns/rows/areas, grid-auto-flow, grid-auto-columns/rows, grid-column/row/area, justify-items, align-items, place-items, gap।
Practice: [Grid Garden](https://cssgridgarden.com/)

## 10.9 Multi-column Layout
Text-কে newspaper-এর মতো একাধিক column-এ ভাগ করা যায়।
```css
.article { columns: 2 18rem; column-gap: 2rem; }
```
Properties: column-count, column-width, columns, column-gap, column-rule, column-span।

## 10.10 Container Queries
Viewport নয়, কোনো Component-এর Container Size অনুযায়ী style বদলাতে পারে।
```css
.card-list { container-type: inline-size; }
@container (width >= 35rem) {
  .card {
    display: grid;
    grid-template-columns: 10rem 1fr;
  }
}
```
Reusable Component-এর জন্য Container Query উপযোগী।

## 10.11 Logical Properties
Writing direction-aware layout-এর জন্য margin-inline, padding-block, inset-inline ব্যবহার করো। এতে শুধু left/right নির্ভর code কমে।

## 10.12 Layout Debugging
DevTools-এ Flexbox/Grid overlay চালু করো। Box Model, computed dimensions, containing block, overflow ও stacking context পরীক্ষা করো।

## Practice Tasks
1. Flexbox দিয়ে Navigation Bar।
2. Grid দিয়ে Product Gallery।
3. Position দিয়ে Card Badge।
4. Multi-column Article।
5. Container Query-সহ reusable Card Component।

## References
- [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
- [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN — Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN — Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
