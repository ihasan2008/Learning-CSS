# অধ্যায় 04 — CSS Properties

## 1. Property কী?

CSS property বলে দেয় selected element-এর কোন বৈশিষ্ট্য পরিবর্তন করতে হবে। Selector element খুঁজে দেয়, property বলে কী পরিবর্তন হবে, আর value বলে সেই পরিবর্তনের মান।

~~~css
.card {
  color: #222;
  background-color: white;
  padding: 1rem;
  border: 1px solid #ddd;
}
~~~

এখানে .card selector; color, background-color, padding ও border property; ডান পাশের অংশ value।

এই অধ্যায়ে property-গুলোকে কাজ অনুযায়ী ভাগ করে শেখা হবে। প্রতিটি property মুখস্থ না করে তার কাজ, accepted value এবং অন্য property-এর সাথে সম্পর্ক বোঝার চেষ্টা করবে।

## 2. Text Properties

Text property দিয়ে লেখার রং, alignment, spacing, decoration ও wrapping নিয়ন্ত্রণ করা হয়।

| Property | কাজ | Example |
|---|---|---|
| color | text color | color: #222 |
| text-align | inline content alignment | text-align: center |
| text-decoration | underline/line-through | text-decoration: underline |
| text-transform | letter case | text-transform: uppercase |
| text-indent | প্রথম line indent | text-indent: 2rem |
| text-shadow | text shadow | text-shadow: 1px 2px 3px #999 |
| letter-spacing | অক্ষরের ব্যবধান | letter-spacing: .05em |
| word-spacing | শব্দের ব্যবধান | word-spacing: .2em |
| line-height | line box-এর উচ্চতা | line-height: 1.6 |
| white-space | whitespace ও wrapping | white-space: nowrap |
| text-overflow | clipped text indicator | text-overflow: ellipsis |
| overflow-wrap | দীর্ঘ word ভাঙা | overflow-wrap: anywhere |
| word-break | word breaking behavior | word-break: normal |

উদাহরণ:

~~~css
.article-text {
  color: #333;
  text-align: start;
  line-height: 1.7;
  letter-spacing: 0.01em;
  overflow-wrap: anywhere;
}
~~~

**line-height কেন গুরুত্বপূর্ণ?** খুব কম হলে line-গুলো গায়ে গায়ে লাগে; খুব বেশি হলে paragraph বিচ্ছিন্ন দেখায়। Body text-এর জন্য 1.5–1.7 একটি starting point হতে পারে; font ও design অনুযায়ী ঠিক করবে।

### Text ellipsis

~~~css
.product-name {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
~~~

এক লাইনের text overflow হলে শেষে ellipsis দেখায়। Element-এর সীমাবদ্ধ width থাকা দরকার।

## 3. Font Properties

Font property লেখার typeface, size, weight ও style নির্ধারণ করে।

| Property | কাজ |
|---|---|
| font-family | font family নির্বাচন |
| font-size | font size |
| font-style | normal/italic/oblique |
| font-weight | font thickness |
| font-variant | variant features |
| font-stretch | font width |
| font | shorthand |

~~~css
body {
  font-family: Arial, Helvetica, sans-serif;
  font-size: 1rem;
  font-weight: 400;
  font-style: normal;
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 700;
}
~~~

font-family-তে একাধিক font দেওয়া হয়। Browser প্রথমটি না পেলে পরেরটি চেষ্টা করে। শেষে generic family রাখা ভালো।

## 4. Background Properties

Background element-এর পেছনের রং বা image নিয়ন্ত্রণ করে।

- background-color — background color।
- background-image — image বা gradient।
- background-repeat — image repeat হবে কি না।
- background-position — image-এর অবস্থান।
- background-size — image-এর size।
- background-attachment — background scroll-এর সাথে কীভাবে থাকবে।
- background-origin — positioning area।
- background-clip — background কোথা পর্যন্ত paint হবে।
- background-blend-mode — একাধিক background layer blend।
- background — shorthand।

~~~css
.hero {
  min-height: 20rem;
  background-color: #172554;
  background-image:
    linear-gradient(rgb(0 0 0 / 45%), rgb(0 0 0 / 15%)),
    url("../images/hero.jpg");
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}
~~~

cover image-কে container পুরো ঢাকতে scale করে; তাই কিছু অংশ crop হতে পারে। contain পুরো image দেখায়, তবে ফাঁকা জায়গা থাকতে পারে।

## 5. Border ও Outline

Border element-এর box-এর চারপাশে line তৈরি করে। Outline সাধারণত box-এর বাইরে আঁকা হয় এবং layout space নেয় না।

~~~css
.card {
  border: 1px solid #d1d5db;
  border-radius: 1rem;
}

button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 3px;
}
~~~

প্রয়োজনীয় property: border-width, border-style, border-color, border-radius, border-top/right/bottom/left, outline-width/style/color/offset।

Keyboard user যেন focus করা element দেখতে পারে, তাই focus outline অকারণে সরাবে না।

## 6. CSS Box Model

প্রতিটি element-এর box-কে চারটি অংশে ভাবো:

1. **Content:** text, image বা child content-এর জায়গা।
2. **Padding:** content ও border-এর মাঝের ভেতরের space।
3. **Border:** padding-এর বাইরের line।
4. **Margin:** border-এর বাইরের space।

~~~css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
~~~

Default content-box হলে মোট border-box width = 300 + 20×2 + 5×2 = 350px। দুই পাশের margin যোগ করলে মোট horizontal occupied space 370px।

~~~css
*,
*::before,
*::after {
  box-sizing: border-box;
}
~~~

border-box হলে declared width-এর মধ্যে content, padding ও border অন্তর্ভুক্ত হয়। তাই layout হিসাব করা সহজ হয়।

### Margin বনাম Padding
- দুইটি card-এর মধ্যে দূরত্ব: margin বা parent-এর gap।
- card-এর border ও text-এর মধ্যে দূরত্ব: padding।
- Flex/Grid item-এর মাঝের spacing-এর জন্য gap সাধারণত পরিষ্কার পদ্ধতি।

## 7. Width, Height ও Sizing

| Property | কাজ |
|---|---|
| width / height | preferred width/height |
| min-width / min-height | সর্বনিম্ন সীমা |
| max-width / max-height | সর্বোচ্চ সীমা |
| aspect-ratio | width-height ratio |
| box-sizing | width/height কীভাবে গণনা হবে |

~~~css
.container {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
~~~

Fixed width সবসময় ব্যবহার কোরো না। ছোট screen-এ overflow হতে পারে। Flexible width-এর সাথে min/max constraint ব্যবহার করো।

## 8. Display ও Visibility

display element-এর layout participation ও box behavior নিয়ন্ত্রণ করে।

| Value | সাধারণ অর্থ |
|---|---|
| block | নতুন line-এ block box |
| inline | text line-এর মধ্যে inline |
| inline-block | inline flow-এ থেকেও width/height গ্রহণ |
| flex | flex formatting context |
| grid | grid formatting context |
| none | element-এর box তৈরি হয় না |

পার্থক্য:
- display: none — element layout থেকে সরে যায়।
- visibility: hidden — জায়গা রেখে দৃশ্যমানতা লুকায়।
- opacity: 0 — transparent করে, কিন্তু নিজে থেকে focus বা pointer interaction বন্ধ করে না।

## 9. Position Properties

position element-এর positioning method নির্ধারণ করে।

- static — default normal flow।
- relative — নিজের normal position ধরে রেখে offset করা যায়; positioned descendant-এর containing block হিসেবেও কাজ করতে পারে।
- absolute — normal flow থেকে বের হয়; containing block অনুযায়ী অবস্থান নেয়।
- fixed — সাধারণত viewport-এর সাথে fixed থাকে।
- sticky — scroll অবস্থার ভিত্তিতে নির্দিষ্ট threshold-এ আটকে থাকে।

~~~css
.product-card {
  position: relative;
}

.product-card__badge {
  position: absolute;
  top: 0.75rem;
  right: 0.75rem;
}

.help-button {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
}
~~~

Offset property: top, right, bottom, left; logical alternative inset-block-start ও inset-inline-end। z-index stacking order নিয়ন্ত্রণ করে, তবে stacking context-এর নিয়ম বুঝতে হবে।

## 10. Float ও Clear

Float-এর ঐতিহাসিক ও গুরুত্বপূর্ণ ব্যবহার হলো text-কে image-এর পাশে wrap করানো।

~~~css
.article-image {
  float: left;
  width: 12rem;
  margin: 0 1rem 1rem 0;
}
~~~

clear floated element-এর পাশ এড়াতে ব্যবহৃত হয়। Modern page layout-এর জন্য Flexbox বা Grid ব্যবহার করো; Float-কে সাধারণ layout system হিসেবে ব্যবহার করার প্রয়োজন নেই।

## 11. Overflow Properties

Content box-এর বাইরে চলে গেলে overflow behavior নিয়ন্ত্রণ করে।

- overflow
- overflow-x
- overflow-y
- overflow-wrap
- text-overflow

~~~css
.scroll-panel {
  max-height: 15rem;
  overflow: auto;
}

.one-line {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
~~~

auto প্রয়োজন হলে scroll তৈরি করে; hidden overflow clip করে; visible default behavior-এর কাছাকাছি।

## 12. Flexbox Properties

Flexbox এক dimension-এ item সাজানোর জন্য—একটি row অথবা একটি column।

Container properties:
- display: flex
- flex-direction
- flex-wrap
- flex-flow
- justify-content
- align-items
- align-content
- gap, row-gap, column-gap

Item properties:
- flex-grow
- flex-shrink
- flex-basis
- flex
- align-self
- order

~~~css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}
~~~

justify-content main axis বরাবর distribution করে; align-items cross axis বরাবর alignment করে। flex-direction বদলালে main axis-ও বদলায়।

## 13. Grid Properties

CSS Grid row এবং column—দুই dimension-এ layout তৈরি করে।

Container properties:
- grid-template-columns, grid-template-rows
- grid-template-areas
- grid-auto-flow, grid-auto-columns, grid-auto-rows
- gap
- justify-items, align-items, place-items

Item properties:
- grid-column, grid-row, grid-area
- justify-self, align-self

~~~css
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
~~~

minmax(15rem, 1fr) প্রতিটি column-কে কমপক্ষে 15rem রাখে এবং অতিরিক্ত জায়গা ভাগ করতে দেয়। Container ছোট হলে auto-fit column সংখ্যা কমাতে পারে।

## 14. Transform, Transition ও Animation

### Transform
Element-এর visual position, rotation, scale বা skew পরিবর্তন করে:

~~~css
.box:hover {
  transform: translateY(-4px) scale(1.02);
}
~~~

### Transition
Property-এর পরিবর্তনকে সময় ধরে smooth করে:

~~~css
.button {
  background: royalblue;
  transition: background-color 180ms ease, transform 180ms ease;
}

.button:hover {
  background: navy;
  transform: translateY(-2px);
}
~~~

### Animation
@keyframes দিয়ে একাধিক state-এর motion তৈরি হয়। বিস্তারিত Effects ও At-Rules অধ্যায়ে।

## 15. Filter ও Backdrop Filter

filter element এবং তার rendered content-এ visual effect প্রয়োগ করে:

~~~css
.photo {
  filter: grayscale(100%);
}

.photo:hover {
  filter: grayscale(0%);
}
~~~

Common functions: blur(), brightness(), contrast(), grayscale(), sepia(), saturate(), hue-rotate(), drop-shadow()।

backdrop-filter element-এর পেছনের দৃশ্যমান অংশে effect দেয়; glass-like surface তৈরিতে ব্যবহার হয়। Browser support ও performance যাচাই করবে।

## 16. Object Properties

Image বা video তার box-এর মধ্যে কীভাবে থাকবে তা নিয়ন্ত্রণ করে।

- object-fit: cover — box পূরণ করে, crop হতে পারে।
- object-fit: contain — পুরো content দেখায়, ফাঁকা জায়গা হতে পারে।
- object-fit: fill — box-এর অনুপাতে stretch হতে পারে।
- object-position — content কোথায় থাকবে।

~~~css
.avatar {
  width: 5rem;
  aspect-ratio: 1;
  object-fit: cover;
  object-position: center;
  border-radius: 50%;
}
~~~

## 17. Cursor ও Interaction Properties

- cursor — pointer, text, grab, not-allowed ইত্যাদি।
- pointer-events — pointer event target হবে কি না।
- user-select — text selection behavior।
- resize — resizable element-এর resize control।
- accent-color — form control-এর accent color।

~~~css
button {
  cursor: pointer;
}

textarea {
  resize: vertical;
}

input[type="checkbox"] {
  accent-color: seagreen;
}
~~~

Cursor শুধু visual hint; button সত্যিই disabled করতে HTML-এ disabled attribute দিতে হবে।

## 18. আরও গুরুত্বপূর্ণ Properties

| Category | Properties |
|---|---|
| List | list-style, list-style-type, list-style-position |
| Table | border-collapse, border-spacing, table-layout |
| Scroll | scroll-behavior, scroll-snap-type, scroll-margin |
| Layer | z-index, isolation |
| Logical spacing | margin-inline, padding-block, border-inline |
| Content | content, quotes |
| Form UI | accent-color, appearance |

## 19. Property শেখার নিয়ম

প্রতিটি property শেখার সময় প্রশ্ন করো:
1. এটি কী নিয়ন্ত্রণ করে?
2. কোন value গ্রহণ করে?
3. কোন element বা layout-এ কাজ করে?
4. অন্য property-এর সাথে dependency আছে কি?
5. value পরিবর্তন করলে browser-এ কী বদলায়?
6. MDN-এ browser compatibility কী বলা আছে?

## 20. Practice Project — Responsive Product Grid

একটি product grid বানাও:
- ৩–৬টি product card।
- Image-এ object-fit ব্যবহার।
- Card-এ padding, border, radius ও shadow।
- Title ও description-এর typography।
- Button-এ hover এবং focus-visible state।
- Grid-এ repeat(auto-fit, minmax(...)) ব্যবহার।
- Mobile width-এ horizontal overflow যেন না হয়।

## 21. Practice Questions
1. Margin ও padding-এর পার্থক্য কী?
2. content-box ও border-box-এর পার্থক্য কী?
3. display: none ও visibility: hidden কীভাবে আলাদা?
4. Flexbox ও Grid কখন ব্যবহার করবে?
5. position: absolute কোন containing block-এর ভিত্তিতে কাজ করে?
6. object-fit: cover কী করে?
7. overflow: auto ও overflow: hidden-এর পার্থক্য কী?

## References
- [MDN — CSS Properties Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference#properties)
- [MDN — Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model)
- [MDN — Display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
- [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN — Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN — Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
