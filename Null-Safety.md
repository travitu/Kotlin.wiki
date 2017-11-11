* **Nullable type** は値が存在しない可能性のある型
* **Non-Null type** は値が必ず存在する型

https://kotlinlang.org/docs/reference/null-safety.html


## Nullable type
nullを許容する型
```Kotlin
val a: String? = null  // OK
var b: String? = "abc"
b = null  // OK
var c = b.length  // error
```

## Non-Null type
nullを許容しない型
```Kotlin
val a: String = null  // error
var b: String = "abc"
b = null  // error
var c = b.length  // OK
```


