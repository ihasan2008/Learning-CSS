# > 13. CSS At-Rules

CSS At-Rule হলো `@` চিহ্ন দিয়ে শুরু হওয়া CSS Statement, যা Style Sheet-এর আচরণ বা নির্দিষ্ট Context নির্ধারণ করে।

সাধারণ Syntax:

```css
@name (condition) {
    /* CSS rules */
}
```

কিছু At-Rule Block-এর বদলে Semicolon দিয়ে শেষ হয়।

## 13.1 @import

অন্য CSS Style Sheet Import করে। সাধারণত অন্যান্য Rule-এর আগে ব্যবহার করতে হয় (অনুমোদিত Header Rule-এর পরে)।

```css
@import url("base.css");
```

বড় Project-এ Build Tool বা HTML `<link>` ব্যবহারে Loading ও Dependency নিয়ন্ত্রণ সহজ হতে পারে।

## 13.2 @media

Media Feature অনুযায়ী CSS Rule প্রয়োগ করে।

```css
@media (width >= 48rem) {
    .layout { display: grid; }
}
```

## 13.3 @font-face

নিজস্ব Font File Register করে।

```css
@font-face {
    font-family: "MyFont";
    src: url("my-font.woff2") format("woff2");
    font-display: swap;
}
```

## 13.4 @keyframes

CSS Animation-এর ধাপ নির্ধারণ করে।

```css
@keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
}
```

## 13.5 @supports

Browser কোনো CSS Feature সমর্থন করে কি না পরীক্ষা করে।

```css
@supports (display: grid) {
    .layout { display: grid; }
}
```

## 13.6 @layer

Cascade Layer তৈরি ও সাজায়। Layer-এর Order Cascade-এ গুরুত্বপূর্ণ।

```css
@layer reset, base, components, utilities;

@layer base {
    body { margin: 0; }
}
```

## 13.7 @page

Paged Media বা Print-এর Page Box Style নির্ধারণ করে।

```css
@media print {
    @page {
        margin: 1.5cm;
    }
}
```

## 13.8 @namespace

XML Namespace-ভিত্তিক Selector ব্যবহারের জন্য Namespace ঘোষণা করে। সাধারণ HTML/CSS Project-এ কম প্রয়োজন হয়।

## 13.9 @property

CSS Custom Property Register করে Syntax, Inheritance এবং Initial Value নির্ধারণ করে।

```css
@property --angle {
    syntax: "<angle>";
    inherits: false;
    initial-value: 0deg;
}
```

## 13.10 অন্যান্য গুরুত্বপূর্ণ At-Rules

* `@container` — Container Query
* `@scope` — নির্দিষ্ট Scope-এর মধ্যে Selector সীমাবদ্ধ করা
* `@starting-style` — আগে Style না থাকা Element-এর Entry Transition-এর Starting Style
* `@counter-style` — Custom Counter Style
* `@font-feature-values` — Font Feature Value Alias
* `@charset` — Encoding Declaration; CSS File-এর শুরুতে নির্দিষ্ট নিয়মে ব্যবহৃত, আধুনিক Web-এ UTF-8 অগ্রাধিকার
* `@viewport` — পুরোনো/অপ্রচলিত; HTML Viewport Meta ব্যবহার করুন

## At-Rule Categories

| Category | Examples |
|---|---|
| Conditional | @media, @supports, @container |
| Resource | @import, @font-face |
| Animation | @keyframes |
| Cascade | @layer |
| Scoping | @scope |
| Page / Print | @page |

## Best Practices

* At-Rule-এর সঠিক Syntax অনুসরণ করুন।
* @import-এর অপ্রয়োজনীয় Chain এড়িয়ে চলুন।
* Feature Query দিয়ে Fallback Strategy তৈরি করুন।
* Cascade Layer-এর Order শুরুতেই পরিকল্পনা করুন।
* Browser Compatibility পরীক্ষা করুন।

## সারসংক্ষেপ

At-Rules Style Sheet-এর নিয়ম ও Context নিয়ন্ত্রণ করে। Responsive Design-এর জন্য `@media`, Animation-এর জন্য `@keyframes`, Feature Detection-এর জন্য `@supports`, এবং Cascade Organization-এর জন্য `@layer` গুরুত্বপূর্ণ।

## References

* [MDN — CSS At-Rules](https://developer.mozilla.org/en-US/docs/Web/CSS/At-rule)
* [MDN — @media](https://developer.mozilla.org/en-US/docs/Web/CSS/@media)
