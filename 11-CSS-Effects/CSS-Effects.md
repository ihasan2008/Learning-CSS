# > 11. CSS Effects

CSS Effects দিয়ে Element-এ Visual Depth, Motion, Color Treatment এবং Special Presentation তৈরি করা হয়।

## 11.1 Box Shadow

`box-shadow` Element-এর চারপাশে Shadow তৈরি করে।

```css
.card {
    box-shadow: 0 8px 24px rgb(0 0 0 / 12%);
}
```

Syntax: `offset-x offset-y blur-radius spread-radius color`। `inset` দিলে Inner Shadow হয়।

## 11.2 Text Shadow

```css
.heading {
    text-shadow: 2px 2px 4px rgb(0 0 0 / 25%);
}
```

## 11.3 Gradients

Gradient Image-এর মতো Background তৈরি করে।

* `linear-gradient()`
* `radial-gradient()`
* `conic-gradient()`
* `repeating-linear-gradient()`
* `repeating-radial-gradient()`
* `repeating-conic-gradient()`

```css
.hero {
    background: linear-gradient(120deg, #2563eb, #9333ea);
}
```

## 11.4 Transform

Element-কে Move, Rotate, Scale বা Skew করা যায়।

```css
.card:hover {
    transform: translateY(-4px) scale(1.02);
}
```

Functions: `translate()`, `translateX()`, `translateY()`, `rotate()`, `scale()`, `skew()`, `matrix()`।

## 11.5 Transition

Property Value পরিবর্তনের সময় Smooth Transition তৈরি করে।

```css
.button {
    background: royalblue;
    transition: background-color 180ms ease, transform 180ms ease;
}

.button:hover {
    background: navy;
    transform: translateY(-2px);
}
```

## 11.6 Animation

`@keyframes` দিয়ে Animation-এর ধাপ নির্ধারণ করা হয়।

```css
@keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

.badge {
    animation: pulse 1.5s ease-in-out infinite;
}
```

Animation-এর Duration, Timing Function, Delay, Iteration Count, Direction, Fill Mode ও Play State নিয়ন্ত্রণ করা যায়।

## 11.7 Filter

`filter` Element-এর Rendered Appearance পরিবর্তন করে।

* `blur()`
* `brightness()`
* `contrast()`
* `grayscale()`
* `hue-rotate()`
* `invert()`
* `opacity()`
* `saturate()`
* `sepia()`
* `drop-shadow()`

## 11.8 Blend Modes

`mix-blend-mode` Element-এর Content-কে পেছনের Content-এর সাথে Blend করে। `background-blend-mode` একাধিক Background Layer Blend করে।

## 11.9 Masking

`mask` ও সংশ্লিষ্ট Property দিয়ে কোনো Element-এর দৃশ্যমান অংশ Mask করা যায়। `clip-path` দিয়ে নির্দিষ্ট Shape-এর বাইরে অংশ Clip করা যায়।

## 11.10 Backdrop Filter

`backdrop-filter` Element-এর পেছনে দৃশ্যমান Content-এ Filter প্রয়োগ করে।

```css
.glass {
    background: rgb(255 255 255 / 20%);
    backdrop-filter: blur(12px);
}
```

## 11.11 Motion Accessibility

Animation সবার জন্য আরামদায়ক নাও হতে পারে। User যদি Reduced Motion পছন্দ করেন, তা সম্মান করুন।

```css
@media (prefers-reduced-motion: reduce) {
    .animated {
        animation: none;
        transition: none;
    }
}
```

## Best Practices

* Motion সংক্ষিপ্ত ও উদ্দেশ্যপূর্ণ রাখুন।
* গুরুত্বপূর্ণ Text-এর Contrast নষ্ট করবেন না।
* Animation দিয়ে গুরুত্বপূর্ণ তথ্য লুকাবেন না।
* Reduced Motion Preference সমর্থন করুন।
* Filter ও Shadow অতিরিক্ত ব্যবহার করবেন না।

## সারসংক্ষেপ

CSS Effects-এর মাধ্যমে Shadow, Gradient, Transform, Transition, Animation, Filter, Blend, Mask ও Backdrop Filter তৈরি করা যায়। Visual Effect-এর পাশাপাশি Performance এবং Accessibility বিবেচনা করা জরুরি।

## References

* [MDN — CSS Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms)
* [MDN — CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations)
* [MDN — Filter Effects](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
