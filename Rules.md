1. Hướng dẫn quy tắc viết code

### Một số nguyên tắc cơ bản

- Khi đặt tên biến, hàm, class ... nên ưu tiên sự rõ ràng hơn sự ngắn gọn và nói lên được ý nghĩa khi sử dụng.
- Sử dụng cú pháp lạc đà ( [camel case](https://en.wikipedia.org/wiki/Camel_case)).
- Viết hoa chữ cái đầu tiên cho tên của các kiểu dữ liệu tự tạo, **Class, Struct, Enum, Protocol**; viết thường chữ cái đầu tiên cho tên **hàm, biến.**
-  Sử dụng các từ ngữ tránh gây nhầm lẫn, có ý nghĩa mơ hồ cho người đọc code tại nơi sử dụng.
- Tránh sử dụng các từ viết tắt không thông dụng, nếu bạn dùng từ viết tắt thì hãy ghi bằng chữ IN HOA.
- Nếu dùng từ viết tắt thì phải thống nhất từ trên xuống dưới và trong toàn bộ project.
- Đặt tên cho các tham số của hàm nên có mối liên hệ với nhau và nói lên được xử lý của hàm đó.
- Nên viết comment để mô tả ngắn gọn ý nghĩa của một hàm hoặc một biến nào đó. Apple hỗ trợ cho chúng ta rất nhiều markup để comment code, [tham khảo tại đây](https://developer.apple.com/library/archive/documentation/Xcode/Reference/xcode_markup_formatting_ref/index.html#//apple_ref/doc/uid/TP40016497-CH2-SW1)
- Nên dùng ngôn ngữ tiếng anh để đặt tên hàm và biến, cũng như các tên khác. cụ thể hơn nên dùng US English.

Ví dụ đặt tên:

```swift
var myName: String?
var myAge: Int?
let numbers: [Int] = [1, 3, 4, 2]

class Student {

}

struct ClassRoom {

}

protocol MyDelegate {

}

func diemTrungBinh(){

}

func random(){

}
```

### **Cấu trúc một project:**

Hãy để tất cả các source nguồn, code của chung trong một thư mục nào đó. Khuyến khích nên đặt tên và sắp xếp cấu trúc thư mục để dễ dàng tìm kiếm các file trong thư mục

### 
├─ Models   
├─ Views   
├─ Controllers (or ViewModels, if your architecture is MVVM)   
├─ Stores   
├─ Helpers

**Models** là thư mục chứa các class modules.

**Views** là thư mục chứa các view, các custom view, các file .xib liên quan.

**Controllers** là thư mục chứa các UIViewcontroller các file .xib liên quan.

**Stores** là thư mục chưa các file database, các xử lý lưu trữ.

**Helpers** là nơi chứa các file hỗ trợ trong code của bạn như các lớp extension, các lớp hỗ trợ request api, các hàm hỗ trợ trong quá trình xử lý

### **Tổ chức code trong một file:**

- Khi sử dụng **extension** trong class hay struct, bạn nên dùng cú pháp: " **// MARK: -** " để comment code, giúp cho việc hiểu ý nghĩa và đọc code về sau dễ dàng hơn.

```swift
class MyViewController: UIViewController {
  // class stuff here
}

// MARK: - UITableViewDataSource
extension MyViewController: UITableViewDataSource {
  // table view data source methods
}

// MARK: - UIScrollViewDelegate
extension MyViewController: UIScrollViewDelegate {
  // scroll view delegate methods
}

```

- Khi đã **import UIKit** thì không nên **import Foundation** vì trong UIKit đã có import Foundation rồi.

- Không nên định nghĩa nhiều public, internal cho class,struct, enum trong cùng một file.

- Gợi ý tổ chức code chung cho một file .Swift, sắp xếp theo thứ tự như sau:

**_Trước tiên sẽ mô tả:_**

- Private  Class/Struct/Enum


_**Sau đó mô tả bên trong sẽ là:**_

- Override Properties

- Properties

- Static/Class Variables

- Static/Class Functions

- Init/Deinit

- Override Functions

- Instance Functions


_**Cuối file nên mô tả:**_

- Extensions

