# অধ্যায় 07 — CSS Values

## 1. CSS Value কী?

CSS property-এর পরে যে মান দেওয়া হয় সেটিই value। যেমন:

~~~css
.card {
  width: 300px;
  color: blue;
  display: flex;
}
~~~

এখানে 300px, blue ও flex হলো value। Property অনুযায়ী valid value আলাদা হয়। width-এ color দেওয়া যাবে না; color-এ 300px দেওয়া যাবে না।

## 2. Value-এর সাধারণ ধরন

| Value type | Example | কোথায় দেখা যায় |
|---|---|---|
| Keyword | auto, none, block | অনেক property |
| Length | 20px, 2rem | size ও spacing |
| Percentage | 50% | relative sizing |
| Number | 1.5, 700 | opacity, line-height, weight |
| Color | red, #fff, rgb(...) | color properties |
| URL | url("image.png") | image/resource |
| Function | calc(), clamp() | calculation ও dynamic values |
| String | "Open" | content ও font family |

প্রতিটি property-এর documentation-এ accepted value type উল্লেখ থাকে।

## 3. auto কী?

auto হলো keyword; এর অর্থ property অনুযায়ী browser বা layout algorithm size/behavior নির্ধারণ করবে।

~~~css
.container {
  width: auto;
  margin-inline: auto;
}
~~~

width: auto block element-কে available inline space ব্যবহার করতে দিতে পারে। margin-inline: auto নির্দিষ্ট width-এর block element-কে মাঝখানে রাখতে পারে।

auto সব property-তে একই অর্থ দেয় না। তাই যে property-তে ব্যবহার করছ তার নিয়ম পড়বে।

## 4. CSS-wide keywords

### initial
Property-কে তার specification-defined initial value দেয়।

~~~css
.title {
  color: initial;
}
~~~

### inherit
Parent-এর computed value গ্রহণ করে।

~~~css
.child {
  color: inherit;
}
~~~

### unset
Property inherited হলে inherit-এর মতো, না হলে initial-এর মতো কাজ করে।

~~~css
.box {
  border-color: unset;
}
~~~

### revert
বর্তমান cascade origin-এর styling থেকে আগের origin-এর cascade result-এ ফিরে যায়।

### revert-layer
বর্তমান cascade layer-এর প্রভাব বাদ দিয়ে আগের layer/origin অনুযায়ী value নির্ধারণ করে।

এগুলোকে একে অপরের বিকল্প মনে কোরো না; cascade-এর ভিন্ন পরিস্থিতিতে কাজে লাগে।

## 5. calc() — হিসাব করা

calc() CSS value-এর মধ্যে arithmetic expression লিখতে দেয়।

~~~css
.main {
  width: calc(100% - 2rem);
  padding: calc(1rem + 1vw);
}
~~~

এখানে container-এর available width থেকে 2rem বাদ দেওয়া হয়েছে। calc()-এ +, -, *, / ব্যবহার করা যায়; operator-এর চারপাশে whitespace রাখা ভালো, বিশেষ করে + ও - এর ক্ষেত্রে।

## 6. min() ও max()

min() দেওয়া value-গুলোর মধ্যে ছোটটি নেয়; max() বড়টি নেয়।

~~~css
.container {
  width: min(90%, 70rem);
}

.sidebar {
  width: max(15rem, 25%);
}
~~~

min() দিয়ে content-এর maximum width সীমাবদ্ধ করা যায়। max() দিয়ে minimum size নিশ্চিত করা যায়।

## 7. clamp()

clamp(minimum, preferred, maximum) value-কে একটি সীমার মধ্যে রাখে।

~~~css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
~~~

- 2rem হলো minimum।
- 5vw হলো preferred fluid value।
- 4rem হলো maximum।

Screen ছোট-বড় হলে font fluidভাবে পরিবর্তিত হবে, কিন্তু minimum-এর নিচে বা maximum-এর ওপরে যাবে না।

## 8. var() ও Custom Property

var() custom property-এর value পড়ে।

~~~css
:root {
  --main-color: royalblue;
}

button {
  background: var(--main-color);
}
~~~

Fallback দেওয়া যায়:

~~~css
button {
  color: var(--button-text, white);
}
~~~

যদি --button-text valid custom property value না থাকে, fallback white ব্যবহৃত হবে। Variable-এর বিস্তারিত অধ্যায় 08-এ।

## 9. URL ও Image Values

~~~css
.hero {
  background-image: url("../images/hero.jpg");
}
~~~

url() দিয়ে external বা local resource reference করা হয়। Relative URL সাধারণত stylesheet file-এর location-এর তুলনায় resolve হয়, HTML file-এর তুলনায় নয়—এটি নতুনদের সাধারণ ভুলের একটি কারণ।

## 10. Gradient Values

Gradient হলো CSS image value; আলাদা image file ছাড়াই color transition তৈরি করে।

~~~css
.banner {
  background-image: linear-gradient(90deg, #1d4ed8, #9333ea);
}
~~~

আরও function: radial-gradient(), conic-gradient(), repeating-linear-gradient()।

## 11. Function value কীভাবে পড়বে?

একটি function-এর নামের পরে parentheses-এর ভেতরে argument থাকে। যেমন:

~~~css
.card {
  width: min(100% - 2rem, 60rem);
  color: rgb(20 40 80 / 90%);
  transform: translateX(10px) rotate(2deg);
}
~~~

- min() width-এর সীমা নির্ধারণ করে।
- rgb() color তৈরি করে।
- translateX() ও rotate() transform নির্ধারণ করে।

## 12. Computed ও Used Values-এর ধারণা

CSS value cascade এবং inheritance-এর পরে computed value-তে রূপ নেয়। Layout-এর সময় কিছু value ব্যবহৃত বা resolved হয়; screen-এ render হওয়ার ফল আরও নির্দিষ্ট হতে পারে। DevTools-এর Computed panel final computed property দেখতে সাহায্য করে।

## 13. Common Mistakes
- ভুল property-তে value ব্যবহার।
- length প্রয়োজন অথচ unit না দেওয়া।
- calc() expression-এ + বা - operator-এর পাশে whitespace না রাখা।
- min(), max(), clamp()-এর argument order ভুল।
- variable fallback-কে সব ধরনের invalid value-এর universal fix মনে করা।
- url() path ভুল বোঝা।

## 14. Practice
1. width: calc(100% - 40px) দিয়ে responsive box বানাও।
2. min() দিয়ে maximum width দাও।
3. max() দিয়ে minimum card width দাও।
4. clamp() দিয়ে heading responsive করো।
5. initial, inherit ও unset পরীক্ষা করো।
6. url() দিয়ে background image যোগ করো।

## References
- [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units)
- [MDN — CSS-wide keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions)
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc)
- [MDN — min()](https://developer.mozilla.org/en-US/docs/Web/CSS/min)
- [MDN — max()](https://developer.mozilla.org/en-US/docs/Web/CSS/max)
- [MDN — clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
