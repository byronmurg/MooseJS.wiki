# Defining classes

Lets start by defining a class. MooseJS classes work in exactly the same way as classes defined in the 'native' JavaScript way.

```js

const Foo = MooseJS.defineClass({
    // "inherits" sets the parent class.
	inherits: Bar,

    // "final" Ensures that no extra properies are set.
    // see Finality
	final: true,

    // The "has" object defines properties.
	has: {
		baz: {
			// "is" sets the access type. Can be either "ro" or "rw"
            // for read-only or read-write.
			is: "ro",

            // "isa" sets the type of the property. The set value
            // must either be an 'instanceof' this type or be
            // copy-constructable, with the exception of some in-built
            // types. See 'casting'.
            isa: String,

            // "required" declares that the property must be set at
            // all times. The value may not be either deleted or set
            // to "undefined" or "null".
            required: true,

            // "default" set the value in initialization if none
            // other is set. The default must pass the type check and
            // any trigger checks.
            default: "baz",

            // "trigger" is a function reference which will be called
            // whenever the property is set. If the trigger throws an
            // exception, the value will be reverted to it's former
            // state. At initialization the trigger is called after
            // all other properies have been set.
            trigger: (object, newValue, oldValue, propName)
                   => console.log(`baz changed to ${newValue}`),

            // "enumerable" sets whether or not the property is
            // included in for loops and serialization functions.
            // This is typically used for 'parent' properties which
            // would othersize cause circular references.
            enumerable: true,
		},
	},
})

```

Note that MooseJS has no construct for setting methods or a
constructor. Thus I would typically recommend that classes are
defined like so:

```js

class Foo extends MooseJS.defineClass({
	// options...
})
{
	constructor(initData){
        super(initData);
    }

    // member functions...
};

```
