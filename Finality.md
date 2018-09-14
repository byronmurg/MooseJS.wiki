Finality is used by MooseJS to declare that a class cannot be further extended and that input structures are not to contain additional keys.

Under normal conditions, as with all javascript objects, additional keys can be added to an object.

Consider the following

```js
class Foo extends MooseJS.defineClass({
    has: {
        name:{ is:"ro", isa:String, required:true },
    }
}){}

const bar = new Foo({ name:"bar" }) // Okay
bar.baz = "Extra property" // Also okay. But no type checking!
// -- or -- //
const bar = new Foo({ name:"bar", baz:"Extra property" }) // property not set but no error either.

```
One way around this would be to use Object.freeze on the object. However this would stop us from modifying the existing read-write properties.

Ergo the concept of finality was added to MooseJS.

```js
class Foo extends MooseJS.defineClass({
    final: true,
    has: {
        name:{ is:"ro", isa:String, required:true },
    }
}){}

const bar = new Foo({ name:"bar" }) // Okay
bar.baz = "Extra property" // Err. Unknown property.
// -- or -- //
const bar = new Foo({ name:"bar", baz:"Extra property" }) // Err. Unknown property!
```

Finality is also particularly useful when parsing from JSON etc. to ensure that one doesn't misspell a key or misunderstood the config format.

```js
const bar = new Foo(JSON.parse('{ "name":"bar", "baz":"important stuff!" }')) // Err. Unknown paramater.
```

### But why isn't this default?

For the same reason that it was called "final" and not strict or something; because it can mess with inherited and inheriting classes. Often you will inherit a class, be it a MooseJS class or otherwise, which required it's own section of the input data.

Thus the option final was added to denote that the class would not be further inherited and therefore not contain additional keys in it's input data.