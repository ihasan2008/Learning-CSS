# > 8. CSS Variables

CSS Variables-এর আনুষ্ঠানিক নাম **CSS Custom Properties**। এগুলোতে কোনো Value সংরক্ষণ করে পরে `var()` Function-এর মাধ্যমে ব্যবহার করা যায়। বড় Project-এ Color, Spacing, Font এবং Theme ধারাবাহিক রাখতে এটি খুব উপকারী।

## 8.1 Variable Declaration

Custom Property-এর নাম দুটি Hyphen (`--`) দিয়ে শুরু হয়।

```css
:root {
    --primary-color: #2563eb;
    --main-spacing: 1rem;
    --border-radius: 10px;
}
```

## 8.2 Variable ব্যবহার

```css
button {
    background-color: var(--primary-color);
    padding: var(--main-spacing);
    border-radius: var(--border-radius);
}
```

## 8.3 Global Variables

`:root` হলো Document-এর Root Element Selector। এখানে Declare করা Custom Property সাধারণত Document-এর Descendant-দের কাছে Inherit হয়।

```css
:root {
    --text-color: #222;
    --surface-color: #fff;
}

body {
    color: var(--text-color);
    background: var(--surface-color);
}
```

## 8.4 Local Variables

কোনো নির্দিষ্ট Selector-এর মধ্যে Variable Declare করলে তা সেই Element ও তার Descendant-দের জন্য উপলব্ধ হয়।

```css
.card {
    --card-padding: 1.25rem;
    padding: var(--card-padding);
}

.card.compact {
    --card-padding: 0.75rem;
}
```

## 8.5 Fallback Value

Variable পাওয়া না গেলে Fallback Value ব্যবহার করা যায়।

```css
.title {
    color: var(--heading-color, navy);
}
```

Fallback নিজেও অন্য Variable হতে পারে:

```css
color: var(--primary, var(--fallback, black));
```

## 8.6 Theme Switching

```css
:root {
    --page-bg: #ffffff;
    --page-text: #1f2937;
}

[data-theme="dark"] {
    --page-bg: #111827;
    --page-text: #f9fafb;
}

body {
    background: var(--page-bg);
    color: var(--page-text);
}
```

JavaScript বা HTML Attribute পরিবর্তন করে Theme বদলানো যায়; CSS Variables নিজে JavaScript চালায় না।

## 8.7 Custom Properties-এর বৈশিষ্ট্য

* নাম Case-sensitive।
* Cascade ও Inheritance অনুসরণ করে।
* সাধারণ Custom Property-এর Value Token Stream হিসেবে সংরক্ষিত হয়।
* `var()` দিয়ে Value স্থানে ব্যবহার করা হয়।
* Invalid বা Missing Variable-এর জন্য Fallback দেওয়া যায়।

## 8.8 @property দিয়ে Registration

`@property` Custom Property-এর Syntax, Inheritance এবং Initial Value নির্ধারণ করতে পারে।

```css
@property --progress {
    syntax: "<number>";
    inherits: false;
    initial-value: 0;
}
```

এতে Browser Variable-এর Type সম্পর্কে জানতে পারে এবং কিছু ক্ষেত্রে Smooth Animation সম্ভব হয়। Browser Support যাচাই করুন।

## Best Practices

* Design Token `:root`-এ রাখুন।
* অর্থবহ নাম দিন: `--color-primary`, `--space-md`।
* Component-specific Variable Component-এর Scope-এ রাখুন।
* Fallback ব্যবহার করুন যেখানে Missing Value-এর সম্ভাবনা আছে।
* Theme-এর জন্য একই Token নাম পুনরায় ব্যবহার করুন।

## সারসংক্ষেপ

CSS Variables বা Custom Properties দিয়ে Reusable Design Value তৈরি করা যায়। `:root`-এ Global Token, Component-এ Local Token এবং `var()`-এর Fallback ব্যবহার করে Maintainable CSS লেখা সম্ভব।

## References

* [MDN — Using CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties)
* [MDN — @property](https://developer.mozilla.org/en-US/docs/Web/CSS/@property)
