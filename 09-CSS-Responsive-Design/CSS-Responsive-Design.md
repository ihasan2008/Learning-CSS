# > 9. Responsive Design

## 9.1 Responsive Design কী?
Responsive Web Design (RWD) এমন Design Approach যেখানে Page বিভিন্ন Screen Size, Orientation, Resolution ও Input Context-এ ব্যবহারযোগ্য থাকে। শুধু Mobile-এ ছোট করে দেওয়া Responsive Design নয়; Content পড়া, Navigation ও Interaction সহজ হওয়াও জরুরি।

## 9.2 Viewport Meta Tag
Mobile Browser-এ Layout Viewport সঠিকভাবে নির্ধারণের জন্য HTML-এর head-এ সাধারণত এটি লাগে:
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
এটি HTML metadata—CSS Property নয়।

## 9.3 Fluid Layout
Fixed width-এর বদলে percentage, max-width, minmax ও flexible units ব্যবহার করো।
```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
```

## 9.4 Media Queries
Media Query নির্দিষ্ট viewport বা user/device preference অনুযায়ী CSS চালু করে।
```css
.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}
@media (width >= 48rem) {
  .cards { grid-template-columns: repeat(2, 1fr); }
}
@media (width >= 70rem) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```
Breakpoint device model দেখে নয়—যেখানে Content আর সুন্দরভাবে fit করে না, সেখানে নির্ধারণ করো।

## 9.5 Mobile-first ও Desktop-first
**Mobile-first:** ছোট viewport-এর base style আগে; বড় screen-এ min-width query দিয়ে enhancement।
**Desktop-first:** বড় viewport-এর base style; ছোট screen-এর জন্য max-width query।
নতুন Project-এ Mobile-first প্রায়ই সহজ, তবে Content ও Design অনুযায়ী সিদ্ধান্ত নাও।

## 9.6 Responsive Images
```css
img, video {
  max-width: 100%;
  height: auto;
}
```
এটি media-কে container-এর বাইরে overflow করা থেকে রক্ষা করে। Responsive source নির্বাচন করতে HTML-এর srcset, sizes ও picture ব্যবহার করা যায়—এগুলো CSS নয়।

## 9.7 Responsive Typography
```css
h1 {
  font-size: clamp(2rem, 4vw + 1rem, 4.5rem);
  line-height: 1.1;
}
```
clamp() minimum ও maximum size নিশ্চিত করে। শুধু viewport অনুযায়ী font বাড়ালে ছোট screen-এ পড়তে অসুবিধা হতে পারে—সীমা রাখো।

## 9.8 Flexbox ও Grid দিয়ে Responsive Layout
```css
.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
  gap: 1rem;
}
```
Available space অনুযায়ী column সংখ্যা বদলাতে পারে; সব layout-এ Media Query দরকার হয় না।

## 9.9 Orientation ও Preference Queries
```css
@media (orientation: landscape) {
  .hero { min-height: 70svh; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto;
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
  }
}
```
prefers-reduced-motion সম্মান করো। prefers-color-scheme, prefers-contrast, hover ও pointer-ও প্রাসঙ্গিক হতে পারে।

## 9.10 Responsive Testing Checklist
- 320px থেকে বড় Desktop width পর্যন্ত পরীক্ষা।
- Horizontal scrolling হচ্ছে কি না।
- Text zoom করলে layout ভাঙে কি না।
- Keyboard দিয়ে সব control ব্যবহার করা যায় কি না।
- Images ও video overflow করছে কি না।
- Touch target যথেষ্ট বড় কি না।
- Landscape ও portrait উভয় অবস্থায় ব্যবহারযোগ্য কি না।

## Practice Tasks
1. Single-column card layout বানাও; tablet-এ ২ ও desktop-এ ৩ column করো।
2. Responsive navigation তৈরি করো।
3. clamp() দিয়ে typography scale বানাও।
4. prefers-reduced-motion পরীক্ষা করো।
5. DevTools Device Toolbar দিয়ে বিভিন্ন viewport পরীক্ষা করো।

## References
- [MDN — Responsive Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN — Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
- [web.dev — Responsive design](https://web.dev/learn/design/)
- [web.dev — Responsive images](https://web.dev/learn/images/responsive-images/)
