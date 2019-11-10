**Q. How can I have loops?**

Unlike MustacheJS or Handlebars, micromustache does not have a custom syntax for loops. Instead it encourages you to use JavaScript for that (pretty much how JSX avoids custom template syntax and encourages using `.map()`).

For example if you have an array of objects:

```javascript
const { render } = require('micromustache')

const people = [
  { name: 'Alex', age: 37 },
  { name: 'Oskar', age: 35 },
  { name: 'Anna', age: 43 }
]

console.log(render(`There are ${people.length} people:\n${peopleBrief}`, {
  people,
  peopleBrief: people.map(p => render(`${name}, ${age} years old`, p)).join('\n')
}))
```

**Q. How do you treat resolver functions?**

The `renderFn()` and `renderFnAsync()` get a function as their second parameter and run them for every variable name in the template. The function gets the variable name and the scope as arguments and is supposed to return the resolved value ready to be injected into the template string. If your function throws, `renderFn()/renderFnAsync()` throw as well.

**Q. Do you support multiple scopes and lookup fall back mechanisms?**

This can easily be done using JavaScript object-spread operator as seen in one of the [examples](./examples).