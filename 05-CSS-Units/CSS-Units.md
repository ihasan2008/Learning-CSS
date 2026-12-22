# > 5. CSS Units

## 5.1 Unit কী?
CSS Unit কোনো Length, Size, Angle, Time বা Numeric Value-এর পরিমাপ বোঝায়। যেমন `width: 300px`, `font-size: 1rem`, `transition-duration: 200ms`।

## 5.2 Absolute Length Units
| Unit | অর্থ | সম্পর্ক |
|---|---|---|
| `px` | CSS Pixel | reference pixel |
| `cm` | Centimeter | 96px = 1in |
| `mm` | Millimeter | 10mm = 1cm |
| `in` | Inch | 1in = 96px |
| `pt` | Point | 1pt = 1/72in |
| `pc` | Pica | 1pc = 12pt |

Screen UI-তে px প্রচলিত; print stylesheet-এ physical unit কাজে লাগতে পারে। CSS px hardware pixel-এর সমান হওয়া বাধ্যতামূলক নয়।

## 5.3 Relative Units

### Font-relative
- `em`: সংশ্লিষ্ট context-এর font size-এর উপর নির্ভরশীল; property ও inheritance অনুযায়ী reference বদলাতে পারে।
- `rem`: Root Element-এর computed font size-এর উপর নির্ভর করে।
- `ch`: বর্তমান font-এ “0” glyph-এর advance measure-এর কাছাকাছি।
- `ex`: বর্তমান font-এর x-height-এর উপর নির্ভর করে।

```css
html { font-size: 100%; }
.card { padding: 1.5rem; }
.card-title { margin-bottom: 1em; }
.article { max-width: 65ch; }
```

### Percentage (%)
Percentage-এর reference Property অনুযায়ী বদলায়—সব ক্ষেত্রে Parent Width নয়।
```css
.container { width: 90%; }
.child { width: 50%; }
```

### Viewport Units
- `vw`, `vh`: viewport width/height-এর 1%।
- `vmin`, `vmax`: viewport-এর ছোট/বড় dimension-এর 1%।
- আধুনিক units: `svh`, `lvh`, `dvh`, `svw`, `lvw`, `dvw` ইত্যাদি।

```css
.hero { min-height: 100svh; }
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

Mobile browser UI bar-এর কারণে vh-এর behavior বিভ্রান্তিকর হতে পারে; প্রয়োজন অনুযায়ী svh/dvh বিবেচনা করো।

## 5.4 Grid Fraction Unit — fr
`fr` হলো CSS Grid-এর flexible track sizing unit; এটি সাধারণ Length Unit নয়।
```css
.layout {
  display: grid;
  grid-template-columns: 1fr 2fr;
}
```
Available space ১:২ অনুপাতে ভাগ হয়।

## 5.5 কোন Unit কখন?
| কাজ | সাধারণ পছন্দ |
|---|---|
| Border thickness | px |
| Body font size | rem |
| Component spacing | rem বা em |
| Text line width | ch |
| Responsive width | %, min(), max(), clamp() |
| Full-screen section | svh/dvh বিবেচনা |
| Grid columns | fr |
| Animation duration | ms বা s |

এগুলো কঠোর নিয়ম নয়; Design Context অনুযায়ী নির্বাচন করো।

## 5.6 Unitless Values
কিছু Property Unit ছাড়াই সংখ্যা গ্রহণ করে—যেমন `line-height: 1.5`, `font-weight: 700`, `z-index: 2`, `opacity: .5`।
```css
p { font-size: 1rem; line-height: 1.6; }
```
Unitless line-height child font size অনুযায়ী scale করতে সুবিধা দেয়।

## 5.7 Responsive Sizing
```css
.wrapper {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
.title {
  font-size: clamp(2rem, 4vw + 1rem, 4rem);
}
```
min(), max(), clamp() দিয়ে responsive bounds তৈরি করা যায়।

## Common Mistakes
- সব জায়গায় px ব্যবহার।
- em ও rem-এর পার্থক্য না বোঝা।
- Percentage সবসময় Parent Width-এর উপর নির্ভর করে ভাবা।
- fr-কে যেকোনো Property-তে ব্যবহার করা।
- Mobile viewport height behavior উপেক্ষা করা।

## Practice Tasks
1. একই Card-এর padding px, em ও rem-এ লিখে তুলনা করো।
2. Root font size পরিবর্তন করে rem-based design দেখো।
3. Grid-এ 1fr 2fr ব্যবহার করো।
4. clamp() দিয়ে responsive heading বানাও।
5. ছোট ও বড় viewport-এ horizontal overflow পরীক্ষা করো।

## References
- [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units)
- [MDN — Length](https://developer.mozilla.org/en-US/docs/Web/CSS/length)
- [MDN — CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [web.dev — Responsive design](https://web.dev/learn/design/)
