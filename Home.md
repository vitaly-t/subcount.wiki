## TO-DO

Consider adding support for modern browsers too.

I just need to replace `process.nextTick` with `nextCall`, defined as follows:

```js
const nextCall = typeof process === 'undefined' ? setTimeout : process.nextTick;
```

And that's basically it, the rest works in modern browsers already.
