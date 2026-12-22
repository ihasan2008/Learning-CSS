# > 2. CSS Syntax

CSS Syntax হলো CSS Rule লেখার নির্দিষ্ট নিয়ম। Browser এই Syntax অনুসরণ করে Style Sheet পড়ে এবং HTML Element-এর উপর Style প্রয়োগ করে।

## CSS Rule-এর গঠন

একটি CSS Rule সাধারণত একটি **Selector** এবং একটি **Declaration Block** নিয়ে গঠিত।

```css
selector {
    property: value;
}
```

উদাহরণ:

```css
p {
    color: blue;
    font-size: 18px;
}
```

এখানে—

* `p` → Selector
* `{ ... }` → Declaration Block
* `color` → Property
* `blue` → Value
* `color: blue;` → Declaration

## Selector

Selector নির্ধারণ করে কোন HTML Element-এ Style প্রয়োগ হবে।

```css
h1 { color: purple; }
.note { background-color: yellow; }
#header { padding: 20px; }
```

## Property ও Value

**Property** বলে দেয় কোন বৈশিষ্ট্য পরিবর্তন হবে; **Value** বলে দেয় সেই বৈশিষ্ট্যের মান কী হবে।

```css
.box {
    width: 300px;
    height: 150px;
    background-color: lightgray;
}
```

## Declaration

একটি Declaration-এর গঠন:

```css
property: value;
```

একটি Rule-এর মধ্যে একাধিক Declaration থাকতে পারে। প্রতিটি Declaration-এর শেষে Semicolon ব্যবহার করুন।

## CSS Comments

Comment Code-এর ব্যাখ্যা বা নোট লেখার জন্য ব্যবহার করা হয়। Browser Comment-কে Style হিসেবে প্রয়োগ করে না।

```css
/* This is a CSS comment */

/*
   This is a
   multi-line comment.
*/
```

CSS-এ HTML-এর মতো `<!-- -->` Comment Syntax ব্যবহার করা হয় না।

## একাধিক Selector একসাথে লেখা

Comma দিয়ে একাধিক Selector Group করা যায়।

```css
h1, h2, h3 {
    font-family: Arial, sans-serif;
    color: navy;
}
```

## Whitespace ও Formatting

CSS-এ সাধারণত Space, Tab এবং Newline Formatting-এর জন্য ব্যবহার করা যায়।

```css
.card {
    padding: 16px;
    margin: 12px;
}
```

Property-এর নাম সাধারণত lowercase এবং একাধিক শব্দ হলে kebab-case ব্যবহার করা হয়: `background-color`, `font-size`।

## CSS Rule কীভাবে Match হয়?

Browser Selector-এর মাধ্যমে Element খুঁজে Rule Match করে। কোনো Element-এর জন্য একাধিক Rule প্রযোজ্য হলে Cascade, Specificity, Importance, Layer এবং Source Order সিদ্ধান্তে ভূমিকা রাখে।

```css
p { color: black; }
.message { color: green; }
#intro { color: blue; }
```

একই Element-এ তিনটি Selector-ই Match করলে সাধারণ অবস্থায় বেশি Specific Selector-এর Rule জয়ী হয়। তবে Cascade-এর অন্যান্য ধাপও বিবেচ্য।

## CSS Syntax Errors

ভুল উদাহরণ:

```css
/* ভুল: colon নেই */
p {
    color red;
}

/* ভুল: value নেই */
h1 {
    color:;
}
```

সঠিক উদাহরণ:

```css
p {
    color: red;
}
```

একটি Declaration ভুল হলে Browser সাধারণত সেই Declaration বাদ দেয়; অন্য বৈধ Declaration কাজ করতে পারে।

## Best Practices

* প্রতিটি Rule-এর Declaration আলাদা লাইনে লিখুন।
* Declaration-এর শেষে Semicolon রাখুন।
* Indentation ধারাবাহিক রাখুন।
* Comment দিয়ে বড় Section আলাদা করুন।
* CSS Validator ও Browser DevTools দিয়ে Error পরীক্ষা করুন।

## সারসংক্ষেপ

CSS Rule-এর মূল কাঠামো হলো Selector, Declaration Block, Property এবং Value। Syntax সঠিক না হলে Browser সংশ্লিষ্ট Declaration উপেক্ষা করতে পারে। পরিষ্কার Formatting এবং সঠিক Naming CSS পড়া ও Maintain করা সহজ করে।

## References

* [MDN — CSS Syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Syntax)
* [MDN — CSS Comments](https://developer.mozilla.org/en-US/docs/Web/CSS/Comments)
