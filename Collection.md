## Nội dung
- [Giới thiệu](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#1-gi%E1%BB%9Bi-thi%E1%BB%87u)
- [Khởi tạo](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#2-kh%E1%BB%9Fi-t%E1%BA%A1o)
- [Phân biệt](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#3-ph%C3%A2n-bi%E1%BB%87t)

## 1. Giới thiệu
Khác với các nhiều ngôn ngữ khác, *Kotlin* phân biệt rõ ràng giữa collection có thể thay đổi giá trị và collection không thể thay đổi giá trị(`list`, `set`, `map`...). Bởi vậy, việc control chính xác lúc nào dùng loại collection thế nào sẽ giúp giảm thiểu bug và việc thiết kế các API được tốt hơn.

Với 2 kiểu collection này, ta cần phân biệt rõ ràng giữa các khái niệm **read only view** của mutable collection và một collection thực sự immutable. Phần này sẽ được nói ở sau

## 2. Khởi tạo
`List<out T>` trong *Kotlin* là một interface cung cấp các thao tác như `size`, `get`.... Cũng như trong *Java*, `List<out T>` kế thừa từ `Collection<T>` và `Iterable<T>`. Đây là immutable collection.

```
  var list: List<Int> = listOf(1, 2, 3, 4, 5) // [1,2,3,4,5]
  var list1: List<Int> = List(5, { index ->
      index + 1
  })  // [2,3,4,5,6]

  list.add(5) //compiler sẽ báo lỗi
  list.clear() // compiler sẽ báo lỗi
```
Vì collection không thể thay đổi, chúng chỉ có thể khởi tạo giá trị lúc khai báo. *Kotlin* cung cấp hàm khởi tạo hoặc chúng ta có thể sử dụng hàm thư viện chuẩn có sẵn `listOf()`, `setOf()` và `mapOf()`. Với `mapOf()`, ta sử dụng cú pháp `mapOf(a to b, c to d)`. Cùng với đó, các hàm `add()`, `clear()` cũng sẽ không có đối với immutable collection.

```
  var list: MutableList<Int> = mutableListOf(1, 2, 3, 4, 5) // [1,2,3,4,5]
  var list1: MutableList<Int> = MutableList(5, { index ->
      index + 1
  })  // [2,3,4,5,6]

  list.add(5) // OK
  list.clear() // OK
```

Với mutable collection, chúng ta có `MutableList<T>`, interface này cung cấp thêm các thao tác như `add`, `clear`...  Việc phân chia cũng tương tự với `Set<out T>/MutableSet<T>` và `Map<K, out V>/MutableMap<K, V>`.

## 3. Phân biệt
Chúng ta cùng xem vd sau:

```
  val numbers: MutableList<Int> = mutableListOf(1, 2, 3)
  val readOnlyView: List<Int> = numbers
  println(numbers)        // prints "[1, 2, 3]"
  numbers.add(4)
  println(readOnlyView)   // prints "[1, 2, 3, 4]"

  readOnlyView.clear()    // -> compiler báo lỗi
  numbers.clear()         // OK
```
`readOnlyView` không thể thay đổi giá trị của list mà chỉ có thể xem được giá trị của list. Giá trị của list thay đổi khi `numbers` thay đổi giá trị bằng cách sử dụng `add` hoặc `clear`. Khi đó, giá trị của `readOnlyView` khi in ra cũng sẽ thay đổi. Điều đó bởi vì cả 2 biến `numbers` và `readOnlyView` đều cùng trỏ vào cùng một list và `readOnlyView` sẽ thay đổi nếu list được trỏ vào thay đổi. Trong trường hợp chỉ có duy nhất 1 tham chiếu tới list, chúng ta có thể coi collection đó hoàn toàn là immutable collection.

Trong trường hợp bạn chỉ muốn thay đổi collection ở bên trong đối tượng mà không muốn bị thay đổi từ bên ngoài:

```
  class Controller {
      private val _items = mutableListOf<String>()
      val items: List<String> get() = _items.toList()
  }
```

Một số extension method quen thuộc

```
  val items = listOf(1, 2, 3, 4)
  items.first() == 1
  items.last() == 4
  items.filter { it % 2 == 0 }   // returns [2, 4]

  val rwList = mutableListOf(1, 2, 3)
  rwList.requireNoNulls()        // returns [1, 2, 3]
  if (rwList.none { it > 6 }) println("No items above 6")  // prints "No items above 6"
  val item = rwList.firstOrNull()
```

Với `map`, ta có thể khởi tạo và truy cập như sau:

```
  val readWriteMap = hashMapOf("foo" to 1, "bar" to 2)
  println(readWriteMap["foo"])  // prints "1"
  val snapshot: Map<String, Int> = HashMap(readWriteMap)
```
