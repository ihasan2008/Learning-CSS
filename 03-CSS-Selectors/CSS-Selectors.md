# > 3. CSS Selectors

CSS Selector হলো এমন Pattern, যার মাধ্যমে HTML Document-এর এক বা একাধিক Element নির্বাচন করে তাদের উপর CSS Rule প্রয়োগ করা হয়।

## 3.1 Basic Selectors

| Selector | কাজ | Example |
|---|---|---|
| Universal | সব Element | `*` |
| Type / Element | নির্দিষ্ট Tag | `p` |
| Class | নির্দিষ্ট Class | `.card` |
| ID | নির্দিষ্ট ID | `#header` |
| Grouping | একাধিক Selector | `h1, p` |

```css
* { box-sizing: border-box; }
p { color: #333; }
.card { padding: 16px; }
#main-title { font-size: 2rem; }
h1, h2 { font-family: sans-serif; }
```

Class সাধারণত পুনরায় ব্যবহারযোগ্য Styling-এর জন্য ভালো। একটি HTML Document-এ ID Unique হওয়া উচিত।

## 3.2 Combinators

Combinator একাধিক Selector-এর মধ্যে Relationship নির্ধারণ করে।

| Combinator | অর্থ | Example |
|---|---|---|
| Descendant (space) | ভিতরের যেকোনো স্তরের Element | `.card p` |
| Child (`>`) | সরাসরি Child | `.menu > li` |
| Next Sibling (`+`) | পরের Immediate Sibling | `h2 + p` |
| Subsequent Sibling (`~`) | পরবর্তী সব Matching Sibling | `h2 ~ p` |

```css
article p { line-height: 1.6; }
ul > li { list-style: square; }
h2 + p { font-weight: bold; }
h2 ~ p { color: #555; }
```

## 3.3 Attribute Selectors

Attribute-এর উপস্থিতি বা Value অনুসারে Element নির্বাচন করে।

| Selector | কাজ |
|---|---|
| `[attr]` | Attribute আছে |
| `[attr="value"]` | Exact Value |
| `[attr~="value"]` | Space-separated শব্দ |
| `[attr|="value"]` | Exact বা value- দিয়ে শুরু |
| `[attr^="value"]` | Value দিয়ে শুরু |
| `[attr$="value"]` | Value দিয়ে শেষ |
| `[attr*="value"]` | Value-এর মধ্যে রয়েছে |

```css
input[required] { border-color: crimson; }
a[href^="https"] { color: green; }
img[alt] { outline: 1px solid transparent; }
```

## 3.4 Pseudo-Classes

Pseudo-Class Element-এর বিশেষ State, Position বা Condition অনুযায়ী Element নির্বাচন করে।

### Link ও Interaction

* `:link` — Unvisited Link
* `:visited` — Visited Link
* `:hover` — Pointer Hover
* `:active` — সক্রিয় অবস্থায়
* `:focus` — Focus পাওয়া Element
* `:focus-visible` — Browser-এর Focus Indicator দেখানোর উপযোগী Focus
* `:focus-within` — নিজে বা Descendant Focus পেলে

### Structural

* `:first-child`, `:last-child`, `:only-child`
* `:nth-child(n)`, `:nth-last-child(n)`
* `:first-of-type`, `:last-of-type`, `:nth-of-type(n)`
* `:empty`, `:root`

### Form ও State

* `:checked`, `:disabled`, `:enabled`
* `:required`, `:optional`
* `:valid`, `:invalid`
* `:in-range`, `:out-of-range`
* `:read-only`, `:read-write`
* `:placeholder-shown`

### Logical ও Modern

* `:not(selector)`
* `:is(selector-list)`
* `:where(selector-list)`
* `:has(relative-selector-list)`
* `:defined`

```css
a:hover { text-decoration: underline; }
button:focus-visible { outline: 3px solid orange; }
li:nth-child(odd) { background: #f4f4f4; }
input:invalid { border-color: red; }
.card:has(img) { padding-top: 0; }
```

## 3.5 Pseudo-Elements

Pseudo-Element Element-এর নির্দিষ্ট অংশ বা Generated Content নির্বাচন করে। আধুনিক Syntax-এ সাধারণত Double Colon (`::`) ব্যবহার হয়।

* `::before` — Content-এর আগে Generated Content
* `::after` — Content-এর পরে Generated Content
* `::first-letter` — প্রথম অক্ষর
* `::first-line` — প্রথম লাইন
* `::selection` — User Selected Text
* `::placeholder` — Input Placeholder
* `::marker` — List Marker
* `::backdrop` — Top Layer Element-এর Backdrop
* `::file-selector-button` — File Input Button

```css
.note::before {
    content: "Note: ";
    font-weight: bold;
}

p::first-letter {
    font-size: 2em;
}
```

## 3.6 Specificity

Specificity হলো একই Element-এর জন্য একাধিক CSS Rule Match করলে Selector-এর গুরুত্ব নির্ধারণের একটি অংশ।

সাধারণ তুলনা (উচ্চ থেকে নিম্ন):

1. Inline Style
2. ID Selector
3. Class, Attribute ও Pseudo-Class
4. Type ও Pseudo-Element
5. Universal Selector-এর Specificity শূন্য

উদাহরণ: `#title` সাধারণত `.title`-এর চেয়ে বেশি Specific। তবে Cascade Origin, Importance এবং Cascade Layer-ও আগে বিবেচিত হয়। `:where()`-এর Specificity শূন্য; `:is()`, `:not()` ও `:has()` তাদের Argument-এর সর্বোচ্চ Specificity গ্রহণ করে।

## Best Practices

* Reusable Class Selector ব্যবহার করুন।
* অতিরিক্ত গভীর Descendant Selector এড়িয়ে চলুন।
* ID Selector দিয়ে সাধারণ Component Styling না করাই ভালো।
* Keyboard User-এর জন্য Focus Style রাখুন।
* Generated Content-কে গুরুত্বপূর্ণ তথ্যের একমাত্র উৎস করবেন না।

## সারসংক্ষেপ

Selectors HTML Element নির্বাচন করে। Basic Selector, Combinator, Attribute Selector, Pseudo-Class এবং Pseudo-Element ভালোভাবে বুঝলে CSS-এর অধিকাংশ Styling Target করা যায়। Specificity ও Cascade বুঝে Selector লিখুন।

## References

* [MDN — CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
* [MDN — Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)
