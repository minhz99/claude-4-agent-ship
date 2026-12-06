---
description: Chạy dây chuyền 4 agent nối ca (Planner, Coder, Tester, Reviewer)
---

Yêu cầu: $ARGUMENTS

Điều phối lần lượt, mỗi chặng dùng đúng subagent tương ứng. Các agent không trao đổi trực tiếp, chỉ bàn giao qua thư mục `.bangiao/`.

1. Tạo thư mục `.bangiao/` nếu chưa có. Gọi **planner** → `ke-hoach.md`. Nếu còn "Câu hỏi bỏ ngỏ", dừng và hỏi người dùng.
2. Gọi **coder** → code trong repo và `thay-doi.md`.
3. Gọi **tester** → `ket-qua-test.md`. Nếu "KẾT QUẢ: RỚT", dừng toàn bộ dây chuyền và báo người dùng.
4. Gọi **reviewer** → `danh-gia.md`.

Cuối cùng báo phán quyết (CHỐT / CẦN SỬA / CHẶN) kèm tóm tắt ngắn.

Ràng buộc an toàn: không push, không tự merge. Người dùng là người duyệt cuối và giữ quyền gộp nhánh.
