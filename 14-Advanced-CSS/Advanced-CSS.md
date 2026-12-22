# অধ্যায় 14 — Advanced CSS

## 1. Advanced CSS কী?
Advanced CSS মানে শুধু নতুন property মুখস্থ করা নয়। বড় project-এ CSS কীভাবে predictable, reusable, maintainable, responsive, accessible এবং performant রাখা যায়—সেটিও advanced skill-এর অংশ।

## 2. Cascade গভীরভাবে বোঝা
একই element-এর একই property-তে একাধিক declaration থাকলে browser cascade অনুসারে winner বেছে নেয়। Origin, importance, cascade layer, specificity এবং source order গুরুত্বপূর্ণ। Specificity একমাত্র factor নয়; !important সব সমস্যার সমাধান নয়।

## 3. Cascade Layers দিয়ে Architecture

~~~css
@layer reset, base, layout, components, utilities;

@layer reset {
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }
}

@layer base {
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
}

@layer components {
  .button { padding: 0.75rem 1rem; }
}

@layer utilities {
  .text-center { text-align: center; }
}
~~~

Layer order শুরুতেই declare করলে priority predictable থাকে। Normal declaration-এ later layer earlier layer-এর উপরে; unlayered normal declaration layered normal declaration-এর উপরে থাকে। Important declaration-এর layer order উল্টো।

## 4. Specificity কম রাখা
অতিরিক্ত deep selector ও ID selector style override কঠিন করে।

Avoid:

~~~css
body main .page .content article.card h2.title {
  color: blue;
}
~~~

Prefer:

~~~css
.card-title {
  color: blue;
}
~~~

Component class সহজে reuse ও override করা যায়। :where() দিয়ে low-specificity base selector লেখা সম্ভব।

## 5. CSS Nesting
Modern CSS nesting related selector একসাথে লিখতে দেয়।

~~~css
.card {
  padding: 1rem;
  border: 1px solid #ddd;

  & h2 { margin-top: 0; }

  &:hover {
    border-color: royalblue;
  }
}
~~~

Nesting code group করে, কিন্তু অতিরিক্ত গভীর nesting selector জটিল করে। Browser support যাচাই করো।

## 6. Container Queries ও Component Design
Viewport query দিয়ে পুরো page responsive হয়; container query component-কে তার নিজের available space অনুযায়ী মানিয়ে নিতে দেয়।

~~~css
.product-list { container-type: inline-size; }

.product-card { display: block; }

@container (min-width: 36rem) {
  .product-card {
    display: grid;
    grid-template-columns: 12rem 1fr;
    gap: 1rem;
  }
}
~~~

একই component sidebar বা main content—দুই জায়গায় ব্যবহার করলেও container size অনুযায়ী layout বদলাতে পারে।

## 7. Logical Properties ও Internationalization
Left/right ধরে style লিখলে right-to-left language বা vertical writing mode-এ সমস্যা হতে পারে। Logical properties writing direction অনুসরণ করে।

~~~css
.card {
  padding-block: 1rem;
  padding-inline: 1.5rem;
  border-inline-start: 4px solid royalblue;
}
~~~

এতে LTR ও RTL layout-এ inline start/end অনুযায়ী style adjust হয়।

## 8. Design Tokens ও Custom Properties
Design token দিয়ে color, spacing, radius ও typography consistent রাখা যায়।

~~~css
:root {
  --color-brand: #2457c5;
  --color-text: #1f2937;
  --color-surface: #ffffff;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --radius-card: 0.75rem;
}

.card {
  padding: var(--space-lg);
  color: var(--color-text);
  background: var(--color-surface);
  border-radius: var(--radius-card);
}
~~~

একটি token বদলালে পুরো design system-এ পরিবর্তন আনা যায়। Token naming consistent রাখো।

## 9. @scope
@scope নির্দিষ্ট subtree-তে selector style সীমাবদ্ধ করতে পারে।

~~~css
@scope (.article) {
  h2 { color: royalblue; }
  p { line-height: 1.7; }
}
~~~

এটি component boundary ও style leakage নিয়ন্ত্রণে সহায়ক হতে পারে। Modern feature; browser compatibility দেখবে।

## 10. Scroll Snap
Scroll container-এর position নির্দিষ্ট snap point-এ আটকে দিতে পারে।

~~~css
.gallery {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: 1rem;
}

.gallery-item {
  flex: 0 0 80%;
  scroll-snap-align: start;
}
~~~

Carousel বা horizontal gallery-তে ব্যবহার হতে পারে। User যেন স্বাভাবিকভাবে scroll করতে পারে তা পরীক্ষা করো।

## 11. Scroll-driven Animations
Modern CSS scroll position বা view progress-এর সাথে animation link করতে পারে। এটি advanced এবং compatibility-sensitive।

~~~css
.progress-bar {
  transform-origin: left;
  animation: grow linear;
  animation-timeline: scroll(root);
}

@keyframes grow {
  from { transform: scaleX(0); }
  to { transform: scaleX(1); }
}
~~~

সব browser-এ support এক নয়। Essential information এই animation-এর উপর নির্ভর করাবে না; fallback ও reduced-motion behavior বিবেচনা করো।

## 12. View Transitions
View Transitions API page বা DOM state-এর মধ্যে visual transition তৈরি করতে পারে। CSS দিয়ে transition pseudo-element-এর appearance style করা যায়।

~~~css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 250ms;
}
~~~

এটি শুধু CSS feature নয়; document বা navigation transition শুরু করতে browser API/JavaScript integration প্রয়োজন হতে পারে। Support ও progressive enhancement পরিকল্পনা করো।

## 13. Performance
- অপ্রয়োজনীয় selector complexity কমাও।
- অপ্রয়োজনীয় animation ও filter এড়াও।
- image optimize করো।
- অপ্রয়োজনীয় font weight load কোরো না।
- image aspect-ratio বা dimensions নির্ধারণ করে layout shift কমাও।
- animation-এ transform ও opacity বিবেচনা করো।
- DevTools Performance panel দিয়ে bottleneck খুঁজো।

কোনো property-কে সবসময় fast বা slow বলে মুখস্থ কোরো না; browser, device ও page structure অনুযায়ী performance বদলায়।

## 14. Accessibility
- Text contrast যথেষ্ট রাখো।
- Keyboard focus indicator দৃশ্যমান রাখো।
- Hover ছাড়াও focus state দাও।
- prefers-reduced-motion মানো।
- শুধু color দিয়ে error/success বোঝাবে না।
- Text zoom ও responsive reflow পরীক্ষা করো।
- Interactive control-এর semantic HTML ব্যবহার করো।
- Focus outline অকারণে remove কোরো না।

## 15. Browser Compatibility ও Progressive Enhancement
1. MDN compatibility table দেখো।
2. Can I Use-এ target browser support দেখো।
3. Basic fallback style দাও।
4. Feature support থাকলে enhancement যোগ করো।
5. বাস্তব device/browser-এ test করো।

~~~css
.card-list { display: block; }

@supports (display: grid) {
  .card-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }
}
~~~

## 16. CSS Architecture
- Component-based CSS: component-এর নিজস্ব class/style।
- BEM naming: Block, Element, Modifier।
- Utility classes: ছোট reusable class।
- Design tokens: shared color, spacing, typography।
- Cascade layers: reset/base/components/utilities priority organization।

BEM উদাহরণ:

~~~css
.card {}
.card__title {}
.card__button {}
.card--featured {}
~~~

একটি পদ্ধতি বেছে নাও, project জুড়ে consistent থাকো।

## 17. Debugging Workflow
1. Element Inspect করো।
2. Selector match করছে কি না দেখো।
3. Styles panel-এ declaration crossed out কি না দেখো।
4. Computed panel-এ final value দেখো।
5. Parent-এর layout ও inherited style পরীক্ষা করো।
6. Stacking context বা containing block issue আছে কি না দেখো।
7. CSS file path ও network loading পরীক্ষা করো।
8. ছোট isolated example বানিয়ে সমস্যা reproduce করো।

## 18. Final Projects

### Project A — Responsive Portfolio
Header, hero, about, skills, projects, contact ও footer। CSS variables দিয়ে tokens, Grid দিয়ে project gallery, Flexbox দিয়ে navigation এবং mobile-first layout ব্যবহার করো।

### Project B — Admin Dashboard
Sidebar, topbar, stat cards ও data table। Grid দিয়ে structure, component-level container query এবং cascade layers দিয়ে CSS organize করো।

### Project C — Design System Starter
Color tokens, spacing scale, typography scale, button, input, card, badge, focus, disabled, hover এবং light/dark theme তৈরি করো।

## 19. এরপর কী করবে?
1. নিজের project-এর CSS refactor করো।
2. একই component বিভিন্ন width-এ test করো।
3. Accessibility audit করো।
4. Browser compatibility check করো।
5. ছোট design system তৈরি করো।
6. DevTools দিয়ে performance ও layout debug করো।

## References
- [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [MDN — CSS Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
- [MDN — CSS Nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
- [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
- [MDN — Scroll-driven Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)
- [Can I Use](https://caniuse.com/)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
