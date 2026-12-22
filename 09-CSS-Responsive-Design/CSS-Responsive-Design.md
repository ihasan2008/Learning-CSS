# > 9. Responsive Design

Responsive Web Design হলো এমন একটি Design Approach, যেখানে Website বিভিন্ন Screen Size, Device এবং Viewport অনুযায়ী Layout ও Content-কে মানিয়ে নেয়।

## 9.1 Responsive Design কেন দরকার?

একটি Website Desktop, Laptop, Tablet ও Mobile-এ ব্যবহারযোগ্য হওয়া উচিত। Responsive Design না থাকলে ছোট Screen-এ Horizontal Scroll, ভাঙা Layout এবং পড়তে অসুবিধা হতে পারে।

## 9.2 Viewport

Viewport হলো Browser-এর দৃশ্যমান Page Area। Mobile Device-এ সঠিক Viewport Configuration-এর জন্য HTML-এ সাধারণত এটি ব্যবহার করা হয়:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

এটি HTML Metadata; CSS Property নয়।

## 9.3 Media Queries

Media Query নির্দিষ্ট Media Feature অনুযায়ী CSS Rule প্রয়োগ করে।

```css
/* Mobile-first base style */
.container {
    width: min(100% - 2rem, 70rem);
    margin-inline: auto;
}

/* Wider screens */
@media (min-width: 48rem) {
    .layout {
        display: grid;
        grid-template-columns: 2fr 1fr;
        gap: 2rem;
    }
}
```

Modern Range Syntax:

```css
@media (width >= 60rem) {
    .sidebar { display: block; }
}
```

## 9.4 Mobile-first ও Desktop-first

**Mobile-first:** ছোট Screen-এর Base Style আগে; বড় Screen-এর জন্য `min-width` Query।

**Desktop-first:** বড় Screen-এর Base Style আগে; ছোট Screen-এর জন্য `max-width` Query।

Mobile-first প্রায়ই সহজ ও Progressive Enhancement-ভিত্তিক পদ্ধতি, তবে Content ও Project-এর প্রয়োজন অনুযায়ী সিদ্ধান্ত নিন।

## 9.5 Breakpoints

Breakpoint হলো এমন Viewport Width যেখানে Layout পরিবর্তন করা হয়। নির্দিষ্ট Device Model মুখস্থ না করে Content যেখানে ভাঙে বা অস্বস্তিকর হয়, সেই অনুযায়ী Breakpoint নির্ধারণ করুন।

উদাহরণস্বরূপ: 40rem, 48rem, 64rem—এগুলো কেবল সম্ভাব্য Starting Point; বাধ্যতামূলক Standard নয়।

## 9.6 Flexible Layout

```css
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
    gap: 1rem;
}
```

Flexbox ও Grid Content অনুযায়ী Layout-কে Flexible করতে সাহায্য করে।

## 9.7 Responsive Images

CSS দিয়ে Image Container-এর বাইরে চলে যাওয়া আটকানো যায়:

```css
img {
    max-width: 100%;
    height: auto;
}
```

HTML-এর `srcset`, `sizes` এবং `<picture>` ব্যবহার করে উপযুক্ত Image Source নির্বাচন করা যায়। এগুলো HTML Feature, CSS নয়।

## 9.8 Responsive Typography

```css
h1 {
    font-size: clamp(2rem, 5vw, 4rem);
    line-height: 1.1;
}
```

`clamp()` দিয়ে Minimum, Fluid Preferred এবং Maximum Font Size নির্ধারণ করা যায়।

## 9.9 অন্যান্য Media Features

* `orientation` — Portrait / Landscape
* `prefers-color-scheme` — Light / Dark Preference
* `prefers-reduced-motion` — কম Motion পছন্দ
* `hover` ও `pointer` — Input Capability
* `resolution` — Display Resolution

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto;
        animation-duration: 0.01ms;
        transition-duration: 0.01ms;
    }
}
```

## Best Practices

* Content-first Breakpoint ব্যবহার করুন।
* Fixed Width-এর বদলে Fluid Layout তৈরি করুন।
* Touch Target যথেষ্ট বড় রাখুন।
* Horizontal Overflow পরীক্ষা করুন।
* Keyboard, Zoom ও Reduced Motion পরীক্ষা করুন।
* বাস্তব Device এবং Browser DevTools—দুইভাবেই পরীক্ষা করুন।

## সারসংক্ষেপ

Responsive Design Website-কে বিভিন্ন Viewport-এ ব্যবহারযোগ্য করে। Media Queries, Flexible Layout, Responsive Images, Fluid Typography এবং Content-driven Breakpoints এর প্রধান উপাদান।

## References

* [MDN — Responsive Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
* [web.dev — Responsive Web Design](https://web.dev/learn/design/)
