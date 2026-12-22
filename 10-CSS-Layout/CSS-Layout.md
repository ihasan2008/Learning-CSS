# অধ্যায় 10 — CSS Layout

## 1. Layout কী?
Layout হলো webpage-এর element কোথায় থাকবে, কত জায়গা নেবে এবং একে অপরের সাথে কীভাবে সাজানো থাকবে তার নিয়ম। Header উপরে, sidebar পাশে, main content মাঝখানে, footer নিচে—এগুলো layout decision।

## 2. Normal Flow
Normal flow হলো browser-এর default layout behavior। Block element সাধারণত নতুন line থেকে শুরু হয়; inline element text line-এর মধ্যে থাকে।

~~~html
<h1>Page title</h1>
<p>First paragraph.</p>
<p>Second paragraph.</p>
~~~

~~~css
p { margin-block: 1rem; }
~~~

Normal flow-কে ভিত্তি হিসেবে বোঝো; তারপর প্রয়োজনমতো layout system ব্যবহার করো।

## 3. Display
- block: সাধারণত নতুন line থেকে শুরু; width/height নিয়ন্ত্রণ করা যায়।
- inline: text flow-এর মধ্যে থাকে।
- inline-block: inline flow-এ থেকেও width/height নেয়।
- flex: flex formatting context।
- grid: grid formatting context।
- none: element-এর box layout থেকে বাদ যায়।

~~~css
.nav-link {
  display: inline-block;
  padding: 0.5rem 1rem;
}
~~~

## 4. Positioning
- static: default normal flow।
- relative: normal flow-তে জায়গা ধরে রেখে visual offset করা যায়।
- absolute: normal flow থেকে বের হয়; containing block অনুযায়ী অবস্থান নেয়।
- fixed: সাধারণত viewport-এর সাথে fixed থাকে।
- sticky: scroll threshold-এ আটকে থাকে।

~~~css
.card { position: relative; }

.card-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
}

.site-nav {
  position: sticky;
  top: 0;
  z-index: 10;
}
~~~

Absolute element-এর containing block সাধারণত নিকটতম positioned ancestor হতে পারে। z-index stacking order নিয়ন্ত্রণ করে, তবে stacking context-এর নিয়ম আছে।

## 5. Float ও Clear
Float text-কে image-এর পাশে wrap করাতে উপযোগী।

~~~css
.article-image {
  float: left;
  width: 10rem;
  margin: 0 1rem 0.75rem 0;
}
~~~

clear float-এর পাশ এড়ায়। সাধারণ page layout-এর জন্য Flexbox বা Grid ব্যবহার করো।

## 6. Flexbox — One-dimensional Layout
Flexbox একবারে একটি প্রধান dimension-এ item সাজায়—row অথবা column। Parent-এ display:flex দিলে direct children flex items হয়।

~~~css
.navbar {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}
~~~

- flex-direction: main axis row না column।
- justify-content: main axis বরাবর distribution।
- align-items: cross axis বরাবর alignment।
- gap: item-এর মাঝের space।
- flex-wrap: জায়গা না থাকলে নতুন line-এ যাবে কি না।

Item properties: flex-grow, flex-shrink, flex-basis, flex, align-self, order।

~~~css
.layout { display: flex; gap: 1rem; }
.sidebar { flex: 0 0 16rem; }
.main { flex: 1; min-width: 0; }
~~~

min-width:0 flex item-কে content-এর intrinsic minimum-এর বাইরে shrink করতে সাহায্য করতে পারে।

Flexbox ব্যবহার করো navigation, toolbar, button content ও এক dimension-এর alignment-এ। Practice: [Flexbox Froggy](https://flexboxfroggy.com/)।

## 7. Grid — Two-dimensional Layout
Grid row ও column দুই dimension-এ layout সাজায়।

~~~css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
~~~

repeat() track pattern পুনরাবৃত্তি করে। fr available space ভাগ করে।

~~~css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr));
  gap: 1rem;
}
~~~

minmax() track-এর minimum ও maximum size নির্ধারণ করে। auto-fit available space অনুযায়ী column সংখ্যা adjust করে।

### Grid Areas
~~~css
.page {
  display: grid;
  grid-template-columns: 15rem 1fr;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  gap: 1rem;
}

header { grid-area: header; }
aside { grid-area: sidebar; }
main { grid-area: main; }
footer { grid-area: footer; }
~~~

## 8. Flexbox বনাম Grid
| Flexbox | Grid |
|---|---|
| এক dimension | দুই dimension |
| row অথবা column | row এবং column |
| nav, toolbar, component alignment | page layout, gallery, dashboard |

দুটো একসাথে ব্যবহার করা স্বাভাবিক। Page structure Grid, card-এর ভেতরের alignment Flexbox হতে পারে।

## 9. Multi-column Layout
Text-কে newspaper-এর মতো একাধিক column-এ ভাগ করতে পারে।

~~~css
.article {
  columns: 2 18rem;
  column-gap: 2rem;
}
~~~

এটি flowing text-এর জন্য; card grid-এর বিকল্প নয়।

## 10. Container Queries
Media query viewport দেখে; container query component-এর container size দেখে child style বদলায়।

~~~css
.card-list { container-type: inline-size; }

@container (min-width: 35rem) {
  .card {
    display: grid;
    grid-template-columns: 10rem 1fr;
  }
}
~~~

একই component narrow sidebar ও বড় content area-তে আলাদা layout নিতে পারে।

## 11. Logical Properties
Logical property left/right/top/bottom-এর বদলে writing direction অনুসরণ করে।

~~~css
.card {
  margin-block: 1rem;
  padding-inline: 1.5rem;
  border-inline-start: 4px solid royalblue;
}
~~~

RTL language বা ভিন্ন writing mode-এ এটি উপকারী।

## 12. Layout Debugging
1. DevTools-এ element inspect করো।
2. Box Model দেখো।
3. Parent-এর display value দেখো।
4. Flex/Grid overlay চালু করো।
5. Computed width/height পরীক্ষা করো।
6. Overflow কোথা থেকে হচ্ছে খুঁজে বের করো।
7. z-index সমস্যা হলে stacking context পরীক্ষা করো।

## 13. Practice Project
Header, sidebar, main content, statistics card ও footer দিয়ে dashboard বানাও। Page structure Grid-এ, navigation Flexbox-এ, badge absolute positioning-এ রাখো। Mobile viewport-এ sidebar stack করো।

## References
- [MDN — CSS Layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
- [MDN — Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout)
- [MDN — Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN — Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_size_and_style_queries)
- [Grid Garden](https://cssgridgarden.com/)
