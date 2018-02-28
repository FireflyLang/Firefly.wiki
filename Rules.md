Rules determines whether a value is valid or not, example:

```
// Okay, I know, 0 is neither positive nor negative
// A better name would be ZeroOrPositive
// But this is only an example
rule Positive<T: Number> { T >= 0 }

interface List<T> {
    fun get(index: Int): Option<T> where index: Positive
}
```

Compiler will ensure that `get(int)` will never be called with a negative number, also if the value is neither implicitly nor explicitly checked against a rule, an explicit check must be made. Examples:

Valid:
```firefly
fun main(args) {
    val myList: List<String> = ...
    myList.get(0) // Ok
}
```

Invalid:
```firefly
fun main(args) {
    val myList: List<String> = ...
    myList.get(-1) // Error: Value `-1` of type `Int` does not follow `Positive` rule.
}
```

"Implicit":
```firefly
fun getIndex(): Int where return: Positive { 0 }

fun main(args) {
    val myList: List<String> = ...
    myList.get(getIndex()) // Works because getIndex specified that return value follows the 'Positive' rule.
}
```

"Explicit":
```firefly
fun getIndex(): Int { -1 }

fun main(args) {
    val myList: List<String> = ...
    val index = getIndex()

    if (index is Positive)
        myList.get(index) // Ok
}
```

Or

```firefly
fun getIndex(): Int { -1 }

fun main(args) {
    val myList: List<String> = ...
    
    getIndex()? Positive {
      myList.get(_)
    }

}
```

But the following code does not work:

```firefly
fun getIndex(): Int { -1 }

fun main(args) {
    val myList: List<String> = ...
    
    myList.get(getIndex()) // Value of `getIndex()` was not checked against `Positive` rule, which is required by `List.get(int)` function.

}
```
