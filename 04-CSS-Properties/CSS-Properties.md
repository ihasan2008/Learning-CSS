# > 4. CSS Properties

## 4.1 Property কী?

CSS Property নির্ধারণ করে নির্বাচিত Element-এর কোন বৈশিষ্ট্য পরিবর্তন হবে। যেমন `color` Text Color, `width` Width এবং `display` Layout behavior নিয়ন্ত্রণ করে।

```css
.card {
  color: #222;
  background-color: white;
  width: min(100%, 30rem);
  padding: 1.25rem;
  border: 1px solid #ddd;
}
```

## 4.2 Text Properties

| Property | কাজ |
|---|---|
| `color` | Text Color |
| `text-align` | Horizontal alignment |
| `text-decoration` | Underline/line-through |
| `text-transform` | Uppercase/lowercase |
| `text-indent` | প্রথম লাইনের indentation |
| `text-shadow` | Text shadow |
| `letter-spacing` | অক্ষরের ব্যবধান |
| `word-spacing` | শব্দের ব্যবধান |
| `line-height` | Line-এর উচ্চতা |
| `white-space` | whitespace ও wrapping |
| `text-overflow` | Overflow text indicator |
| `overflow-wrap` | দীর্ঘ শব্দ ভাঙা |
| `word-break` | Word breaking behavior |

```css
.article {
  color: #252525;
  line-height: 1.7;
  text-align: start;
  overflow-wrap: anywhere;
}
.title {
  text-decoration: none;
  letter-spacing: -0.02em;
}
```

## 4.3 Font Properties

- `font-family`: Font stack।
- `font-size`: Text size।
- `font-style`: normal/italic।
- `font-weight`: Boldness।
- `font-variant`: Variant features।
- `font-stretch`: Font width।
- `font`: Shorthand।

```css
body {
  font-family: Inter, system-ui, sans-serif;
  font-size: 1rem;
  font-weight: 400;
}
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

## 4.4 Background Properties

`background-color`, `background-image`, `background-repeat`, `background-position`, `background-size`, `background-attachment`, `background-origin`, `background-clip`, `background-blend-mode`, shorthand `background`।

```css
.hero {
  background:
    linear-gradient(rgb(0 0 0 / 45%), transparent),
    url("../images/hero.jpg") center / cover no-repeat;
}
```

একাধিক Background Layer comma দিয়ে আলাদা হয়। প্রথম Layer সামনে থাকে।

## 4.5 Border ও Outline

Border-এর Property: `border-width`, `border-style`, `border-color`, `border-radius`, `border-top`, ইত্যাদি।

```css
.card {
  border: 1px solid #ddd;
  border-radius: 1rem;
}
button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 3px;
}
```

Outline সাধারণত Layout-এর জায়গা নেয় না; keyboard focus indicator হিসেবে গুরুত্বপূর্ণ। Focus outline সরিয়ে দিলে বিকল্প দৃশ্যমান Focus Style দিতে হবে।

## 4.6 Box Model

প্রতিটি CSS Box-এর চারটি প্রধান স্তর:
1. Content
2. Padding
3. Border
4. Margin

Default `content-box`-এ declared width শুধু content width। `border-box`-এ width-এর মধ্যে padding ও border অন্তর্ভুক্ত।

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

`margin` বাইরের spacing, `padding` ভেতরের spacing। Vertical margin collapse হতে পারে; Flex/Grid item-এ সাধারণ block margin collapsing হয় না।

## 4.7 Sizing Properties

`width`, `min-width`, `max-width`, `height`, `min-height`, `max-height`, `aspect-ratio`, `box-sizing`।

```css
.container {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}
.thumbnail {
  aspect-ratio: 16 / 9;
}
```

## 4.8 Display ও Visibility

- `display: block`, `inline`, `inline-block`
- `display: flex`, `inline-flex`
- `display: grid`, `inline-grid`
- `display: none`
- `visibility: hidden`
- `opacity: 0`

`display:none` Element-কে layout থেকে সরায়; `visibility:hidden` জায়গা রেখে লুকায়; `opacity:0` visual transparency দেয়, কিন্তু Element interaction/focus behavior নিজে থেকে বন্ধ করে না।

## 4.9 Positioning Properties

`position`: static, relative, absolute, fixed, sticky। সাথে `top`, `right`, `bottom`, `left`, logical inset properties ও `z-index`।

```css
.card { position: relative; }
.badge {
  position: absolute;
  inset-block-start: .75rem;
  inset-inline-end: .75rem;
}
```

Absolute Element সাধারণত normal flow থেকে বের হয় এবং containing block অনুযায়ী অবস্থান নেয়।

## 4.10 Float ও Clear

`float: left/right/none` মূলত Text-এর পাশে Image বা Element ভাসানোর জন্য। `clear` float-এর পাশ এড়াতে ব্যবহৃত হয়। Modern Page Layout-এর জন্য Flexbox/Grid বেশি উপযুক্ত।

## 4.11 Overflow

`overflow`, `overflow-x`, `overflow-y`, `overflow-wrap`, `text-overflow`।

```css
.panel {
  max-height: 20rem;
  overflow: auto;
}
.single-line {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## 4.12 Flexbox Properties

Container: `flex-direction`, `flex-wrap`, `flex-flow`, `justify-content`, `align-items`, `align-content`, `gap`।

Items: `flex-grow`, `flex-shrink`, `flex-basis`, `flex`, `align-self`, `order`।

## 4.13 Grid Properties

Container: `grid-template-columns`, `grid-template-rows`, `grid-template-areas`, `grid-auto-flow`, `grid-auto-columns`, `grid-auto-rows`, `gap), `justify-items`, `align-items), `place-items)।

Items: `grid-column`, `grid-row`, `grid-area`, `justify-self`, `align-self`।

## 4.14 Transform, Transition ও Animation

`transform`: translate, rotate, scale, skew।
`transition`: property change smooth করে।
`animation`: @keyframes-এর মাধ্যমে multi-step motion।

```css
.button {
  transition: transform 180ms ease, background-color 180ms ease;
}
.button:hover { transform: translateY(-2px); }
```

## 4.15 Filter, Object ও Cursor

- `filter`: blur(), brightness(), contrast(), grayscale(), drop-shadow()।
- `backdrop-filter`: Element-এর পেছনের দৃশ্যমান অংশে filter।
- `object-fit`: replaced content কীভাবে box পূরণ করবে।
- `object-position`: content alignment।
- `cursor`: pointer, not-allowed, text, grab ইত্যাদি।

```css
.avatar {
  width: 5rem;
  aspect-ratio: 1;
  object-fit: cover;
  border-radius: 50%;
}
```

## 4.16 আরও দরকারি Properties

| Group | Properties |
|---|---|
| Spacing | `margin`, `padding`, `gap` |
| List | `list-style`, `list-style-type`, `list-style-position` |
| Table | `border-collapse`, `border-spacing`, `table-layout` |
| Interaction | `pointer-events`, `user-select`, `resize`, `accent-color` |
| Layering | `z-index`, `isolation` |
| Motion | `scroll-behavior`, `scroll-snap-type`, `scroll-margin` |
| Logical | `margin-inline`, `padding-block`, `border-inline` |

## শেখার পদ্ধতি

প্রতিটি Property-এর জন্য পাঁচটি প্রশ্ন করো: এটি কী নিয়ন্ত্রণ করে? কোন Value গ্রহণ করে? কোন Element-এ প্রযোজ্য? অন্য Property-এর সাথে কী সম্পর্ক? Browser-এ পরিবর্তন করলে কী দেখা যায়?

## Practice Tasks

1. Profile Card তৈরি করে Box Model-এর প্রতিটি অংশ পরীক্ষা করো।
2. Navigation Bar Flexbox দিয়ে বানাও।
3. Product Gallery Grid দিয়ে বানাও।
4. Long text overflow সামলাও।
5. Focus, hover ও disabled button state style করো।

## References

- [MDN — CSS Properties Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference#properties)
- [MDN — Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model)
- [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN — Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN — CSS Display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
