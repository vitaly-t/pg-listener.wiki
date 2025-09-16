## Simple Example

Below is the most simplistic example of using the library:

```ts
import {PgListener} from 'pg-listener';

const ls = new PgListener({pgp, db}); // properties are from pg-promise

await ls.listen(['channel_1', 'channel_2'], {
    onMessage(msg) {
        console.log(msg); // print notification message
    }
});
```

## RXJS Observables

Below is a complete solution for handling `LISTEN` notifications with RXJS observables.

We add class `PgListenerExt` that extends `PgListenerExt` with method `listenAndObserve`, which returns an `Observable`,
while correctly handling all aspects of error-handling and un-subscribe logic, i.e. it will automatically call `cancel`
when no more subscribers left.

```ts
import {finalize, Observable, Subject} from 'rxjs';
import {IListenMessage, IListenResult, PgListener} from 'pg-listener';
import {IConnected, ILostContext} from 'pg-promise';

/**
 * Options for listening and observing events, as used by `PgListenerExt.listenAndObserve()`.
 */
interface IListenObserveOptions {
    /**
     * If true, unlistens from channels after the first subscription is closed.
     */
    unlisten?: Boolean;
    /**
     * Callback for connection events, same as for `PgListener.listen()`.
     */
    onConnected?: (con: IConnected<{}, any>, count: number) => void;
    /**
     * Callback for disconnection events, same as for `PgListener.listen()`.
     */
    onDisconnected?: (err: any, ctx: ILostContext) => void;
    /**
     * Callback for failed reconnect events, same as for `PgListener.listen()`.
     */
    onFailedReconnect?: (err: any) => void;
    /**
     * Callback for errors that occur during the cancellation of the listening process.
     */
    onCancelError?: (err: any) => void;
}

/**
 * Extends `PgListener` with a method for observing `LISTEN` notifications.
 */
class PgListenerExt extends PgListener {

    /**
     * Subscribes to the specified channels and returns an observable to listen to incoming notification messages.
     *
     * It also manages connection and disconnection events and provides optional hooks for handling those.
     *
     * @param {string[]} channels - An array of channel names to listen to.
     * @param {IListenObserveOptions} [options] - Optional configuration options.
     *
     * @return {Observable<IListenMessage>} An observable that emits messages from the subscribed channels.
     */
    listenAndObserve(channels: string[], options?: IListenObserveOptions): Observable<IListenMessage> {
        const s = new Subject<IListenMessage>();
        const errStop = (err: any) => {
            s.error(err);
            s.complete();
        }
        let result: IListenResult | undefined;
        this.listen(channels, {
            onMessage(msg) {
                s.next(msg);
            },
            onConnected(con, count) {
                options?.onConnected?.(con, count);
            },
            onDisconnected(err, ctx) {
                options?.onDisconnected?.(err, ctx);
                s.error(err);
            },
            onFailedReconnect(err) {
                options?.onFailedReconnect?.(err);
                errStop(err);
            }
        })
            .then(r => {
                result = r;
            })
            .catch(errStop);
        return s.pipe(finalize(() => {
            result?.cancel(!!options?.unlisten).catch(err => {
                options?.onCancelError?.(err);
            });
        }));
    }
}
```

Usage example below unsubscribes after just 1 message, to show that `cancel` is invoked just as we unsubscribe,
and the process ends without delay, as the connection closes correctly too.

```ts
const ls = new PgListenerExt({pgp, db});

const obs = ls.listenAndObserve(['channel_1', 'channel_2']);

const sub = obs.subscribe(msg => {
    console.log(msg);
    sub.unsubscribe(); // unsubscribe after 1 message
});
