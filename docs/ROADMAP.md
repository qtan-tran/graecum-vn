# ROADMAP phát triển project – Graecum VN

> **Quy ước làm việc**: công việc chia thành **Phần (Part)**. File này chỉ giữ **trạng thái hiện tại và bước tiếp theo** – không ghi continuation notes hay lịch sử các bước đã làm (chi tiết từng bước nằm trong commit message; tra cứu git log khi cần). Cứ **6–7 steps** thì bản roadmap được cập nhật và báo cáo lại cho người sở hữu project. Tốc độ không quan trọng – tính bền vững và chất lượng mới quyết định.

## Nguyên tắc sustainability (đứng sau mọi quyết định)

1. Không phụ thuộc công nghệ sẽ lỗi thời (static HTML, Unicode, không build).
2. Không phụ thuộc một người duy nhất: tài liệu hóa đầy đủ (docs/), license cho phép fork tiếp tục.
3. Không phụ thuộc nội dung không được phép giữ: chỉ PD + tự biên soạn.
4. Không phụ thuộc hosting trả phí: GitHub Pages + export offline (MS Word/PDF).
5. Mỗi bài publish là ổn định vĩnh viễn (URL không đổi).

## Trạng thái các Phần

| Phần | Nội dung | Trạng thái |
| --- | --- | --- |
| **1** | Kiến trúc + tài liệu nền (README, ARCHITECTURE, STYLE, COPYRIGHT, CURRICULUM 48 bài, ROADMAP) + portal skeleton + lesson template | ✅ XONG |
| **2** | Tạo repo GitHub + push Phần 1 + bật GitHub Pages; chuẩn hóa pilot: chuyển hóa **Lesson 1** sang quy ước mới (thuật ngữ tiếng Việt là chính, bảng 4 cột có phiên âm, Latin corner) | ✅ XONG |
| **3** | Chuyển hóa Lesson 2–6 sang quy  conventions mới, audit bản quyền từng bài; ghi công tác giả (BY) trên COPYRIGHT + footer mọi bài giảng; mở rộng **lớp tiếng Anh (EN edition)** cho repo + bài giảng | ✅ XONG |
| **4** | Repo `ancient-greek-toolkit` (hub tools EN + so sánh tài liệu) – đổi tên + chuyển tiếng Anh theo quyết định người sở hữu | ✅ XONG |
| **5** | Lesson 7–10 mới hoàn chỉnh (bắt đầu phần curriculum chưa có bản thảo) + readings pipeline (bản simplified đầu tiên) | ✅ XONG |
| **6** | Vocab TSV + script sinh Anki deck cho L1–10 (CC BY-SA) | ✅ XONG |
| **7–12** | Lesson 11–24 (hoàn thành Graecum I); cập nhật roadmap giữa chừng | ✅ XONG (L11–L24, Ôn tập #1–#5) |
| **13+** | Graecum II (L25–48) + satzanalyse platform + cộng đồng | 🚧 đang tiến hành: L25 ✅, L26 ✅, L27 ✅ |

## Bước tiếp theo (Phần 13+ – Graecum II)

1. **Graecum II – L28** (đọc sâu: văn mô tả & lập luận (Plato); Platon, Politeia 369d–372d; Lukian, Deorum dialogi 4) theo pipeline chuẩn: soạn → QA → push → verify (file >50K đọc theo chunk khi push) → roadmap → skeleton → KNOWLEDGE. Ôn tập #6 sau B29 (review-25-29 + vocab-25-29.tsv + anki-25-29.txt).
2. EN edition: L1–L21 + 09b đã publish (mới nhất EN L21 `4d942003`); EN L22–L24 theo pipeline EN khi người sở hữu kích hoạt.
