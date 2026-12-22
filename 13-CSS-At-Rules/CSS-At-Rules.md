# > 13. CSS At-Rules

## 13.1 At-Rule কী?
CSS At-Rule হলো `@` দিয়ে শুরু হওয়া নির্দেশনা, যা stylesheet-এর behavior, conditional styling, resource loading, animation বা organization নিয়ন্ত্রণ করে।
```css
@rule-name (condition) {
  /* CSS rules */
}
```
কিছু At-Rule block ছাড়াও লেখা হয়।

## 13.2 @import
অন্য stylesheet import করে।
```css
@import url("base.css");
@import url("print.css") print;
```
সাধারণত অন্যান্য style rule-এর আগে রাখতে হয় (প্রযোজ্য charset/layer ordering rules মেনে)। অনেক import chain performance ও maintenance জটিল করতে পারে।

## 13.3 @media
```css
@media (width >= 48rem) {
  .layout { grid-template-columns: 1fr 1fr; }
}
```
Viewport, media type ও user preference অনুযায়ী Rule প্রয়োগ করে।

## 13.4 @font-face
```css
@font-face {
  font-family: "MyFont";
  src: url("../fonts/my-font.woff2") format("woff2");
  font-display: swap;
}
body { font-family: "MyFont", sans-serif; }
```
Font licensing, file size, format ও fallback বিবেচনা করো।

## 13.5 @keyframes
```css
@keyframes slide-in {
  from { transform: translateX(-1rem); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}
.panel { animation: slide-in 300ms ease both; }
```
Animation-এর intermediate state নির্ধারণ করে।

## 13.6 @supports
```css
@supports (display: grid) {
  .layout { display: grid; }
}
```
Feature support query করে; Progressive Enhancement-এ কাজে লাগে। Syntax support check মানেই সব Browser-এ behavior সমান—এমন নয়।

## 13.7 @layer
```css
@layer reset, base, components, utilities;
@layer base { body { margin: 0; } }
@layer components { .button { padding: .75rem 1rem; } }
```
Cascade Layer তৈরি ও order নির্ধারণ করে। Normal Declaration-এ পরের layer সাধারণত অগ্রাধিকার পায়; Important Declaration-এর layer priority উল্টো—সতর্কভাবে ব্যবহার করো।

## 13.8 @page
Print Document-এর Page Box ও margin নির্ধারণে ব্যবহৃত হয়।
```css
@media print {
  @page { margin: 1.5cm; }
  nav, .no-print { display: none; }
}
```

## 13.9 @namespace
XML-based document বা namespace-aware selector-এর ক্ষেত্রে namespace declare করে। সাধারণ HTML-only project-এ সচরাচর দরকার হয় না।

## 13.10 @property
```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}
```
Custom Property-এর type, inheritance ও initial value register করে।

## 13.11 আরও গুরুত্বপূর্ণ At-Rules
- @container: Container Query।
- @scope: নির্দিষ্ট DOM subtree-তে Style Scope সীমিত করে।
- @starting-style: নতুনভাবে render হওয়া Element-এর entry transition-এর initial style দেয়।
- @charset: Stylesheet encoding ঘোষণা; নির্দিষ্ট অবস্থানে ব্যবহৃত হয়।
- @counter-style: Custom counter/list marker style।
- @font-feature-values: কিছু font feature-এর named values।
- @viewport: পুরোনো/obsolete proposal; আধুনিক HTML viewport meta tag-এর বিকল্প নয়।

সব At-Rule সব Browser-এ সমানভাবে supported নয়; MDN compatibility table দেখো।

## Practice Tasks
1. Screen width অনুযায়ী layout বদলাও।
2. Local WOFF2 Font register করো।
3. @keyframes দিয়ে animation তৈরি করো।
4. @supports দিয়ে fallback rule লেখো।
5. @layer দিয়ে reset/base/components/utilities organize করো।
6. Print stylesheet তৈরি করো।

## References
- [MDN — CSS At-Rules](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule)
- [MDN — @media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)
- [MDN — @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)
- [MDN — @keyframes](https://developer.mozilla.org/en-US/docs/Web/CSS/@keyframes)
- [MDN — @supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports)
- [MDN — @layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
