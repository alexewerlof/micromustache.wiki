For the sake of speed and smaller code size, some edge cases are not addressed but you should be aware of:

**A varName cannot include the `']'` character**

For example if you have an object like:

```javascript
const a = {
  ']': 'close'
}
```

`a[']']` will not give `'close'` but rather throws a syntax error complaining that you have a mismatching quotation!

**Variables cannot contain the open or close tags even when properly quoted**

Examples:
- `Hello {{name["{{"]}}!`
- `Hello {{name["}}"]}}!`

**Variable names don't require string delimiters:**

Suppose you have this in Javascript:

```javascript
const a = {
  'foo': 'bar'
}
```

If you want to get the value of the `foo` property, in Javascript you can say `a['foo']`. This works in micromustache too but you can also say `a[foo]` which is not valid Javascript strictly speaking but works without error.

This has a side effect that might be surprising:

```javascript
const foo = 'baz'
const a = {
  foo: 'bar',
  baz: 'qux'
}
console.log(micromustache.render('{{a['foo']}}'))
// 'bar'
console.log(`${a['foo']}`)
// 'bar'
console.log(micromustache.render('{{a[foo]}}`)
// 'bar'
console.log(`${a[foo]}`)
// 'qux'
```

**No support for comments**

Unlike Mustache.js you cannot comment a variable name.
You can of course work around this limitation by using your own resolve function.

**No escape sequence**

The templates cannot currently contain `{{` and there's no way to escape it. One workaround is to literally pass `'{{'` as a value for a variable. Another workaround is to explicitly set the `tags` option to something other than `['{{', '}}']`, for example `['<', '>']`. 

**No nested variables**

Currently there is no way to use a nested variable name:

```javascript
const scope = {
  a: ['Java', 'Python', 'Ruby'],
  b: 1
}

micromustache.render(`My favorite language is not {{a[b]}}`)
// 'foo'
```

Will not give `'Python'` because `a[b]` is treated as `a['b']` or `a.b`. In other words instead of `scope.a[scope.b]` it gives the value of `scope.a.b`.