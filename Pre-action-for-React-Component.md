React Component requires initial state to render page and content correctly. There are many way to make it works but not all of them works for isomorphic. `Lantern` provided a way to pre-fetch data before React component rendering, and it works on client and server both.

## Pre-Action Decorator

`@preAction` decorator is used to do some works to get states which is required by React Component.

First, you have to load decorator:
```js
import { preAction } from 'Decorator';
```

Attach it to class:
```js
@preAction('Chatroom.fetchMessages')
class MyComponent extends React.Component {
    // ...
}
```
In the example above, it will call `action.Chatroom.fetchMessages` with FLUX framework to prepare state for `Chatroom` store. Then React Component can use current initial state for rendering.