## Nội dung
- [Giới thiệu](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#1-gi%E1%BB%9Bi-thi%E1%BB%87u)
- [Khởi tạo](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#2-kh%E1%BB%9Fi-t%E1%BA%A1o)
- [Phân biệt](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#3-ph%C3%A2n-bi%E1%BB%87t)
- [Một số hàm phổ biến](https://github.com/ngohado/Kotlin-Docs/wiki/Collection#m%E1%BB%99t-s%E1%BB%91-h%C3%A0m-ph%E1%BB%95-bi%E1%BA%BFn)

## Giới thiệu
Khác với các nhiều ngôn ngữ khác, *Kotlin* phân biệt rõ ràng giữa collection có thể thay đổi giá trị và collection không thể thay đổi giá trị(`list`, `set`, `map`...). Bởi vậy, việc control chính xác lúc nào dùng loại collection thế nào sẽ giúp giảm thiểu bug và việc thiết kế các API được tốt hơn.

*Kotlin* cung cấp cho chúng ta một tập các native interface để làm việc với collection:
- **Iterable**: Lớp cha. Bất kỳ class nào kế thừa từ interface này đại diện cho một chuỗi các phần tử mà chúng ta có thể duyệt qua
- **MutableIterable**: `Iterable` hỗ trợ việc xóa các phần tử trong khi đanh duyệt
- **Collection**: Class đại diện cho một tập các phần tử. Chúng ta có thể truy cập đến các hàm mà trả về size của collection, kiểm tra collection có rỗng hay không,... Tất cả các method cho loại này chỉ là lấy dữ liệu, bởi vì collection là immutable.
- **MutableCollection**: `Collection` hỗ trợ việc thêm hoặc xóa các phần tử: các hàm `add`, `remove`, `clear`...
- **List**: Collection có lẽ là được dùng nhiều nhất. Nó đại diện cho một tập các phần tử có thứ tự. Bởi vì có thứ tự, ta có thể truy cập các phần tử thông qua chỉ số
- **MutableList**: `List` hỗ trợ việc thêm hoặc xóa các phần tử
- **Set**: một tập các phần tử không có thứ tự và không hỗ trợ lưu các phần tử trùng
- **MutableSet**: `Set` hỗ trợ việc thêm và xóa các phần tử
- **Map**: một tập các cặp key - value với key trong map là duy nhất
- **MutableMap**: `Map` hỗ trợ việc thêm và xóa các phần tử

Với 2 kiểu collection này, ta cần phân biệt rõ ràng giữa các khái niệm **read only view** của mutable collection và một collection thực sự immutable. Phần này sẽ được nói ở sau

## Khởi tạo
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

## Phân biệt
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

## Một số hàm phổ biến
Đây là các hàm nằm trong thư viện chuẩn được *Kotlin* cung cấp với nhiều loại collection khác nhau
### Các hàm làm việc với tổng thể
#### any
Trả về `true` nếu có ít nhất 1 phần tử thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 5, 7)
  list.any { it == 3 } // true
```

#### all
Trả về `true` nếu tất cả các phần tử thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 9)
  list.all { it % 3 == 0 } //true
```

#### count
Trả về số phần tử thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 5, 9)
  list.count { it % 3 == 0 } // 2
```

#### fold

Tổng của các giá trị bắt đầu từ giá trị khởi tạo và áp dụng việc tính toán ở hàm được đưa vào với các phần tử từ đầu đến cuối collection.

```
  var list = mutableListOf(3, 5, 6)
  val result = list.fold(0, { total: Int, i: Int ->
      total + i
  })
  print(result) // 14
```
Như ở ví dụ trên: `0` là giá trị khởi tạo, `total` là tổng của quá trình, `i` là giá trị của từng phần tử, lần lượt là `3`, `5`, `6`

#### foldRight
Tương tự như `fold` nhưng duyệt theo thứ tự từ cuối trở về đầu

```
  var list = mutableListOf(3, 5, 6)
  val result = list.foldRight(0, { total: Int, i: Int ->
      total + i
  })
  print(result) // 14
```
Giá trị lần lượt của `i` bây giờ là: `6`, `5`, `3`

#### forEach
Thực hiện hàm được truyền vào với mỗi phần tử trong collection:

```
  var list = mutableListOf(3, 5, 6)
  list.forEach {
      println(it)
  }
```

#### forEachIndexed
Tương tự như `forEach`, tuy nhiên có thêm chỉ số của các phần tử:

```
  var list = mutableListOf(3, 5, 6)
  list.forEachIndexed {index: Int, value: Int ->  
      println("position $index: $value")
  }
```

#### max
Trả về phần tử lớn nhất của collection hoặc `null` nếu collection rỗng

```
  var list = mutableListOf(3, 5, 6)
  print(list.max()) // 6
```

<!-- #### maxBy
Trả về phần tử lớn nhất của collection dựa vào logic được truyền vào hoặc `null` nếu collection rỗng

```
  var list = mutableListOf(3, 5, 6)
  print(list.maxBy {
      -it
  })
``` -->

#### min
Trả về phần tử nhỏ nhất của collection hoặc `null` nếu collection rỗng

```
  var list = mutableListOf(3, 5, 6)
  print(list.min()) // 3
```

<!-- #### maxBy
Trả về phần tử lớn nhất của collection dựa vào logic được truyền vào hoặc `null` nếu collection rỗng

```
  var list = mutableListOf(3, 5, 6)
  print(list.maxBy {
      -it
  })
``` -->

#### none
Trả về `true` nếu không có phần tử nào thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 5, 6)
  print(list.none {
      it > 8
  })
```

#### reduce
Tương tự như `fold` nhưng không có giá trị khởi tạo mà chỉ áp dụng với các phần tử của dãy

```
  var list = mutableListOf(3, 5, 6)
  var result = list.reduce { total: Int, i: Int ->
      total + i
  }
  print(result) // 14
```

#### reduceRight
Tương tự như `reduce` nhưng duyệt từ cuối dãy trở về đầu

```
  var list = mutableListOf(3, 5, 6)
  var result = list.reduce { total: Int, i: Int ->
      total + i
  }
  print(result) // 14
```

#### sumBy
Trả về tổng của tất cả các phần tử nhưng được xử lý thông qua logic được truyền vào

```
  var list = mutableListOf(3, 5, 7)
  var result = list.sumBy {
      it % 3
  }
  print(result) // 3
```
`result` ở trên là tổng của các số dư của dư của từng phần tử

### Các hàm lọc

#### drop
Trả về một list bao gồm tất cả các phần tử trừ n phần tử đầu tiên

```
  var list = mutableListOf(3, 5, 6, 7, 9)
  var result = list.drop(3)
  print(result) // [7, 9]
```

#### dropWhile
Trả về một list bao gồm tất cả các phần tử trừ các phần tử đầu tiên mà thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.dropWhile {
      it % 3 == 0
  }
  print(result) // [7, 9]
```
Trong ví dụ trên, các phần từ đầu tiên mà thỏa mãn yêu cầu sẽ bị loại ra.

#### dropLastWhile
Tương tự như `dropWhile` tuy nhiên sẽ loại các phần tử cuối nếu thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.dropLastWhile {
      it % 3 == 0
  }
  print(result) // [3, 6, 6, 7]
```

#### filter
Trả về một list các phần tử thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.filter {
      it % 3 == 0
  }
  print(result) // [3, 6, 6, 9]
```

#### filterNot
Trả về một list các phần tử không thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.filterNot {
      it % 3 == 0
  }
  print(result) // [7]
```

#### filterNotNull
Trả về một list các phần tử trừ các phần tử null

```
  var list = mutableListOf(3, 6, 6, null, 9)
  var result = list.filterNotNull()
  print(result) // [3, 6, 6, 9]
```

#### slice
Trả về một list các phần tử ở các vị trí xác định

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.slice(listOf(0, 1, 3, 4))
  print(result) // [3, 6, 6, 9]
```

#### take
Trả về một list gồm n phần tử đầu tiên

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.take(4)
  print(result) // [3, 6, 6, 7]
```

#### takeLast
Trả về một list gồm n phần tử cuối cùng

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.takeLast(4)
  print(result) // [6, 6, 7, 9]
```

#### takeWhile
Trả về một list bao gồm các phần tử đầu tiên mà thỏa mãn logic truyền vào

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.takeWhile {
      it % 3 == 0
  }
  print(result) // [3, 6, 6]
```

### Các hàm chuyển đổi
#### flatMap
Duyệt qua tất cả các phần tử và tạo ra một collection mới cho mỗi phần tử bằng cách áp dụng logic truyền vào, cuối cùng trả về một list bao gồm tất cả các phần tử của các list vừa được tạo ra

```
var list = mutableListOf(3, 6, 6, 7, 9)
var result = list.flatMap { listOf(it, it + 1,it+2) }
print(result) // [3, 4, 5, 6, 7, 8, 6, 7, 8, 7, 8, 9, 9, 10, 11]
```

#### groupBy
Trả về một map bằng cách áp dụng logic truyền vào và phân loại các phần tử trong collection thành các nhóm

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.groupBy { if (it % 2 == 0) "even" else "odd" }
  print(result) // {odd=[3, 7, 9], even=[6, 6]}
```

#### map
Trả về một list là kết quả của logic chuyển đổi được truyền vào áp dụng với tất cả các phần tử của collection ban đầu

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.map { it + 1 }
  print(result) //[4, 7, 7, 8, 10]
```

#### mapIndexed
Trả về một list là kết quả của logic chuyển đổi được truyền vào áp dụng với tất cả các phần tử và chỉ số của các phần tử của collection ban đầu

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.mapIndexed { index, value ->
    value + index
  }
  print(result) //[3, 7, 8, 10, 13]
```

<!-- #### mapNotNull
Trả về một list là kết quả của logic chuyển đổi được truyền vào áp dụng với tất cả các phần tử non-null của collection ban đầu

```
  var list = mutableListOf(3, 6, 6, 7, 9)
  var result = list.mapIndexed { index, value ->
    value + index
  }
  print(result) //[3, 7, 8, 10, 13]
``` -->
