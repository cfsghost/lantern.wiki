There are some script and css files required we want to load dynamically when specific react component is being initialized. Lantern provided a extension `Loader` to do this work for developer.

## Import Loader Extension

```js
import Loader from 'Extension/Loader.jsx';
```

## Load a Remote JavaScript File

```js
Loader.script('http://cdn.jsdelivr.net/jquery/2.1.4/jquery.min.js', function() {
    // Do something after loaded
});
```
Note that `Loader.script()` won't call the callback function on server rendering. 

## Load multiple JavaScript Files

```js
Loader.script([
    'http://cdn.jsdelivr.net/jquery/2.1.4/jquery.min.js',
    'cdn.jsdelivr.net/semantic-ui/2.0.7/semantic.min.js'
], function() {
    // Do something after loaded
});
```

## Load Remote CSS Files

```js
Loader.css('http://cdn.jsdelivr.net/semantic-ui/2.0.7/semantic.min.css', function() {
    // Do something after loaded
});
```