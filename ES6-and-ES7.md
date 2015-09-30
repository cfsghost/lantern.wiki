Lantern is widely using ECMAScript 6 and 7, so you might need to know a little bit before working on your new service. We wrote down comparison here for your reference.

## Import Files and Modules

Traditional:
```js
var foo = require('foo');
```

ES6:
```js
import foo from 'foo';
```

## Export Object
 
Traditional:
```js
module.exports = {};
```

ES6:
```js
export default {};
```

## Anonymous Function

Traditional:
```js
function() {
    // Do something...
}
```

ES6:
```js
() => {
    // Do something...
}
```

## Generator Function

The generator is a new feature in ECMAScript 6, it provides a special function which can be exited and later re-entered. Node.js 0.12+ and io.js natively support such syntax, but browser supports it by using babel.

All of route handlers of Koa are using generator 
```js
function *() {
    // Do something...
}
```