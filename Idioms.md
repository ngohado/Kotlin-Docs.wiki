## Nội dung
- [Tạo một POJO object](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#t%E1%BA%A1o-m%E1%BB%99t-pojo-object)
- [Giá trị mặc định tham số của function](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#gi%C3%A1-tr%E1%BB%8B-m%E1%BA%B7c-%C4%91%E1%BB%8Bnh-tham-s%E1%BB%91-c%E1%BB%A7a-function)
- [Lọc một list](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#l%E1%BB%8Dc-m%E1%BB%99t-list)
- [Single template](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#string-template)
- [Kiểm tra kiểu](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#ki%E1%BB%83m-tra-ki%E1%BB%83u)
- [Duyệt một map/list theo cặp](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#duy%E1%BB%87t-m%E1%BB%99t-maplist-theo-c%E1%BA%B7p)
- [Sử dụng ranges](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#s%E1%BB%AD-d%E1%BB%A5ng-ranges)
- [List/Map chỉ đọc](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#listmap-ch%E1%BB%89-%C4%91%E1%BB%8Dc)
- [Khởi tạo Lazy](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#kh%E1%BB%9Fi-t%E1%BA%A1o-lazy)
- [Extension function](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#extension-function)
- [Tạo một singleton](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#t%E1%BA%A1o-m%E1%BB%99t-singleton)
- [Kiểm tra null](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#ki%E1%BB%83m-tra-null)
- [Chạy một câu lệnh nếu null hoặc không null](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#ch%E1%BA%A1y-m%E1%BB%99t-c%C3%A2u-l%E1%BB%87nh-n%E1%BA%BFu-null-ho%E1%BA%B7c-kh%C3%B4ng-null)
- [Gán giá trị cho một biến nếu null hoặc không null](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#g%C3%A1n-gi%C3%A1-tr%E1%BB%8B-cho-m%E1%BB%99t-bi%E1%BA%BFn-n%E1%BA%BFu-null-ho%E1%BA%B7c-kh%C3%B4ng-null)
- [Sử dụng when để return](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#s%E1%BB%AD-d%E1%BB%A5ng-when-%C4%91%E1%BB%83-return)
- [Biểu thức try/catch](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#bi%E1%BB%83u-th%E1%BB%A9c-trycatch)
- [Biểu thức if](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#bi%E1%BB%83u-th%E1%BB%A9c-if)
- [Single-expression functions](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#single-expression-functions)
- [Gọi nhiều method trên cùng một instance object](https://github.com/ngohado/Kotlin-Docs/wiki/Idioms#g%E1%BB%8Di-nhi%E1%BB%81u-method-tr%C3%AAn-c%C3%B9ng-m%E1%BB%99t-instance-object)


### Tạo một POJO object

```
  data class Customer(val name: String, val email: String)
```

Tạo một lớp `Customer` cùng với các function sau:
- getter, setter cho các property
- `equals()`
- `hashCode()`
- `toString()`
- `copy()`
- `componentN()` cho các `property`

xem thêm [Data class](https://kotlinlang.org/docs/reference/data-classes.html)

### Giá trị mặc định tham số của function

```
fun foo(a: Int = 0, b: String = "") { ... }
```

xem thêm [Giá trị mặc định cho parameter](https://github.com/ngohado/Kotlin-Docs/wiki/Function#3gi%C3%A1-tr%E1%BB%8B-m%E1%BA%B7c-%C4%91%E1%BB%8Bnh-cho-parameter)

### Lọc một list

```
  val positives = list.filter { x -> x > 0 }
```

hoặc

```
  val positives = list.filter { it > 0 }
```

### String template

```
  val name: String = "tu"
  println("Name $name")
```

xem thêm [String](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#d-string)

### Kiểm tra kiểu

```
  when (x) {
      is Foo -> ...
      is Bar -> ...
      else   -> ...
  }
```

### Duyệt một map/list theo cặp

```
  for ((k, v) in map) {
      println("$k -> $v")
  }  
```

`k`, `v` có thể gọi ở trong vòng lặp

### Sử dụng ranges

```
  for (i in 1..100) { ... }  //khoảng đóng, i chạy từ 1 đến 100
  for (i in 1 until 100) { ... } // khoảng mở một nửa i chạy từ 1 đến 99
  for (x in 2..10 step 2) { ... }
  for (x in 10 downTo 1) { ... }
  if (x in 1..10) { ... }
```

### List/Map chỉ đọc

```
val list = listOf("a", "b", "c")

val map = mapOf("a" to 1, "b" to 2, "c" to 3)
```
xem thêm [Collection](https://github.com/ngohado/Kotlin-Docs/wiki/Collection)
### Khởi tạo lazy

```
val p: String by lazy {
    // compute the string
}
```

### Extension function

```
  fun String.spaceToCamelCase() { ... }

  "Convert this to camelcase".spaceToCamelCase()
```
xem thêm [extension function](https://github.com/ngohado/Kotlin-Docs/wiki/Function#5extension-functions)

### Tạo một singleton

```
  object Resource {
      val name = "Name"
  }
```

### Kiểm tra null

```
  // if not null
  val files = File("Test").listFiles()
  println(files?.size)

  // if not null and else
  val files = File("Test").listFiles()
  println(files?.size ?: "empty
```

xem thêm [Null safety](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#3-null-safety)

### Chạy một câu lệnh nếu null hoặc không null

```
  //if null
  val data = ...
  val email = data["email"] ?: throw IllegalStateException("Email is missing!")

  //if not null
  val data = ...
  data?.let {
      ... // execute this block if not null
  }
```
xem thêm [Null safety](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#3-null-safety)

### Gán giá trị cho một biến nếu null hoặc không null

```
val data = ...

val mapped = data?.let { transformData(it) } ?: defaultValueIfDataIsNull
```

### Sử dụng when để return

```
fun transform(color: String): Int {
    return when (color) {
        "Red" -> 0
        "Green" -> 1
        "Blue" -> 2
        else -> throw IllegalArgumentException("Invalid color param value")
    }
}
```
xem thêm [Cấu trúc điều khiển when](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#b-c%E1%BA%A5u-tr%C3%BAc-when)

### Biểu thức try/catch

```
fun test() {
    val result = try {
        count()
    } catch (e: ArithmeticException) {
        throw IllegalStateException(e)
    }

    // Working with result
}
```

### Biểu thức if

```
fun foo(param: Int) {
    val result = if (param == 1) {
        "one"
    } else if (param == 2) {
        "two"
    } else {
        "three"
    }
}
```
xem thêm [Cấu trúc điều khiển if](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#a-c%E1%BA%A5u-tr%C3%BAc-if)

### Single-expression functions

```
fun theAnswer() = 42
```

tương đương với
```
fun theAnswer(): Int {
    return 42
}
```

Sử dụng cùng với `when`:
```
fun transform(color: String): Int = when (color) {
    "Red" -> 0
    "Green" -> 1
    "Blue" -> 2
    else -> throw IllegalArgumentException("Invalid color param value")
}
```

### Gọi nhiều method trên cùng một instance object

```
class Turtle {
    fun penDown()
    fun penUp()
    fun turn(degrees: Double)
    fun forward(pixels: Double)
}

val myTurtle = Turtle()
with(myTurtle) { //draw a 100 pix square
    penDown()
    for(i in 1..4) {
        forward(100.0)
        turn(90.0)
    }
    penUp()
}
```
