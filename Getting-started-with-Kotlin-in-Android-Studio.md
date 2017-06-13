Bài hướng dẫn này sẽ giúp bạn cài đặt và chạy một ứng dụng Android đầu tiên bằng Kotlin trên Android Studio:
- [Cài đặt môi trường](https://github.com/ngohado/Kotlin-Docs/wiki/Getting-started-with-Kotlin-in-Android-Studio#c%C3%A0i-%C4%91%E1%BA%B7t-m%C3%B4i-tr%C6%B0%E1%BB%9Dng)
- [Configure cho project](https://github.com/ngohado/Kotlin-Docs/wiki/Getting-started-with-Kotlin-in-Android-Studio#configure-cho-project)
- [Viết Acitivty bằng kotlin đầu tiên](https://github.com/ngohado/Kotlin-Docs/wiki/Getting-started-with-Kotlin-in-Android-Studio#vi%E1%BA%BFt-acitivty-b%E1%BA%B1ng-kotlin-%C4%91%E1%BA%A7u-ti%C3%AAn)
- [Chạy ứng dụng](https://github.com/ngohado/Kotlin-Docs/wiki/Getting-started-with-Kotlin-in-Android-Studio#ch%E1%BA%A1y-%E1%BB%A9ng-d%E1%BB%A5ng)

## 1. Cài đặt môi trường
### Android Studio
Android Studio được Google giới thiệu vào năm 2013. Android Studio được xây dựng dựa trên Intelliji IDEA - một Java IDE được xây dựng bởi JetBrains, cũng là công ty tạo ra *kotlin*. Kotlin teams cũng đã xây dựng các plugin cho Eclipse. Tuy nhiên, việc hỗ trợ không thể hoàn hảo được so với Android Studio. Bởi vậy, nếu bạn chưa cài đặt Android Studio, hãy cài đặt tại đây [Android Studio bản stable](https://developer.android.com/studio/index.html) hoặc [Android Studio bản preview ](https://developer.android.com/studio/preview/index.html)

### Kotlin plugin
- Phiên bản ổn định: với phiên bản ổn định hiện nay là 2.3.3, để sử dụng được *kotlin*, ta cần cài đặt plugin cho Android Studio và cài đặt cho *kotlin*. Ta làm theo các bước sau: Chọn `Preferences (OSX)` hoặc `Settings (Windows/Linux) -> Plugins -> Browse Repositories`, gõ `Kotlin` để tìm Kotlin plugin. Chọn `Install` và tuân theo chỉ dẫn.

- Phiên bản preview: phiên bản preview hiện tại là 3.0 đã cài đặt sẵn Kotlin plugin.

## Tạo một Project
Với *kotlin*, việc tạo project so với tạo một project bằng *java* là không có gì khác biệt. Nếu chưa biết cách, hãy theo các hướng dẫn sau:
- Chọn `Start a new Android Studio projcet` hoặc `File -> New Project`
- Đặt tên cho project

![](https://kotlinlang.org/assets/images/tutorials/kotlin-android/0-create-new-project.png)

- Chọn các cài đặt cho project

![](https://kotlinlang.org/assets/images/tutorials/kotlin-android/1-create-new-project.png)

- Đặt tên cho Activity đầu tiên

![](https://kotlinlang.org/assets/images/tutorials/kotlin-android/3-create-new-project.png)

## 2. Configure cho project
- Chọn `Tools -> Kotlin -> Configure Kotlin Project`

![](https://camo.githubusercontent.com/f50b5048660039d0ecc7a50e5e565113305b5464/687474703a2f2f692e696d6775722e636f6d2f656665754264582e706e67)

- Chọn `Android with Gradle`

![](https://camo.githubusercontent.com/a67e0b614571e7cec100c934d7fd6d21a4ad4852/687474703a2f2f692e696d6775722e636f6d2f63664a4f4951482e706e67)

- Chọn `All Modules` -> Chọn  `Kotlin compiler and the runtime version` bạn muốn trong dropdown và chọn `OK` để tiền hành configure

![](https://camo.githubusercontent.com/40e09ea98da3cdfcd504e6207c8c31706251daa3/687474703a2f2f692e696d6775722e636f6d2f495456576e70302e706e67)

Khi đó, file `build.gradle` sẽ trông như thế này

```
apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'

android {
  compileSdkVersion 25
  buildToolsVersion "25.0.3"
  defaultConfig {
    applicationId "com.example.ominext.myapplication"
    minSdkVersion 17
    targetSdkVersion 25
    versionCode 1
    versionName "1.0"
    testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
  }
  buildTypes {
    release {
      minifyEnabled false
      proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
    }
  }
}

dependencies {
  implementation fileTree(dir: 'libs', include: ['*.jar'])
  androidTestImplementation('com.android.support.test.espresso:espresso-core:2.2.2', {
    exclude group: 'com.android.support', module: 'support-annotations'
  })
  implementation 'com.android.support:appcompat-v7:25.3.1'
  testImplementation 'junit:junit:4.12'
  implementation 'com.android.support.constraint:constraint-layout:1.0.2'
  compile "org.jetbrains.kotlin:kotlin-stdlib-jre7:$kotlin_version"
}
repositories {
  mavenCentral()
}

```

Chọn `Sync` để tiền hành configure bằng Gradle

## 3. Viết Acitivty bằng kotlin đầu tiên
Nếu bạn đã có file Activity bằng *java*, bạn có thể convert từ *java* sang *kotlin* bằng cách tạo một file kotlin với đuôi `.kt`. Khi đó, chỉ cần copy và paste code *java* vào file này, Android Studio sẽ có suggestion convert từ *java* sang *kotlin*. Nếu bạn muốn tạo một file Activity bằng *kotlin*, chọn `New -> Kotlin File/Class` -> Gõ tên của file `KotlinActivity` và chọn `Kind` Class. Từ đó, viết một activity như thế này

```
  package com.example.ominext.myapplication

  import android.os.Bundle
  import android.support.v7.app.AppCompatActivity

  class KotlinActivity : AppCompatActivity() {

      override fun onCreate(savedInstanceState: Bundle?) {
          super.onCreate(savedInstanceState)
          setContentView(R.layout.activity_kotlin)
      }
  }
```

## 4. Chạy ứng dụng
Sau các bước cài đặt trước, ứng dụng hiện tại đã có thể chạy trên các thiết bị. Phần này giống hệt với cách chạy các ứng dụng viết bằng *java*.

 *Kotlin* có dung lượng khá nhỏ: thư viện có dung lượng xấp xỉ 859KB (ver 1.1.2-2). Tức là *kotlin* chỉ thêm một #xíu dung lượng cho file .apk

 Compiler của *kotlin* cũng cho ra byte-code. Bởi vậy, thực sự không có nhiều khác biệt giữa các ứng dụng viết bằng *java* và *kotlin*
