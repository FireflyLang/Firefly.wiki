Loops are very simple, but have some interesing tricks that can be used on them, in case of `Iterable` and `Iterator`, we can forward inside foreach loops.

# Next element please

A good name for a feature, this allows the forward inside foreach loops, but only for `Array`, `Iterable` and `Iterator`:

```firefly
fun getOptions(input: String): List<String> {
  val list = MutableList.new()

  for(c : input.chars) {
    if (c == '-')
      list.add(for.next()) // Next element please
  }
}
```

Calling `for.next()` returns the next element of `Iterator` that foreach is exploring, but it also jumps the element, meaning that the foreach will not loop on it. `for.next()` is the same as calling `Iterator.next()`.

But this is not perfect, imagine if I call `getOptions` with `options -`, an error will be throw, so, to fix that, we will change the code to:

```firefly
fun getOptions(input: String): List<String> {
  val list = MutableList.new()

  for(c : input.chars) {
    if (c == '-')
      if (for.next()) { list.add(_) }
  }
}
```

Wow, what the **** is that? In this case, is a sugar syntax to `if (for.hasNext()) { list.add(for.next()) }`, but, in Firefly, you can test optional values in if expressions, returning `true` if value is present, or `false` if not, and then, assigning a variable to value. See more [here](https://github.com/FireflyLang/Firefly/wiki/Optional)

You can do this way too:

```firefly
fun getOptions(input: String): List<String> {
  val list = MutableList.new()

  for(c : input.chars) {
    if (c == '-')
      for.next() ? { list.add(_) }
  }
}
```