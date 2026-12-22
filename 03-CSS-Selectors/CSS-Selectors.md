# অধ্যায় 03 — CSS Selectors

## 1. Selector কী এবং কেন লাগে?

HTML page-এ অনেক element থাকতে পারে। CSS-কে জানাতে হয় কোন element-এ কোন style প্রয়োগ হবে। এই element খুঁজে বের করার pattern-কে **Selector** বলে।

~~~html
<h1 class="title">Welcome</h1>
<p class="description">Learn CSS step by step.</p>
<p>Another paragraph.</p>
~~~

~~~css
.title {
  color: blue;
}

.description {
  color: gray;
}
~~~

.title শুধু title class-যুক্ত element-কে নির্বাচন করে। Selector ভালোভাবে না জানলে page-এর নির্দিষ্ট অংশ style করা কঠিন হবে।

## 2. Universal Selector

~~~css
* {
  box-sizing: border-box;
}
~~~

* হলো Universal Selector। এটি সব element নির্বাচন করে। সাধারণত global baseline বা reset-এর কাজে ব্যবহৃত হয়।

Pseudo-element-সহ box sizing দিতে প্রচলিত pattern:

~~~css
*,
*::before,
*::after {
  box-sizing: border-box;
}
~~~

## 3. Type Selector

~~~css
p {
  line-height: 1.6;
}

h1 {
  font-size: 2rem;
}
~~~

HTML tag name লিখে সেই type-এর সব element নির্বাচন করা হয়। সব paragraph-এ একই base style দেওয়ার জন্য উপযোগী। একটি নির্দিষ্ট paragraph আলাদা করতে class ব্যবহার করো।

## 4. Class Selector

HTML:

~~~html
<div class="card">Product</div>
<div class="card">Service</div>
~~~

CSS:

~~~css
.card {
  padding: 1rem;
  border: 1px solid #ddd;
}
~~~

Class selector-এর আগে dot দিতে হয়। একই class অনেক element-এ ব্যবহার করা যায়। Reusable component style করার জন্য class খুব গুরুত্বপূর্ণ।

একটি element-এ একাধিক class থাকতে পারে:

~~~html
<button class="button button-primary is-large">Save</button>
~~~

এখানে button-এর তিনটি class আছে; CSS-এ প্রতিটির আলাদা দায়িত্ব থাকতে পারে।

## 5. ID Selector

~~~html
<header id="site-header">My Website</header>
~~~

~~~css
#site-header {
  background: #111827;
  color: white;
}
~~~

ID selector-এর আগে # দিতে হয়। একটি document-এ ID unique হওয়া উচিত। CSS styling-এ ID-এর specificity বেশি, তাই reusable style-এর জন্য সাধারণত class পছন্দ করো।

## 6. Attribute Selector

Attribute selector HTML attribute-এর উপস্থিতি বা value দেখে element নির্বাচন করে।

~~~css
input[required] {
  border-color: crimson;
}

a[target="_blank"] {
  text-decoration: underline;
}

a[href^="https"] {
  color: green;
}

img[src$=".svg"] {
  width: 2rem;
}

[class*="button"] {
  cursor: pointer;
}
~~~

| Pattern | অর্থ |
|---|---|
| [attr] | attribute উপস্থিত |
| [attr="value"] | exact value |
| [attr~="word"] | whitespace-separated list-এ word |
| [attr|="en"] | exact en বা en- দিয়ে শুরু |
| [attr^="start"] | value নির্দিষ্ট text দিয়ে শুরু |
| [attr$="end"] | value নির্দিষ্ট text দিয়ে শেষ |
| [attr*="part"] | value-তে text অংশটি আছে |
| [attr="value" i] | case-insensitive matching |

Attribute selector form, link ও data attribute style করতে কাজে লাগে।

## 7. Selector Grouping

~~~css
h1,
h2,
.section-title {
  font-family: system-ui, sans-serif;
}
~~~

Comma দিয়ে selector list তৈরি হয়। একই declaration একাধিক selector-এ প্রয়োগ হয়। Comma-র বদলে space দিলে descendant relationship বোঝায়—দুটো এক নয়।

## 8. Combinators — element-এর সম্পর্ক ধরে নির্বাচন

Combinator একাধিক selector-এর মধ্যে সম্পর্ক প্রকাশ করে।

### Descendant combinator (space)

~~~css
.article p {
  color: #444;
}
~~~

.article-এর ভেতরের যেকোনো গভীর স্তরের paragraph নির্বাচন করে। সরাসরি child হওয়া দরকার নেই।

### Child combinator (>)

~~~css
.menu > li {
  list-style: none;
}
~~~

শুধু .menu-এর সরাসরি child li নির্বাচন করে। nested list-এর আরও ভেতরের li match করবে না, যদি সেটি সরাসরি child না হয়।

### Next-sibling combinator (+)

~~~css
h2 + p {
  margin-top: 0;
}
~~~

h2-এর ঠিক পরের matching sibling paragraph নির্বাচন করে।

### Subsequent-sibling combinator (~)

~~~css
h2 ~ p {
  color: #555;
}
~~~

একই parent-এর অধীনে h2-এর পরে থাকা matching paragraph-গুলো নির্বাচন করে।

## 9. Pseudo-class কী?

Pseudo-class কোনো element-এর state, interaction বা document-এর অবস্থান দেখে match করে। এর আগে single colon ব্যবহার হয়।

### Mouse ও keyboard interaction

~~~css
a:hover {
  color: tomato;
}

button:focus {
  outline: 2px solid blue;
}

button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 3px;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
~~~

- :hover — pointer element-এর উপর থাকলে।
- :focus — element focus পেলে।
- :focus-visible — browser focus indication প্রয়োজনীয় মনে করলে।
- :active — element activate হওয়ার সময়।
- :disabled — disabled form control।

শুধু hover style দিয়ে interaction বোঝাবে না; keyboard user-এর focus state-ও পরিষ্কার রাখবে।

### Form state

~~~css
input:required {
  border-left: 3px solid orange;
}

input:valid {
  border-color: seagreen;
}

input:invalid {
  border-color: crimson;
}

input:checked {
  accent-color: seagreen;
}

input:placeholder-shown {
  background: #f8fafc;
}
~~~

Browser-এর built-in form validation state অনুযায়ী selector-গুলো match করতে পারে। শুধু CSS validation যথেষ্ট নয়; প্রয়োজনীয় ক্ষেত্রে HTML এবং server-side validation-ও দরকার।

### Structural pseudo-classes

~~~css
li:first-child { font-weight: bold; }
li:last-child { border-bottom: 0; }
li:nth-child(odd) { background: #f3f4f6; }
li:nth-child(even) { background: white; }
p:only-child { margin: 0; }
~~~

- :first-child — parent-এর প্রথম child।
- :last-child — শেষ child।
- :nth-child(n) — নির্দিষ্ট child position।
- :nth-of-type(n) — একই element type-এর মধ্যে position।
- :only-child — parent-এর একমাত্র child।

:nth-child() formula-তে odd, even, 3, 2n, 2n+1 ইত্যাদি ব্যবহার করা যায়।

## 10. Modern logical pseudo-classes

### :not()

~~~css
button:not(:disabled) {
  cursor: pointer;
}
~~~

ভেতরের selector-এর সাথে match করে না এমন element নির্বাচন করে।

### :is()

~~~css
:is(h1, h2, h3) {
  line-height: 1.2;
}
~~~

একাধিক selector-এর common style সহজে লেখা যায়।

### :where()

~~~css
:where(article, section) p {
  margin-block: 1rem;
}
~~~

:is()-এর মতো match করলেও :where()-এর specificity শূন্য। সহজে override করা যায় এমন base style লিখতে উপযোগী।

### :has()

~~~css
.card:has(img) {
  padding-top: 0;
}
~~~

:has() দিয়ে কোনো element-এর মধ্যে নির্দিষ্ট related element আছে কি না দেখে subject নির্বাচন করা যায়। একে অনেক সময় parent selector বলা হয়, যদিও এর ব্যবহার শুধু parent selection-এ সীমাবদ্ধ নয়। ব্যবহার করার আগে target browser support যাচাই করো।

## 11. Pseudo-element কী?

Pseudo-element element-এর নির্দিষ্ট অংশ বা generated content style করে। আধুনিক CSS-এ double colon ব্যবহার করো।

~~~css
p::first-letter {
  font-size: 2rem;
}

p::first-line {
  font-weight: bold;
}

.card::before {
  content: "Featured";
  display: inline-block;
}

::selection {
  background: gold;
  color: black;
}

li::marker {
  color: tomato;
}
~~~

- ::before ও ::after — generated content যোগ করতে পারে; সাধারণত content declaration প্রয়োজন।
- ::first-letter — প্রথম অক্ষর।
- ::first-line — প্রথম line।
- ::selection — user text select করলে selected অংশ।
- ::marker — list marker।
- ::placeholder — input placeholder text।

গুরুত্বপূর্ণ তথ্য শুধু generated content-এ রাখবে না। এটি semantic HTML content-এর বিকল্প নয়।

## 12. Specificity সম্পর্কে সতর্কতা

Selector-এর specificity cascade decision-এর একটি অংশ। সাধারণভাবে ID-এর weight class-এর চেয়ে বেশি, class-এর weight type-এর চেয়ে বেশি। তবে origin, importance ও cascade layer-এর সিদ্ধান্ত আগে আসতে পারে। :where() zero specificity; :is(), :not() ও :has() তাদের argument list-এর সর্বোচ্চ specificity নেয়।

নতুনদের জন্য পরামর্শ: খুব জটিল selector না লিখে ছোট reusable class ব্যবহার করো।

## 13. বাস্তব উদাহরণ

~~~html
<section class="products">
  <article class="product-card">
    <span class="badge">New</span>
    <h2>Keyboard</h2>
    <p>Mechanical keyboard</p>
    <a href="/keyboard">View product</a>
  </article>
  <article class="product-card">
    <h2>Mouse</h2>
    <p>Wireless mouse</p>
    <a href="/mouse">View product</a>
  </article>
</section>
~~~

~~~css
.products {
  display: grid;
  gap: 1rem;
}

.product-card {
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 0.75rem;
}

.product-card > h2 {
  color: #1d4ed8;
}

.product-card a:hover,
.product-card a:focus-visible {
  text-decoration: none;
}

.product-card:has(.badge) {
  border-color: #1d4ed8;
}

.badge::before {
  content: "★ ";
}
~~~

এখানে class selector, child combinator, pseudo-class, :has() এবং pseudo-element একসাথে ব্যবহার হয়েছে।

## 14. সাধারণ ভুল
- Class selector-এ dot না দেওয়া।
- ID selector-এ # না দেওয়া।
- > ও space-এর পার্থক্য না বোঝা।
- Grouping-এর comma বাদ দেওয়া।
- :nth-child() ও :nth-of-type() একই মনে করা।
- Hover style আছে কিন্তু keyboard focus style নেই।
- ::before-এ গুরুত্বপূর্ণ content রেখে দেওয়া।
- অকারণে জটিল selector লেখা।

## 15. Practice Tasks
1. পাঁচটি paragraph-এর মধ্যে .important class-যুক্ত paragraph আলাদা style করো।
2. Navigation list-এ child combinator ব্যবহার করো।
3. a[href^="https"] দিয়ে external link আলাদা করো।
4. :nth-child(odd) দিয়ে table-এর alternate row color করো।
5. button-এর hover, focus-visible, active ও disabled state style করো।
6. :is() ও :where() ব্যবহার করে specificity তুলনা করো।
7. .card:has(img) দিয়ে image-যুক্ত card আলাদা style করো।

## 16. Interactive resources
- [CSS Diner](https://flukeout.github.io/) — selector practice game
- [MDN — CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)
- [MDN — Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
- [MDN — Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
- [MDN — Attribute selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)
