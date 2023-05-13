
# [📁](https://github.com/Tasye24/tasye-languages-tools/tree/6652d1e9239a0659bf86a96e182456f60dcad8b5/examples) Examples



Deprecated work only for (<= v.0.1-0)
1. ~~[first.js](https://github.com/Tasye24/tasye-languages-tools/blob/6652d1e9239a0659bf86a96e182456f60dcad8b5/examples/first.js)~~
```js
import "../short-long.js"

const prefix = "Le vélo"
const pretext = {
    long:  prefix + "de", // Le vélo de
    short: prefix + "d'"  // Le vélo d'
}
const names = ["John", "Andrea"]

// 1st name (John)
full_text = take_long_or_short(pretext, names[0])
// > full_text = "Le vélo de John"

// 2nd name (Andrea)
full_text = take_long_or_short(pretext, names[1])
// > full_text = "Le vélo d'Andrea"
```
---
2. ~~[second.js](https://github.com/Tasye24/tasye-languages-tools/blob/6652d1e9239a0659bf86a96e182456f60dcad8b5/examples/second.js)~~
```js
import "../short-long.js"

// example #1
let items = ["Aaron", "Martin", "Jacques", "Georges"];
let pre = "Le vélo ";
// pref for example : 
/* pref= {
  long: "de" OR "le" OR "la"
  short: "d'" OR "l'" OR "l'"
}
*/
let pref = {
  long: pre + "de",
  short: pre + "d'",
};

items.forEach((element) => {
  a = take_long_or_short(pref, element);
  console.log(a);
});

// output:
/*

>  Le vélo d'Aaron
>  Le vélo de Martin
>  Le vélo de Jacques
>  Le vélo de Georges

*/
```