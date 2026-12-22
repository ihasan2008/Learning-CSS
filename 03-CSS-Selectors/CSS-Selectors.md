# > 3. CSS Selectors

## 3.1 Selector কী?

Selector হলো CSS Pattern, যা DOM-এর কোন Element-এ Rule প্রয়োগ হবে তা নির্ধারণ করে। Selector যত নির্দিষ্ট হবে, ভুল Element style হওয়ার ঝুঁকি তত কমবে।

## 3.2 Basic Selectors

| Selector | উদাহরণ | নির্বাচন করে |
|---|---|---|
| Universal | `*` | সব Element |
| Type | `p` | সব paragraph |
| Class | `.card` | class card-যুক্ত Element |
| ID | `#header` | id header-যুক্ত Element |
| Attribute | `[disabled]` | disabled attribute-যুক্ত Element |

```css
* { box-sizing: border-box; }
p { line-height: 1.6; }
.card { padding: 1rem; }
#main-header { background: #222; }
input[required] { border-color: crimson; }
```

সাধারণ styling-এর জন্য Class Selector-কে অগ্রাধিকার দাও; ID unique fragment বা scripting-এর জন্য বেশি উপযোগী।

## 3.3 Selector Grouping

```css
h1, h2, .section-title {
  font-family: system-ui, sans-serif;
}
```

Comma-separated list প্রতিটি Selector-কে আলাদাভাবে match করে।

## 3.4 Combinators

| Combinator | অর্থ | Example |
|---|---|---|
| Descendant (space) | যেকোনো গভীর descendant | `.menu a` |
| Child (`>`) | সরাসরি child | `.menu > li` |
| Next sibling (`+`) | ঠিক পরের sibling | `h2 + p` |
| Subsequent sibling (`~`) | পরের সব matching sibling | `h2 ~ p` |

```css
article p { color: #444; }
.list > li { margin-block: .5rem; }
h2 + p { font-weight: 600; }
h2 ~ p { max-width: 65ch; }
```

## 3.5 Attribute Selectors

```css
input[required] { border-color: red; }
a[target="_blank"] { text-decoration: underline; }
a[href^="https"] { color: green; }
img[src$=".svg"] { width: 2rem; }
[class*="button"] { cursor: pointer; }
```

- `[attr]`: Attribute আছে।
- `[attr="value"]`: Exact value।
- `[attr~="word"]`: Space-separated list-এ word।
- `[attr|="en"]`: Exact value বা hyphen-সহ prefix।
- `[attr^="start"]`: শুরুতে মেলে।
- `[attr$="end"]`: শেষে মেলে।
- `[attr*="part"]`: যেকোনো স্থানে substring মেলে।
- `i` flag case-insensitive comparison করতে পারে: `[type="TEXT" i]`।

## 3.6 Pseudo-classes

Pseudo-class Element-এর State, User Interaction বা DOM Position অনুযায়ী match করে।

### User action / state

```css
a:hover { color: tomato; }
button:focus-visible { outline: 3px solid royalblue; }
input:focus { border-color: royalblue; }
button:disabled { opacity: .5; cursor: not-allowed; }
input:checked { accent-color: seagreen; }
```

### Structural

```css
li:first-child { font-weight: bold; }
li:last-child { border-bottom: 0; }
li:nth-child(odd) { background: #f5f5f5; }
p:only-child { margin: 0; }
```

গুরুত্বপূর্ণ: `:nth-child()` parent-এর child position গণনা করে; `:nth-of-type()` একই Element type-এর position গণনা করে।

### Form validation

```css
input:required { border-left: 3px solid orange; }
input:valid { border-color: seagreen; }
input:invalid { border-color: crimson; }
input:placeholder-shown { background: #fafafa; }
```

### Modern logical pseudo-classes

- `:not(selector)`: নির্দিষ্ট Selector বাদ দেয়।
- `:is(A, B)`: Selector list সহজ করে; specificity argument অনুযায়ী।
- `:where(A, B)`: `:is()`-এর মতো match, কিন্তু specificity শূন্য।
- `:has(selector)`: relative selector match হলে parent/subject নির্বাচন করতে পারে।

```css
.card:has(img) { padding-top: 0; }
:is(h1, h2, h3) { line-height: 1.2; }
:where(article, section) p { margin-block: 1rem; }
button:not(:disabled) { cursor: pointer; }
```

## 3.7 Pseudo-elements

Pseudo-element Element-এর নির্দিষ্ট অংশ বা generated content style করে। আধুনিক syntax-এ double colon ব্যবহার করো।

```css
p::first-letter { font-size: 2em; }
p::first-line { font-weight: bold; }
.card::before { content: "New"; }
.card::after { content: ""; display: block; }
::selection { background: gold; color: black; }
input::placeholder { color: #777; }
li::marker { color: tomato; }
```

`::before` ও `::after`-এর generated content-এর জন্য `content` লাগে। গুরুত্বপূর্ণ তথ্য শুধু generated content-এ রেখো না; Screen Reader/semantic content-এর জন্য HTML-এ রাখো।

## 3.8 Selector Specificity

একই Cascade Context-এ সাধারণত ID Selector > Class/Attribute/Pseudo-class > Type/Pseudo-element। `:where()` শূন্য Specificity; `:is()`, `:not()`, `:has()` argument-এর সর্বোচ্চ Specificity নেয়। Specificity ছাড়াও origin, importance, layer ও source order গুরুত্বপূর্ণ।

## 3.9 Best Practices

- Reusable class name ব্যবহার করো।
- অতিরিক্ত deep nesting এড়াও।
- Styling-এর জন্য অকারণে ID ব্যবহার কোরো না।
- Pseudo-class-এ keyboard focus state নিশ্চিত করো।
- Generated content-এ essential text রেখো না।
- Complex selector DevTools-এ পরীক্ষা করো।

## Practice Tasks

1. Class, ID, Type ও Attribute Selector দিয়ে Profile Card style করো।
2. Descendant এবং Child Selector-এর পার্থক্য পরীক্ষা করো।
3. `:hover`, `:focus-visible`, `:disabled` দিয়ে accessible button বানাও।
4. `:nth-child()` দিয়ে striped table তৈরি করো।
5. `:has()`, `:is()`, `:where()` browser support যাচাই করে পরীক্ষা করো।

## References

- [MDN — Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)
- [MDN — Selectors Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference#selectors)
- [MDN — Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
- [MDN — Pseudo-elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-elements)
- [CSS Diner — Interactive selector game](https://flukeout.github.io/)
