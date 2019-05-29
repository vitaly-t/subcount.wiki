# TO-DO

Consider adding support for modern browsers too.

I just need to replace `process.nextTick` with `nextCall` defined as follows:

```js
const nextCall = typeof process === 'undefined' ? setTimeout : process.nextTick;
```
