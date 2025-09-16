Most simplistic example of using the library:

```ts
import {PgListener} from 'pg-listener';

const ls = new PgListener({pgp, db}); // properties are from pg-promise

await ls.listen(['channel_1', 'channel_2'], {
    onMessage(msg) {
        console.log(msg); // print notification message
    }
});
```

Creating a listening observable with RxJs:

```ts
import {Observable, Subject} from 'rxjs';
import {IListenMessage, PgListener} from 'pg-listener';

const ls = new PgListener({pgp, db});

function listen(channels: string[]): Observable<IListenMessage> {
    const s = new Subject<IListenMessage>();
    ls.listen(channels, {
        onMessage(msg) {
            s.next(msg);
        },
        onFailedReconnect(err) {
            s.error(err);
            s.complete();
        }
    })
        .catch(err => {
            s.error(err);
            s.complete();
        });
    return s;
}

// usage example:

listen(['channel_1', 'channel_2'])
    .subscribe(msg => console.log(msg));
```