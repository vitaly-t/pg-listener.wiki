Most simplistic example of using the library

```ts
import {PgListener} from 'pg-listener';

const ls = new PgListener({pgp, db}); // properties are from pg-promise

// listen to 2 channels on one connection:
await ls.listen(['channel_1', 'channel_2'], {
    onMessage(msg) {
        console.log(msg);
    }
});
```
