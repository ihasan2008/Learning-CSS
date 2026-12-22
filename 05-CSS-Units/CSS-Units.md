# > 5. CSS Units

CSS Unit হলো কোনো Length, Size, Spacing বা অন্য পরিমাপের মান প্রকাশের একক। যেমন Width, Height, Font Size, Margin ও Padding নির্ধারণে Unit ব্যবহৃত হয়।

## 5.1 Absolute Units

Absolute Unit নির্দিষ্ট পরিমাপের সাথে সম্পর্কিত। Screen-এ বাস্তব আকার সবসময় একই দেখাবে—এমন নিশ্চয়তা নেই।

| Unit | অর্থ |
|---|---|
| `px` | CSS Pixel |
| `cm` | Centimeter |
| `mm` | Millimeter |
| `in` | Inch |
| `pt` | Point (1/72 inch) |
| `pc` | Pica (12 points) |

```css
.box {
    width: 320px;
    border-width: 1px;
}
```

Web Screen Design-এ px বহুল ব্যবহৃত। Print Style-এ pt, cm বা in প্রাসঙ্গিক হতে পারে।

## 5.2 Relative Units

Relative Unit অন্য কোনো Reference Size-এর উপর নির্ভর করে।

| Unit | Reference |
|---|---|
| `%` | Property অনুযায়ী containing block বা অন্য নির্দিষ্ট reference |
| `em` | সাধারণত Element-এর computed font-size; font-size Property-তে Parent-এর font-size |
| `rem` | Root Element-এর font-size |
| `vw` | Viewport Width-এর 1% |
| `vh` | Viewport Height-এর 1% |
| `vmin` | Viewport-এর ছোট dimension-এর 1% |
| `vmax` | Viewport-এর বড় dimension-এর 1% |
| `ch` | Font-এর “0” glyph-এর advance measure |
| `ex` | Font-এর x-height |
| `fr` | Grid-এর available space-এর fraction |

```css
html { font-size: 16px; }

.title {
    font-size: 2rem;
}

.card {
    width: 80%;
    max-width: 60rem;
    padding: 1.5em;
}

.hero {
    min-height: 100vh;
}
```

## 5.3 em বনাম rem

* `em` Context অনুযায়ী পরিবর্তিত হতে পারে এবং Nested Element-এ Size Compound হতে পারে।
* `rem` Root Font Size-এর উপর নির্ভর করে; তাই ধারাবাহিক Typography ও Spacing Scale তৈরি করা সহজ।

## 5.4 Viewport Units

`vw`, `vh`, `vmin`, `vmax` Viewport-ভিত্তিক। Mobile Browser-এর Dynamic Toolbar-এর কারণে `vh`-এর আচরণে পার্থক্য দেখা যেতে পারে। আধুনিক CSS-এ `svh`, `lvh`, `dvh`-ও রয়েছে।

```css
.hero {
    min-height: 100dvh;
}
```

## 5.5 fr Unit

`fr` হলো CSS Grid-এর Flexible Track Unit; এটি সাধারণ Length Unit নয়।

```css
.grid {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 1rem;
}
```

এখানে অবশিষ্ট Available Space দুই ভাগে ভাগ হবে; দ্বিতীয় Column পাবে প্রথমটির দ্বিগুণ অংশ।

## কোন Unit কখন ব্যবহার করবেন?

* Typography: `rem`, কখনো `em`।
* Border: সাধারণত `px`।
* Fluid Width: `%`, `vw`, `min()`, `max()`।
* Layout: Flexbox/Grid-এর flexible sizing।
* Content-based limit: `ch` (যেমন Paragraph-এর line length)।
* Grid track: `fr`।

## Best Practices

* Responsive Layout-এ অকারণে Fixed Pixel Width ব্যবহার করবেন না।
* User-এর Font Scaling যেন কাজ করে, তা নিশ্চিত করুন।
* Viewport Unit ব্যবহার করলে ছোট ও বড় Screen-এ পরীক্ষা করুন।
* Unit ছাড়া শূন্য মান লেখা যায়: `margin: 0;`।
* `fr` শুধু Grid Track Sizing-এর Context-এ ব্যবহার করুন।

## সারসংক্ষেপ

CSS Unit বিভিন্ন মাপ নির্ধারণ করে। Absolute Unit-এর মধ্যে px জনপ্রিয়; Relative Unit যেমন rem, em, %, vw এবং vh Responsive Design-এ গুরুত্বপূর্ণ। সঠিক Unit নির্বাচন করলে Layout Flexible ও Accessible হয়।

## References

* [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
* [MDN — Length](https://developer.mozilla.org/en-US/docs/Web/CSS/length)
