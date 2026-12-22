# অধ্যায় 13 — CSS At-Rules

## 1. At-Rule কী?
CSS At-rule হলো @ চিহ্ন দিয়ে শুরু হওয়া special instruction। এগুলো stylesheet-এর structure, conditional styling, font loading, animation, cascade layer ও browser capability অনুযায়ী rule প্রয়োগ নিয়ন্ত্রণ করতে পারে।

~~~css
@media (min-width: 48rem) {
  .container {
    width: 80%;
  }
}
~~~

এখানে @media একটি at-rule; condition সত্য হলে ভেতরের CSS কার্যকর হয়।

## 2. @import
অন্য stylesheet থেকে CSS import করে।

~~~css
@import url("reset.css");

body {
  font-family: system-ui, sans-serif;
}
~~~

@import সাধারণত stylesheet-এর শুরুতে রাখতে হয়। অনেক import করলে loading dependency ও performance issue হতে পারে। বড় project-এ build tool দিয়ে CSS bundle করা বা HTML link ব্যবহার করা ভালো হতে পারে।

## 3. @media
Media query condition অনুযায়ী CSS প্রয়োগ করে।

~~~css
.card { padding: 1rem; }

@media (min-width: 48rem) {
  .card { padding: 2rem; }
}
~~~

Media feature: width, height, orientation, hover, pointer, prefers-color-scheme, prefers-reduced-motion।

~~~css
@media (prefers-reduced-motion: reduce) {
  .motion {
    animation: none;
    transition: none;
  }
}
~~~

## 4. @font-face
নিজস্ব font file load করে font-family হিসেবে ব্যবহার করা যায়।

~~~css
@font-face {
  font-family: "MyFont";
  src: url("../fonts/my-font.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "MyFont", sans-serif;
}
~~~

Font path সঠিক হতে হবে। Font license মেনে ব্যবহার করবে। অপ্রয়োজনীয় অনেক font file load করলে performance কমতে পারে।

## 5. @keyframes
Animation-এর বিভিন্ন stage নির্ধারণ করে।

~~~css
@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateX(-1rem);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.panel {
  animation: slide-in 300ms ease-out both;
}
~~~

from মানে 0%, to মানে 100%; চাইলে 25%, 50% ইত্যাদি keyframe দিতে পারো।

## 6. @supports
Browser কোনো CSS feature support করে কি না condition check করে।

~~~css
.card-list { display: block; }

@supports (display: grid) {
  .card-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
  }
}
~~~

এটি feature detection-এর একটি CSS পদ্ধতি। Support check মানেই feature-এর সব behavior perfect হবে এমন নয়; বাস্তবে test করো।

## 7. @layer
Cascade layer তৈরি করে। বড় stylesheet-এ কোন group-এর style কোন priority পাবে তা সংগঠিত করা যায়।

~~~css
@layer reset, base, components, utilities;

@layer base {
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
}

@layer components {
  .button { padding: 0.75rem 1rem; }
}
~~~

Normal author declaration-এ later layer earlier layer-এর চেয়ে বেশি priority পায়; unlayered normal declaration layered normal declaration-এর উপরে থাকে। Important declaration-এর layer order উল্টো হয়। তাই layer order পরিকল্পনা করে ব্যবহার করো।

## 8. @page
Paged media বা print output-এর page box নিয়ন্ত্রণ করে।

~~~css
@media print {
  nav,
  .no-print {
    display: none;
  }
}

@page {
  margin: 1.5cm;
}
~~~

PDF/print stylesheet-এ margin ও page behavior সামলাতে কাজে লাগে। Browser print support ভিন্ন হতে পারে।

## 9. @namespace
XML বা namespaced document-এ namespace-যুক্ত selector-এর জন্য ব্যবহৃত হয়। সাধারণ HTML project-এ খুব কম প্রয়োজন হয়।

~~~css
@namespace svg url("http://www.w3.org/2000/svg");
svg|a {
  cursor: pointer;
}
~~~

## 10. @property
Custom property-এর syntax, inheritance ও initial value নির্ধারণ করে।

~~~css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.spinner {
  --angle: 45deg;
  transform: rotate(var(--angle));
}
~~~

Typed custom property animation ও validation behavior উন্নত করতে পারে। Browser compatibility যাচাই করবে।

## 11. @container
Container-এর size অনুযায়ী child component-এর style বদলায়।

~~~css
.card-area { container-type: inline-size; }

@container (min-width: 34rem) {
  .card {
    display: grid;
    grid-template-columns: 9rem 1fr;
  }
}
~~~

Media query viewport দেখে; @container component-এর container দেখে। Reusable component-এর জন্য উপকারী।

## 12. @scope
নির্দিষ্ট DOM subtree-তে CSS rule scope করতে সাহায্য করে।

~~~css
@scope (.article) {
  h2 { color: royalblue; }
  p { line-height: 1.7; }
}
~~~

Scope বড় stylesheet-এ style leakage কমাতে সাহায্য করতে পারে। Syntax ও support যাচাই করবে।

## 13. @starting-style
কিছু state change-এ element-এর initial style নির্ধারণ করতে পারে; যেমন display:none থেকে visible হওয়া element-এর entry transition।

~~~css
.dialog {
  opacity: 1;
  transition: opacity 200ms;
}

@starting-style {
  .dialog { opacity: 0; }
}
~~~

এটি modern feature; browser compatibility ও transition behavior পরীক্ষা করো।

## 14. At-rule Summary

| At-rule | কাজ |
|---|---|
| @import | stylesheet import |
| @media | media/viewport condition |
| @font-face | custom font register |
| @keyframes | animation stages |
| @supports | feature support condition |
| @layer | cascade layer |
| @page | print page rules |
| @namespace | namespace selector |
| @property | typed custom property |
| @container | container condition |
| @scope | scoped styling |
| @starting-style | entry/initial transition style |

## 15. Common Mistakes
- @import ভুল জায়গায় লেখা।
- @media-এর parentheses বা braces ভুল।
- @font-face path ভুল।
- @keyframes name ও animation-name mismatch।
- @supports-কে full runtime test মনে করা।
- @layer order না বোঝা।
- নতুন at-rule-এর browser support না দেখা।

## 16. Practice
1. 48rem-এর বেশি width-এ navigation style বদলাও।
2. একটি local WOFF2 font @font-face দিয়ে load করো।
3. @keyframes দিয়ে fade-in তৈরি করো।
4. @supports দিয়ে Grid enhancement যোগ করো।
5. reset, base ও components cascade layer বানাও।
6. print stylesheet-এ navigation hide করো।
7. @container দিয়ে card layout বদলাও।

## References
- [MDN — CSS At-rules](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule)
- [MDN — @media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)
- [MDN — @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)
- [MDN — @keyframes](https://developer.mozilla.org/en-US/docs/Web/CSS/@keyframes)
- [MDN — @supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports)
- [MDN — @layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
