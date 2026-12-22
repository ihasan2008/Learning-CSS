# অধ্যায় 06 — CSS Colors

## 1. CSS Color কী?

Color দিয়ে text, background, border, shadow এবং অন্যান্য visual অংশের রং নির্ধারণ করা হয়। সঠিক color শুধু design সুন্দর করে না—text পড়া, action বোঝা এবং accessibility-তেও ভূমিকা রাখে।

উদাহরণ:

~~~css
.title {
  color: navy;
}

.card {
  background-color: white;
  border-color: #ddd;
}
~~~

color property text-এর রং নিয়ন্ত্রণ করে। background-color element-এর background রং নির্ধারণ করে।

## 2. Named Colors

CSS-এ অনেক predefined color name আছে:

~~~css
.box {
  color: white;
  background-color: royalblue;
  border-color: tomato;
}
~~~

Named color সহজে পড়া যায়, কিন্তু নির্দিষ্ট brand shade বা exact color system তৈরি করতে HEX/RGB/HSL বেশি সুবিধাজনক।

## 3. HEX Color

HEX হলো hexadecimal color notation। সাধারণ form #RRGGBB; প্রতিটি pair red, green ও blue channel-এর মান বোঝায়।

~~~css
.colors {
  color: #000000;
  background: #ffffff;
  border-color: #ff0000;
}
~~~

- #000000 — black
- #ffffff — white
- #ff0000 — red
- #00ff00 — green
- #0000ff — blue

Short form #RGB-ও আছে। যেমন #f00 হলো #ff0000-এর সংক্ষিপ্ত রূপ।

Alpha channel-সহ 8-digit form #RRGGBBAA ব্যবহার করা যায়; শেষ দুই digit transparency channel।

~~~css
.overlay {
  background: #00000080;
}
~~~

## 4. RGB ও RGBA

RGB মানে Red, Green, Blue। প্রতিটি channel-এর মান color তৈরি করে। আধুনিক syntax:

~~~css
.box {
  color: rgb(255 0 0);
  background: rgb(20 40 80 / 50%);
}
~~~

Slash-এর পর alpha channel দেওয়া হয়েছে। 0 মানে transparent, 1 বা 100% মানে opaque।

পুরোনো comma syntax-ও দেখা যায়:

~~~css
.box {
  background: rgba(0, 0, 0, 0.5);
}
~~~

নতুন code-এ modern space-separated syntax ব্যবহার করতে পারো; পুরোনো code চিনতে comma syntax জানাও দরকার।

## 5. HSL ও HSLA

HSL মানে Hue, Saturation, Lightness।
- Hue: color wheel-এর angle, সাধারণত degree।
- Saturation: রঙের intensity।
- Lightness: রং কতটা light বা dark।

~~~css
.brand {
  color: hsl(220 80% 45%);
  background: hsl(220 80% 45% / 12%);
}
~~~

একই hue রেখে saturation বা lightness বদলে color palette বানানো যায়। Design token তৈরি করতে HSL অনেকের কাছে সহজবোধ্য।

## 6. Opacity এবং Alpha-এর পার্থক্য

opacity পুরো element এবং তার descendants-কে transparent করে।

~~~css
.card {
  opacity: 0.5;
}
~~~

এতে card-এর text, image ও child content-ও transparent হবে।

অন্যদিকে color-এর alpha শুধু ওই color paint-কে transparent করে:

~~~css
.card {
  background-color: rgb(0 0 0 / 50%);
}
~~~

এতে background semi-transparent, কিন্তু child text নিজে থেকে transparent হয় না।

Opacity 0 করলেও element layout-এ থাকতে পারে এবং interaction/focus behavior থেকে যেতে পারে। শুধু লুকাতে চাইলে প্রয়োজন অনুযায়ী display, visibility বা অন্য accessible pattern বেছে নাও।

## 7. transparent ও currentColor

transparent হলো সম্পূর্ণ transparent color:

~~~css
.box {
  background-color: transparent;
}
~~~

currentColor keyword element-এর computed color value ব্যবহার করে:

~~~css
.icon-button {
  color: royalblue;
  border: 1px solid currentColor;
  box-shadow: 0 0 0 2px currentColor;
}
~~~

Text ও border-এর color একই রাখতে currentColor উপকারী।

## 8. Modern Color Functions

CSS-এ color() এবং আধুনিক color space যেমন lab(), lch(), oklab(), oklch() পাওয়া যায়। এগুলো advanced color work, perceptual color adjustment এবং wide-gamut color-এর কাজে উপযোগী হতে পারে।

~~~css
.heading {
  color: oklch(55% 0.18 250);
}
~~~

সব browser বা output device-এ একইভাবে support নাও থাকতে পারে। Production-এ fallback এবং compatibility যাচাই করবে।

## 9. Color Contrast ও Accessibility

Text এবং background-এর contrast যথেষ্ট না হলে কম দৃষ্টিশক্তি বা নির্দিষ্ট display condition-এ পড়া কঠিন হতে পারে।

ভালো অভ্যাস:
- Body text-এর জন্য যথেষ্ট contrast রাখো।
- শুধু red/green দিয়ে success/error বোঝাবে না; text বা icon-ও দাও।
- Button-এর hover, focus, disabled state আলাদা ও পরিষ্কার করো।
- Placeholder text-কে একমাত্র label হিসেবে ব্যবহার কোরো না।
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) দিয়ে contrast পরীক্ষা করো।

WCAG-এর সাধারণ AA contrast লক্ষ্য normal text-এর জন্য 4.5:1 এবং large text-এর জন্য 3:1। এই সংখ্যাগুলো ব্যবহার করার সময় text size ও weight-এর সংজ্ঞা যাচাই করো।

## 10. Color Palette তৈরি

একটি ছোট interface-এর জন্য:
- Primary: প্রধান brand/action color
- Secondary: সহায়ক color
- Background: page-এর পেছনের color
- Surface: card/panel color
- Text: মূল লেখা
- Muted text: secondary লেখা
- Border: boundary
- Success, warning, danger: status color

~~~css
:root {
  --color-primary: #2457c5;
  --color-text: #1f2937;
  --color-muted: #64748b;
  --color-surface: #ffffff;
  --color-background: #f8fafc;
  --color-border: #e2e8f0;
}
~~~

পরের Variables অধ্যায়ে এগুলো আরও ভালোভাবে শিখবে।

## 11. Common Mistakes
- RGB channel-এর order ভুল করা।
- HEX-এ digit সংখ্যা ভুল করা।
- opacity দিয়ে পুরো content অপ্রত্যাশিতভাবে fade করা।
- low contrast text ব্যবহার করা।
- status বোঝাতে শুধু color-এর উপর নির্ভর করা।
- নতুন color space-এর browser support না দেখা।

## 12. Practice
1. একই blue color named, HEX, RGB ও HSL-এ লেখো।
2. 10%, 50% ও 90% alpha তুলনা করো।
3. opacity ও alpha background-এর পার্থক্য পরীক্ষা করো।
4. currentColor দিয়ে icon ও border একই রঙে রাখো।
5. একটি accessible light palette এবং dark palette বানাও।
6. Contrast checker দিয়ে text/background pair পরীক্ষা করো।

## References
- [MDN — CSS Color](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
- [MDN — color()](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
- [MDN — opacity](https://developer.mozilla.org/en-US/docs/Web/CSS/opacity)
- [WebAIM — Contrast Checker](https://webaim.org/resources/contrastchecker/)
