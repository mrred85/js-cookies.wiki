## Cookie name

Cookie name has validation resprecting rules for naming cookies from [RFC 2616](https://tools.ietf.org/html/rfc2616#section-2.2).

## List

List cookies set in browser. Returns object with name and value.

```javascript
function list(): Object;
```

## Check

Check if cookie exists.

```javascript
function check(name): boolean;
```

## Read

Read cookie by name.

```javascript
function read(name): any;
```

## Write

Write cookie in browser.

### Options
The options are defined in `set` function.

```javascript
function write(name, value, expires = 0, path = '/', domain = '', secure = false, sameSite = ''): void;
```

## Delete

Delete the cookie completely.

```javascript
function delete(name, path = '/'): void;
```