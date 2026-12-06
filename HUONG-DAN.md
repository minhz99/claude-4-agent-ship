# Dây chuyền nối ca 4 agent cho Claude Code

```
/ship <yêu cầu>
   │
   ▼
[1] Planner  (opus)   ──► .bangiao/ke-hoach.md     câu hỏi bỏ ngỏ? → DỪNG, hỏi người
[2] Coder    (sonnet) ──► code + .bangiao/thay-doi.md   đụng file ngoài phạm vi? → DỪNG
[3] Tester   (sonnet) ──► test + .bangiao/ket-qua-test.md  RỚT? → DỪNG
[4] Reviewer (opus)   ──► .bangiao/danh-gia.md     CHỐT / CẦN SỬA / CHẶN
   │
   ▼
Con người duyệt & tự gộp nhánh
```

## Cài vào dự án
Chép vào gốc repo của bạn (repo phải là git):

```
.claude/
  agents/planner.md    — Read, Grep, Glob, Write (chỉ ke-hoach.md) · không Edit/Bash
  agents/coder.md      — đủ quyền sửa, nhưng chỉ file trong "Phạm vi file"
  agents/tester.md     — chỉ được tạo/sửa file test
  agents/reviewer.md   — Read, Grep, Glob · không có công cụ ghi nào
  commands/ship.md     — người điều phối
  settings.json        — danh sách chặn (push, merge, rebase, rm -rf, sửa .claude/.git/.env...)
.bangiao/.gitignore    — không commit file bàn giao
```

Nếu repo đã có `.claude/settings.json`, gộp mục `permissions` thay vì ghi đè.

## Dùng
```
/ship thêm rate limit đăng nhập
```

## Cơ chế an toàn
| Cơ chế | Thực hiện ở đâu |
|---|---|
| Planner/Reviewer không sửa được code | trường `tools:` trong file agent (cứng, không phải lời dặn) |
| Reviewer chỉ đọc | không có Edit/Write/Bash; người điều phối xuất `diff.patch` cho nó đọc và tự lưu `danh-gia.md` |
| Coder không lan ra ngoài phạm vi | người điều phối đối chiếu `git status` với bảng phạm vi |
| Tester không sửa code để test xanh | người điều phối kiểm tra `git diff --stat` sau chặng 3 |
| Test rớt = dừng | bước 3 của `ship.md` |
| Không push / merge / tự commit | `permissions.deny` trong `settings.json` |
| Làm trên nhánh riêng | `ship/<slug>`, nhánh gốc không bị đụng |

## Chạy qua đêm trên Windows
`caffeinate` là lệnh của macOS. Trên Windows dùng một trong hai cách:
- Bật tùy chọn giữ máy thức (keep awake) trong cài đặt Claude desktop app.
- Hoặc tạm tắt chế độ ngủ khi cắm điện (nhớ bật lại sáng hôm sau):

```powershell
powercfg /change standby-timeout-ac 0
```

```powershell
powercfg /change standby-timeout-ac 30
```

## Mô hình
File agent dùng bí danh `opus` / `sonnet` — tự trỏ đến bản mới nhất. Muốn ghim phiên bản cụ thể, thay bằng model ID đầy đủ, ví dụ `model: claude-sonnet-4-6`.

## Lưu ý: trùng tên `/ship`
Claude desktop app có sẵn một lệnh `/ship` (commit, push, mở PR). Nếu gõ `/ship` mà nó chạy lệnh có sẵn thay vì dây chuyền này, đổi tên `ship.md` thành `noi-ca.md` và dùng `/noi-ca <yêu cầu>`.
