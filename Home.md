# NEW GUIDE: https://garlic-team.js.org/guide/hyttpo/ 
# NEW DOCS: https://garlic-team.js.org/docs/#/docs/hyttpo/master/general/welcome

You can use:
- `hyttpo.request({ ...params })`
- `hyttpo.METHODNAME(url, { ...params })`
  

```js
hyttpo.request({
    url: 'url',
    method: 'GET'
})
    .catch(e => e)
    .then(res => console.log(res))
```

```js
hyttpo.get('url')
    .catch(e => e)
    .then(res => console.log(res))
```

Documentation: https://garlic-team.github.io/hyttpo/