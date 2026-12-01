# Ai là Triệu phú – KTC

Game trắc nghiệm vừa chơi vừa học, ôn thi giáo viên (Luật Viên chức, Luật Giáo dục, Luật Nhà giáo, các Nghị định/Thông tư 2023–2026).

## Chạy game

Mở file `index.html` bằng trình duyệt (không cần cài đặt gì). Hai file `index.html` và `questions.js` phải nằm cùng thư mục.

Có thể đưa lên GitHub Pages: Settings → Pages → chọn branch `main`, thư mục `/ (root)`.

## Chế độ chơi

- **Thi đấu**: 15 câu leo thang điểm, 30 giây/câu, 3 quyền trợ giúp (50:50, hỏi khán giả, gọi người thân).
- **Ôn tập**: 20 câu ngẫu nhiên, không giới hạn thời gian.
- **Ôn tập tất cả**: toàn bộ câu của chủ đề đã chọn, giữ đúng thứ tự trong tài liệu. Tiến độ tự lưu theo từng chủ đề, lần sau làm tiếp; có nút làm lại từ câu 1. Ô **Nhảy đến câu** để chuyển nhanh tới câu bất kỳ (ví dụ làm trên điện thoại đến câu 350 thì sang máy tính nhập 350).
- **Ôn lại câu sai**: các câu từng làm sai được lưu trong trình duyệt.
- **Thi thử**: đề 60 câu hoặc 30 câu, chọn 20/30/60/90/120 phút, chấm điểm thang 10 khi nộp bài, có thể tiếp tục bài làm dở.

## Dữ liệu

`questions.js` gồm 2.258 câu, mỗi câu có: `q` (câu hỏi), `a` (4 phương án), `c` (đáp án đúng, 0 = A … 3 = D), `topic` (chủ đề), `ref` (căn cứ pháp lý), `src` (mã câu, ví dụ `s1-C55`).

Dữ liệu được trích bằng OCR từ tài liệu gốc nên có thể còn lỗi chính tả nhỏ. Nếu gặp câu sai, ghi lại mã câu (`src`) để đối chiếu.

Thêm câu mới: nối thêm phần tử vào mảng `QUESTIONS` trong `questions.js`.
