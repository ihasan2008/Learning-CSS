# অধ্যায় 05 — CSS Units

## 1. CSS Unit কী?

CSS-এ size, distance, spacing, font ও layout নির্ধারণ করতে value-এর সাথে unit ব্যবহার করা হয়। যেমন width: 200px; এখানে 200 হলো number এবং px হলো unit।

সব property-তে unit লাগে না। color: red বা opacity: 0.5-এ length unit নেই। আবার font-size: 20 লিখলে সাধারণত invalid, কারণ font-size-এর জন্য length বা অন্য valid sizing value দরকার।

CSS unit-কে প্রধানত Absolute এবং Relative—এই দুই ভাগে শেখা সুবিধাজনক।

## 2. Absolute Units

Absolute unit নির্দিষ্ট physical বা CSS reference unit বোঝায়। Web screen design-এ সবচেয়ে বেশি দেখা যায় px।

| Unit | অর্থ |
|---|---|
| px | CSS pixel |
| cm | centimeter |
| mm | millimeter |
| in | inch |
| pt | point |
| pc | pica |

~~~css
.box {
  width: 300px;
  border-width: 2px;
}

.print-note {
  font-size: 12pt;
}
~~~

CSS-এ 1in = 96px, 1in = 2.54cm, 1pt = 1/72in। Screen design-এ cm বা in সাধারণত ব্যবহার করা হয় না; print stylesheet-এ এগুলো উপকারী হতে পারে।

**CSS pixel বনাম device pixel:** CSS px হলো logical unit। High-density screen-এ একটি CSS pixel একাধিক physical device pixel দিয়ে render হতে পারে। তাই CSS px মানেই monitor-এর একটি physical pixel নয়।

## 3. Relative Units কেন দরকার?

Relative unit অন্য কোনো size বা context-এর সাথে সম্পর্ক রেখে মাপ নির্ধারণ করে। ফলে text size, parent width বা viewport বদলালে layout মানিয়ে নিতে পারে। Responsive design-এ relative unit গুরুত্বপূর্ণ।

## 4. Percentage (%)

Percentage-এর reference নির্ভর করে কোন property-তে ব্যবহার হচ্ছে তার উপর। Width-এর ক্ষেত্রে সাধারণত containing block-এর width-এর তুলনায় হিসাব হয়।

~~~css
.parent {
  width: 600px;
}

.child {
  width: 50%;
}
~~~

এখানে child-এর width 300px হবে, কারণ parent-এর width 600px।

Percentage সব property-তে একই reference ব্যবহার করে না। তাই নির্দিষ্ট property-এর MDN documentation দেখে নাও।

## 5. em

em font-relative unit। font-size property-তে em সাধারণত parent-এর font size-এর সাথে সম্পর্কিত; অন্য অনেক property-তে em element-এর নিজের computed font size-এর সাথে সম্পর্কিত।

~~~css
.parent {
  font-size: 20px;
}

.child {
  font-size: 1.5em;
  padding: 1em;
}
~~~

এখানে child-এর font-size 30px হবে। padding: 1em child-এর computed font size অনুযায়ী 30px হবে।

Nested element-এ em-based font-size একাধিক স্তরে scale হতে পারে। তাই কোথায় em ব্যবহার করছ বুঝে নাও।

## 6. rem

rem হলো root em। সাধারণত root element html-এর font size-এর ভিত্তিতে হিসাব হয়।

~~~css
html {
  font-size: 16px;
}

.card {
  padding: 1.5rem;
  border-radius: 0.75rem;
}
~~~

সাধারণ default root size 16px হলে 1rem = 16px, 1.5rem = 24px, 0.75rem = 12px। তবে user/browser setting বদলালে root size-ও বদলাতে পারে। rem ব্যবহার করলে nested parent font size-এর কারণে spacing অপ্রত্যাশিতভাবে বদলায় না।

**em বনাম rem:** component-এর text-এর সাথে সম্পর্কিত sizing চাইলে em; site-wide consistent spacing ও type scale চাইলে rem সুবিধাজনক।

## 7. Viewport Units

Viewport হলো browser-এর visible page area।

| Unit | অর্থ |
|---|---|
| vw | viewport width-এর 1% |
| vh | viewport height-এর 1% |
| vmin | viewport-এর ছোট dimension-এর 1% |
| vmax | viewport-এর বড় dimension-এর 1% |

~~~css
.hero {
  width: 100vw;
  min-height: 70vh;
}

.heading {
  font-size: 5vw;
}
~~~

Mobile browser-এর dynamic toolbar-এর কারণে vh কখনও প্রত্যাশিত আচরণ নাও করতে পারে। আধুনিক viewport units:
- svh — small viewport height
- lvh — large viewport height
- dvh — dynamic viewport height

~~~css
.full-screen-section {
  min-height: 100dvh;
}
~~~

100vw কিছু layout-এ vertical scrollbar-এর জায়গাসহ horizontal overflow তৈরি করতে পারে। প্রয়োজন না হলে width: 100% বেশি উপযোগী হতে পারে।

## 8. ch এবং ex

- ch সাধারণত current font-এর “0” glyph-এর advance measure-এর ভিত্তিতে।
- ex সাধারণত current font-এর x-height-এর ভিত্তিতে।

~~~css
.article {
  max-width: 65ch;
}

.search-input {
  width: 25ch;
}
~~~

65ch text line-এর দৈর্ঘ্য নিয়ন্ত্রণের একটি সুবিধাজনক starting point; এটি 65টি অক্ষরের নিশ্চয়তা নয়, কারণ glyph width আলাদা।

## 9. fr — Grid-এর Fraction Unit

fr হলো CSS Grid track sizing unit; এটি সাধারণ length unit নয়। Grid container-এ available space ভাগ করে।

~~~css
.layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 1rem;
}
~~~

Available space-এর দুই ভাগের এক ভাগ প্রথম column এবং দুই ভাগ দ্বিতীয় column পাবে—তবে minimum sizing ও content constraint-ও বিবেচিত হয়।

## 10. কোন কাজে কোন unit?

| প্রয়োজন | ভালো starting choice |
|---|---|
| Thin border | px |
| Body font size | rem |
| Component-এর সাথে proportional padding | em |
| Container-এর অংশবিশেষ width | % |
| Screen-relative hero | vh/dvh বা min-height |
| Readable text width | ch |
| Grid columns | fr |
| Responsive font | clamp() + rem/vw |

এগুলো কঠোর নিয়ম নয়; design requirement ও accessibility অনুযায়ী বেছে নেবে।

## 11. Responsive sizing উদাহরণ

~~~css
.page {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

h1 {
  font-size: clamp(2rem, 4vw + 1rem, 4rem);
}

.card {
  padding: clamp(1rem, 2vw, 2rem);
}
~~~

এখানে width screen অনুযায়ী ছোট-বড় হয়, তবে 72rem-এর বেশি হয় না। clamp() minimum, preferred ও maximum value-এর মধ্যে size নিয়ন্ত্রণ করে।

## 12. Common Mistakes

- সবকিছু px-এ fixed করে responsive না রাখা।
- em nested scaling কীভাবে কাজ করে না বোঝা।
- rem-কে সবসময় 16px ধরে নেওয়া।
- fr-কে যেকোনো property-তে length হিসেবে ব্যবহার করা।
- 100vw দিয়ে scrollbar overflow তৈরি করা।
- font-size-এর মতো property-তে unit ভুলে যাওয়া।

## 13. Practice Tasks

1. 300px parent-এর 50% child তৈরি করো।
2. em ও rem দিয়ে একই padding তৈরি করে parent font-size বদলাও।
3. 50vw ও 50% width-এর ফল তুলনা করো।
4. 100vh এবং 100dvh দিয়ে mobile browser-এ পরীক্ষা করো।
5. Grid-এ 1fr 2fr 1fr columns বানাও।
6. clamp() দিয়ে responsive heading তৈরি করো।

## References
- [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units)
- [MDN — Length](https://developer.mozilla.org/en-US/docs/Web/CSS/length)
- [MDN — Viewport-relative lengths](https://developer.mozilla.org/en-US/docs/Web/CSS/length#viewport-percentage_lengths)
- [web.dev — CSS units](https://web.dev/learn/css/sizing/)
