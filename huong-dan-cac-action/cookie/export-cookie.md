---
description: Lấy cookie của trang đang mở ra để lưu lại.
---

# Export cookie

Export cookie là hành động trích xuất toàn bộ dữ liệu cookie hiện tại của trang web đang mở để lưu trữ, sao lưu hoặc chuyển sang sử dụng cho các hệ thống, thiết bị khác.

🎥 Xem thêm video hướng dẫn: [Tại đây](https://youtu.be/OLHoUtANkXw).

#### Tham số cấu hình

* Cookie file: Đường dẫn chỉ định nơi sẽ tạo và ghi tệp dữ liệu sau khi xuất (Ví dụ: `D:\fb_cookie.json`). Dữ liệu xuất ra sẽ tự động được đóng gói dưới định dạng JSON chuẩn.

#### ⚠️ Lưu ý vận hành quan trọng

* Cần Go to URL trước: Bạn cũng phải điều hướng trình duyệt đến trang web cần lấy dữ liệu trước, chờ trang web tải xong hoàn toàn rồi mới gọi hành động Export cookie để thu về được đầy đủ các session đăng nhập hiện tại.

<figure><img src="../../.gitbook/assets/ck-01.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/ck-02.png" alt=""><figcaption></figcaption></figure>
