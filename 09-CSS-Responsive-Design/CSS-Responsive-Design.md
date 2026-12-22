# অধ্যায় 09 — Responsive Web Design

## 1. Responsive Design কী?

Responsive Web Design হলো এমনভাবে website তৈরি করা, যাতে content ও layout বিভিন্ন screen size, orientation এবং device condition অনুযায়ী ব্যবহারযোগ্য থাকে।

একটি website শুধু laptop-এর বড় screen-এ ভালো দেখালেই যথেষ্ট নয়। একই page phone, tablet, laptop ও বড় monitor-এ পড়তে ও ব্যবহার করতে সুবিধা হতে হবে।

Responsive design মানে শুধু mobile-এর জন্য আলাদা page নয়। Flexible layout, flexible media, readable typography এবং প্রয়োজনমতো media query ব্যবহার করে একই content-কে মানিয়ে নেওয়া।

## 2. Viewport Meta Tag

Responsive page-এর HTML head-এ সাধারণত এই meta tag থাকে:

~~~html
<meta name="viewport" content="width=device-width, initial-scale=1">
~~~

এটি HTML metadata, CSS নয়। Mobile browser-কে device-এর viewport width অনুযায়ী page render করতে সাহায্য করে। এটি না থাকলে mobile browser page-কে desktop-like layout viewport ধরে scale করতে পারে।

## 3. Fixed বনাম Fluid Layout

Fixed width:

~~~css
.container {
  width: 1000px;
}
~~~

ছোট screen-এ 1000px container overflow করতে পারে।

Fluid/flexible width:

~~~css
.container {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}
~~~

এখানে container screen ছোট হলে available width-এর মধ্যে থাকে; বড় screen-এ 70rem-এর বেশি হয় না।

Responsive design-এ width, max-width, min-width, percentages, flexible units এবং Grid/Flexbox ব্যবহার করো।

## 4. Media Query কী?

Media query হলো CSS condition। নির্দিষ্ট condition সত্য হলে তার ভেতরের CSS rule কার্যকর হয়।

~~~css
.card {
  padding: 1rem;
}

@media (min-width: 48rem) {
  .card {
    padding: 2rem;
  }
}
~~~

এখানে viewport width কমপক্ষে 48rem হলে card-এর padding 2rem হবে।

## 5. Mobile-first ও Desktop-first

### Mobile-first

প্রথমে ছোট screen-এর style লিখবে, তারপর বড় screen-এর জন্য enhancement যোগ করবে।

~~~css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 40rem) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 64rem) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
~~~

Mobile-first-এ default style সহজ থাকে; screen বড় হলে column বাড়ে।

### Desktop-first

প্রথমে বড় screen-এর style, পরে max-width query দিয়ে ছোট screen-এর style override করা হয়।

~~~css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 48rem) {
  .grid {
    grid-template-columns: 1fr;
  }
}
~~~

দুই পদ্ধতিই ব্যবহার করা যায়; project জুড়ে consistent approach রাখো। নতুন project-এ mobile-first অনেক সময় সহজ হয়।

## 6. Breakpoint কীভাবে বাছবে?

Breakpoint মানে যেখানে layout বদলানো দরকার সেই width threshold। শুধু জনপ্রিয় device model দেখে breakpoint বসাবে না। Content যেখানে আরামদায়কভাবে fit করে না, সেখানে breakpoint দরকার।

পরীক্ষা:
1. Browser width ধীরে ধীরে ছোট করো।
2. Navigation wrap বা overlap করছে কি দেখো।
3. Card খুব সরু হয়ে যাচ্ছে কি দেখো।
4. Heading অস্বাভাবিকভাবে line break হচ্ছে কি দেখো।
5. Horizontal scrolling হচ্ছে কি দেখো।
6. Content-এর প্রয়োজন অনুযায়ী breakpoint ঠিক করো।

## 7. Responsive Images

Image container-এর বাইরে যেন না যায়:

~~~css
img {
  max-width: 100%;
  height: auto;
}
~~~

Image crop করে নির্দিষ্ট box পূরণ করতে:

~~~css
.product-image {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
~~~

এখানে cover image crop করতে পারে। পুরো image দেখাতে contain ব্যবহার করো।

HTML-এর srcset ও sizes attribute দিয়ে device অনুযায়ী image source বাছাই করা যায়। এগুলো HTML feature, CSS নয়।

## 8. Responsive Typography

একই font size সব screen-এ আরামদায়ক নাও হতে পারে। clamp() দিয়ে fluid type scale তৈরি করা যায়।

~~~css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
}

body {
  font-size: 1rem;
  line-height: 1.6;
}
~~~

clamp-এর প্রথম value minimum, মাঝের value preferred fluid size, শেষ value maximum। শুধু viewport unit ব্যবহার করলে খুব ছোট বা বড় screen-এ text অতিরিক্ত ছোট/বড় হতে পারে; তাই সীমা দাও।

## 9. Flexbox দিয়ে Responsive Layout

~~~css
.navigation {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}
~~~

flex-wrap: wrap থাকলে জায়গা কম হলে item পরের line-এ যেতে পারে। প্রয়োজনে media query দিয়ে direction পরিবর্তন:

~~~css
.navigation {
  display: flex;
  flex-direction: column;
}

@media (min-width: 48rem) {
  .navigation {
    flex-direction: row;
  }
}
~~~

## 10. Grid দিয়ে Responsive Layout

~~~css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
}
~~~

এখানে browser container-এ যতগুলো column fit হয় ততগুলো বসায়। প্রতিটি column-এর preferred minimum 16rem; container তার চেয়েও ছোট হলে min(100%, 16rem) overflow কমাতে সাহায্য করে।

## 11. Responsive Navigation-এর ধারণা

ছোট screen-এ navigation item wrap, stack বা collapsible হতে পারে। CSS দিয়ে layout করা যায়, কিন্তু menu button দিয়ে খুলে/বন্ধ করার behavior সাধারণত JavaScript বা native disclosure pattern দিয়ে করতে হয়। শুধু CSS দিয়ে visual layout আর interaction-এর পার্থক্য বুঝবে।

## 12. Preference Media Queries

Responsive design শুধু width নয়; user preference-ও বিবেচনা করা উচিত।

### Reduced motion

~~~css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
~~~

যারা reduced motion preference দিয়েছেন তাদের জন্য unnecessary motion কমায়। Production-এ selector scope ও animation behavior project অনুযায়ী ঠিক করবে।

### Dark color scheme preference

~~~css
@media (prefers-color-scheme: dark) {
  body {
    background: #0f172a;
    color: #f8fafc;
  }
}
~~~

User-এর operating system/browser color scheme preference অনুযায়ী style বদলায়।

## 13. Container Query-এর পরিচয়

Media query viewport দেখে; container query কোনো component-এর parent container-এর size দেখে style বদলাতে পারে। Component-based design-এ এটি উপকারী।

~~~css
.card-list {
  container-type: inline-size;
}

@container (min-width: 35rem) {
  .card {
    display: grid;
    grid-template-columns: 10rem 1fr;
  }
}
~~~

এটি Advanced Layout অধ্যায়ে বিস্তারিত পড়বে।

## 14. Responsive Testing Checklist

- 320px-এর মতো ছোট viewport-এ content দেখা যায়?
- Text পড়তে zoom করতে হয়?
- Horizontal overflow আছে?
- Image distorted বা cropped অস্বাভাবিক?
- Button ও link touch করার মতো জায়গা আছে?
- Navigation overlap করছে?
- Form input screen-এর বাইরে যাচ্ছে?
- Landscape orientation-এ page ঠিক আছে?
- Keyboard focus visible?
- Reduced motion preference মানা হচ্ছে?

DevTools responsive mode এবং বাস্তব phone—দুই জায়গায় পরীক্ষা করো।

## 15. Common Mistakes
- সব element fixed pixel width-এ রাখা।
- শুধু iPhone/Android-এর নির্দিষ্ট model ধরে breakpoint বানানো।
- viewport meta tag বাদ দেওয়া।
- image-এর max-width না দেওয়া।
- খুব ছোট text ব্যবহার।
- hover-এর উপর নির্ভর করা; touch device-এ hover নাও থাকতে পারে।
- mobile menu visual তৈরি করে interaction না দেওয়া।
- reduced-motion preference উপেক্ষা করা।

## 16. Practice Project — Responsive Portfolio
একটি portfolio page বানাও:
1. Header ও navigation।
2. Hero section।
3. About section।
4. Skills card grid।
5. Projects section।
6. Contact form।
7. Footer।

প্রথমে narrow screen design করো। তারপর 40rem ও 64rem-এর মতো content-driven breakpoint দিয়ে layout উন্নত করো। তিনটি viewport width-এ screenshot নিয়ে পার্থক্য পর্যবেক্ষণ করো।

## References
- [MDN — Responsive Design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
- [MDN — Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
- [web.dev — Responsive design](https://web.dev/learn/design/)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
- [Can I Use](https://caniuse.com/)
