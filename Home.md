## Compatibility

This library works in all versions of Node.js, even prior to v4, and in all browsers, including ones as old as IE9.

However, some of the DEV dependencies, like `chai`, require Node.js v6 as minimum, in order to run local tests.

## Misc

This is how easy it is to implement some of the popular functions:

```ts
function fromEvent(from: Node, event: string): Observable<Event> {
    const obs = new Observable<Event>();
    from.addEventListener(event, e => obs.next(e));
    return obs;
}
```
