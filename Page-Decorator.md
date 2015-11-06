`@page` decorator is used to setup basic configuration and state for specific page, that means you can set page title or other page state by using this decorator.

## Basic Usage

Load and attach `@page` decorator to class for being able to use methods which can be used to setup page component. Here is example to show how to set page title with `@page` decorator:
```js
import { page } from 'Decorator';

@page({ title: 'My Page' });
class MyPage extends React.Component {
    // ...
}
```