Bản chất của Unit test là kiểm thử đơn vị chỉ mình nó làm sao chạy được mà không bị phụ thuộc vào một module hay đơn vị khác khi run test. Khi xây dựng ứng dụng, khi một hàm của class A được sử dụng trong hàm class B, dẫn đến class B phụ thuộc class A. Trong nguyên lý **SOLID**, chữ cái **D** có nghĩa là **Dependency**.
> //Dependency Inversion Principle
>
>Các module cấp cao không nên phụ thuộc vào các module cấp thấp. Cả 2 nên phụ thuộc vào abstraction.
>Interface (abstraction) không nên phụ thuộc vào chi tiết, mà ngược lại. (Các class giao tiếp với nhau thông qua interface, >không phải thông qua implementation.)

Mọi người có thể tham khảo thêm về [Dependency](https://en.wikipedia.org/wiki/Dependency_injection)
