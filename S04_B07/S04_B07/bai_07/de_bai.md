# S04-B07 [Giỏi] Tra cứu đơn hàng và bảng phí giao hàng của Ba Lô Mây Trắng

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: Session 03 (biểu mẫu, phương thức gửi, `pattern`); Session 01 Lesson 04 (bảng có ô gộp hàng, ô gộp cột, chân bảng)

Tệp phát: `S04_B07.zip`, giải nén rồi mở thư mục `S04_B07/bai_07` (link tải gắn trên LMS)

## 1. Bối cảnh

Cửa hàng Ba Lô Mây Trắng đã có cổng đăng ký và đặt hàng. Khách hay hỏi "đơn của mình tới đâu rồi" và "giao về tỉnh mình mất bao nhiêu tiền". Cửa hàng muốn thêm một biểu mẫu thứ hai để khách tra cứu đơn và gửi lại được địa chỉ kết quả cho người nhà, cùng một bảng phí giao hàng trong nội dung phụ.

Cửa hàng, sản phẩm, người trong bài đều là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang hoàn chỉnh: khung thẻ ngữ nghĩa đủ năm vùng, thanh điều hướng ba liên kết, biểu mẫu đặt mua đủ ô và thuộc tính xác thực.
- `starter/noi_dung.txt`: chữ của trang; cuối tệp có chữ của mục "Tra cứu đơn hàng" và câu về phí giao hàng.
- `kiem_tra.py`; ảnh mẫu `mau/nang_cao_390.png`, `mau/nang_cao_1280.png`. Thư mục `cong_cu` nằm cạnh thư mục `bai_07`, giữ nguyên.

## 3. Việc cần làm

1. Thêm mục "Tra cứu đơn hàng" (`id="tra-cuu"`) vào nội dung chính, ngay sau mục "Đăng ký và đặt mua". Mục có tiêu đề, câu dẫn trong `noi_dung.txt`, rồi một biểu mẫu gửi tới `/tra-cuu`. Địa chỉ kết quả phải lưu và gửi lại được; mã đơn không phải dữ liệu cá nhân. Chọn phương thức gửi theo yêu cầu này.
2. Biểu mẫu tra cứu có:
   - ô "Mã đơn" (`id="ma-don"`, `name="ma_don"`): bắt buộc; đúng chữ `MT` viết hoa và 6 chữ số; chữ gợi ý `MT260001`;
   - nút "Tra cứu".
3. Thanh điều hướng thêm liên kết "Tra cứu đơn" tới mục mới, đứng giữa "Đặt mua" và "Lưu ý giao hàng".
4. Trong nội dung phụ, sau ba lưu ý: câu "Phí giao hàng theo tỉnh thành:" rồi bảng dưới đây. Ô phí giống nhau của các tỉnh liền nhau chỉ viết một lần, trong một ô cao nhiều hàng; câu miễn phí là ghi chú của cả bảng, một ô rộng hết bề ngang.

   | Tỉnh thành | Phí giao | Thời gian giao |
   |---|---|---|
   | Hà Nội | 20.000 đồng | 1 ngày |
   | Hải Phòng | 30.000 đồng (một ô cao ba hàng) | 2 ngày |
   | Huế | (chung ô với hàng trên) | 3 ngày |
   | Đà Nẵng | (chung ô với hàng trên) | 3 ngày |
   | Thành phố Hồ Chí Minh | 40.000 đồng (một ô cao hai hàng) | 4 ngày |
   | Cần Thơ | (chung ô với hàng trên) | 4 ngày |
   | Đơn từ 2 ba lô được miễn phí giao hàng. (ghi chú, một ô rộng 3 cột) | | |

5. Mở trang trực tiếp, gõ `MT260001`, bấm Tra cứu; rồi thử `mt260001`.

Không CSS, không JavaScript, không ARIA, không `div`, không thuộc tính trình bày lỗi thời.

## 4. Kết quả mong đợi

- Gõ `MT260001` rồi bấm Tra cứu: thanh địa chỉ hiện `.../tra-cuu?ma_don=MT260001`. Gõ `mt260001`: bị chặn ở ô Mã đơn.
- Biểu mẫu đặt mua cũ vẫn gửi bằng `post` như trước.
- Bảng phí có đủ đầu bảng, thân bảng, chân bảng; mọi hàng chiếm đúng 3 cột.
- Trình kiểm W3C: 0 lỗi, 0 cảnh báo; ở 390 px không cuộn ngang. Script báo mọi mục đạt.

![Trang mở rộng ở 390 px](mau/nang_cao_390.png)

![Trang mở rộng ở 1280 px](mau/nang_cao_1280.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script:

1. VS Code: File, Open Folder, mở thư mục `bai_07`.
2. Menu Terminal, New Terminal.
3. Gõ `python kiem_tra.py nang-cao` rồi Enter. Windows báo không có lệnh `python` thì thử `py kiem_tra.py nang-cao`; macOS thử `python3 kiem_tra.py nang-cao`.

Luôn ghi `nang-cao` sau tên script. Sau đó gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload") và xem ở chế độ thiết bị 390 px.

Lỗi thường gặp:

- Biểu mẫu tra cứu dùng cùng phương thức với biểu mẫu đặt mua: địa chỉ kết quả không có mã đơn, không gửi lại được cho người nhà.
- Mẫu mã đơn nhận cả chữ thường: `mt260001` không bị chặn.
- Gộp hàng nhưng quên bớt ô ở các hàng dưới: hàng đó thừa cột, trình kiểm báo cảnh báo.
- Câu miễn phí để trong thân bảng: câu đó là ghi chú của cả bảng.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S04_B07` (ví dụ `CNTT1_IT104_S04_B07`). Gốc kho là nội dung thư mục `starter` sau khi làm: `index.html`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
