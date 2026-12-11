# Ai là Triệu phú – KTC

Game trắc nghiệm vừa chơi vừa học, ôn thi giáo viên (Luật Viên chức, Luật Giáo dục, Luật Nhà giáo, các Nghị định/Thông tư 2023–2026).

## Chạy game

Mở file `index.html` bằng trình duyệt (không cần cài đặt gì). Bốn file `index.html`, `questions.js`, `situations.js`, `exams.js` phải nằm cùng thư mục.

Có thể đưa lên GitHub Pages: Settings → Pages → chọn branch `main`, thư mục `/ (root)`.

## Chế độ chơi

- **Thi đấu**: 15 câu leo thang điểm, 30 giây/câu, 3 quyền trợ giúp (50:50, hỏi khán giả, gọi người thân).
- **Ôn tập**: 20 câu ngẫu nhiên, không giới hạn thời gian.
- **Ôn tập tất cả**: toàn bộ câu của chủ đề đã chọn, giữ đúng thứ tự trong tài liệu. Tiến độ tự lưu theo từng chủ đề, lần sau làm tiếp; có nút làm lại từ câu 1. Ô **Nhảy đến câu** để chuyển nhanh tới câu bất kỳ (ví dụ làm trên điện thoại đến câu 350 thì sang máy tính nhập 350).
- **Tình huống giả lập**: 277 câu tình huống (Cô A, Thầy B…) soạn từ tài liệu lý thuyết, chia 3 mức Khó/Trung bình/Dễ, chơi theo thứ tự khó → dễ hoặc lọc từng mức. Sau mỗi câu có giải thích và trích dẫn nguyên văn điều khoản.
- **Bộ đề cố định**: 74 đề (`exams.js`) chia ngẫu nhiên từ toàn bộ 2.198 câu ôn tập, mỗi câu chỉ nằm ở đúng 1 đề (đề 1–73: 30 câu, đề 74: 8 câu còn lại). Đề nào đã làm sẽ hiện ✓ và điểm cao nhất.
- Trong lúc làm đề/thi thử: tick **Hiện đúng/sai ngay** để chọn đáp án là thấy đúng/sai và căn cứ ngay bên dưới (câu đã chọn bị khóa); bỏ tick để làm như thi thật. Nút **🔀 Đảo thứ tự câu** đảo thứ tự câu và đáp án trong đề đang làm, làm lại từ đầu.
- **🔀 Xáo lại bộ đề** (ở menu): chia lại ngẫu nhiên toàn bộ câu vào 74 đề, vẫn không trùng câu giữa các đề. Mỗi lần xáo có **mã bộ đề**; nhập cùng mã bằng **🔢 Nhập mã** trên máy khác sẽ ra đúng bộ đề đó (mã 0 = bộ đề gốc trong `exams.js`).
- **Câu hỏi số liệu**: lọc riêng 244 câu có đáp án là con số (số ngày, năm, %, điểm, tuổi…) từ cả ngân hàng ôn tập lẫn tình huống; lọc tiếp được theo chủ đề.
- **Ôn lại câu sai**: các câu từng làm sai được lưu trong trình duyệt.
- **Thi thử**: đề 60 câu hoặc 30 câu, chọn 20/30/60/90/120 phút, chấm điểm thang 10 khi nộp bài, có thể tiếp tục bài làm dở.

## Dữ liệu

`questions.js` gồm 2.198 câu, mỗi câu có: `q` (câu hỏi), `a` (4 phương án), `c` (đáp án đúng, 0 = A … 3 = D), `topic` (chủ đề), `ref` (căn cứ pháp lý), `src` (mã câu, ví dụ `s1-C55`).

Dữ liệu được trích bằng OCR từ tài liệu gốc nên có thể còn lỗi chính tả nhỏ. Nếu gặp câu sai, ghi lại mã câu (`src`) để đối chiếu.

Thêm câu mới: nối thêm phần tử vào mảng `QUESTIONS` trong `questions.js`.
