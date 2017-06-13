## Nội dung:
- [Giới thiệu](https://github.com/ngohado/Kotlin-Docs/wiki/Nested-class#1-gi%E1%BB%9Bi-thi%E1%BB%87u)
- [Anonymous inner class (Lớp con vô danh)](https://github.com/ngohado/Kotlin-Docs/wiki/Nested-class#2-inner-class)
- [Inner class](https://github.com/ngohado/Kotlin-Docs/wiki/Nested-class#3-anonymous-inner-class-l%E1%BB%9Bp-con-v%C3%B4-danh)

## 1. Giới thiệu
Class có thể lồng bên trong một class khác:

```
  class Outer {
      private val bar: Int = 1
      class Nested {
          fun foo() = 2
      }
  }

  val demo = Outer.Nested().foo() // == 2
```

## 2. Inner class
Một class có thể được khai báo với từ khóa `inner` có thể truy cập đến các phần tử của class chứa nó. Inner class mang một tham chiếu đến một đối tượng của class chứa nó:

```
  class Outer {
    private val bar: Int = 1
    private var fooz: String = "hello"
    inner class Inner {
        fun foo() = bar
        fun baz() {
          this@Outer.fooz = "hi"
        }
    }
  }

  val demo = Outer().Inner().foo() // == 1
```
Để trỏ đến outer class, ta sử dụng từ khóa `this` với `@label` như đã nói trong phần [Biểu thức this](https://github.com/ngohado/Kotlin-Docs/wiki/Basic#9-bi%E1%BB%83u-th%E1%BB%A9c-this).

## 3. Anonymous inner class (Lớp con vô danh)
Để khởi tạo anonymous inner class, chúng ta sử dụng [object expression]:

```
  textView?.setOnClickListener(object : View.OnClickListener {
    override fun onClick(v: View?) {
      //....
    }
  })
```
Nếu object được khởi tạo là một **functional Java interface** (một interface chỉ có duy nhất một method), chúng ta có thể sử dụng [lambda](https://github.com/ngohado/Kotlin-Docs/wiki/Lambdas) và khai báo như sau:

```
  val listener = View.OnClickListener {

  }
```
