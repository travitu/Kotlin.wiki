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

## Nullableへのアクセス方法
Nullable typeの変数や定数にアクセスして値を利用する方法は４つ
* nullチェック
* Safe Call演算子
* Elvis演算子
* !!演算子

### nullチェック
条件式でnullチェックしてから使用
```Kotlin
var b: String? = "abc"
val length: if (b != null) b.length else -1
println(length) // 3
```
コンパイラがnullチェックの情報を追跡するため、if内でlengthメソッドの呼び出しが許可される

```Kotlin
val b: String? = "abc"
if (b != null && b.length > 0) {
   print("String of length ${b.length}")
} else {
   print("Empty string")
}
```
この方法は、nullチェックの後でnullに変わるかもしれないので、bが`immutable`なところでのみ利用可能。

### Safe Call演算子
#### ?.演算子を使用
```Kotlin
var a: String? = "abc"
println(a?.length)  // 3

var b: String? = null
println(b?.length)  // null
```
?とドットの記号を使った演算子。Swiftのオプショナルチェインと同じ感覚で使える。

```Kotlin
bob.?department?head?name
```
このようなチェーン呼び出しは、いずれかのプロパティがnullであればnullを返す。

#### ?.演算子 + let を使用
```Kotlin
val listWithNulls: List<String?> = ListOf("A", null)
for (item in listWithNulls) {
    item?.let {println(it)}  // prints A and ignnores null
}
```
値がnullではないときだけ、何かを処理したい場合

### Elvis演算子
#### ?:演算子を使用
aがnullでない場合はそれを使用し、aがnullの場合は値bを使用するということが出来る
```Kotlin
var s: String? = "abc"
val result = a?.length ?: 1
println(result)  // 3

a = null
val result2 = a?.length ?: 1
println(result2)  // 1
```
?とコロンの記号を使った演算子。Swiftの??演算子を使ったアンラップと同じ感覚で使える。
```Kotlin
fun foo(node: Node): String? {
    val parent = node.getParent() ?: return null
    val name = node.getName() ?: throw IllegalArgumentException("name expected")
}
```
?:の右辺でreturn式やthrowを投げることもできる

### !!演算子
!!演算子を使用
```
var a: String? = "abc"
val result1 = a!!.length
println(result1)  // 3

a = null
val result2 = a!!.length
println(resutl2)  // NullPointerException
```
## NUllableを利用すべきとき
すべてNullableで宣言すれば安全だが、無駄なnullチェックで冗長になるため、基本的に値の不在が想定される場合に利用する。  
例：サーバーからのJSONレスポンスからHumanインスタンスを生成する。idとnameの値は必須。emailはオプションとする。
#### すべてのフィールドをNullableで宣言した例
```Kotlin
data class Human(
    val id: Int?
    val name: String?
    val email: String?
)

val human = Human(91, "Taro", "taro@hoge.com")
if (human.id != null &&) {
   println("The humam's id : ${human.id}, name_length: ${human.name.length}")
} else {
   println("invalid json")
}
```Kotlin
#### 使用通りにプロパティを宣言した改善例
```Kotlin
data class Human(
    val id: Int,
    val name: String,
    val email: String?
)

val human = Human(91, "Taro", "taro@hoge.com")
println("The humam's id : ${human.id}, name_length: ${human.name.length}")

human.email?.let {
   println("email_length: ${human.email.length}")
}
```

## lateinit修飾子
初期化の時だけ値が決まっておらず、値を利用する時は必ずnullではない場合
```Kotlin
private lateinit var textView: TextView

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstance)
    setContentView(R.layout.activity_main)
    textView = findViewById(R.id.textView) as TextView
}
```
nullチェック不要で、Swiftの`暗黙的アンラップ`のように使える。