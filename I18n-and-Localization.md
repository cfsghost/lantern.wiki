## Translations

All of translation are stored in the `./src/translations`, developer and translator can just work on for multiple language support. Remember to run `webpack` to update settings after modified files.

## Translating Your Application

You can found a React component `I18n` out there:
```js
import 'I18n' from 'Extension/I18n.jsx';
```

### Use with React Component

Replace a string with translation by using React Component:
```js
<I18n sign='header.menu.settings'>Settings</I18n>
```

Replace with specific format:
```js
<I18n sign='foo.welcome' args={[ 'Fred', 'Stacy' ]}>Hello %s and %s!</I18n>
```

### Inline Method

You might have a component which requires the text as property value.
```js
<Input placeholder={I18n.getMessage('sign_in.email', 'E-mail address')} />
```

With specific format:
```js
<Input placeholder={I18n.getFmtMessage('foo.welcome', 'Hello %s and %s!', 'Fred', 'Stacy')} />
```