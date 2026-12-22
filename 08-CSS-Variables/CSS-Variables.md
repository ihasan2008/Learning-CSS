# অধ্যায় 08 — CSS Variables (Custom Properties)

## 1. CSS Variable কী?

CSS Custom Property হলো নিজের তৈরি করা reusable value, যা stylesheet-এর একাধিক জায়গায় ব্যবহার করা যায়। সাধারণ কথায় অনেকে একে CSS Variable বলে।

ধরো, website-এর অনেক button, link ও heading-এ একই brand color ব্যবহার করছ। প্রতিটি জায়গায় color code লিখলে পরে পরিবর্তন করতে অনেক line edit করতে হবে। Custom Property দিয়ে এক জায়গায় color রেখে সব জায়গায় ব্যবহার করা যায়।

~~~css
:root {
  --brand-color: #2457c5;
}

button {
  background-color: var(--brand-color);
}

a {
  color: var(--brand-color);
}
~~~

Variable name অবশ্যই double hyphen দিয়ে শুরু হয়।

## 2. Variable declare করার নিয়ম

~~~css
selector {
  --variable-name: value;
}
~~~

উদাহরণ:

~~~css
:root {
  --main-color: royalblue;
  --space-medium: 1rem;
  --card-radius: 0.75rem;
}
~~~

এখানে তিনটি custom property তৈরি হয়েছে। নাম case-sensitive; --main-color ও --Main-Color আলাদা property।

## 3. :root কেন ব্যবহার করা হয়?

:root document-এর root element-কে নির্বাচন করে। HTML document-এ এটি সাধারণত html element। এখানে variable রাখলে document-এর অধিকাংশ জায়গা থেকে inherit হয়ে ব্যবহার করা যায়।

~~~css
:root {
  --color-primary: #2457c5;
  --color-text: #1f2937;
  --color-surface: #ffffff;
  --page-width: 72rem;
}

.card {
  color: var(--color-text);
  background: var(--color-surface);
  border-color: var(--color-primary);
}
~~~

Global token বা design value রাখার জন্য :root একটি প্রচলিত জায়গা।

## 4. var() দিয়ে variable ব্যবহার

var() function custom property-এর value নেয়।

~~~css
.button {
  background: var(--color-primary);
}
~~~

Syntax:

~~~css
var(--custom-property-name, fallback-value)
~~~

Fallback উদাহরণ:

~~~css
.button {
  color: var(--button-text, white);
}
~~~

যদি --button-text-এর usable value না থাকে, fallback white ব্যবহার হবে। Fallback হলো variable missing বা invalid হলে বিকল্প value; কিন্তু property-র context-এ fallback নিজেও valid হতে হবে।

## 5. Local ও Global Variables

Global variable :root-এ রাখলে অনেক component ব্যবহার করতে পারে। Local variable নির্দিষ্ট component-এর scope-এ রাখা যায়।

~~~css
:root {
  --brand: #2457c5;
}

.card {
  --card-padding: 1.25rem;
  padding: var(--card-padding);
  border-color: var(--brand);
}
~~~

.card-এর ভেতরের descendant-ও --card-padding inherit করে ব্যবহার করতে পারে। কিন্তু card-এর বাইরের element সাধারণত এই local variable পাবে না।

## 6. Inheritance ও Cascade

Custom property সাধারণত inherit হয়। একই নামের variable child-এ আবার declare করলে child scope-এ নতুন value কার্যকর হয়।

~~~css
:root {
  --text-color: #222;
}

.dark-card {
  --text-color: white;
  color: var(--text-color);
  background: #111827;
}
~~~

.dark-card-এর ভেতরের descendant-ও inherited --text-color পেতে পারে, যদি আরও নির্দিষ্ট scope-এ override না করা হয়।

## 7. Theme তৈরি করা

CSS variables দিয়ে light/dark theme তৈরি করা যায়।

~~~css
:root {
  color-scheme: light;
  --page-bg: #f8fafc;
  --surface: #ffffff;
  --text: #1f2937;
  --border: #e2e8f0;
}

[data-theme="dark"] {
  color-scheme: dark;
  --page-bg: #0f172a;
  --surface: #1e293b;
  --text: #f8fafc;
  --border: #334155;
}

body {
  background: var(--page-bg);
  color: var(--text);
}

.card {
  background: var(--surface);
  border: 1px solid var(--border);
}
~~~

HTML-এ theme attribute বসিয়ে theme select করা যায়:

~~~html
<body data-theme="dark">
~~~

এখানে JavaScript দিয়ে attribute বদলালে theme পরিবর্তন করা সম্ভব; CSS নিজে theme toggle-এর interaction চালায় না।

## 8. Design Tokens

Design system-এ color, spacing, radius, shadow ও typography-এর reusable value-কে design token হিসেবে রাখা হয়।

~~~css
:root {
  /* Colors */
  --color-primary: #2457c5;
  --color-danger: #dc2626;
  --color-success: #15803d;

  /* Spacing */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;

  /* Shape */
  --radius-small: 0.25rem;
  --radius-card: 0.75rem;

  /* Typography */
  --font-body: system-ui, sans-serif;
}
~~~

Token-এর সুবিধা:
- এক জায়গা থেকে design update।
- consistent spacing ও color।
- component-গুলোর মধ্যে shared design language।
- light/dark theme করা সহজ।

## 9. @property দিয়ে typed custom property

Modern CSS-এ @property দিয়ে custom property-এর syntax, inheritance ও initial value নির্ধারণ করা যায়।

~~~css
@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.progress {
  --progress: 40%;
  background: conic-gradient(
    royalblue var(--progress),
    #e5e7eb 0
  );
}
~~~

এটি advanced feature। Browser compatibility যাচাই করবে; সাধারণ variable ব্যবহার করতে @property প্রয়োজন হয় না।

## 10. Common Mistakes
- Variable name-এর শুরুতে -- না দেওয়া।
- var() বাদ দিয়ে variable name সরাসরি লেখা।
- spelling বা uppercase/lowercase mismatch।
- local variable scope না বোঝা।
- fallback value invalid দেওয়া।
- একই token-এর অনেক inconsistent নাম তৈরি করা।

## 11. Practice Tasks
1. :root-এ primary, secondary, text ও background color রাখো।
2. পাঁচটি button-এ একই variable ব্যবহার করো।
3. card-এর local padding variable তৈরি করো।
4. light ও dark theme বানাও।
5. spacing ও radius-এর design token তৈরি করো।
6. একটি variable override করে cascade/inheritance পরীক্ষা করো।

## References
- [MDN — Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [MDN — var()](https://developer.mozilla.org/en-US/docs/Web/CSS/var)
- [MDN — @property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
