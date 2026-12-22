# অধ্যায় 01 — CSS Basics

## 1. CSS কী?

CSS-এর পূর্ণরূপ **Cascading Style Sheets**। এটি একটি Style Sheet Language, যা HTML document-এর presentation বা দৃশ্যমান রূপ নির্ধারণ করে।

সহজ উদাহরণ: একটি বাড়ির কাঠামো, দরজা ও জানালা কোথায় থাকবে—এটি HTML-এর মতো। বাড়ির দেয়ালের রং, ঘরের সাজসজ্জা ও আসবাবের বিন্যাস—এটি CSS-এর মতো। আর দরজা খোলা, আলো জ্বালানো বা কোনো কাজ ঘটানো JavaScript-এর মতো।

Web page-এ:
- HTML দিয়ে heading, paragraph, image, link, form তৈরি হয়।
- CSS দিয়ে color, font, size, spacing, border, layout ও animation নির্ধারণ হয়।
- JavaScript দিয়ে interaction ও dynamic behavior তৈরি হয়।

## 2. CSS কেন শিখবে?

CSS দিয়ে ওয়েবপেজকে সুন্দর, পড়তে সুবিধাজনক, ব্যবহারযোগ্য এবং বিভিন্ন screen size-এর উপযোগী করা যায়। যেমন:
- Text-এর font, size, color ও line spacing পরিবর্তন।
- Button, card, menu ও form সাজানো।
- একাধিক element সারি বা কলামে সাজানো।
- Mobile, tablet ও desktop-এ layout মানিয়ে নেওয়া।
- Hover, focus ও animation-এর মাধ্যমে visual feedback দেওয়া।
- একই stylesheet একাধিক page-এ ব্যবহার করে design consistent রাখা।

## 3. প্রথম CSS page তৈরি করো

একটি folder তৈরি করো। তার ভেতরে দুটি file রাখো: index.html এবং style.css।

index.html:

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My First CSS Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="profile">
    <h1 class="profile__name">Hello, CSS!</h1>
    <p class="profile__description">
      I am learning how to style a web page.
    </p>
    <button class="profile__button">Explore</button>
  </main>
</body>
</html>
~~~

style.css:

~~~css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f1f5f9;
}

.profile {
  width: min(90%, 32rem);
  margin: 5rem auto;
  padding: 2rem;
  background-color: white;
  border-radius: 1rem;
  text-align: center;
}

.profile__name {
  color: #1d4ed8;
  font-size: 2rem;
}

.profile__description {
  color: #475569;
  line-height: 1.6;
}

.profile__button {
  padding: 0.7rem 1.2rem;
  color: white;
  background-color: #1d4ed8;
  border: 0;
  border-radius: 0.5rem;
  cursor: pointer;
}
~~~

### কোডটি কী করছে?

- body হলো page-এর মূল visible content-এর parent। margin: 0 browser-এর default outer spacing সরায়।
- font-family লেখার font বেছে নেয়। প্রথম font না থাকলে browser পরের font চেষ্টা করে।
- background-color page-এর পেছনের রং নির্ধারণ করে।
- .profile class-যুক্ত main element-কে card-এর মতো বানায়।
- width: min(90%, 32rem) মানে 90% এবং 32rem-এর মধ্যে ছোট width নেওয়া।
- margin: 5rem auto উপরে-নিচে 5rem এবং দুই পাশে automatic margin দেয়; ফলে card horizontal center-এ আসে।
- padding card-এর content ও border-এর মাঝে ভেতরের জায়গা তৈরি করে।
- border-radius কোণা গোল করে।
- text-align: center card-এর inline content center করে।
- line-height paragraph-এর line spacing নিয়ন্ত্রণ করে।
- cursor: pointer pointer device-এ clickable hint দেখায়; তবে button-এর কাজ করাতে JavaScript প্রয়োজন।

এখন color, padding, font-size, width ও border-radius নিজে পরিবর্তন করো। কী বদলায় লিখে রাখো।

## 4. CSS-এর গুরুত্বপূর্ণ শব্দ

| Term | সহজ ব্যাখ্যা |
|---|---|
| Stylesheet | CSS rules-এর file বা collection |
| Selector | কোন HTML element-এ style লাগবে |
| Property | কোন বৈশিষ্ট্য বদলাবে |
| Value | property-টির মান |
| Declaration | property ও value-এর জোড়া |
| Rule | selector এবং declaration block |
| Cascade | একাধিক declaration-এর মধ্যে কার্যকরটি বাছাইয়ের নিয়ম |
| Inheritance | কিছু property parent থেকে child-এ পাওয়া |
| Specificity | selector-এর অগ্রাধিকার হিসাবের একটি অংশ |

## 5. CSS-এর পূর্ণরূপের অর্থ

- **Cascading:** একই element-এর একই property-তে একাধিক declaration থাকলে browser নির্দিষ্ট নিয়মে সিদ্ধান্ত নেয় কোনটি কার্যকর হবে।
- **Style:** element-এর presentation—যেমন color, font, border ও spacing।
- **Sheets:** style rules এক বা একাধিক stylesheet-এ সংগঠিত রাখা যায়।

মনে রাখবে, শেষ লাইনে লেখা rule সবসময় জেতে না। Cascade, importance, layer, specificity ও source order বিবেচিত হয়।

## 6. HTML-এ CSS যুক্ত করার ৩টি পদ্ধতি

### 6.1 Inline CSS

একটি HTML element-এর style attribute-এর ভেতরে CSS লেখা হয়:

~~~html
<p style="color: red; font-size: 20px;">Hello World</p>
~~~

এখানে paragraph-এর text red এবং font size 20px।

**কখন ব্যবহার করবে?** দ্রুত experiment বা খুব বিশেষ একবারের style-এর ক্ষেত্রে।

**কেন বড় project-এ এড়িয়ে চলবে?** HTML-এর মধ্যে presentation মিশে যায়; অনেক element-এর style আলাদাভাবে edit করতে হয়; reuse কঠিন হয়।

### 6.2 Internal CSS

একই HTML file-এর head-এর মধ্যে style element ব্যবহার করা হয়:

~~~html
<head>
  <style>
    p {
      color: green;
      line-height: 1.5;
    }
  </style>
</head>
~~~

একটি ছোট single-page demo-তে সুবিধাজনক। কিন্তু অনেক page-এ একই style লাগলে পুনরায় লিখতে হবে।

### 6.3 External CSS

আলাদা .css file তৈরি করে HTML থেকে link করা হয়:

~~~html
<head>
  <link rel="stylesheet" href="style.css">
</head>
~~~

এখানে href হলো stylesheet-এর path। HTML ও CSS একই folder-এ থাকলে style.css যথেষ্ট। CSS folder-এর ভেতরে থাকলে href="css/style.css" লিখবে।

**External CSS সাধারণত recommended**, কারণ:
- HTML structure ও CSS presentation আলাদা থাকে।
- একই stylesheet একাধিক page-এ ব্যবহার করা যায়।
- বড় project maintain করা সহজ।
- Browser stylesheet cache করতে পারে।

## 7. CSS file extension

CSS file-এর extension হলো .css। উদাহরণ: style.css, main.css, responsive.css, components.css। File name ছোট ও অর্থবহ রাখো।

## 8. CSS Comments

Comment developer-এর note; browser এটিকে style হিসেবে প্রয়োগ করে না।

~~~css
/* Main page styles */
body {
  margin: 0;
}

/* Profile card styles */
.profile {
  padding: 1rem;
}
~~~

CSS comment শুরু হয় /* দিয়ে এবং শেষ হয় */ দিয়ে। CSS file-এ JavaScript-এর // comment syntax ব্যবহার কোরো না।

## 9. Browser কীভাবে CSS দেখায়?

সহজভাবে browser-এর rendering process:
1. Browser HTML parse করে DOM tree তৈরি করে।
2. CSS parse করে CSSOM তৈরি করে।
3. DOM ও CSSOM থেকে render করার উপযোগী structure তৈরি হয়।
4. Layout ধাপে element-এর size ও position হিসাব হয়।
5. Paint ধাপে text, color, border ও image আঁকা হয়।
6. Compositing ধাপে প্রয়োজনীয় layer একত্র করে screen-এ দেখানো হয়।

কিছু CSS change layout আবার হিসাব করায়, কিছু paint করায়, আবার কিছু ক্ষেত্রে compositing হয়। তাই performance-sensitive animation-এ অকারণে layout-heavy property বারবার পরিবর্তন করা ঠিক নয়।

## 10. CSS versions সম্পর্কে সত্য

CSS-কে CSS1 → CSS2 → CSS3 → CSS4—এমন একক version sequence হিসেবে ভাবা ঠিক নয়। আধুনিক CSS আলাদা module-এ develop হয়—যেমন Selectors, Grid, Flexbox, Color ও Animations। Module-গুলোর আলাদা specification level থাকতে পারে। নতুন feature সব browser-এ একইভাবে support নাও করতে পারে।

Compatibility দেখো: [Can I Use](https://caniuse.com/)।

## 11. Developer Tools (DevTools)

DevTools দিয়ে browser-এ CSS পরীক্ষা ও debug করা যায়।

1. Browser-এ নিজের page খোলো।
2. element-এর উপর right-click করে Inspect করো।
3. Styles panel-এ কোন rule element-এ লাগছে দেখো।
4. checkbox দিয়ে property সাময়িকভাবে off/on করো।
5. Computed panel-এ final calculated value দেখো।
6. Layout panel-এ Flexbox/Grid overlay দেখো।
7. Responsive toolbar দিয়ে mobile width পরীক্ষা করো।

কোনো style কাজ না করলে পরীক্ষা করো: CSS file load হয়েছে কি? selector-এর নাম ঠিক? syntax valid? অন্য rule override করছে? DevTools-এ declaration crossed out কি না?

## 12. Browser default style ও box sizing

Browser কিছু element-এ default margin, font বা style দেয়। সব default style মুছে ফেলা দরকার নেই। অনেক project-এ এই baseline ব্যবহার করা হয়:

~~~css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
}
~~~

border-box হলে declared width-এর মধ্যে padding ও border গণনা হয়। Box Model অধ্যায়ে বিস্তারিত শিখবে।

## 13. ভালো CSS লেখার অভ্যাস

1. Reusable class ব্যবহার করো।
2. অর্থবহ class name দাও—যেমন profile-card, primary-button।
3. অকারণে ID selector বা !important ব্যবহার কোরো না।
4. একই style বারবার না লিখে shared class বা variable ব্যবহার করো।
5. Keyboard focus যেন দৃশ্যমান থাকে।
6. Text ও background-এর contrast যথেষ্ট রাখো।
7. Mobile screen-এ layout পরীক্ষা করো।
8. বড় stylesheet-এ section comment ব্যবহার করো।
9. DevTools দিয়ে অনুমান নয়, পরীক্ষা করে সমস্যা সমাধান করো।

## 14. নতুনদের সাধারণ ভুল

| ভুল | কেন সমস্যা | সমাধান |
|---|---|---|
| CSS path ভুল | stylesheet load হয় না | relative path পরীক্ষা |
| .title ও title গুলিয়ে ফেলা | class selector match করে না | HTML class ও CSS selector মিলাও |
| property=value লেখা | syntax invalid | property: value; লেখো |
| semicolon বাদ | পরের declaration parse সমস্যা হতে পারে | declaration শেষে ; দাও |
| // comment | CSS comment syntax নয় | /* comment */ লেখো |
| সব জায়গায় fixed width | ছোট screen-এ overflow | flexible sizing ব্যবহার |
| focus outline সরানো | keyboard user focus বুঝতে পারে না | focus-visible style দাও |

## 15. Practice Tasks

### Beginner
1. heading, paragraph ও button দিয়ে একটি HTML page বানাও।
2. External CSS যুক্ত করো।
3. body background, heading color ও paragraph line-height বদলাও।
4. button-এ padding, border ও border-radius দাও।

### Experiment
1. card width 300px, 80% এবং min(90%, 32rem) করে তুলনা করো।
2. margin auto সরিয়ে দেখো card কোথায় যায়।
3. box-sizing পরিবর্তন করে width ও padding-এর ফল দেখো।
4. CSS file-এর নাম বদলে HTML link update না করলে কী হয় পরীক্ষা করো।

### Mini Project: Profile Card
নিজের পরিচিতি দিয়ে একটি card বানাও। এতে নাম, ছোট পরিচয়, image, paragraph, link/button, background, spacing, border ও typography থাকবে।

## 16. নিজেকে যাচাই করো
1. CSS-এর পূর্ণরূপ কী?
2. HTML ও CSS-এর দায়িত্বের পার্থক্য কী?
3. External CSS কেন ব্যবহার করা হয়?
4. .card এবং #card-এর পার্থক্য কী?
5. CSS comment কীভাবে লিখবে?
6. DevTools দিয়ে কার্যকর CSS rule কীভাবে দেখবে?

## সারাংশ
CSS ওয়েবপেজের presentation নিয়ন্ত্রণ করে। HTML-এর সাথে CSS যুক্ত করার তিনটি পদ্ধতি Inline, Internal ও External; সাধারণ project-এ External CSS maintain করা সহজ। CSS শেখার সময় নিজে code লিখে browser-এ চালানো, DevTools দিয়ে inspect করা এবং value বদলে ফলাফল বোঝা জরুরি।

## References
- [MDN — What is CSS?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/What_is_CSS)
- [MDN — Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started)
- [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
