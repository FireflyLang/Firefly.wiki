FireflyLang compiler is very restrictive, this means that unless you check something against a `Rule` for example, you could not tell the compiler in some other way that the value matches the `Rule` conditions, example:

```firefly
fun main() {
  val numbers = seq(5, 7, 9)
  numbers[0] // Works because compiler could ensure that 0 follows the InRange(0, 3) rule.
  val numbers2: Seq<Int, *> = seq(5, 7, 9)
  numbers2[1] // Does not work because there is not explicit size and compiler could not ensure that numbers2 has an element at index 1. 
}
```

In these scenarios, a human could easily identify that `1` does not exceeds `numbers2` size, but compiler couldn't and there is not way to bypass this check. A simple way to workaround that is to use option operator (`?`), this will generate a Rule check and give you a `Result<T, RuleNotSatisfied>` object to work with.

**TODO**