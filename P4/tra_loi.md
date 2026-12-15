Thiếu thẻ <meta name="viewport">
Hậu quả: trên điện thoại (bề rộng 390 px), trình duyệt thu nhỏ toàn bộ trang như màn hình máy tính để bàn (980 px), chữ bị bé.
Cách sửa: thêm <meta name="viewport" content="width=device-width, initial-scale=1.0"> vào <head>.

Thẻ <img> sai đường dẫn, kích thước vượt khung 390 px, thiếu height và alt sơ sài (dòng 8):
Hiện tại: <img src="[https://example.com/images/nang-som.jpg](https://example.com/images/nang-som.jpg)" alt="Đội Nắng Sớm" width="600">
Hậu quả:đường dẫn trỏ ra link giả định [https://example.com/](https://example.com/)... nên không hiển thị ảnh cục bộ mà đề đã cấp sẵn
Cách sửa: đổi thành đường dẫn tương đối images/doi-tinh-nguyen.png, 
Dùng thẻ <b> thay vì <strong> cho mã đợt tuyển quan trọng (dòng 9):

Hiện tại: mã đợt tuyển: <b>NS-02</b>.
Hậu quả: mã NS-02 là thông tin bắt buộc phải ghi vào phiếu đăng ký (mức độ quan trọng cao), nhưng thẻ <b> chỉ in đậm về mặt hình thức mà không mang ngữ nghĩa nhấn mạnh tầm quan trọng cho trình đọc màn hình (trong khi ở mục Cách đăng ký dòng 34 lại dùng <strong> cho ngày hạn chót).
Cách sửa: đổi <b>NS-02</b> thành <strong>NS-02</strong> để đồng nhất ngữ nghĩa.

