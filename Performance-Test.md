Below is a complete performance test for looping `LISTEN` -> `NOTIFY` for 1 second.

It measures performance of events for the database server, and has no relevance to performance of `pg-listener` or `NodeJS`.

```ts
import pgPromise from 'pg-promise';
import {PgListener} from 'pg-listener';

const pgp = pgPromise();

const db = pgp({
    user: 'db-user',
    database: 'db-name',
    // etc.
});

const ls = new PgListener({pgp, db});

const totalTests = 10; // number of attempts
let stop = false;
const allCounts: number[] = [];

(async function test() {
    let count = 0;
    const r = await ls.listen(['channel_1'], {
        onMessage(msg) {
            count++;
        }
    });
    for (let i = 0; i < totalTests; i++) {
        count = 0;
        stop = false;
        while (!stop) {
            await r.notify(['channel_1'], 'hello');
        }
        allCounts.push(count);
    }
    await r.cancel();
})();

setInterval(() => {
    stop = true;
    if (!ls.connections.length) {
        const avg = allCounts.reduce((a, b) => a + b, 0) / totalTests;
        console.log('Average:', avg);
        process.exit(0);
    }
}, 1000);
```

**Results:**

| PostgreSQL | Average Result |
|:----:|:----:|
| v12 | ~14,000 |
| v16 | ~14,000 | 
| v18 | ~14,700 |

In all, we see that PostgreSQL can loop `NOTIFY` -> `LISTEN` events approximately 14,000 per second, with only 5% improvement in v18.

**Test Environment:**

* NodeJS v24.10.0
* Windows 11 Pro
* PostgreSQL versions: 12, 16 and 18
* `pg-listener` v1.0.0
* `pg-promise` v12.1.0

