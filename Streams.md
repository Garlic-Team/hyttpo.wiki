## Download Stream
```cjs
const hyttpo = require('hyttpo').default;
const fs = require('fs');

(async() =>{
    const req = await hyttpo.request({
        method: 'GET',
        responseType: 'stream',
        url: 'stream url'
    })

    const file = fs.createWriteStream('./video.mp3');
    console.log(req.data.pipe(file))
})();
```

```mjs
import hyttpo from 'hyttpo';
import * as fs from 'fs';

(async() =>{
    const req = await hyttpo.request({
        method: 'GET',
        responseType: 'stream',
        url: 'stream url'
    })

    const file = fs.createWriteStream('./video.mp3');
    console.log(req.data.pipe(file))
})();
```