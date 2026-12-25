# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1\. Xem các bưu cục | Không (chọn 1) | <stt>. <tên>: <m> bưu phẩm cho từng bưu cục | Danh sách rỗng nếu không có bưu cục |
| 2\. Nhận bưu phẩm | office_text (str), code (str), time_text (str) | Đã nhận <MÃ> tại bưu cục <tên> | Lỗi: Bưu cục phải từ 1 đến <k> (kiểm tra trước cả mã/giờ); Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số; Lỗi: Mã bưu phẩm đã có: <mã>; Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>) |
| 3\. Xem bảng kê chung | Không (chọn 3) | Các dòng <stt>. <HH:MM> \| <MÃ> và Tổng <n> bưu phẩm, <c> phép so sánh | Không có bưu cục / tất cả rỗng: Tổng 0 bưu phẩm, 0 phép so sánh; 1 bưu cục: list mới; không sửa dữ liệu gốc |
| 4\. Xem bưu phẩm trong khung giờ | start_text (str), end_text (str) | Các dòng <stt>. <HH:MM> \| <MÃ> (tính cả 2 đầu) | Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc; không có: Không có bưu phẩm trong khung giờ này |
| 5\. Thoát | Chọn 5 | Tạm biệt! và thoát vòng lặp | Menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo offices = make_offices().
2. Lặp vô hạn: in menu (show_menu()), đọc lựa chọn đã .strip().
3. Nếu 1: in số bưu phẩm từng bưu cục.
4. Nếu 2: đọc bưu cục, mã, giờ; gọi add_parcel(...); thành công thì in xác nhận, lỗi ValueError thì in Lỗi: <thông báo>.
5. Nếu 3: gọi merge_all(offices); in danh sách bằng show_rows và dòng tổng hợp.
6. Nếu 4: đọc giờ bắt đầu/kết thúc; gọi in_window(...); in kết quả hoặc thông báo rỗng; lỗi ValueError thì in Lỗi: <thông báo>.
7. Nếu 5: in Tạm biệt! và break.
8. Khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### Giải thuật merge_all(offices)

* Nếu offices rỗng: trả (\[\], 0).
* Khởi tạo acc = list(offices\[0\]\[1\]) (bản sao mới, không trỏ chung list gốc), total_cmp = 0.
* Với từng bưu cục tiếp theo (\_, parcels) trong offices\[1:\]:
  * Gọi acc, cmp_cnt = merge_two(acc, parcels) (hai con trỏ i, j; mỗi bước so sánh left\[i\]\[0\] <= right\[j\]\[0\] tăng cmp_cnt += 1).
  * Cộng total_cmp += cmp_cnt.
* Trả (acc, total_cmp).

### Lưu đồ

\[Bắt đầu merge_all(offices)\] | offices rỗng? --(Có)--> Trả (\[\], 0) | (Không) acc = list(offices\[0\]\[1\]) total_cmp = 0 | Còn bưu cục tiếp theo? --(Không)--> Trả (acc, total_cmp) | (Có) acc, c = merge_two(acc, parcels) total_cmp += c | (Quay lại vòng lặp)

### Chạy tay trên dữ liệu mẫu

* Sau bưu cục 1 (Cầu Giấy, 3 mục): acc = 3 mục, **0** phép so sánh.
* Trộn thêm bưu cục 2 (Hà Đông, 2 mục): so sánh 07:10 vs 07:10 (lấy VP1001), 08:40 vs 07:10, 08:40 vs 09:00, 10:05 vs 09:00 -> acc = 5 mục, cmp = 4, cộng dồn **4** phép so sánh.
* Trộn thêm bưu cục 3 (Long Biên, 3 mục): acc = 8 mục (VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008), cmp = 7, cộng dồn **11** phép so sánh.

## 4. Quy định cùng giờ

* Trong merge_two(left, right), điều kiện left\[i\]\[0\] <= right\[j\]\[0\] ưu tiên phần tử từ left khi bằng giờ (tính ổn định / stability).
* Trong merge_all, bộ tích lũy acc luôn đóng vai trò left và bưu cục sau là right, nên mọi bưu phẩm có cùng giờ luôn giữ đúng thứ tự bưu cục xuất hiện ban đầu (Cầu Giấy -> Hà Đông -> Long Biên).

## 5. Chi phí khi có k bưu cục

* Ở bước trộn thứ t (t = 1..k-1), acc có kích thước t\*m và right có kích thước m, nên số phần tử được chép/duyệt cỡ (t + 1)\*m.
* Tổng cộng qua k - 1 lần trộn: $\sum_{t=1}^{k-1} (t+1)m \approx \frac{k^2 m}{2}$ (cỡ $O(k^2 m)$).
* **Gợi ý cách trộn ít tốn hơn (chỉ mô tả):** Trộn theo cặp chia để trị (tournament / pairwise merge từng tầng như Merge Sort) hoặc dùng min-heap kích thước k để giảm chi phí xuống $O(km \log k)$.
