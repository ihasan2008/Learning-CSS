# > 7. CSS Values

## 7.1 CSS Value কী?
Declaration-এর Colon-এর পর Property-এর যে মান লেখা হয় সেটি Value। প্রতিটি Property নির্দিষ্ট ধরনের Value গ্রহণ করে—Color, Length, Number, Keyword, URL বা Function।

```css
.card {
  width: 20rem;       /* length */
  opacity: 0.9;       /* number */
  color: navy;        /* color */
  display: grid;      /* keyword */
  margin: auto;       /* keyword */
}
```

## 7.2 Common Value Types
| Type | Example |
|---|---|
| Length | `12px`, `2rem` |
| Percentage | `50%` |
| Number | `1.5`, `700` |
| Color | `tomato`, `#123456` |
| Keyword | `auto`, `none`, `solid` |
| URL | `url("../image.png")` |
| Function | `calc(100% - 2rem)` |
| String | `"Open Sans"` |

## 7.3 auto
auto-এর অর্থ Property অনুযায়ী বদলায়। Width-এ available space বা intrinsic sizing behavior, margin-এ automatic distribution, Grid/Flex-এ auto sizing—সব একই অর্থ নয়।
```css
.container { width: auto; }
.center {
  width: min(100% - 2rem, 60rem);
  margin-inline: auto;
}
```

## 7.4 CSS-wide Keywords

- `initial`: Property-কে specification-defined initial value-এ ফিরিয়ে দেয়।
- `inherit`: Parent-এর computed value inherit করে।
- `unset`: Property inherited হলে inherit, না হলে initial-এর মতো।
- `revert`: বর্তমান Cascade Origin-এর style rollback করে আগের origin-এর উপযুক্ত value ব্যবহার করে।
- `revert-layer`: বর্তমান Cascade Layer-এর Declaration rollback করে আগের layer/পর্যায়ের value বিবেচনা করে।

```css
.child { color: inherit; }
.reset { all: initial; }
```
সতর্কতা: `all` shorthand custom properties ও কিছু বিশেষ property বাদে অনেক property reset করে।

## 7.5 calc()
```css
.sidebar { width: calc(100% - 18rem); }
```
Compatible unit-এর calculation করা যায়। Arithmetic operator-এর চারপাশে whitespace রাখো: `calc(100% - 2rem)`।

## 7.6 min(), max(), clamp()
```css
.container { width: min(100% - 2rem, 72rem); }
.title { font-size: clamp(2rem, 5vw, 4rem); }
.panel { padding: max(1rem, 3vw); }
```
- min(): ছোট মানটি নির্বাচন করে।
- max(): বড় মানটি নির্বাচন করে।
- clamp(min, preferred, max): preferred value-কে সীমার মধ্যে রাখে।

## 7.7 var()
```css
:root { --brand: #2457c5; }
a { color: var(--brand); }
.card { color: var(--text-color, #222); }
```
Custom Property ব্যবহার করে; দ্বিতীয় argument fallback।

## 7.8 Value Processing
CSS Value বিভিন্ন পর্যায়ে resolve হয়—Specified, Computed, Used এবং Actual Value। উদাহরণ: `width: 50%`-এর percentage Layout-এর সময় containing block অনুযায়ী Used Value-তে রূপ নিতে পারে।

## 7.9 Invalid Value
Property unsupported বা invalid Value পেলে Declaration সাধারণত বাদ পড়ে। DevTools-এ invalid Declaration ও Computed Style দেখে কারণ খুঁজে বের করো।

## Practice Tasks
1. একই Property-তে initial, inherit, unset তুলনা করো।
2. calc() দিয়ে viewport width থেকে spacing বাদ দাও।
3. clamp() দিয়ে responsive font size বানাও।
4. revert ও revert-layer নিয়ে Cascade Layer example পরীক্ষা করো।

## References
- [MDN — CSS Values and Units](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Values_and_Units)
- [MDN — CSS-wide keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/Value_definition_syntax#css-wide_keywords)
- [MDN — calc()](https://developer.mozilla.org/en-US/docs/Web/CSS/calc)
- [MDN — min()](https://developer.mozilla.org/en-US/docs/Web/CSS/min)
- [MDN — clamp()](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp)
