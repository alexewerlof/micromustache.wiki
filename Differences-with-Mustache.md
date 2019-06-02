Micromustache achieves its faster speed and smaller size by dropping the following features from [MustacheJS](https://github.com/janl/mustache.js):

* Array iterations: `{{# ...}}` (you can still pass the result in a variable)
* Partials: `{{> ...}}`
* Inverted selection: `{{^ ...}}`
* Comments: `{{! ...}}`
* HTML sanitization: `{{{ propertyName }}}`

Mustache allows variables with empty names. All of these are valid in Mustache:

* `{{}}`
* `{{ }}`
* `{{   }}`

However Mustache accepts some other invalid parameters.
For example:

```javascript
mustache.render('{{a{{b}}', {
  a: 'foo',
  b: 'bar'
  'a{{b': 'wat?',
}) // gives "wat?"
```