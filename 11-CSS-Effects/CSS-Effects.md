# > 11. CSS Effects

## 11.1 CSS Effects কী?
CSS Effects দিয়ে Element-এর visual appearance ও motion উন্নত করা হয়। Effects যেন Content readability, performance বা accessibility নষ্ট না করে—এটি গুরুত্বপূর্ণ।

## 11.2 Box Shadow
```css
.card { box-shadow: 0 8px 24px rgb(0 0 0 / 12%); }
```
Syntax: offset-x, offset-y, blur-radius, spread-radius, color। একাধিক Shadow comma দিয়ে লেখা যায়; inset দিলে ভিতরের দিকে Shadow হয়।

## 11.3 Text Shadow
```css
.hero-title { text-shadow: 0 2px 8px rgb(0 0 0 / 30%); }
```
Text readability নষ্ট হয় এমন ভারী Shadow এড়াও।

## 11.4 Gradients
```css
.linear { background: linear-gradient(120deg, #2563eb, #9333ea); }
.radial { background: radial-gradient(circle, white, #cbd5e1); }
.conic { background: conic-gradient(red, yellow, lime, blue, red); }
```
Gradient image-like background তৈরি করে; এটি CSS image value।

## 11.5 Transform
```css
.card:hover { transform: translateY(-4px) scale(1.02); }
```
Functions: translate(), rotate(), scale(), skew(), matrix() এবং 3D variants। Transform visual position বদলায়; normal flow-এর জায়গা সাধারণত বদলায় না।

## 11.6 Transition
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
Properties: transition-property, transition-duration, transition-timing-function, transition-delay, shorthand transition। সব Property smoothly animate হয় না। সম্ভব হলে transform/opacity ব্যবহার করো, তবে profile করে নিশ্চিত হও।

## 11.7 Animation ও @keyframes
```css
@keyframes fade-in {
  from { opacity: 0; transform: translateY(1rem); }
  to { opacity: 1; transform: translateY(0); }
}
.message { animation: fade-in 400ms ease both; }
```
Animation properties: name, duration, timing-function, delay, iteration-count, direction, fill-mode, play-state।

## 11.8 Filter ও Backdrop Filter
```css
.photo { filter: grayscale(1) contrast(1.1); }
.glass {
  background: rgb(255 255 255 / 20%);
  backdrop-filter: blur(12px);
}
```
Filter functions: blur, brightness, contrast, grayscale, hue-rotate, invert, opacity, saturate, sepia, drop-shadow। Backdrop filter Element-এর পেছনের দৃশ্যমান অংশে effect দেয়; support যাচাই করো।

## 11.9 Blend Modes
mix-blend-mode Element-এর content নিচের background-এর সাথে blend করে; background-blend-mode একাধিক background layer blend করে।

## 11.10 Masking ও Clip Path
```css
.circle { clip-path: circle(45%); }
.fade { mask-image: linear-gradient(to bottom, black, transparent); }
```
Mask ও clip-path দিয়ে দৃশ্যমান অংশ নিয়ন্ত্রণ করা যায়। Essential content accidental hide কোরো না।

## 11.11 Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  .animated { animation: none; transition: none; }
}
```
ব্যবহারকারীর motion preference সম্মান করো। Flashing বা দ্রুত motion এড়াও।

## Practice Tasks
1. তিন ধরনের Shadow তৈরি করো।
2. Hero Section-এ Gradient দাও।
3. Button Hover Transition তৈরি করো।
4. Fade-in Animation বানাও।
5. Reduced Motion preference পরীক্ষা করো।

## References
- [MDN — CSS Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms)
- [MDN — CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions)
- [MDN — CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations)
- [MDN — Filter Effects](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
- [MDN — CSS Masking](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_masking)
