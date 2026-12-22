# > 12. CSS Functions

## 12.1 CSS Function কী?
CSS Function হলো Value-এর মধ্যে ব্যবহৃত notation, যা calculation, color generation, resource reference বা transformation নির্ধারণ করে। Function-এর নামের পর parentheses-এর মধ্যে argument থাকে।
```css
.box {
  width: calc(100% - 2rem);
  color: rgb(20 80 180);
  background: url("../images/bg.jpg");
}
```

## 12.2 Mathematical Functions

### calc()
```css
.content { width: calc(100% - 4rem); }
```
Compatible units-এর মধ্যে arithmetic calculation করে।

### min() ও max()
```css
.container { width: min(100% - 2rem, 70rem); }
.panel { padding: max(1rem, 3vw); }
```
min() ছোট, max() বড় মান নির্বাচন করে।

### clamp()
```css
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```
Minimum, preferred ও maximum value-এর মধ্যে result রাখে।

### minmax()
Grid track-এর minimum ও maximum sizing নির্ধারণ করে।
```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
```

## 12.3 var()
```css
:root { --brand: #2457c5; }
button { background: var(--brand, blue); }
```
Custom Property value পড়ে; optional fallback থাকতে পারে।

## 12.4 Color Functions
rgb(), hsl(), hwb(), lab(), lch(), oklab(), oklch(), color(), color-mix()।
```css
:root {
  --brand: oklch(55% 0.2 255);
  --brand-soft: color-mix(in oklab, var(--brand), white 75%);
}
```
নতুন Color Space ব্যবহারের আগে Browser Support ও fallback যাচাই করো।

## 12.5 url()
External resource reference করে।
```css
.hero { background-image: url("../images/hero.webp"); }
```
Path stylesheet-এর অবস্থান অনুযায়ী resolve হয়। Asset size ও loading বিবেচনা করো।

## 12.6 attr()
HTML Attribute-এর value CSS-এ ব্যবহার করতে পারে।
```css
.tooltip::after { content: attr(data-label); }
```
attr() content generation-এ প্রচলিত। Typed attribute value অন্য Property-তে ব্যবহার করার support feature অনুযায়ী ভিন্ন হতে পারে।

## 12.7 Gradient Functions
linear-gradient(), radial-gradient(), conic-gradient(), repeating-linear-gradient(), repeating-radial-gradient(), repeating-conic-gradient()।
```css
.banner { background: linear-gradient(90deg, #0f172a, #2563eb); }
```

## 12.8 Transform Functions
```css
.element { transform: translate(10px, 5px) rotate(5deg) scale(1.05); }
```
2D: translate, rotate, scale, skew, matrix।
3D: translate3d, rotateX/Y/Z, scale3d, perspective, matrix3d।

## 12.9 Other Useful Functions
- counter(), counters(): CSS counters।
- cubic-bezier(), steps(): animation timing।
- path(): motion-path geometry।
- fit-content(): intrinsic sizing।
- repeat(): Grid track repetition।
- image-set(): resolution-aware image source selection।

## Practice Tasks
1. calc() দিয়ে responsive container বানাও।
2. clamp() দিয়ে heading scale করো।
3. color-mix() দিয়ে tint তৈরি করো।
4. attr() দিয়ে data attribute tooltip তৈরি করো।
5. Gradient ও Transform Function একসাথে ব্যবহার করো।

## References
- [MDN — CSS Functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units/CSS_Value_Functions)
- [MDN — CSS Values Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference#functions)
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc)
- [MDN — color-mix()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix)
