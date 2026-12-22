# > 7. CSS Values

CSS Value হলো কোনো Property-তে দেওয়া নির্দিষ্ট মান। Value হতে পারে Keyword, Number, Length, Percentage, Color, String, URL বা Function।

## 7.1 Common Keywords

### auto

Browser বা Layout Algorithm-কে স্বয়ংক্রিয়ভাবে Value নির্ধারণ করতে দেয়। এর অর্থ Property অনুযায়ী বদলে যায়।

```css
.container {
    width: auto;
    margin-inline: auto;
}
```

### initial

Property-কে CSS Specification-এ নির্ধারিত Initial Value-তে ফিরিয়ে দেয়।

```css
.box { display: initial; }
```

### inherit

Parent Element-এর Computed Value গ্রহণ করে।

```css
.child { color: inherit; }
```

### unset

Property Inherited হলে `inherit`, না হলে `initial`-এর মতো কাজ করে।

### revert

বর্তমান Cascade Origin-এর Style থেকে আগের Origin-এর দিকে Revert করে; এটি `initial`-এর সমান নয়।

### revert-layer

বর্তমান Cascade Layer-এর Style বাদ দিয়ে আগের Layer-এর উপযুক্ত Value-তে ফিরে যায়।

## 7.2 Number ও Length Values

```css
.box {
    opacity: 0.8;
    width: 300px;
    margin: 1rem;
    line-height: 1.5;
}
```

Length-এর জন্য উপযুক্ত Unit দরকার; তবে শূন্যের ক্ষেত্রে Unit বাদ দেওয়া যায়।

## 7.3 Percentage Values

Percentage-এর Reference Property অনুযায়ী নির্ধারিত হয়।

```css
.child {
    width: 50%;
}
```

## 7.4 CSS Functions as Values

`calc()`, `min()`, `max()`, `clamp()` এবং `var()` Value তৈরি বা হিসাব করতে সাহায্য করে।

```css
.container {
    width: calc(100% - 2rem);
    max-width: 70rem;
    padding: clamp(1rem, 3vw, 2rem);
}
```

## 7.5 CSS-wide Keywords বনাম সাধারণ Keywords

`inherit`, `initial`, `unset`, `revert`, `revert-layer` হলো CSS-wide Keywords। অন্যদিকে `auto`, `none`, `normal`, `transparent` নির্দিষ্ট Property-তে ব্যবহৃত সাধারণ Value হতে পারে।

## 7.6 Invalid Values

কোনো Property-তে অসমর্থিত Value দিলে Browser সাধারণত সেই Declaration বাদ দেয়।

```css
p {
    color: ultrablue; /* Invalid color */
    font-size: 18px;  /* Valid declaration */
}
```

## Best Practices

* Property অনুযায়ী Value-এর Syntax শিখুন।
* `inherit` ও `initial`-কে একই মনে করবেন না।
* `revert` ও `revert-layer`-এর Cascade সম্পর্ক বুঝুন।
* Responsive Value-এর জন্য `clamp()` ও `min()` অনুশীলন করুন।
* DevTools-এ Computed Value পরীক্ষা করুন।

## সারসংক্ষেপ

CSS Value কোনো Property-এর কার্যকর মান নির্ধারণ করে। Keyword, Number, Unit, Percentage, Color এবং Function—সবই Value হতে পারে। CSS-wide Keyword Cascade ও Inheritance নিয়ন্ত্রণে গুরুত্বপূর্ণ।

## References

* [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units)
* [MDN — CSS-wide Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Cascade)
