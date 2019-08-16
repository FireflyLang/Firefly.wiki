Types are part of generic system, you may use them to define which methods, fields, type variables you expect to be present in the input value, and/or to define the hierarchy of expected value.

```
type Sized {
  val size: Int // either a size field, size() method or getSize() method.
}

type SizedSequence<T: Sized> {
    iterator(): Iterator<T>
}

fun printSize<T: Sized>(sized: T) { 
    println(sized.size) 
}

fun printSizedElements<T: SizedSequence>(seq: T) { 
    seq.forEach { 
        printSize(_) // _: Sized 
    } 
}
```

```
class MyList<E> {
  ...
  val size: Int
  ...
}

printSize(myList)
```

As Type:

```
val string = "well"
val sizedString = string as Sized { size = _.length() }

printSize(sizedString)
```

### Any could not be of type X

You could not use `Any` type as subject of a `type` checking, example:

```firefly
fun serialize(type: Any): Json {
  if (type is Sized) { // error: Any object could not be determined if is a `Sized` object.
    return Json { "size": type.size }
  } else {
    return Json {}
  }
}
```

#### Why this happens?

Firefly compiler does not permit a check against an object of `Any` type because it is too less restrictive, it is almost like using a dynamic typing system. If you need a dynamic check you should use a dynamic type, like:


```firefly
fun serialize(type: dynamic) Json {
  if (type is Sized) {
    return Json { "size": type.size }
  } else {
    return Json {}
  }
}
```

### More restrictive is better
Firefly compiler could optimize restrictive cases (and it means, faster resulting performance). Example:

```firefly
class Car {
  fun move...
  fun remainingFuel...
  fun health...
}

class Bus {
  fun move...
  fun remainingFuel...
  fun health...
}

type Movable {
  fun move(distance: Double): MoveResult where distance: Positive
}

type Motorized {
  fun remainingFuel(): Double where return: Positive
  fun health(): Double where return: InRange(0.0, 100.0)
}

fun move(object: Car|Bus|Movable) {
  object.move(5.5)
}

fun health(object: Motorized): Double {
  object.health()
}
```

In the first case, Firefly could create specialized versions of `move` which will be faster than using only `Movable` object, because that implies in type resolution during runtime and method checking.

In the second case, Firefly will only create specialized versions of `move` if types is used within same project (because firefly could analyze usages before compiling the code).

### Single function types are functions
**TODO**