MooseJS classes are named by the class name accessible via object.constructor.name . However in certain circumstances this is not possible. For such instances the 'name' parameter is available.

```js
// No class name would be defined as we are setting to an object parameter.
o.bunny = class extends MooseJS.defineClass({
	name: "Bunny", // Setting the name allows for a fallback
	has: {
		teeth: { is:"ro", isa:String },
	}
})
{};

const mable = new o.bunny();
mable.teeth = 'huge'; // Property "teeth\" of "Bunny" is read only
```