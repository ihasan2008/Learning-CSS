# > 12. CSS Functions

CSS Function হলো এমন একটি Value Expression, যা Function Name ও Parentheses-এর মধ্যে Argument নিয়ে নির্দিষ্ট Value তৈরি করে বা হিসাব করে।

সাধারণ Syntax:

```css
property: function-name(argument);
```

## 12.1 Calculation Functions

### calc()

বিভিন্ন Unit-এর Value গাণিতিকভাবে হিসাব করে।

```css
.container {
    width: calc(100% - 2rem);
}
```

### min()

দেওয়া Value-গুলোর মধ্যে ছোটটি বেছে নেয়।

```css
.box { width: min(90%, 70rem); }
```

### max()

Value-গুলোর মধ্যে বড়টি বেছে নেয়।

```css
.box { padding: max(1rem, 3vw); }
```

### clamp()

Minimum, Preferred এবং Maximum Value নির্ধারণ করে।

```css
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

## 12.2 Variable Function

`var()` Custom Property-এর Value পড়ে।

```css
.card {
    color: var(--text-color, #222);
}
```

## 12.3 Color Functions

* `rgb()`, `rgba()`
* `hsl()`, `hsla()`
* `hwb()`
* `lab()`, `lch()`
* `oklab()`, `oklch()`
* `color()`, `color-mix()`

```css
.box {
    color: rgb(20 40 80);
    background: color-mix(in srgb, royalblue 70%, white);
}
```

Browser Support অনুযায়ী আধুনিক Color Function ব্যবহার করুন।

## 12.4 URL Function

`url()` External বা Local Resource-এর URL নির্দেশ করে।

```css
.hero {
    background-image: url("../images/hero.jpg");
}
```

## 12.5 attr() Function

`attr()` Element-এর Attribute Value পড়তে পারে; এটি সাধারণত `content`-এ ব্যবহৃত হয়। Typed Attribute Value-এর আধুনিক ব্যবহার ও Browser Support সীমিত বা পরিবর্তনশীল হতে পারে।

```css
.tooltip::after {
    content: attr(data-label);
}
```

## 12.6 Gradient Functions

* `linear-gradient()`
* `radial-gradient()`
* `conic-gradient()`
* Repeating Variants

```css
.banner {
    background: radial-gradient(circle, #fff, #2563eb);
}
```

## 12.7 Transform Functions

* `translate()`, `translateX()`, `translateY()`, `translateZ()`
* `rotate()`, `rotateX()`, `rotateY()`, `rotateZ()`
* `scale()`, `scaleX()`, `scaleY()`
* `skew()`, `skewX()`, `skewY()`
* `matrix()`, `matrix3d()`
* `perspective()`

## 12.8 Other Useful Functions

* `repeat()` — Grid Track Repeat
* `minmax()` — Grid Track-এর Minimum ও Maximum
* `fit-content()` — Content-aware Sizing
* `counter()`, `counters()` — Generated Counter
* `cubic-bezier()`, `steps()` — Timing Function
* `element()` — কিছু Context-এ Element Rendering; Support সীমিত
* `env()` — Environment Variable
* `image-set()` — Resolution অনুযায়ী Image নির্বাচন
* `cross-fade()` — Image Blend; Support যাচাই করুন

## Best Practices

* Function-এর Argument ও Unit সঠিকভাবে দিন।
* জটিল Calculation ছোট ছোট Rule-এ ভাগ করুন।
* Experimental বা কম সমর্থিত Function-এর জন্য Compatibility যাচাই করুন।
* `clamp()` দিয়ে Fluid Typography ও Spacing অনুশীলন করুন।

## সারসংক্ষেপ

CSS Function Value তৈরি, হিসাব, Color Mixing, Gradient, Transform এবং Layout Control-এ সাহায্য করে। `calc()`, `min()`, `max()`, `clamp()`, `var()` এবং `url()` বিশেষভাবে গুরুত্বপূর্ণ।

## References

* [MDN — CSS Functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Functions)
