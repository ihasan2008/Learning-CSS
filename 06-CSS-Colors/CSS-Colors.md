# > 6. CSS Colors

## 6.1 CSS Color
Color Value দিয়ে Text, Background, Border, Shadow ও অন্যান্য visual অংশের রং নির্ধারণ করা হয়। CSS একাধিক Color Space ও notation সমর্থন করে।

## 6.2 Named Colors
```css
h1 { color: tomato; }
p { color: darkslategray; }
```
CSS-এ predefined color keyword আছে। দ্রুত Demo-তে সুবিধাজনক; নির্দিষ্ট Brand Palette-এর জন্য HEX/RGB/HSL বেশি নিয়ন্ত্রণ দেয়।

## 6.3 HEX
Format: `#RRGGBB`; প্রতিটি pair Red, Green, Blue channel-এর hexadecimal value।
```css
.primary { color: #2563eb; }
.short { color: #fff; }
.alpha { background: #0008; }
```
3-digit `#RGB`, 4-digit `#RGBA`, 8-digit `#RRGGBBAA` shorthand/extended notation।

## 6.4 RGB ও RGBA
```css
.box { color: rgb(30 80 180); }
.overlay { background: rgb(0 0 0 / 50%); }
```
RGB Red, Green, Blue channel দিয়ে Color প্রকাশ করে। Modern syntax-এ slash-এর পর Alpha দেওয়া যায়; legacy rgba() syntax-ও প্রচলিত।

## 6.5 HSL ও HSLA
- Hue: Color wheel-এর angle।
- Saturation: Color-এর vividness।
- Lightness: উজ্জ্বলতা।
```css
.brand { color: hsl(220 80% 50%); }
.overlay { background: hsl(220 80% 50% / 25%); }
```
Palette-এর shade তৈরি করতে HSL সুবিধাজনক।

## 6.6 Alpha, Opacity ও Transparency
Alpha Color-এর transparency নিয়ন্ত্রণ করে। `opacity` পুরো Element এবং তার descendants-কে প্রভাবিত করে।
```css
/* শুধু background transparent */
.card { background: rgb(255 255 255 / 80%); }
/* পুরো element ও child content transparent */
.disabled-look { opacity: .5; }
```
Text readable রাখতে শুধু Background-এ alpha ব্যবহার করা ভালো হতে পারে।

## 6.7 currentColor ও transparent
```css
.button {
  color: royalblue;
  border: 2px solid currentColor;
}
.overlay { background: transparent; }
```
currentColor Element-এর computed color value ব্যবহার করে; transparent সম্পূর্ণ transparent color keyword।

## 6.8 Modern Color Spaces
CSS-এ `lab()`, `lch()`, `oklab()`, `oklch()`, `color()` ও `color-mix()`-এর মতো notation আছে। Wide-gamut ও perceptual color কাজের জন্য উপকারী; Browser compatibility যাচাই করবে।
```css
:root {
  --brand: oklch(55% 0.2 255);
  --soft: color-mix(in oklab, var(--brand), white 75%);
}
```

## 6.9 Contrast ও Accessibility
Text ও Background-এর contrast যথেষ্ট হওয়া দরকার। শুধু Color দিয়ে error/success বোঝাবে না—Icon বা Text Label-ও দাও। Focus, hover ও disabled state স্পষ্ট করো।
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [WCAG — W3C](https://www.w3.org/WAI/standards-guidelines/wcag/)

## 6.10 Palette তৈরি
```css
:root {
  --color-primary: #2457c5;
  --color-text: #202124;
  --color-surface: #fff;
  --color-muted: #6b7280;
  --color-border: #d1d5db;
}
```

## Common Mistakes
- Alpha color ও Element opacity-কে একই মনে করা।
- Low contrast Text ব্যবহার।
- Color দিয়ে একাই status বোঝানো।
- Random palette ব্যবহার।
- Dark background-এ readability পরীক্ষা না করা।

## Practice Tasks
1. ৫-Color Palette তৈরি করো।
2. HEX, RGB ও HSL দিয়ে একই Color লেখো।
3. Alpha background ও opacity-এর পার্থক্য দেখো।
4. Button-এর hover/focus/disabled palette বানাও।
5. Contrast Checker দিয়ে Text পরীক্ষা করো।

## References
- [MDN — CSS Color](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
- [MDN — color](https://developer.mozilla.org/en-US/docs/Web/CSS/color)
- [MDN — rgb()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/rgb)
- [MDN — hsl()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl)
- [WebAIM — Contrast Checker](https://webaim.org/resources/contrastchecker/)
