Keeps food additive data. {field}

```javascript
foode.corpus;
// --> Map {code => {code, names, type, status}}
```

```javascript
const foode = require('food-e');

foode.load();
/* load corpus first */
// true

foode.corpus;
// Map {
//   'E100' => {
//     code: 'E100',
//     names: 'Curcumin (from turmeric)',
//     type: 'color (Yellow-orange)',
//     status: 'e u'
//   },
//   'E101' => {
//     code: 'E101',
//     names: 'Riboflavin (Vitamin B2), formerly called lactoflavin',
//     type: 'color (Yellow-orange)',
//     status: 'e u'
//   }, ...
// }
```