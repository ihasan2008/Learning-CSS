# > 1. CSS Basics

CSS (Cascading Style Sheets) হলো একটি **Style Sheet Language**, যা HTML বা XML Document-এর Presentation, Layout এবং Visual Design নিয়ন্ত্রণ করে। HTML দিয়ে Web Page-এর Structure তৈরি করা হয়, আর CSS দিয়ে সেই Structure-এর রং, আকার, অবস্থান, spacing, typography এবং responsive behavior নির্ধারণ করা হয়।

## CSS-এর পূর্ণরূপ (Full Form)

**CSS = Cascading Style Sheets**

* **Cascading** → একাধিক Style Rule-এর মধ্যে কোন Rule কার্যকর হবে, তা নির্ধারণের নিয়ম।
* **Style** → কোনো Element কীভাবে প্রদর্শিত হবে, তার Design বা Presentation।
* **Sheets** → একাধিক Style Rule একসাথে সংরক্ষণের ব্যবস্থা।

## CSS কেন ব্যবহার করা হয়?

CSS ব্যবহার করে—

* Text, Font, Color এবং Background পরিবর্তন করা যায়।
* Element-এর Width, Height, Margin ও Padding নিয়ন্ত্রণ করা যায়।
* Page Layout তৈরি করা যায়।
* Flexbox ও Grid দিয়ে জটিল Layout সাজানো যায়।
* Animation, Transition ও Visual Effects তৈরি করা যায়।
* বিভিন্ন Screen Size-এর জন্য Responsive Design করা যায়।
* একই CSS File দিয়ে অনেক HTML Page-এর Design নিয়ন্ত্রণ করা যায়।

## HTML ও CSS-এর সম্পর্ক

| Technology | প্রধান কাজ |
|---|---|
| HTML | Structure ও Content |
| CSS | Presentation ও Layout |
| JavaScript | Behavior ও Interaction |

একটি সহজ উদাহরণ:

```html
<h1 class="title">Learning CSS</h1>
<p>CSS makes web pages presentable.</p>
```

```css
.title {
    color: royalblue;
    font-size: 32px;
    text-align: center;
}
```

HTML Element তৈরি করেছে; CSS সেই Element-এর চেহারা নির্ধারণ করেছে।

## CSS কীভাবে কাজ করে?

1. Browser HTML পড়ে DOM (Document Object Model) তৈরি করে।
2. Browser CSS পড়ে Style Rules বিশ্লেষণ করে।
3. Selector দিয়ে HTML Element-এর সাথে Rule Match করে।
4. Cascade, Specificity ও Inheritance অনুযায়ী Computed Style নির্ধারণ করে।
5. Browser Layout, Paint এবং প্রয়োজন অনুযায়ী Composite করে Screen-এ Page দেখায়।

## CSS Versions ও Standards

CSS-কে HTML-এর মতো একটিমাত্র ধারাবাহিক Version হিসেবে ভাবা ঠিক নয়। আধুনিক CSS বিভিন্ন **Module**-এ উন্নত হয়; যেমন Selectors, Flexbox, Grid, Color এবং Animations। CSS-এর কোনো একক “CSS4” Release নেই। Browser Support Module ও Feature অনুযায়ী আলাদা হতে পারে।

## CSS File Extension

CSS File-এর Extension হলো **.css**।

উদাহরণ: `style.css`, `main.css`, `responsive.css`।

## CSS লেখার পদ্ধতি

### 1. Inline CSS

HTML Element-এর `style` Attribute-এর মধ্যে CSS লেখা হয়।

```html
<p style="color: red;">Hello CSS</p>
```

ছোট পরীক্ষায় ব্যবহার করা যায়; বড় Project-এ এড়ানো ভালো।

### 2. Internal CSS

HTML-এর `<head>` অংশে `<style>` Element-এর মধ্যে লেখা হয়।

```html
<head>
    <style>
        p {
            color: green;
        }
    </style>
</head>
```

একটি নির্দিষ্ট HTML Document-এর জন্য উপযোগী।

### 3. External CSS

আলাদা `.css` File তৈরি করে HTML-এর সাথে যুক্ত করা হয়।

```html
<link rel="stylesheet" href="style.css">
```

এটি সাধারণত সবচেয়ে ভালো পদ্ধতি, কারণ Style পুনরায় ব্যবহার করা যায় এবং HTML পরিষ্কার থাকে।

## CSS Editor ও Browser Tools

* **Editor:** Visual Studio Code, WebStorm, Notepad++।
* **Browser:** Chrome, Firefox, Edge।
* **Developer Tools:** Inspect Element, Styles, Computed, Layout, Responsive View।

Developer Tools খুলতে সাধারণত F12 অথবা Ctrl + Shift + I ব্যবহার করা যায়।

## CSS-এর গুরুত্বপূর্ণ ভিত্তি

* CSS Rule ও Declaration
* Selector ও Specificity
* Cascade ও Inheritance
* Box Model
* Display ও Positioning
* Flexbox ও Grid
* Responsive Design

## Best Practices

1. সম্ভব হলে External CSS ব্যবহার করুন।
2. Class Selector-কে সাধারণ Styling-এর জন্য অগ্রাধিকার দিন।
3. অর্থবহ ও ধারাবাহিক নাম ব্যবহার করুন।
4. CSS Property-গুলো readable ভাবে সাজান।
5. অপ্রয়োজনীয় `!important` এড়িয়ে চলুন।
6. বিভিন্ন Screen Size-এ পরীক্ষা করুন।
7. Accessibility ও Reduced Motion বিবেচনা করুন।

## Common Mistakes

* CSS File-এর ভুল Path দেওয়া।
* Selector-এর বানান ভুল করা।
* Declaration-এর শেষে Semicolon বাদ দেওয়া।
* একই Property বারবার অপ্রয়োজনীয়ভাবে লেখা।
* Specificity না বুঝে Rule Override করার চেষ্টা করা।

## সারসংক্ষেপ

CSS হলো Web Page-এর Presentation নিয়ন্ত্রণের ভাষা। HTML-এর Structure-কে CSS রং, Typography, Spacing, Layout, Responsive Behavior ও Effects দিয়ে সাজায়। CSS শেখার জন্য Syntax, Selectors, Properties, Box Model, Layout এবং Responsive Design ভালোভাবে অনুশীলন করা জরুরি।

## References

* [MDN — What is CSS?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/What_is_CSS)
* [MDN — CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [W3C CSS](https://www.w3.org/Style/CSS/)
