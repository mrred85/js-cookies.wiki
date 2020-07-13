Set cookie with default options:

```javascript
var options = {
    expires: 0,
    maxAge: null,
    path: '/',
    domain: '',
    secure: false,
    sameSite: ''
};
Cookies.set(name, value, options);
```

## Options

### `expires`
Type: integer - in days. Defaults to `0`.

### `maxAge`
Type: integer - in seconds. Defaults to `null`.

### `path`
Type: string. Defaults to `/`.

### `domain`
Type: string. Defaults to `''`.

### `secure`
Type: boolean. Defaults to `false`.

Values: `true` or `false`.

### `sameSite`
Type: string. Defaults to `''`.

Values: lax, strict

## Encoding

The cookie value string can use `encodeURIComponent()` to ensure that the string does not contain any commas, semicolons, or whitespace (which are disallowed in cookie values).