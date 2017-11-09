Firefly have a "hybrid" type system, you can have both dynamic and static types, compiler sometimes can "improve" dynamic code compiling it to static.

Example:

```firefly
fun parseInput(input) {
  for(c : input.chars) {
    if (c == '-')
      parseOption(for.next())
  }
}

fun parseOption(option) {
  if (option == 'd')
    this.debug = true
}
```

The compiler can infer that `input` is a sequence of characters because we invoked `chars`, and infer that `option` is a character because we compared it to character `d`, so this code above will be compiled as:

```firefly
fun parseInput(input: CharSequence) {
  for(c : input.chars) {
    if (c == '-')
      parseOption(for.next())
  }
}

fun parseOption(option: Char) {
  if (option == 'd')
    this.debug = true
}
```

**Like the loop? read about loops [here](https://github.com/FireflyLang/Firefly/wiki/Loops).**

# Dynamic type

**TODO**