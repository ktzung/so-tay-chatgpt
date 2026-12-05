# Năm task theo lịch cho tổ chuyên môn — bản mẫu

Kèm Sổ tay ChatGPT cho nhà giáo. Tài liệu OpenAI gọi tính năng này là
Scheduled tasks và quản lý tập trung tại bảng **Scheduled**. Con số dưới đây
phản ánh tài liệu tại thời điểm 12/2026 và có thể thay đổi — hãy xem giới hạn
đang hiện trong tài khoản của thầy/cô.

Trần số task đang chạy: 3 (Free, Go), 5 (Plus), 10 (Business, Edu),
15 (Pro, Enterprise). Gói Free chỉ đặt được lịch tối đa mỗi ngày một lần trong
khung giờ mềm; cần chạy theo giờ chính xác hoặc mỗi giờ thì phải dùng gói trả
phí.

## Task 1 — Tổng hợp tiến độ tuần

- Lịch: thứ Sáu, 16:00
- Đầu vào: dán nội dung bảng điểm đã ẩn danh (hoặc đính tệp CSV)
- Prompt:

```text
Nhiệm vụ: từ bảng điểm đính kèm, lập báo cáo tuần: số học sinh có điểm, điểm
trung bình mỗi bài, số em dưới 5, danh sách mã HS tiến bộ giữa hai bài 15 phút.
Ràng buộc: chỉ dùng mã HS; không suy đoán nguyên nhân; nếu thiếu cột nào thì ghi
"thiếu" và dừng ở đó; không tạo số liệu.
Kiểm chứng: đối chiếu số dòng với sổ gọi tên; tính tay điểm trung bình của
5 dòng đầu và so khớp.
```

## Task 2 — Soạn khung giáo án đầu tuần

- Lịch: thứ Hai, 07:00
- Prompt:

```text
Nhiệm vụ: soạn khung giáo án 45 phút theo bốn mục của Công văn 5512 cho bài
"Hệ thức Viète", Toán 9, gồm bảng tiến trình 4 cột và 3 mức độ câu hỏi.
Ràng buộc: tổng thời lượng đúng 45 phút; mỗi hoạt động ghi rõ sản phẩm học sinh
phải viết ra; không dùng tên riêng học sinh; tiếng Việt có dấu, không emoji.
Kiểm chứng: cộng các số phút phải bằng 45; đối chiếu yêu cầu cần đạt với SGK.
```

## Task 3 — Ngân hàng câu hỏi kèm đáp án

- Lịch: chủ nhật, 20:00, hai tuần một lần (đặt thủ công mỗi lần nếu gói không
  cho lịch cách tuần — kiểm tra trong bảng **Scheduled**)
- Prompt:

```text
Nhiệm vụ: thêm 6 câu hỏi trắc nghiệm 4 lựa chọn cho chủ đề đã học tuần này,
phân bố 2 nhận biết / 2 thông hiểu / 2 vận dụng, kèm đáp án và lời giải.
Ràng buộc: mỗi lời giải tối đa 3 dòng; không trùng câu đã có trong tệp đính kèm.
Kiểm chứng: tự giải lại từng câu trước khi đưa đáp án; tìm câu có hai đáp án đúng.
```

## Task 4 — Nhắc deadline chuyên môn

- Lịch: thứ Tư, 08:00
- Prompt:

```text
Nhiệm vụ: soạn tin nhắn ngắn cho tổ trưởng nhắc ba mốc: nộp đề kiểm tra giữa kì,
duyệt ma trận, nhập điểm.
Ràng buộc: tối đa 90 từ, giọng trung tính, không ghi tên học sinh.
Kiểm chứng: đối chiếu ba mốc với kế hoạch tháng của tổ trước khi gửi.
```

## Task 5 — Rà soát chính sách dữ liệu

- Lịch: ngày 1 hàng tháng
- Prompt:

```text
Nhiệm vụ: liệt kê dưới dạng checklist những gì tôi cần kiểm tra trong cài đặt
riêng tư trước khi dùng AI cho dữ liệu lớp.
Ràng buộc: không tự bịa tên nhãn menu; nếu không chắc nhãn, mô tả hành động và
ghi "hãy đọc nhãn trên màn hình".
Kiểm chứng: mở app đối chiếu từng dòng với màn hình thực tế của tôi.
```

## Bốn điều phải biết trước khi đặt task

1. Task không đọc được tệp đã lưu trong project nơi tạo ra nó — đây là điểm bất
   cập hay gặp nhất; hãy đính kèm dữ liệu ngay trong prompt.
2. Task hoàn thành vẫn tiêu allowance kể cả khi không dùng kết quả.
3. Task dạng webhook/event chạy trong Work, không tạo được ở gói Free/Go.
4. Scheduled tasks không hỗ trợ voice chat, GPTs và chat đã khóa.
