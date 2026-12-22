# > 6. CSS Colors

CSS Color দিয়ে Text, Background, Border, Shadow এবং অন্যান্য Visual অংশের রং নির্ধারণ করা হয়। Color Value বিভিন্ন Format-এ লেখা যায়।

## 6.1 Named Colors

CSS-এ নির্দিষ্ট নামের মাধ্যমে Color লেখা যায়।

```css
h1 { color: red; }
p { color: royalblue; }
```

উদাহরণ: `red`, `blue`, `green`, `black`, `white`, `tomato`, `rebeccapurple`।

## 6.2 HEX Colors

HEX হলো Hexadecimal Color Notation।

* `#RGB` — সংক্ষিপ্ত 3-digit
* `#RRGGBB` — 6-digit
* `#RGBA` — 4-digit, শেষ digit Alpha
* `#RRGGBBAA` — 8-digit, শেষ দুই digit Alpha

```css
.title { color: #ff0000; }
.card { background: #336699; }
.overlay { background: #00000080; }
```

## 6.3 RGB ও RGBA

RGB Red, Green ও Blue Channel দিয়ে Color তৈরি করে। আধুনিক Syntax-এ Channel সাধারণত 0–255 বা Percentage হিসেবে লেখা যায়।

```css
.box {
    color: rgb(255 0 0);
    background: rgb(20 40 80 / 50%);
}
```

পুরোনো Comma Syntax-ও দেখা যায়: `rgba(0, 0, 0, 0.5)`।

## 6.4 HSL ও HSLA

HSL-এর অংশ:

* **Hue** — Color-এর ধরন, সাধারণত Degree।
* **Saturation** — Color-এর Saturation Percentage।
* **Lightness** — উজ্জ্বলতা Percentage।

```css
.button {
    background: hsl(220 80% 50%);
    color: hsl(0 0% 100%);
}
```

Alpha যোগ করতে `hsl(220 80% 50% / 0.7)` লেখা যায়। `hsla()` নামটিও প্রচলিত।

## 6.5 Opacity

`opacity` Element এবং তার Descendant-সহ সম্পূর্ণ Element Group-কে স্বচ্ছ করে।

```css
.disabled {
    opacity: 0.5;
}
```

শুধু Background Transparent করতে Alpha Color ব্যবহার করা ভালো:

```css
.overlay {
    background-color: rgb(0 0 0 / 50%);
}
```

## 6.6 currentColor

`currentColor` Element-এর বর্তমান `color` Property-এর মান ব্যবহার করে।

```css
.icon {
    color: teal;
    border: 2px solid currentColor;
}
```

## 6.7 transparent

`transparent` সম্পূর্ণ স্বচ্ছ Color বোঝায়।

```css
button {
    background: transparent;
}
```

## 6.8 Color Contrast ও Accessibility

Text এবং Background-এর Contrast পর্যাপ্ত হওয়া জরুরি। শুধু Color দিয়ে Error বা Success বোঝাবেন না; Icon বা Text Label-ও দিন। WCAG Contrast Guideline অনুসরণ করুন এবং বাস্তব UI-তে Contrast Checker ব্যবহার করুন।

## Best Practices

* Design-এর জন্য Color Palette ও Design Tokens তৈরি করুন।
* একই Color বারবার ব্যবহারে CSS Variables ব্যবহার করুন।
* Text-এর Readability পরীক্ষা করুন।
* Alpha Color ও Element Opacity-এর পার্থক্য বুঝুন।
* Light ও Dark Theme-এ Color যাচাই করুন।

## সারসংক্ষেপ

CSS-এ Named, HEX, RGB, HSL এবং Alpha Color ব্যবহার করা যায়। `currentColor` বর্তমান Text Color পুনরায় ব্যবহার করে; `transparent` সম্পূর্ণ স্বচ্ছ। সুন্দর Design-এর পাশাপাশি Color Contrast ও Accessibility নিশ্চিত করতে হবে।

## References

* [MDN — CSS Color](https://developer.mozilla.org/en-US/docs/Web/CSS/color)
* [MDN — Color Values](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
