# > 4. CSS Properties

CSS Property হলো Element-এর কোন বৈশিষ্ট্য পরিবর্তন হবে তা নির্ধারণকারী নাম। Property-এর সাথে Value লিখে Declaration তৈরি হয়: `property: value;`।

## 4.1 Text Properties

* `color` — Text Color
* `text-align` — Horizontal Alignment
* `text-decoration` — Underline, Overline, Line-through
* `text-transform` — Uppercase, Lowercase, Capitalize
* `text-indent` — প্রথম লাইনের Indent
* `text-shadow` — Text Shadow
* `text-overflow` — Overflow Text-এর আচরণ
* `letter-spacing` — অক্ষরের ব্যবধান
* `word-spacing` — শব্দের ব্যবধান
* `line-height` — Line-এর উচ্চতা
* `white-space` — Whitespace ও Wrapping
* `overflow-wrap` — দীর্ঘ শব্দ ভাঙা
* `word-break` — শব্দ ভাঙার নিয়ম
* `direction`, `vertical-align`

## 4.2 Font Properties

* `font-family`, `font-size`, `font-weight`, `font-style`
* `font-variant`, `font-stretch`, `font-feature-settings`
* `font-kerning`, `font-optical-sizing`, `font` (shorthand)

```css
body {
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
}
```

## 4.3 Background Properties

* `background-color`, `background-image`, `background-repeat`
* `background-position`, `background-size`, `background-attachment`
* `background-origin`, `background-clip`, `background-blend-mode`
* `background` (shorthand)

## 4.4 Border Properties

* `border`, `border-width`, `border-style`, `border-color`
* `border-radius`, `border-top`, `border-right`
* `border-bottom`, `border-left`, `border-image`

## 4.5 Box Model Properties

* `width`, `height`, `min-width`, `max-width`
* `min-height`, `max-height`
* `margin`, `padding`, `box-sizing`
* `box-shadow`

Box Model-এর অংশ: Content → Padding → Border → Margin। `box-sizing: border-box` দিলে Declared Width/Height-এর মধ্যে Padding ও Border অন্তর্ভুক্ত হয়।

## 4.6 Outline Properties

* `outline`, `outline-width`, `outline-style`
* `outline-color`, `outline-offset`

Outline Box Model-এর জায়গা দখল করে না। Focus Indicator অকারণে সরিয়ে ফেলবেন না।

## 4.7 Display Properties

প্রধান Value: `block`, `inline`, `inline-block`, `none`, `flex`, `inline-flex`, `grid`, `inline-grid`, `flow-root`, `contents`, `table`, `list-item`।

## 4.8 Position Properties

* `position`: `static`, `relative`, `absolute`, `fixed`, `sticky`
* `top`, `right`, `bottom`, `left`, `inset`
* `z-index`

## 4.9 Float ও Clear

* `float`: `left`, `right`, `none`, `inline-start`, `inline-end`
* `clear`: Float-এর পাশে Flow আটকায়।

Float মূলত Text Wrapping-এর জন্য; আধুনিক Page Layout-এ Flexbox বা Grid ব্যবহার করুন।

## 4.10 Overflow Properties

* `overflow`, `overflow-x`, `overflow-y`
* `overflow-clip-margin`
* Value: `visible`, `hidden`, `clip`, `scroll`, `auto`

## 4.11 Flexbox Properties

Container: `display: flex`, `flex-direction`, `flex-wrap`, `flex-flow`, `justify-content`, `align-items`, `align-content`, `gap`, `row-gap`, `column-gap`।

Item: `order`, `flex`, `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`।

## 4.12 Grid Properties

Container: `grid-template-columns`, `grid-template-rows`, `grid-template-areas`, `grid-auto-columns`, `grid-auto-rows`, `grid-auto-flow`, `grid`, `gap`, `justify-items`, `align-items`, `place-items`, `justify-content`, `align-content`।

Item: `grid-column`, `grid-row`, `grid-area`, `justify-self`, `align-self`, `place-self`।

## 4.13 Transform Properties

* `transform`, `transform-origin`, `transform-style`
* `translate`, `rotate`, `scale`
* `perspective`, `perspective-origin`, `backface-visibility`

## 4.14 Transition Properties

* `transition`, `transition-property`
* `transition-duration`, `transition-timing-function`
* `transition-delay`

## 4.15 Animation Properties

* `animation`, `animation-name`, `animation-duration`
* `animation-timing-function`, `animation-delay`
* `animation-iteration-count`, `animation-direction`
* `animation-fill-mode`, `animation-play-state`, `animation-composition`

## 4.16 Filter Properties

* `filter` — blur, brightness, contrast, grayscale, hue-rotate, invert, opacity, saturate, sepia, drop-shadow
* `backdrop-filter` — Element-এর পেছনের দৃশ্যমান অংশে Filter

## 4.17 Object Properties

* `object-fit`: fill, contain, cover, none, scale-down
* `object-position`: Image/Video Content-এর Position

## 4.18 Cursor Properties

`cursor`: auto, default, pointer, text, move, grab, grabbing, not-allowed, wait, progress, crosshair, zoom-in, zoom-out।

## 4.19 Miscellaneous Properties

* `opacity`, `visibility`, `content`
* `list-style`, `list-style-type`, `list-style-position`
* `resize`, `user-select`, `pointer-events`
* `aspect-ratio`, `accent-color`, `caret-color`
* `scroll-behavior`, `scroll-margin`, `scroll-padding`
* `isolation`, `contain`, `container-type`
* `appearance`, `will-change` (সতর্কভাবে ব্যবহার করুন)

## Practical Example

```css
.card {
    width: min(100% - 2rem, 40rem);
    margin-inline: auto;
    padding: 1.5rem;
    border: 1px solid #ddd;
    border-radius: 12px;
    box-shadow: 0 8px 24px rgb(0 0 0 / 10%);
    display: flex;
    flex-direction: column;
    gap: 1rem;
}
```

## Best Practices

* Shorthand ব্যবহার করলে কোন Longhand Property প্রভাবিত হচ্ছে বুঝুন।
* Layout-এর জন্য Flexbox ও Grid শিখুন।
* Fixed Width-এর বদলে প্রয়োজনমতো max-width ও fluid sizing ব্যবহার করুন।
* অপ্রয়োজনীয় `will-change` এবং অতিরিক্ত Animation এড়িয়ে চলুন।
* Browser DevTools-এর Computed Panel দিয়ে Final Value পরীক্ষা করুন।

## সারসংক্ষেপ

CSS Properties দিয়ে Text, Font, Background, Border, Box Model, Layout, Effects এবং Interaction-এর Presentation নিয়ন্ত্রণ করা হয়। Property-এর Value ও Context বুঝে ব্যবহার করাই CSS শেখার মূল অনুশীলন।

## References

* [MDN — CSS Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties)
