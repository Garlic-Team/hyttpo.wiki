# NodeJS
```js
// CJS
const hyttpo = require('hyttpo').default;

// ESM, TYPESCRIPT
import hyttpo from 'hyttpo';
```

## Example Usage:
```js
(async() => {
   console.log(await hyttpo.default.get('url'))
})();
```

# Browser
1. Download `hyttpo-webpack.js` from https://github.com/Garlic-Team/hyttpo/releases
2. Put to your website
3. Import `<script src='./hyttpo-webpack.js'></script>`

## Example Usage:
```html
<script src='./hyttpo-webpack.js'></script>

<script>
(async() => {
   console.log(await hyttpo.default.get('url'))
})();
</script>
```