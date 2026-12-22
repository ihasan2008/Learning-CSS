# > 14. Advanced CSS

Advanced CSS হলো CSS-এর এমন বিষয়গুলো, যেগুলো দিয়ে বড় Project-এর Styling Architecture, Browser Rendering, Complex Layout, Accessibility, Maintainability এবং Performance আরও ভালোভাবে নিয়ন্ত্রণ করা যায়।

## 14.1 Cascade

একই Element-এর জন্য একাধিক Declaration প্রযোজ্য হলে Browser Cascade অনুযায়ী Winning Declaration নির্ধারণ করে। Cascade-এ Origin, Importance, Cascade Layer, Specificity এবং Source Order গুরুত্বপূর্ণ।

## 14.2 Specificity in Depth

সাধারণ Selector Specificity তুলনা:

* ID Selector
* Class, Attribute ও Pseudo-Class
* Type ও Pseudo-Element

`:where()`-এর Specificity শূন্য। `:is()`, `:not()` ও `:has()` তাদের Argument List-এর সর্বোচ্চ Specificity গ্রহণ করে। `!important` Specificity বাড়ায় না; এটি Cascade-এর Importance ধাপ পরিবর্তন করে।

## 14.3 Inheritance

কিছু Property Parent থেকে Child-এ Inherit হয়; যেমন `color` ও `font-family`। অন্যগুলো সাধারণত Inherit হয় না; যেমন `margin` ও `border`। প্রয়োজন হলে `inherit`, `initial`, `unset` ব্যবহার করুন।

## 14.4 Box Model

প্রতিটি Element-এর Box Model:

```text
Margin
 └─ Border
     └─ Padding
         └─ Content
```

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

## 14.5 Stacking Context ও z-index

`z-index` সব Element-এর মধ্যে একটি Global Number Ranking নয়। বিভিন্ন Property যেমন Positioned Element-এর z-index, Transform, Opacity (1-এর কম), Filter এবং Isolation নতুন Stacking Context তৈরি করতে পারে। Child-এর z-index Parent Stacking Context-এর বাইরে বের হতে পারে না।

## 14.6 Logical Properties ও Writing Modes

`margin-inline`, `padding-block`, `border-inline-start`, `inset-block` Writing Direction-নির্ভর। International Layout ও Right-to-Left Language সমর্থনে এগুলো উপকারী।

## 14.7 CSS Nesting

আধুনিক CSS-এ Rule-এর ভিতরে Rule লেখা যায়।

```css
.card {
    padding: 1rem;

    & .title {
        font-size: 1.25rem;
    }

    &:hover {
        box-shadow: 0 8px 20px rgb(0 0 0 / 12%);
    }
}
```

Target Browser Support যাচাই করুন; অতিরিক্ত Nesting এড়িয়ে চলুন।

## 14.8 Cascade Layers

`@layer` দিয়ে Reset, Base, Components এবং Utilities-এর Priority পরিকল্পনা করা যায়।

```css
@layer reset, base, components, utilities;
```

Layer Order ইচ্ছাকৃতভাবে নির্ধারণ করুন; Normal Declaration ও Important Declaration-এর Layer Order আলাদা Cascade Rule অনুসরণ করে।

## 14.9 Scope

`@scope` নির্দিষ্ট DOM Subtree-এর মধ্যে Selector-এর প্রভাব সীমাবদ্ধ করতে পারে।

```css
@scope (.profile-card) {
    h2 { color: navy; }
}
```

## 14.10 Container Queries

Component-এর Parent Container-এর Size অনুযায়ী Component Style পরিবর্তন করুন। এটি Reusable Component Design-এ কার্যকর।

## 14.11 Scroll-driven Animations

Scroll Position বা View Progress-এর সাথে Animation যুক্ত করা যায়। এটি সব Browser-এ সমানভাবে সমর্থিত নাও হতে পারে; Progressive Enhancement ব্যবহার করুন।

## 14.12 View Transitions

View Transition API-এর সাথে CSS ব্যবহার করে Page বা DOM State পরিবর্তনের মধ্যে Transition তৈরি করা যায়। API Support ও Navigation Context যাচাই করা জরুরি।

## 14.13 CSS Architecture

বড় Project-এ CSS সংগঠিত রাখার কিছু পদ্ধতি:

* **BEM:** Block, Element, Modifier Naming।
* **Utility Classes:** ছোট Reusable Class।
* **Component CSS:** Component অনুযায়ী Style।
* **Design Tokens:** Color, Spacing, Typography Variables।
* **Layering:** Reset, Base, Layout, Components, Utilities।

একটি Naming Example:

```css
.product-card {}
.product-card__title {}
.product-card--featured {}
```

## 14.14 Accessibility

* যথেষ্ট Text Contrast রাখুন।
* Keyboard Focus স্পষ্ট রাখুন।
* শুধু Color দিয়ে State বোঝাবেন না।
* Reduced Motion Preference সমর্থন করুন।
* Text Zoom ও Reflow পরীক্ষা করুন।
* Interactive Element-এর Focus Outline অকারণে সরাবেন না।

## 14.15 Performance

* অপ্রয়োজনীয় CSS বাদ দিন।
* Duplicate ও Unused Rule কমান।
* Critical Rendering Path বিবেচনা করুন।
* বড় Animation-এ Layout-triggering Property-এর বদলে উপযুক্ত ক্ষেত্রে Transform ও Opacity ব্যবহার করুন।
* অকারণে `will-change` ব্যবহার করবেন না।
* Font ও Image Loading Optimize করুন।

## 14.16 Debugging ও Browser Compatibility

Browser DevTools দিয়ে Styles, Computed Values, Box Model, Flexbox/Grid Overlay এবং Performance পরীক্ষা করুন। MDN Compatibility Data ও Can I Use-এর মতো Reference দিয়ে Feature Support যাচাই করুন। Unsupported Feature-এর জন্য Fallback রাখুন।

## 14.17 Progressive Enhancement

প্রথমে একটি কাজের উপযোগী Basic Experience তৈরি করুন; পরে সমর্থিত Browser-এ Advanced Feature যোগ করুন। এতে বিভিন্ন Device ও Browser-এ Website বেশি নির্ভরযোগ্য হয়।

## Practice Projects

1. Responsive Personal Portfolio
2. Responsive Navigation Bar
3. Product Card Grid
4. Dashboard Layout
5. Dark / Light Theme
6. Responsive Blog Layout
7. Animated Button Collection
8. Accessible Form UI
9. CSS-only Tooltip / Accordion Presentation
10. Component Library with Design Tokens

## Best Practices

* CSS-এর Cascade ও Specificity বোঝার পর Architecture নির্ধারণ করুন।
* Reusable Component ও Design Token ব্যবহার করুন।
* Feature Support যাচাই করে Progressive Enhancement করুন।
* Accessibility-কে পরে যোগ করা কাজ হিসেবে দেখবেন না।
* DevTools দিয়ে বাস্তব সমস্যা খুঁজে সমাধান করুন।

## সারসংক্ষেপ

Advanced CSS-এ Cascade, Specificity, Inheritance, Box Model, Stacking Context, Logical Properties, Nesting, Layers, Scope, Container Queries, Animation, Architecture, Accessibility এবং Performance অন্তর্ভুক্ত। এগুলো ভালোভাবে শিখলে বড় ও Maintainable Web Interface তৈরি করা সহজ হয়।

## References

* [MDN — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [W3C — CSS Working Group](https://www.w3.org/Style/CSS/)
* [web.dev — Learn CSS](https://web.dev/learn/css/)
