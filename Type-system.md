Firefly have a hybrid type system, also the language have implicit types.

Implict type example:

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

The compiler will infer `CharSequence` type to `input` argument and infer `Char` to `option` argument. The code above is equal to:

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