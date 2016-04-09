This the documentation of v3.x, see the [README](https://github.com/Zhouzi/linkhunter/blob/master/README.md) for the latest version's api.

---

### `.looksLikeALink(string, includeEmail)`

Return whether or not a string looks like a link.

1. **string** (type: `string`) - The string to test.
2. **includeEmail** (type: `boolean`, default: `false`) - If true, consider that emails looks like links too.

@return boolean

```javascript
linkhunter.looksLikeALink('site.com');
// -> true

linkhunter.looksLikeALink('http://site.com');
// -> true

linkhunter.looksLikeALink('email@domain.com');
// -> false

linkhunter.looksLikeALink('email@domain.com', true);
// -> true

linkhunter.looksLikeALink('Whatever!');
// -> false
```

---

### `.looksLikeAnEmail(string)`

Return whether or not a string looks like an email. Note: according to the specs, `email@domain` is a valid email address. However, such emails are considered invalid by LinkHunter.

1. **string** (type: `string`) - The string to test.

@return boolean

```javascript
linkhunter.looksLikeAnEmail('email@domain.com');
// -> true

linkhunter.looksLikeAnEmail('http://site.com');
// -> false
```

---

### `.getLinks(string, includeEmail)`

Extract links from a string.

1. **string** (type: `string`) - The string to get links from.
2. **includeEmail** (type: `boolean`, default: `false`) - If true, get emails as well.

@return array

```javascript
linkhunter.getLinks('Have a look at site.com!');
// -> ['site.com']

linkhunter.getLinks('Say hello at email@domain.com!');
// -> []

linkhunter.getLinks('Say hello at email@domain.com!', true);
// -> ['email@domain.com']
```

---

### `.replaceLinks(string, callback, context)`

Call `callback` for each links found in `string`. The `callback` receives only one argument: the matched link. Its return value must be a string that will be used to replace the link from `string`.

1. **string** (type: `string`) - The string where to find and replace links using callback.
2. **callback** (type: `function`) - Called for each links, receives the matched link as first and only argument. Must return the replacement value.
3. **context** (type: `object`, default: `this`) - Set callback's context.

@return string

```javascript
linkhunter.replaceLinks('Have a look at http://site.com/sub/path/to/article-title', function (link) {
    return 'REPLACEMENT';
});
// -> 'Have a look at REPLACEMENT'

linkhunter.replaceLinks('Have a look at http://site.com/sub/path/to/article-title', function (link) {
    return linkhunter.beautify(link);
});
// -> 'Have a look at site.com/.../article-title'
```

---

### `.linky(string, options)`

Search links in `string` and replace them by html anchor tags. Note: this method actually uses `.replaceLinks`.

1. **string** (type: `string`) - Where to search and replace links.
2. **options** (type: `object`, default: see below)
    * **ignoreEmail** (type: `boolean`, default: `false`) - If false, replace emails by `<a href="mailto:{email}">{email}</a>`.
    * **target** (type: `string`, default: `null`) - If not null, adds a `target` attribute with the given value.
    * **protocol** (type: `string`, default: `"http://"`) - The protocol to prepend when needed.
    * **displayValue** (type: `object`, default: see below) - Alters the link's display value.

|name|default|description|
|----|-------|-----------|
|cleanUp (boolean)|`false`|If true, calls `.cleanUp()` on the link's display value.|
|beautify (boolean)|`false`|If true, calls `.beautify()` on the link's display value.|
|shorten (number)|`false`|If not false, calls `.shorten(number)` on the link's display value.|

@return string

```javascript
linkhunter.linky('Have a look at twitter.com and say hello at email@domain.com!', { ignoreEmail: false, targetBlank: false, protocol: 'http://' });
// -> "Have a look at <a href="http://twitter.com">twitter.com</a> and say hello at <a href="mailto:email@domain.com">email@domain.com</a>!"

linkhunter.linky('Have a look at http://site.com/sub/path/to/article-title', { displayValue: { beautify: true } });
// -> "Have a look at <a href="http://site.com/sub/path/to/article-title">site.com/.../article-title</a>"

linkhunter.linky('Have a look at http://site.com/sub/path/to/article-title', { displayValue: { shorten: 15 } });
// -> "Have a look at <a href="http://site.com/sub/path/to/article-title">http://site....</a>"

linkhunter.linky('Have a look at http://site.com/sub/path/to/article-title', { displayValue: { cleanUp: true, shorten: 15 } });
// -> "Have a look at <a href="http://site.com/sub/path/to/article-title">site.com/sub...</a>"
```

---

### `.hasProtocol(link)`

Return whether or not a link has a protocol.

1. **link** (type: `string`) - The link to test.

```javascript
linkhunter.hasProtocol('site.com');
// -> false

linkhunter.hasProtocol('http://site.com');
// -> true

linkhunter.hasProtocol('https://site.com');
// -> true
```

---

### `.withProtocol(link, protocol)`

Add the given protocol **if needed**. Emails' protocol is considered to be `mailto:` and is not configurable.

1. **link** (type: `string`) - The link to add a protocol to.
2. **protocol** (type: `string`, default: `'http://'`) - The protocol to prepend when needed.

@return string

```javascript
linkhunter.withProtocol('site.com');
// -> "http://site.com"

linkhunter.withProtocol('site.com', 'https://');
// -> "https://site.com"

linkhunter.withProtocol('http://site.com', 'http://');
// -> "http://site.com"

linkhunter.withProtocol('http://site.com', 'https://');
// -> "http://site.com"

linkhunter.withProtocol('email@domain.com');
// -> "mailto:email@domain.com"

linkhunter.withProtocol('email@domain.com', 'https://');
// -> "mailto:email@domain.com"
```

---

### `.cleanUp(link, removeQueryParams)`

Remove the protocol and trailing `/` or `/#` (not `/#hash`).

1. **link** (type: `string`) - The link to clean up.
2. **removeQueryParams** (type: `boolean`, default: `false`) - If true, removes query parameters.

@return string

```javascript
linkhunter.cleanUp('http://site.com/#');
// -> "site.com"

linkhunter.cleanUp('http://site.com?some=params');
// -> "site.com?some=params"

linkhunter.cleanUp('http://site.com?some=params', true);
// -> "site.com"
```

---

### `.shorten(link, maxLength)`

Basically substr the link.

1. **link** (type: `string`) - The link to shorten.
2. **maxLength** (type: `integer`) - The maximum length of the string to return.

@return string

```javascript
linkhunter.shorten('http://site.com/some/sub/path', 20);
// -> "http://site.com/s..."

linkhunter.shorten('email@domain.com', 12);
// -> "email@dom..."

linkhunter.shorten('http://site.com/some/sub/path', 99);
// -> "http://site.com/some/sub/path"
```

---

### `.beautify(link, removeQueryParams)`

Clean up a link and keep the last part of the url which often contains a clearer reference to the page's content.

1. **link** (type: `string`) - The link to beautify.
2. **removeQueryParams** (type: `boolean`, default: `true`) - If true, removes query parameters.

```javascript
linkhunter.beautify('http://site.com/path/to/article-title?utf8&tracker=data');
// -> "site.com/.../article-title"

linkhunter.beautify('http://site.com/path/to/article-title?utf8&tracker=data', false);
// -> "site.com/.../article-title?utf8&tracker=data"
```