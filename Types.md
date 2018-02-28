Types are part of generic system, you may use them to define which methods, fields, type variables that you expect to be present in the input value, and/or to define the hierarchy of expected value.

```
type Sized {
  val size: Int // either a size field, size() method or getSize() method.
}

type SizedSequence<T: Sized> {
    iterator(): Iterator<T>
}

fun printSize<T: Sized>(sized: T) { 
    println(size.size) 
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
