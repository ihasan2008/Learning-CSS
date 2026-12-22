# > 8. CSS Variables (Custom Properties)

## 8.1 CSS Variable কী?
CSS Custom Properties হলো reusable value সংরক্ষণের ব্যবস্থা। নামের শুরুতে দুটি Hyphen `--` থাকে এবং value ব্যবহার করতে `var()` লাগে।
```css
:root {
  --brand-color: #2457c5;
  --space: 1rem;
}
.button {
  background: var(--brand-color);
  padding: var(--space);
}
```

## 8.2 :root ও Global Variables
:root হলো Document-এর root Element-এর pseudo-class; HTML Document-এ সাধারণত html-কে match করে। এখানে declare করা Custom Property সাধারণত descendants-এ inherit হয়।
```css
:root {
  --font-body: system-ui, sans-serif;
  --color-text: #202124;
  --radius-card: .75rem;
}
body { font-family: var(--font-body); color: var(--color-text); }
.card { border-radius: var(--radius-card); }
```

## 8.3 Local Variables ও Scope
কোনো নির্দিষ্ট Selector-এ declare করলে সেটি সেই Element ও তার descendants-এ cascade/inherit করে।
```css
.card {
  --card-accent: teal;
  border-top: 4px solid var(--card-accent);
}
.card a { color: var(--card-accent); }
```

## 8.4 Fallback Value
```css
.title { color: var(--heading-color, #222); }
```
Variable unavailable বা invalid হলে fallback ব্যবহার হতে পারে। তবে variable defined থাকলেও তার substituted value target Property-তে invalid হলে fallback স্বয়ংক্রিয়ভাবে আবার চেষ্টা হয় না।

## 8.5 Theme Switching
```css
:root {
  color-scheme: light;
  --surface: white;
  --text: #222;
}
[data-theme="dark"] {
  color-scheme: dark;
  --surface: #171717;
  --text: #f5f5f5;
}
body { background: var(--surface); color: var(--text); }
```
HTML-এর root বা wrapper-এ data-theme="dark" দিলে values বদলাবে। JavaScript দিয়ে attribute পরিবর্তন করা যায়; CSS variable নিজে JavaScript নয়।

## 8.6 Variables ও Cascade
Custom Properties case-sensitive। এগুলো সাধারণ CSS Property-এর মতো Cascade ও Inheritance অনুসরণ করে এবং runtime-এ resolve হয়।
```css
:root { --gap: 1rem; }
.compact { --gap: .5rem; }
.list { display: grid; gap: var(--gap); }
```

## 8.7 @property দিয়ে Registration
```css
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}
```
@property Custom Property-এর Syntax, Inheritance ও Initial Value নির্ধারণ করতে পারে; typed animation use case-এ উপকারী। Browser support যাচাই করো।

## 8.8 Naming Convention
- `--color-primary`
- `--space-2`
- `--font-heading`
- `--radius-card`
- `--shadow-popover`

একই Design Token-এর জন্য consistent naming রাখো।

## Best Practices
1. Repeated value Custom Property-তে রাখো।
2. Global Token :root-এ, Component-specific Token Component-এ রাখো।
3. অর্থবহ নাম দাও।
4. অপ্রয়োজনীয় variable তৈরি কোরো না।
5. দরকারে fallback দাও।
6. Theme-এ contrast পরীক্ষা করো।

## Practice Tasks
1. Color, spacing, radius ও font token বানাও।
2. Card-এ local variable override করো।
3. Light/Dark theme তৈরি করো।
4. @property দিয়ে numeric variable animate করো।

## References
- [MDN — Using CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties)
- [MDN — var()](https://developer.mozilla.org/en-US/docs/Web/CSS/var)
- [MDN — @property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
- [web.dev — Custom properties](https://web.dev/learn/css/custom-properties/)
