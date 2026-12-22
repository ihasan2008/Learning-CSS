# অধ্যায় 02 — CSS Syntax

## 1. CSS Syntax কী?

Syntax মানে কোনো language লেখার নিয়ম। CSS-এ browser-কে তিনটি বিষয় জানাতে হয়:
1. কোন HTML element-কে লক্ষ্য করা হচ্ছে?
2. তার কোন বৈশিষ্ট্য পরিবর্তন হবে?
3. সেই বৈশিষ্ট্যের নতুন মান কী?

একটি সাধারণ CSS rule:

~~~css
p {
  color: blue;
  font-size: 18px;
}
~~~

এখানে p হলো Selector, color ও font-size হলো Property, blue ও 18px হলো Value। Curly braces-এর ভেতর Declaration Block থাকে।

## 2. Rule, Declaration ও Declaration Block

**Rule:** Selector এবং Declaration Block মিলে CSS Rule।

**Declaration:** একটি property এবং তার value-এর জোড়া।

**Declaration Block:** { এবং }-এর ভেতরের declaration-গুলোর অংশ।

~~~css
h1 {
  color: darkblue;
  font-size: 2rem;
  text-align: center;
}
~~~

এখানে একটি rule, একটি selector এবং তিনটি declaration আছে। Declaration-এর format হলো property: value;। Property ও value-এর মাঝে colon লাগে; declaration শেষ করতে semicolon ব্যবহার করো।

শেষ declaration-এর semicolon অনেক ক্ষেত্রে বাদ গেলেও সেটি রাখার অভ্যাস করো—নতুন declaration যোগ করা সহজ হয়।

## 3. একাধিক Selector একসাথে লেখা

একই style একাধিক selector-এ দিতে comma ব্যবহার হয়:

~~~css
h1,
h2,
h3 {
  font-family: Arial, sans-serif;
  color: #222;
}
~~~

এখানে h1, h2 ও h3 প্রত্যেকে একই style পাবে। Comma বাদ দিয়ে h1 h2 লিখলে অর্থ বদলে যায়: তখন h1-এর ভেতরের h2 descendant নির্বাচন হয়।

## 4. CSS Comments

~~~css
/* Header section */
.site-header {
  padding: 1rem;
}

/* Main content section */
.main-content {
  max-width: 70rem;
}
~~~

Comment browser-এ style হিসেবে প্রয়োগ হয় না। বড় stylesheet-এ section বোঝাতে ব্যবহার করো। CSS-এ // comment syntax নেই।

## 5. Whitespace ও Indentation

Line break ও indentation সাধারণত code পড়া সহজ করে। নিচের দুইটি সাধারণত একই ফল দেয়:

~~~css
.card { color: black; background: white; }
~~~

~~~css
.card {
  color: black;
  background: white;
}
~~~

দ্বিতীয়টি পড়া ও debug করা সহজ। তবে string বা কিছু value-এর ভেতরের whitespace অর্থপূর্ণ হতে পারে।

## 6. Shorthand ও Longhand

Shorthand property একাধিক সম্পর্কিত property একসাথে নির্ধারণ করে।

~~~css
.card {
  margin: 10px 20px;
  border: 1px solid #ccc;
}
~~~

margin: 10px 20px মানে:
- top = 10px
- right = 20px
- bottom = 10px
- left = 20px

Longhand:

~~~css
.card {
  margin-top: 10px;
  margin-right: 20px;
  margin-bottom: 10px;
  margin-left: 20px;
}
~~~

Shorthand code ছোট করে, কিন্তু কোনো shorthand সংশ্লিষ্ট longhand property-এর কিছু মান reset করতে পারে। তাই shorthand ব্যবহারের আগে সেটি কী কী sub-property নিয়ন্ত্রণ করে বোঝো।

## 7. Cascade — কোন CSS কার্যকর হবে?

একই element-এর একই property একাধিক rule সেট করতে পারে। Browser Cascade অনুসারে final value বেছে নেয়।

~~~css
p {
  color: gray;
}

.note {
  color: blue;
}

p.note {
  color: green;
}
~~~

HTML:

~~~html
<p class="note">Read this note.</p>
~~~

তিনটি rule-ই paragraph-এ match করে। কিন্তু p.note selector-এর specificity বেশি, তাই green কার্যকর হবে—যদিও সেটি .note-এর পরে লেখা।

Cascade-এ বিবেচিত হয়:
1. Declaration-এর origin—browser, user বা author।
2. Normal declaration নাকি !important।
3. Cascade layer-এর অবস্থান।
4. Selector specificity।
5. একই পর্যায়ে source order।

তাই “শেষে লেখা rule সবসময় জেতে” সত্য নয়।

## 8. Specificity সহজভাবে

Specificity হলো selector-এর অগ্রাধিকার হিসাবের একটি অংশ। সাধারণভাবে:
- ID selector: #main
- Class, attribute ও pseudo-class: .card, [disabled], :hover
- Type ও pseudo-element: p, ::before

~~~css
p { color: gray; }
.message { color: blue; }
p.message { color: green; }
~~~

p.message-এর specificity .message-এর চেয়ে বেশি। তবে cascade layer, origin ও importance-এর নিয়ম specificity-এর আগেও সিদ্ধান্ত নিতে পারে।

Modern selector:
- :where(...) match করলেও specificity শূন্য।
- :is(...), :not(...), :has(...) argument list-এর সর্বোচ্চ specificity গ্রহণ করে।

Specificity বাড়িয়ে conflict ঢেকে না রেখে selector সহজ রাখো।

## 9. Inheritance — Parent থেকে Child-এ Style

কিছু property parent element থেকে child-এ inherit হয়। যেমন color ও font-family সাধারণত inherit হয়।

~~~css
body {
  color: #222;
  font-family: Arial, sans-serif;
}
~~~

body-এর ভেতরের paragraph সাধারণত এই color ও font পাবে। কিন্তু margin, padding ও border সাধারণত inherit হয় না। Inheritance property-র নিয়মের উপর নির্ভর করে।

## 10. CSS-wide Keywords

| Keyword | অর্থ |
|---|---|
| initial | property-এর specification-defined initial value |
| inherit | parent-এর computed value নেয় |
| unset | inherited property হলে inherit, না হলে initial |
| revert | বর্তমান origin-এর styling আগের cascade origin অনুযায়ী ফিরিয়ে দেয় |
| revert-layer | বর্তমান cascade layer-এর প্রভাব আগের layer/origin অনুযায়ী ফিরিয়ে দেয় |

এগুলো CSS-wide keyword। auto, calc() ও clamp() সাধারণ value বা function; CSS-wide keyword নয়।

## 11. Invalid Declaration হলে কী হয়?

~~~css
p {
  color: bluish-red;
  font-size: 20px;
}
~~~

bluish-red valid color নয়, তাই browser সাধারণত color declaration বাদ দেয়। কিন্তু valid font-size declaration কার্যকর থাকতে পারে।

ভুলের সাধারণ কারণ:
- Property name ভুল।
- Value supported নয়।
- Unit প্রয়োজন কিন্তু দেওয়া হয়নি।
- Colon বা semicolon ভুল।
- Bracket বন্ধ করা হয়নি।

DevTools-এর Styles panel-এ invalid বা overridden declaration খুঁজে বের করো।

## 12. বাস্তব উদাহরণ: Article Style

~~~css
.article {
  width: min(100% - 2rem, 65rem);
  margin-inline: auto;
  color: #252525;
  font-family: system-ui, sans-serif;
}

.article h1,
.article h2 {
  line-height: 1.2;
}

.article p {
  line-height: 1.7;
  margin-block: 1rem;
}

.article a:hover {
  text-decoration: none;
}
~~~

- .article article container নির্বাচন করে।
- margin-inline: auto দুই পাশে automatic margin দেয়।
- .article h1 এবং .article h2 article-এর ভেতরের heading নির্বাচন করে।
- .article a:hover article-এর link hover করলে style দেয়।

## 13. নতুনদের সাধারণ ভুল

1. color = red লেখা—CSS-এ colon লাগে।
2. Curly brace বন্ধ না করা।
3. Selector group করতে comma না দেওয়া।
4. Property name ভুল লেখা।
5. font-size: 20 লেখা—সাধারণত 20px বা অন্য valid size দরকার।
6. শেষ rule সবসময় জেতে মনে করা।
7. !important দিয়ে সব conflict সমাধান করতে চাওয়া।

## 14. Practice Tasks

1. .box selector-এ পাঁচটি declaration লেখো।
2. h1, h2 ও h3-কে একই font দাও।
3. একই paragraph-এ তিনটি conflicting color rule লিখে কোনটি কার্যকর দেখো।
4. Parent-এ color ও margin দিয়ে child-এ কী inherit হয় পরীক্ষা করো।
5. margin shorthand-কে চারটি longhand property-তে লেখো।
6. initial, inherit ও unset ব্যবহার করে ফলাফল তুলনা করো।

## 15. নিজেকে প্রশ্ন করো
- Selector এবং property-এর পার্থক্য কী?
- Declaration-এর গঠন কী?
- Cascade ও specificity কি একই জিনিস?
- Inheritance কী?
- !important অকারণে ব্যবহার করা উচিত নয় কেন?

## References
- [MDN — CSS Syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax)
- [MDN — Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
- [MDN — Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
- [MDN — Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/inheritance)
- [MDN — Shorthand properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties)
