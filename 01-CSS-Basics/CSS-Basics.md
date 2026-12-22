# > 1. CSS Basics

## 1.1 CSS কী?

**CSS (Cascading Style Sheets)** হলো একটি Style Sheet Language, যা HTML বা XML Document-এর Presentation, Layout এবং Visual Appearance নির্ধারণ করে। HTML বলে Content-এর অর্থ ও Structure কী; CSS বলে সেই Content কীভাবে দেখা যাবে।

উদাহরণ: HTML-এ একটি heading তৈরি করা হয়, CSS দিয়ে তার color, font, size, alignment ও spacing নির্ধারণ করা হয়।

## 1.2 Full Form ও শব্দের অর্থ

- **Cascading:** একাধিক Style Rule একই Element-এ প্রযোজ্য হলে কোন Declaration কার্যকর হবে, তা নির্ধারণের ব্যবস্থা।
- **Style:** Element-এর visual presentation।
- **Sheets:** এক বা একাধিক Rule-এর সংগঠিত সংগ্রহ।

## 1.3 CSS কেন শিখবে?

CSS দিয়ে Typography, Color, Spacing, Borders, Background, Layout, Responsive Design, Animation এবং Accessibility-related visual states নিয়ন্ত্রণ করা যায়। একটি External Stylesheet অনেক HTML Page-এ ব্যবহার করা যায়; ফলে Design consistency ও maintenance সহজ হয়।

## 1.4 HTML, CSS ও JavaScript

| Technology | দায়িত্ব | উদাহরণ |
|---|---|---|
| HTML | Structure ও Meaning | Heading, paragraph, form |
| CSS | Presentation ও Layout | Color, spacing, grid |
| JavaScript | Behavior ও Interaction | Button click, data update |

### Example

HTML:
```html
<h1 class="page-title">Learning CSS</h1>
<p class="intro">I am learning web design.</p>
```

CSS:
```css
.page-title {
  color: #2457c5;
  font-size: 2rem;
  text-align: center;
}

.intro {
  color: #444;
  line-height: 1.6;
}
```

**কী ঘটছে?** `.page-title` class-যুক্ত Element নির্বাচন করে তার Text Color, Font Size ও Alignment বদলানো হয়েছে।

## 1.5 Browser কীভাবে CSS প্রয়োগ করে?

একটি simplified rendering process:

1. Browser HTML parse করে DOM (Document Object Model) তৈরি করে।
2. CSS parse করে CSSOM (CSS Object Model) তৈরি করে।
3. DOM ও CSSOM থেকে Render Tree তৈরি হয়।
4. Layout ধাপে Element-এর অবস্থান ও আকার হিসাব হয়।
5. Paint ধাপে pixels আঁকা হয়; প্রয়োজন হলে compositing হয়।

এটি বোঝা জরুরি, কারণ CSS পরিবর্তনে কখন Layout, Paint বা শুধু Composite কাজ হতে পারে।

## 1.6 CSS Standards ও Versions

CSS-কে CSS1 → CSS2 → CSS3 → CSS4—এভাবে একটি একক ধারাবাহিক Version ভাবা সঠিক নয়। আধুনিক CSS আলাদা আলাদা Module-এ বিকশিত হয়—যেমন Selectors, Grid, Flexbox, Color, Animations। প্রতিটি Module-এর নিজস্ব Level থাকতে পারে। তাই নতুন Feature ব্যবহারের আগে Browser Compatibility যাচাই করবে।

## 1.7 CSS File ও Extension

CSS File-এর Extension হলো `.css`।

উদাহরণ: `style.css`, `main.css`, `responsive.css`।

## 1.8 HTML-এ CSS যুক্ত করার ৩টি পদ্ধতি

### Inline CSS

```html
<p style="color: crimson;">Hello CSS</p>
```

একটি Element-এর `style` Attribute-এ লেখা হয়। দ্রুত পরীক্ষা বা খুব নির্দিষ্ট ক্ষেত্রে ব্যবহার করা যায়; বড় Project-এ maintain করা কঠিন।

### Internal CSS

```html
<head>
  <style>
    p {
      color: seagreen;
    }
  </style>
</head>
```

একটি HTML Document-এর `<head>`-এর `<style>` Element-এ লেখা হয়।

### External CSS — Recommended

HTML:
```html
<head>
  <link rel="stylesheet" href="css/style.css">
</head>
```

css/style.css:
```css
body {
  font-family: system-ui, sans-serif;
}
```

External CSS reusable, maintainable এবং HTML থেকে presentation আলাদা রাখে। `href`-এর path সঠিক হওয়া জরুরি।

## 1.9 CSS Comments

```css
/* This is a CSS comment.
   Browser does not display it. */
.card {
  padding: 1rem;
}
```

CSS-এ comment শুরু হয় `/*` দিয়ে এবং শেষ হয় `*/` দিয়ে। CSS-এ JavaScript-এর `//` comment syntax ব্যবহার করবে না।

## 1.10 Editors ও Developer Tools

- Code Editor: [Visual Studio Code](https://code.visualstudio.com/), WebStorm।
- Browser: Chrome, Firefox, Edge।
- DevTools: Element inspect, live style editing, Computed styles, Box Model, Grid/Flex overlays, responsive viewport।

সাধারণত F12 বা Ctrl + Shift + I দিয়ে DevTools খোলা যায়। কোনো style কাজ না করলে DevTools-এ Rule crossed out কি না, file load হয়েছে কি না এবং computed value কী—তা দেখো।

## 1.11 CSS Reset ও Browser Default Style

Browser অনেক HTML Element-এ default style দেয়। CSS Reset বা Normalize stylesheet দিয়ে default difference কমানো যায়। শুরুতে ছোট reset:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
}
```

Reset মানে সব style নির্বিচারে মুছে ফেলা নয়; প্রয়োজন অনুযায়ী baseline নির্ধারণ করা।

## 1.12 Best Practices

1. সাধারণ Project-এ External CSS ব্যবহার করো।
2. Styling-এর জন্য সাধারণত reusable class ব্যবহার করো।
3. HTML-এ semantic Element ব্যবহার করো।
4. Meaningful class name রাখো, যেমন `.product-card`।
5. অপ্রয়োজনীয় `!important` এড়াও।
6. Responsive width-এর জন্য fixed width-এর বদলে flexible sizing বিবেচনা করো।
7. Keyboard focus ও color contrast পরীক্ষা করো।
8. DevTools দিয়ে computed styles পরীক্ষা করো।

## 1.13 Common Mistakes

- CSS file path ভুল।
- `<link>` Element ভুল জায়গায় বা ভুলভাবে লেখা।
- Selector-এর নাম HTML class-এর সাথে মেলে না।
- CSS-এ `//` comment ব্যবহার।
- Parent/child সম্পর্ক না বুঝে selector লেখা।
- একই property বারবার override করে জটিলতা তৈরি করা।

## 1.14 Practice Tasks

1. একটি HTML Page বানিয়ে External CSS যুক্ত করো।
2. Heading, Paragraph ও Button-এর আলাদা class তৈরি করো।
3. Inline, Internal ও External CSS তিনভাবেই একই Element style করে পার্থক্য দেখো।
4. DevTools দিয়ে একটি Element-এর Computed Style ও Box Model দেখো।
5. CSS বন্ধ করে Page দেখো; HTML Structure ও CSS Presentation-এর পার্থক্য লিখে রাখো।

## সারসংক্ষেপ

CSS হলো Web Page-এর Presentation Language। HTML Structure দেয়, CSS Style ও Layout দেয়, JavaScript Interaction যোগ করে। CSS শেখার শুরুতে External Stylesheet, Rule Syntax, Browser workflow এবং DevTools ভালোভাবে আয়ত্ত করা জরুরি।

## References & Further Reading

- [MDN — What is CSS?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/What_is_CSS)
- [MDN — Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started)
- [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)
- [W3C — CSS](https://www.w3.org/Style/CSS/)
- [web.dev — Learn CSS](https://web.dev/learn/css/)
