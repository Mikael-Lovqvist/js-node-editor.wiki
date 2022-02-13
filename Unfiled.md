# Unfiled notes

## Rough Journal

This project aims to be a graphical node editor, for defining data flows or even electrical networks (yes, it shall support hypergraphs).
I started with some helpers to define UI elements. The idea is to use a calling convention where your arguments are processed from left to right and if they are instances of specific objects you do specific things with those objects.
To facilitate this I made a function that you give the arguments object and then the remaining arguments are base types.
This is probably sounding a bit messy so here is an example of a function call you may be doing.
Assumption here is that `Volvo` and `Saab` are both extensions of `Vehicle` and `Flowerpot` is an extension of `HouseholdItem`.

```es6
some_function(new Volvo(), new Saab(), {item: 123}, new Flowerpot());
```

The first thing `some_function` would do (assuming it supports `Vehicle`s and `HouseholdItem`s:

```es6
const args = arguments_to_bins_and_settings(arguments, Vehicle, HouseholdItem);
```

Which will result in args containing a `Map` with 3 keys: `Vehicle`, `HouseholdItem` and a `Datum` called `SETTINGS`.
The two first ones will contain `Array`s of the corresponding derived instances and the last one will contain a `Map` that represents the merge of all `Object`s or foreign objects that were passed into the `arguments` parameter.
I may add some strictness and also feature automatic unpacking of `Arrays` here later on.
The main idea is to define a versatile calling convention that is easy and not too costly to reuse throughout the application.
The main drawback is that as far as I know you can't define variable amount of arguments like in python. In python you can do:

```python3
def some_function(pos1, remaining_pos*, named_arg, **remaining_named_args):
   pass
```

Which is great for when someone looks up the function instead of like it is now since I use the magical `arguments` object:

```es6
function arguments_to_bins_and_settings() {
   /* ... */
}
```
