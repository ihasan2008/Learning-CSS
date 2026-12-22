# > 10. CSS Layout

CSS Layout হলো Web Page-এর Element-গুলো কীভাবে সাজানো, অবস্থান করা এবং উপলব্ধ জায়গা ভাগ করে নেওয়া হবে তার ব্যবস্থা।

## 10.1 Normal Flow

Normal Flow হলো Browser-এর Default Layout Behavior। Block Element সাধারণত নতুন লাইনে শুরু হয়; Inline Element Text Line-এর মধ্যে থাকে। Element-এর Content, Margin, Padding ও Size Flow-কে প্রভাবিত করে।

## 10.2 Display

`display` Element-এর Layout Participation নির্ধারণ করে।

* `block`
* `inline`
* `inline-block`
* `none`
* `flex`, `inline-flex`
* `grid`, `inline-grid`
* `flow-root`

`display: none` Element-কে Layout থেকে সরিয়ে দেয়; `visibility: hidden` সাধারণত Layout Space রেখে Element লুকায়।

## 10.3 Position

| Value | কাজ |
|---|---|
| static | Default Normal Flow |
| relative | নিজের স্বাভাবিক অবস্থানের তুলনায় Offset; Original Space থাকে |
| absolute | Containing Block অনুযায়ী Position; Normal Flow থেকে সরানো |
| fixed | সাধারণত Viewport-এর তুলনায় স্থির |
| sticky | Scroll Context-এ নির্দিষ্ট Threshold-এ Sticky |

```css
.parent {
    position: relative;
}
.badge {
    position: absolute;
    top: 0.5rem;
    right: 0.5rem;
}
```

## 10.4 Float ও Clear

Float Element-কে এক পাশে সরিয়ে Text-কে তার চারপাশে Flow করতে দেয়। `clear` Float-এর পাশে Flow আটকায়। আধুনিক Main Layout-এর জন্য Flexbox বা Grid বেশি উপযুক্ত।

## 10.5 Flexbox

Flexbox হলো One-dimensional Layout System; একবারে Row অথবা Column Axis বরাবর Item সাজায়।

```css
.nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
}
```

গুরুত্বপূর্ণ Container Property: `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `align-content`, `gap`।

Item Property: `flex`, `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`, `order`।

## 10.6 CSS Grid

Grid হলো Two-dimensional Layout System; Row ও Column উভয় দিক নিয়ন্ত্রণ করে।

```css
.dashboard {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
}

.wide {
    grid-column: span 2;
}
```

গুরুত্বপূর্ণ Feature: Grid Lines, Tracks, Cells, Areas, `fr`, `minmax()`, `repeat()`, `auto-fit`, `auto-fill`।

## 10.7 Multi-column Layout

Text Content-কে একাধিক Column-এ ভাগ করতে পারে।

```css
.article {
    columns: 2 18rem;
    column-gap: 2rem;
}
```

প্রাসঙ্গিক Property: `column-count`, `column-width`, `column-gap`, `column-rule`, `column-span`।

## 10.8 Container Queries

Container Query Parent Container-এর Size বা State অনুযায়ী Child Component-এর Style বদলায়।

```css
.card-wrapper {
    container-type: inline-size;
}

@container (width > 30rem) {
    .card {
        display: grid;
        grid-template-columns: 1fr 2fr;
    }
}
```

এটি Reusable Component-এর জন্য উপকারী, কারণ Viewport নয়, Component-এর নিজস্ব Container বিবেচনা করা হয়।

## 10.9 Alignment ও Logical Properties

* `justify-content`, `align-items`, `place-items`
* `margin-inline`, `padding-block`
* `inset-inline-start`, `border-block`

Logical Properties Writing Direction অনুযায়ী কাজ করে; শুধু left/right ধারণার উপর নির্ভর করে না।

## Best Practices

* Page-Level Layout-এ Grid, Component-Level Alignment-এ Flexbox বিবেচনা করুন।
* Layout-এর জন্য Float ব্যবহার করবেন না।
* অপ্রয়োজনীয় Absolute Positioning এড়িয়ে চলুন।
* Overflow ও Small Screen পরীক্ষা করুন।
* Component পুনরায় ব্যবহারের জন্য Container Query বিবেচনা করুন।

## সারসংক্ষেপ

CSS Layout-এর ভিত্তি Normal Flow, Display, Position এবং Float। আধুনিক Responsive Layout তৈরিতে Flexbox ও Grid গুরুত্বপূর্ণ; Multi-column ও Container Queries বিশেষ ধরনের Layout সমস্যার সমাধান করে।

## References

* [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
* [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
* [MDN — Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
