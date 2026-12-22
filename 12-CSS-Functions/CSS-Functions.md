# অধ্যায় 12 — CSS Functions

## 1. CSS Function কী?
CSS function হলো এমন value expression, যার নামের পরে parentheses-এর মধ্যে argument থাকে। Function browser-কে calculation, color generation, resource reference বা transform operation করতে বলে।

~~~css
.container {
  width: calc(100% - 2rem);
  color: rgb(20 40 80);
  transform: translateX(10px);
}
~~~

এখানে calc(), rgb() ও translateX() function।

## 2. calc()
calc() বিভিন্ন unit-এর value নিয়ে calculation করতে পারে।

~~~css
.main {
  width: calc(100% - 2rem);
  padding: calc(1rem + 1vw);
}
~~~

এটি percentage-এর সাথে fixed length যোগ/বিয়োগ করতে কাজে লাগে। + ও - operator-এর দুই পাশে whitespace রাখবে।

## 3. min()
min() argument-গুলোর মধ্যে সবচেয়ে ছোট value নেয়।

~~~css
.container {
  width: min(90%, 70rem);
}
~~~

Container screen-এর 90% পর্যন্ত বড় হতে পারে, কিন্তু 70rem ছাড়াবে না।

## 4. max()
max() argument-গুলোর মধ্যে সবচেয়ে বড় value নেয়।

~~~css
.panel {
  width: max(20rem, 50%);
}
~~~

এটি minimum size নিশ্চিত করতে পারে; ছোট screen-এ overflow হচ্ছে কি না পরীক্ষা করবে।

## 5. clamp()
clamp(minimum, preferred, maximum) preferred value-কে minimum ও maximum-এর মধ্যে রাখে।

~~~css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}
~~~

Viewport বাড়লে font size fluidভাবে বাড়ে, তবে 2rem-এর নিচে বা 4rem-এর উপরে যায় না।

## 6. var()
var() custom property-এর value নেয়।

~~~css
:root {
  --brand: #2457c5;
}

.button {
  background: var(--brand, blue);
}
~~~

প্রথম argument variable name; দ্বিতীয় optional fallback। Custom property অধ্যায়ে scope, inheritance ও fallback বিস্তারিত আছে।

## 7. Color Functions

~~~css
.box {
  color: rgb(255 0 0);
  background: rgb(0 0 0 / 50%);
  border-color: hsl(220 80% 45%);
}
~~~

Modern color functions-এর মধ্যে color(), lab(), lch(), oklab(), oklch() আছে। এগুলো perceptual color tuning বা wide-gamut color-এর কাজে উপযোগী হতে পারে। Browser support যাচাই করবে।

## 8. url()
url() external বা local resource reference করে।

~~~css
.hero {
  background-image: url("../images/hero.jpg");
}
~~~

Relative URL সাধারণত stylesheet file-এর অবস্থানের তুলনায় resolve হয়। Path ভুল হলে image load হবে না।

## 9. attr()
attr() element-এর attribute থেকে value পড়তে পারে। Generated content-এ পরিচিত ব্যবহার:

~~~css
.tooltip::after {
  content: attr(data-label);
}
~~~

~~~html
<button data-label="Save changes">Save</button>
~~~

গুরুত্বপূর্ণ accessible text শুধু pseudo-element content-এ রেখো না। Typed attr() capability ও support সম্পর্কে MDN compatibility তথ্য পড়বে।

## 10. Gradient Functions
Gradient function image তৈরি করে; আলাদা image file লাগে না।

~~~css
.linear {
  background: linear-gradient(90deg, blue, purple);
}

.radial {
  background: radial-gradient(circle, white, skyblue);
}

.conic {
  background: conic-gradient(red, yellow, green, blue, red);
}
~~~

আরও function: repeating-linear-gradient(), repeating-radial-gradient(), repeating-conic-gradient()।

## 11. Transform Functions
~~~css
.box {
  transform: translateX(10px) translateY(5px) rotate(5deg) scale(1.1);
}
~~~

Common function: translate(), translateX(), translateY(), rotate(), rotateX(), rotateY(), scale(), scaleX(), scaleY(), skew(), matrix(), perspective()।

Function-এর order গুরুত্বপূর্ণ। rotate তারপর translate এবং translate তারপর rotate একই ফল নাও দিতে পারে।

## 12. Math ও Trigonometric Functions
Modern CSS-এ আরও math function আছে:
- round(), mod(), rem()
- abs(), sign()
- sin(), cos(), tan()
- asin(), acos(), atan(), atan2()
- pow(), sqrt(), hypot()
- log(), exp()

এসব advanced layout ও animation calculation-এ ব্যবহার হতে পারে। সব feature সব browser-এ support নাও করতে পারে; MDN compatibility table দেখবে।

## 13. Function Nesting
এক function-এর মধ্যে অন্য function ব্যবহার করা যায়।

~~~css
.card {
  width: min(100% - 2rem, 70rem);
  padding: clamp(1rem, 2vw, 2rem);
  background: linear-gradient(
    135deg,
    rgb(20 40 80 / 95%),
    rgb(80 40 150 / 90%)
  );
}
~~~

Nested function পড়তে indentation ও line break ব্যবহার করো।

## 14. Common Mistakes
- Parentheses বন্ধ না করা।
- calc() এ + বা - এর পাশে whitespace না রাখা।
- min/max/clamp argument order ভুল।
- url() relative path ভুল বোঝা।
- transform function order-এর প্রভাব না বোঝা।
- unsupported modern function fallback ছাড়া ব্যবহার।

## 15. Practice
1. calc() দিয়ে viewport width থেকে 32px বাদ দাও।
2. min() দিয়ে container maximum width দাও।
3. max() দিয়ে card-এর minimum width নির্ধারণ করো।
4. clamp() দিয়ে fluid heading বানাও।
5. তিন ধরনের gradient তৈরি করো।
6. translate, rotate ও scale একসাথে প্রয়োগ করো।
7. attr() দিয়ে data attribute-এর value pseudo-element-এ দেখাও।

## References
- [MDN — CSS Functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions)
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc)
- [MDN — clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
- [MDN — CSS Color Values](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
- [MDN — Transform functions](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function)
