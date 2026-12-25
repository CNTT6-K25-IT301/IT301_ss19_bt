Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến
1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng
Dữ liệu:
routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]


Chạy với mã tuyến "TD-11" bằng code cũ:
Vòng	lo	hi	mid	routes[mid]	Quyết định	Độ dài đoạn
1	0	5	2	Q1-07	lo = mid = 2	4
2	2	5	3	Q3-02	lo = mid = 3	3
3	3	5	4	TD-05	lo = mid = 4	2
4	4	5	4	TD-05	lo = mid = 4	2
5	4	5	4	TD-05	lo = mid = 4	2
Nhận xét: Khi lo = 4, hi = 5, mid = 4. Lệnh lo = mid không làm thay đổi biên tìm kiếm nên chương trình lặp vô hạn.
2. Câu hỏi soát lỗi trả lời "không"
- Có phải do danh sách chưa được sắp xếp không? Không. Danh sách đã được sắp xếp tăng dần theo mã tuyến.
- Có phải do mã tuyến TD-11 không tồn tại không? Không. Mã tuyến TD-11 có trong danh sách tại vị trí 5.
- Có phải do phép tính mid sai không? Không. Công thức (lo + hi) // 2 là đúng.
- Có phải do vòng lặp thiếu điều kiện dừng không? Không. Điều kiện lo <= hi có thể kết thúc khi lo > hi, nhưng cách cập nhật biên hiện tại khiến biên không thay đổi.
3. Lỗi thứ hai (tra AA-00)
Sau khi chỉ sửa lo = mid + 1, nhưng vẫn giữ hi = mid, thử tìm "AA-00":
Vòng	lo	hi	mid	routes[mid]	Quyết định	Độ dài đoạn
1	0	5	2	Q1-07	hi = mid = 2	3
2	0	2	1	Q1-01	hi = mid = 1	2
3	0	1	0	BT-02	hi = mid = 0	1
4	0	0	0	BT-02	hi = mid = 0	1
5	0	0	0	BT-02	hi = mid = 0	1
Nhận xét: Khi lo = 0, hi = 0, mid = 0, lệnh hi = mid không làm thay đổi biên. Vì vậy, phải sửa thành hi = mid - 1.
4. Vì sao Q1-07, BT-02, Q1-01 không bị treo
Các mã tuyến này được tìm thấy ngay trong quá trình tìm kiếm:
- Q1-07 được tìm thấy ở vòng 1.
- BT-02 được tìm thấy ở vòng tiếp theo.
- Q1-01 được tìm thấy ở vòng tiếp theo.
Khi tìm thấy mã tuyến, hàm thực hiện return mid và kết thúc ngay, không cần cập nhật biên tìm kiếm.
5. Vì sao hàm sau khi sửa luôn dừng
Sau khi sửa:
lo = mid + 1
hi = mid - 1


Mỗi vòng lặp đều loại bỏ vị trí mid khỏi đoạn tìm kiếm.
- Nếu mã tại mid nhỏ hơn mã cần tìm, tăng lo lên mid + 1.
- Nếu mã tại mid lớn hơn mã cần tìm, giảm hi xuống mid - 1.
- Nếu tìm thấy mã tuyến, trả về vị trí.
- Nếu không tìm thấy, vòng lặp kết thúc khi lo > hi và trả về None.
Do đoạn tìm kiếm luôn thu hẹp nên hàm không bị lặp vô hạn.
6. Số vòng nhiều nhất với 500 tuyến
Số vòng tìm kiếm tối đa:
\[
\lceil \log_2(500+1) \rceil = 9
\]

Vậy với 500 tuyến, thuật toán cần tối đa 9 vòng lặp.
7. Độ phức tạp
Thành phần	Độ phức tạp	Giải thích
Thời gian	\(O(\log n)\)	Mỗi vòng loại bỏ khoảng một nửa đoạn tìm kiếm.
Bộ nhớ phụ	\(O(1)\)	Chỉ sử dụng các biến lo, hi, mid.
8. Bộ dữ liệu thử
Dữ liệu	Kết quả mong đợi	Kết quả sau khi sửa
Danh sách rỗng [], tìm A	None	None
"[""B""], tìm A"	None	None
"[""B""], tìm C"	None	None
"[""A"", ""B""], tìm A"	0	0
"[""A"", ""B""], tìm B"	1	1
Danh sách mẫu, tìm Q1-07	2	2
Danh sách mẫu, tìm BT-02	0	0
Danh sách mẫu, tìm TD-11	5	5
Danh sách mẫu, tìm Q2-04	None	None
Danh sách mẫu, tìm AA-00	None	None
Kết luận: Lỗi xuất phát từ việc cập nhật biên tìm kiếm không loại bỏ vị trí giữa, khiến thuật toán có thể lặp vô hạn. Sửa thành lo = mid + 1 và hi = mid - 1 giúp thuật toán tìm kiếm nhị phân hoạt động đúng và đảm bảo kết thúc.