# MLN131 - Website ôn tập CNXHKH

Website ôn tập môn **MLN131 - Chủ nghĩa xã hội khoa học**.

## Tính năng
- Học **7 chương** theo dạng **lý thuyết tóm tắt**.
- Mỗi chương có **70 flashcard**.
- Mỗi chương có thể làm **trắc nghiệm/kiểm tra tối đa 70 câu**.
- Chọn nhanh số câu: **10, 20, 30, 40, 50, 60, 70**.
- Có **2 chế độ**:
  - **Luyện tập**: xem đáp án ngay sau mỗi câu.
  - **Kiểm tra**: xem kết quả cuối bài.
- Lưu **tiến độ học lý thuyết** và **điểm cao nhất** bằng Local Storage.
- Có **dark mode**.

## Cách chạy
Chỉ cần mở file `index.html` bằng trình duyệt.

Hoặc chạy local server:
```bash
python -m http.server 8000
```
Sau đó truy cập `http://localhost:8000`

## Cấu trúc file
- `index.html`: giao diện chính
- `styles.css`: CSS
- `flashcards.js`: dữ liệu 70 flashcard/chương
- `app.js`: logic lý thuyết, flashcard, trắc nghiệm, lưu tiến độ
