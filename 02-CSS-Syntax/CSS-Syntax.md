# > 2. CSS Syntax

## 2.1 CSS Rule-এর গঠন

CSS-এর একটি সাধারণ Style Rule-এর দুটি প্রধান অংশ: **Selector** এবং **Declaration Block**।

```css
selector {
  property: value;
}
```

- Selector: কোন Element-এ Style প্রয়োগ হবে।
- Declaration Block: `{ }`-এর ভেতরে এক বা একাধিক Declaration।
- Property: কোন বৈশিষ্ট্য পরিবর্তন হবে।
- Value: সেই বৈশিষ্ট্যের মান।
- Colon `:`: Property ও Value আলাদা করে।
- Semicolon `;`: Declaration শেষ করে।

## 2.2 Declaration ও Declaration Block

```css
h1 {
  color: navy;
  font-size: 2rem;
  text-align: center;
}
```

এখানে তিনটি Declaration আছে। প্রতিটি Declaration-এর format হলো `property: value;`। শেষ Declaration-এর Semicolon রাখা ভালো—পরে নতুন Declaration যোগ করা সহজ হয়।

## 2.3 Selector List / Grouping

```css
h1,
h2,
h3 {
  font-family: system-ui, sans-serif;
}
```

Comma দিয়ে একাধিক Selector একই Rule-এ লেখা যায়। Comma বাদ দিলে সেটি ভিন্ন descendant selector হয়ে যেতে পারে।

## 2.4 CSS Comments

```css
/* Section: Navigation */
.navbar {
  display: flex;
}
```

Comment Browser-এ Style হিসেবে প্রয়োগ হয় না। বড় stylesheet-এ Section বোঝাতে comment কাজে লাগে।

## 2.5 Whitespace ও Formatting

CSS-এ indentation ও line break সাধারণত readability-এর জন্য; বেশিরভাগ ক্ষেত্রে এগুলো Rule-এর অর্থ বদলায় না। তবে string, URL এবং কিছু value-এর ভেতরের whitespace অর্থপূর্ণ হতে পারে।

Readable format:
```css
.card {
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 0.75rem;
}
```

## 2.6 Shorthand ও Longhand

একটি Shorthand Property একাধিক related Property একসাথে সেট করে।

```css
.card {
  margin: 1rem 2rem;
  border: 1px solid #ccc;
  background: white;
}
```

সমতুল্য Longhand উদাহরণ:
```css
.card {
  margin-top: 1rem;
  margin-right: 2rem;
  margin-bottom: 1rem;
  margin-left: 2rem;
  border-width: 1px;
  border-style: solid;
  border-color: #ccc;
  background-color: white;
}
```

সতর্কতা: Shorthand অনেক সময় সংশ্লিষ্ট Longhand-এর কিছু মান reset করে দিতে পারে। তাই আগে-পরে Declaration-এর order বুঝে ব্যবহার করো।

## 2.7 CSS Cascade

একই Element-এর একই Property-তে একাধিক Declaration প্রযোজ্য হলে Browser Cascade Algorithm ব্যবহার করে। সহজভাবে মনে রাখো: Origin/Importance, Cascade Layer, Specificity এবং Source Order—সব বিবেচিত হয়; শুধু “শেষে লেখা Rule সবসময় জেতে” সত্য নয়।

```css
p { color: gray; }
.note { color: blue; }
p.note { color: green; }
```

একটি `<p class="note">`-এর ক্ষেত্রে `p.note` বেশি Specific হওয়ায় সবশেষে না থাকলেও সেটি জিতবে।

## 2.8 Specificity-এর ধারণা

সাধারণ তুলনায়:
- Inline style-এর Specificity সাধারণ stylesheet selector-এর চেয়ে বেশি।
- ID Selector
- Class, Attribute ও Pseudo-class
- Type ও Pseudo-element

Specificity-কে সংখ্যার মতো যোগ করে ভুল তুলনা করবে না; Cascade layer এবং `!important`-এর নিয়মও আছে। `:where()`-এর Specificity শূন্য; `:is()`, `:not()`, `:has()` তাদের argument selector list-এর সর্বোচ্চ Specificity গ্রহণ করে।

## 2.9 Inheritance

কিছু Property Parent থেকে Child-এ inherit হয়—যেমন `color` ও `font-family`; অন্যগুলো সাধারণত inherit হয় না—যেমন `margin`, `padding`, `border`।

```css
body {
  color: #222;
  font-family: Arial, sans-serif;
}
```

Child Element-গুলো সাধারণত এই Text Color ও Font পাবে, যদি অন্য Rule override না করে।

## 2.10 CSS Rule Invalid হলে

ভুল Property বা Value থাকলে Browser সাধারণত সেই Declaration বাদ দেয়; পুরো stylesheet সবসময় বাতিল হয় না। তবে malformed block বা parsing error পরবর্তী অংশের parsing-এ প্রভাব ফেলতে পারে। DevTools-এর Console/Styles Panel দেখো।

## 2.11 Best Practices

- Property-গুলো এক Declaration-এ এক লাইন করে লেখো।
- Consistent indentation রাখো।
- একই Selector অকারণে বারবার লিখো না।
- Specificity কম ও predictable রাখো।
- `!important` দিয়ে conflict ঢেকে না রেখে মূল কারণ ঠিক করো।
- Shorthand ব্যবহারের আগে কোন Longhand reset হচ্ছে বুঝে নাও।

## Practice Tasks

1. একটি Heading-এ ৪টি Declaration লেখো।
2. তিনটি Selector Group করে একই Font দাও।
3. একই Element-এ conflicting Color Rule লিখে Cascade পরীক্ষা করো।
4. Parent-এ `color` এবং `margin` দিয়ে Inheritance পার্থক্য দেখো।
5. একটি shorthand declaration-কে longhand-এ রূপান্তর করো।

## References

- [MDN — CSS Syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax)
- [MDN — Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
- [MDN — Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
- [MDN — Inheritance](https://developer.mozilla.org/en-US/docs/Web/CSS/inheritance)
- [MDN — Shorthand properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties)
