# অধ্যায় 11 — CSS Effects

## 1. CSS Effects কী?
CSS Effects হলো visual treatment, যা element-কে depth, color transition, movement বা special appearance দেয়। যেমন shadow, gradient, transform, transition, animation, filter ও masking। Effect-এর উদ্দেশ্য hierarchy ও visual feedback তৈরি করা; অতিরিক্ত effect readability ও performance খারাপ করতে পারে।

## 2. Box Shadow
box-shadow element-এর box-এর চারপাশে shadow তৈরি করে।

~~~css
.card {
  box-shadow: 0 4px 14px rgb(0 0 0 / 12%);
}
~~~

সাধারণ syntax-এ horizontal offset, vertical offset, blur radius, spread radius ও color থাকে। inset দিলে shadow ভেতরের দিকে হয়। একাধিক shadow comma দিয়ে লেখা যায়।

## 3. Text Shadow
~~~css
.hero-title {
  color: white;
  text-shadow: 0 2px 8px rgb(0 0 0 / 40%);
}
~~~

Image background-এর উপর heading পড়তে সুবিধা দিতে shadow ব্যবহার হতে পারে; কিন্তু যথেষ্ট contrast-এর বিকল্প নয়।

## 4. Gradients
Gradient হলো CSS image value; আলাদা image file ছাড়াই color transition তৈরি করে।

~~~css
.banner {
  background: linear-gradient(90deg, #1d4ed8, #9333ea);
}

.circle {
  background: radial-gradient(circle, #fff, #60a5fa);
}

.chart {
  background: conic-gradient(
    royalblue 0 40%,
    orange 40% 70%,
    seagreen 70% 100%
  );
}
~~~

- linear-gradient: একটি দিক বরাবর transition।
- radial-gradient: কেন্দ্র থেকে বাইরের দিকে।
- conic-gradient: কেন্দ্র ঘিরে angle অনুযায়ী।
- repeating gradient: নির্দিষ্ট pattern পুনরাবৃত্তি।

Decorative chart হলে accessible legend ও text-ও দাও।

## 5. Transform
transform element-এর visual position, rotation, scale বা skew পরিবর্তন করে।

~~~css
.card:hover {
  transform: translateY(-4px) scale(1.02);
}
~~~

Common functions: translate(), rotate(), scale(), skew(), matrix()। Transform সাধারণত normal flow-এ element-এর জায়গা পুনর্নির্ধারণ করে না; visual rendering বদলায়।

## 6. Transform Origin
transform-origin বলে transform কোন point-কে কেন্দ্র করে হবে।

~~~css
.tile {
  transform-origin: top left;
  transform: rotate(5deg);
}
~~~

Default origin সাধারণত center। Pivot animation করতে origin বদলানো যায়।

## 7. Transition
Transition property change-কে সময় ধরে smooth করে।

~~~css
.button {
  background-color: royalblue;
  transform: translateY(0);
  transition: background-color 180ms ease, transform 180ms ease;
}

.button:hover {
  background-color: navy;
  transform: translateY(-2px);
}
~~~

মূল property: transition-property, transition-duration, transition-timing-function, transition-delay ও transition shorthand। নির্দিষ্ট property উল্লেখ করা ভালো; অকারণে all ব্যবহার করলে অপ্রত্যাশিত property animate হতে পারে।

## 8. Animation ও Keyframes
Transition সাধারণত দুই state-এর change smooth করে। Animation keyframes দিয়ে একাধিক stage নির্ধারণ করতে পারে।

~~~css
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message {
  animation: fade-in 500ms ease-out both;
}
~~~

Animation property: animation-name, duration, timing-function, delay, iteration-count, direction, fill-mode ও play-state। Animation name অবশ্যই matching keyframes-এর নাম হতে হবে।

## 9. Reduced Motion
কিছু ব্যবহারকারীর motion sensitivity থাকতে পারে। তাদের preference সম্মান করো।

~~~css
@media (prefers-reduced-motion: reduce) {
  .animated {
    animation: none;
    transition: none;
  }
}
~~~

অপ্রয়োজনীয় parallax, flashing ও continuous movement এড়িয়ে চলো। Motion কমালেও তথ্য যেন হারিয়ে না যায়।

## 10. Filter
filter element-এর rendered appearance-এ effect প্রয়োগ করে।

~~~css
.photo {
  filter: grayscale(100%);
}

.photo:hover {
  filter: grayscale(0%);
}
~~~

Common functions: blur(), brightness(), contrast(), grayscale(), hue-rotate(), invert(), opacity(), saturate(), sepia(), drop-shadow()।

~~~css
.image {
  filter: brightness(0.9) contrast(1.1) saturate(1.2);
}
~~~

## 11. Backdrop Filter
backdrop-filter element-এর পেছনের দৃশ্যমান content-এ effect দেয়।

~~~css
.glass-panel {
  background: rgb(255 255 255 / 65%);
  backdrop-filter: blur(12px);
}
~~~

Glass-like appearance দিতে পারে। Background transparency না থাকলে effect স্পষ্ট নাও হতে পারে। Browser support ও performance পরীক্ষা করো।

## 12. Blend Modes
mix-blend-mode element কীভাবে পেছনের content-এর সাথে blend হবে তা নিয়ন্ত্রণ করে। background-blend-mode একটি element-এর background layer-গুলোর blending নিয়ন্ত্রণ করে।

~~~css
.blended-title {
  mix-blend-mode: screen;
}
~~~

Blend mode ব্যবহার করলে contrast ও readability পরীক্ষা করো।

## 13. Masking ও Clip Path
Masking element-এর কোন অংশ দৃশ্যমান থাকবে তা নিয়ন্ত্রণ করে।

~~~css
.fade-image {
  mask-image: linear-gradient(to bottom, black 65%, transparent);
}
~~~

clip-path নির্দিষ্ট geometric region-এর বাইরে অংশ clip করে।

~~~css
.avatar-shape {
  clip-path: circle(50%);
}

.banner {
  clip-path: polygon(0 0, 100% 0, 85% 100%, 0 100%);
}
~~~

Focus indicator যেন shape-এর কারণে অদৃশ্য না হয় তা পরীক্ষা করো।

## 14. Performance ও Accessibility
- প্রয়োজন ছাড়া বড় blur/shadow layer ব্যবহার কোরো না।
- animation-এ transform ও opacity বিবেচনা করো।
- অপ্রয়োজনীয় সব property transition কোরো না।
- reduced-motion preference সম্মান করো।
- animation যেন content পড়তে বাধা না দেয়।
- visual effect-কে meaning-এর একমাত্র সংকেত কোরো না।

## 15. Practice
1. তিনটি card-এ আলাদা box-shadow দাও।
2. linear, radial ও conic gradient বানাও।
3. hover-এ translateY ও scale transition করো।
4. keyframes দিয়ে fade-in তৈরি করো।
5. reduced-motion query দিয়ে animation বন্ধ করো।
6. grayscale filter hover-এ সরিয়ে দাও।
7. translucent navbar-এ backdrop-filter ব্যবহার করো।

## References
- [MDN — CSS Transforms](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transforms)
- [MDN — CSS Transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions)
- [MDN — CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations)
- [MDN — Filter Effects](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_filter_effects)
- [MDN — CSS Masking](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_masking)
