# Seminar: Tối ưu Claude Code trong workflow hàng ngày

## Thông tin chung

- **Audience:** Team dev (~15 người), 50% đã dùng Claude Code 3–6 tháng, 50% mới hoặc chưa dùng. Có 2 tester.
- **Thời lượng:** 25–30 phút
- **Format:** Slides + Live demo
- **Ngôn ngữ:** Tiếng Việt
- **Tone:** Chuyên nghiệp nhưng gần gũi, có chút hài hước. Không quá formal.
- **Visual direction:** Clean, modern, dark tech aesthetic. Font monospace cho code snippets. Màu accent gợi ý: teal hoặc amber trên nền tối.

---

## Cấu trúc slide

### SLIDE 1 — Tiêu đề

**Tiêu đề chính:** Tối ưu Claude Code
**Subtitle:** Những thứ bạn hay bỏ sót dù đã dùng lâu
**Note cho designer:** Slide đơn giản, impactful. Có thể thêm icon terminal hoặc hình minh họa AI + code.

---

### SLIDE 2 — Claude là gì?

**Heading:** Bạn đang dùng Claude ở mức nào?

**Nội dung:**
Claude là AI assistant của Anthropic — có thể đọc code, viết code, gọi tool, tự lên kế hoạch và thực thi task nhiều bước. Nhưng đa số mọi người mới chỉ dùng ở mức cơ bản nhất.

**Bảng so sánh 2 cách dùng:**

| Cách dùng phổ biến | Cách dùng tối ưu |
|---|---|
| Hỏi → nhận text → copy paste vào code | Claude đọc trực tiếp codebase của bạn |
| Giải thích context lại mỗi lần hỏi | Claude nhớ project qua CLAUDE.md |
| Claude chỉ tư vấn | Claude thực thi, sửa file, chạy lệnh thật |

**Câu kết slide:** "Hôm nay mình sẽ nói về cách chuyển từ cột trái sang cột phải."

**Note cho designer:** Layout bảng 2 cột, cột trái dùng màu muted/xám, cột phải dùng màu accent nổi bật. Tạo cảm giác "upgrade" rõ ràng khi nhìn vào.

---

### SLIDE 3 — Claude Code là gì?

**Heading:** Claude Code — Claude trong terminal của bạn

**Nội dung:**
- CLI tool chạy ngay trong terminal, không cần mở browser
- Đọc được toàn bộ codebase, thao tác file thật, chạy lệnh thật
- Tích hợp trực tiếp vào workflow dev — không bị gián đoạn context khi làm việc

**Code snippet (hiển thị trên slide):**
```bash
npm install -g @anthropic-ai/claude-code
claude
```

**Câu dẫn sang phần tiếp theo:** "Hôm nay mình không nói về cách chat với Claude. Mình nói về cách biến Claude thành một thành viên thực sự trong team."

---

### SLIDE 4 — Vấn đề: Claude không nhớ gì sau mỗi session

**Heading:** Bạn có thấy quen không?

**Nội dung (dạng quote/scenario):**
> "Ừ, project này dùng React + TypeScript, convention của tụi mình là..."
> *(lần thứ 5 bạn giải thích điều này cho Claude)*

**Pain point:**
- Mỗi session mới = Claude không biết gì về project của bạn
- Bạn tốn 5–10 phút đầu mỗi session chỉ để "onboard" lại Claude

**Note cho designer:** Slide này nên có cảm giác relatable, hài hước nhẹ. Có thể dùng hình minh họa conversation lặp đi lặp lại.

---

### SLIDE 5 — CLAUDE.md: Bộ nhớ dài hạn

**Heading:** CLAUDE.md — Dạy Claude một lần, dùng mãi mãi

**Nội dung:**
- File markdown đặt ở root của project
- Claude tự động đọc file này mỗi khi bắt đầu session trong project đó
- Ghi vào đó: tech stack, coding convention, kiến trúc hệ thống, những lỗi Claude hay mắc

**Nên viết gì vào CLAUDE.md:**
- Tech stack: "Project dùng React 18 + TypeScript + Shadcn UI + Go backend"
- Convention: "Tên component dùng PascalCase, file dùng kebab-case"
- Kiến trúc: "API prefix là /api/v1, authentication dùng JWT"
- Những thứ Claude hay sai: "Không dùng `any` trong TypeScript, luôn define type rõ ràng"

**Tip quan trọng:** Không cần viết hoàn hảo ngay từ đầu — cứ dùng Claude bình thường, mỗi khi bạn viết instruction nào có thể dùng lại trong tương lai thì bảo Claude lưu vào CLAUDE.md luôn.

**Note cho designer:** Hiển thị ví dụ CLAUDE.md thực tế dạng code block. Có thể dùng layout 2 cột: trái là "Không có CLAUDE.md", phải là "Có CLAUDE.md".

---

### SLIDE 6 — Chia nhỏ CLAUDE.md

**Heading:** Khi file lớn — tách ra, đừng để một file khổng lồ

**Nội dung:**
- Ban đầu: ghi hết vào 1 file `CLAUDE.md`
- Khi file đã đủ lớn và khó maintain: tách thành nhiều file con theo domain

**Cách import:**
```markdown
# CLAUDE.md (file tổng)

@import ./docs/architecture.md
@import ./docs/conventions.md
@import ./docs/api-reference.md
```

**Ví dụ cấu trúc thực tế:**
```
project/
├── CLAUDE.md              ← file tổng, chỉ chứa @import
├── docs/
│   ├── architecture.md    ← kiến trúc hệ thống
│   ├── conventions.md     ← coding convention
│   └── api-reference.md   ← các endpoint quan trọng
```

**Tip:** Có 2 loại CLAUDE.md — file trong project (`./CLAUDE.md`) và file global (`~/.claude/CLAUDE.md`) cho preferences cá nhân áp dụng cho mọi project.

---

### SLIDE 7 — Context Window: Bộ nhớ ngắn hạn

**Heading:** Context window — giới hạn bạn cần biết

**Nội dung:**
- Claude có một "bộ nhớ ngắn hạn" trong mỗi session gọi là context window
- Khi context đầy → Claude bắt đầu "quên" phần đầu cuộc hội thoại → ra kết quả kém, lặp lỗi, mất nhất quán
- Dấu hiệu nhận biết: Claude bắt đầu làm sai những thứ đã đúng trước đó

**3 lệnh cần biết:**

| Lệnh | Tác dụng | Khi nào dùng |
|------|----------|--------------|
| `/context` | Xem đang dùng bao nhiêu token | Khi nghi ngờ context gần đầy |
| `/clear` | Xóa toàn bộ, bắt đầu lại | Khi chuyển sang task hoàn toàn khác |
| `/compact` | Tóm tắt conversation, giải phóng token | Khi session dài nhưng muốn tiếp tục |

**Note cho designer:** Table này nên hiển thị rõ ràng, dễ scan. Có thể dùng icon cho mỗi lệnh.

---

### SLIDE 8 — Caveman: Tiết kiệm token ngay từ đầu

**Heading:** 🪨 Caveman — why use many token when few token do trick

**Vấn đề:** Claude mặc định rất "lịch sự":
> "Sure! I'd be happy to help you with that. The reason this is happening is because..."
> *(8–10 token vô nghĩa trước khi vào vấn đề)*

**Giải pháp — Caveman skill:**
- Bắt Claude bỏ hết filler words, giữ nguyên độ chính xác kỹ thuật
- Tiết kiệm ~75% token output → session sống lâu hơn, response nhanh hơn

**Ví dụ so sánh:**

*Normal Claude (69 tokens):*
> "The reason your React component is re-rendering is likely because you're creating a new object reference on each render cycle..."

*Caveman Claude (19 tokens):*
> "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."

**Cài đặt:**
```bash
claude install-skill JuliusBrussee/caveman
```
Trigger: gõ `/caveman` hoặc "less tokens please"

**Note cho designer:** Slide này nên vui, có contrast rõ giữa 2 ví dụ. Có thể dùng icon 🗣️ vs 🪨 như trong repo gốc.

---

### SLIDE 9 — Agents: Giới thiệu khái niệm

**Heading:** Agents — Claude không chỉ trả lời, Claude hành động

**Nội dung:**
- Cho đến giờ: bạn hỏi → Claude trả lời bằng text
- Agent mode: Claude có thể gọi vào hệ thống thực của bạn để lấy dữ liệu, tính toán, rồi mới trả lời
- Bạn định nghĩa **tools** — Claude tự quyết định dùng tool nào, khi nào, với params gì

**Tại sao quan trọng:**
- Không cần viết if-else cho từng câu hỏi
- Claude tự chọn tool phù hợp dựa trên câu hỏi của user
- Có thể gọi nhiều tools trong 1 lần hỏi để tổng hợp thông tin

**Note cho designer:** Slide này là intro khái niệm, giữ đơn giản. Chuẩn bị cho flow diagram ở slide tiếp theo.

---

### SLIDE 10 — Agent Flow Diagram

**Heading:** Agent hoạt động như thế nào?

**Note cho designer: ĐÂY LÀ SLIDE QUAN TRỌNG NHẤT — cần vẽ flow diagram theo đúng cấu trúc dưới đây**

**Flow diagram (top-to-bottom, dạng vertical flowchart):**

```
[USER]
"Tồn kho sản phẩm A còn bao nhiêu?"
        ↓

[CLAUDE]
Nhận câu hỏi + danh sách tools bạn cung cấp
→ Claude suy nghĩ: "Tôi cần dùng tool get_inventory"
        ↓

[CLAUDE → HỆ THỐNG]
Claude trả về:
{ tool: "get_inventory", params: { product: "A" } }
← Frontend/Backend của BẠN thực thi function này
        ↓

[DATABASE]
Database trả về:
{ stock: 120, unit: "cái" }
→ Bạn gửi kết quả này lại cho Claude
        ↓

[CLAUDE]
Claude tổng hợp và trả lời:
"Sản phẩm A còn 120 cái trong kho"
        ↓

[UI]
Render lên UI cho nhân viên
```

**Màu sắc gợi ý cho từng node:**
- USER: màu tím/purple
- CLAUDE: màu xanh dương/blue
- HỆ THỐNG (code block): màu xám/neutral
- DATABASE: màu xanh lá/green
- UI: màu vàng amber/orange

**Key insight cần highlight:** Claude không tự chạy query vào DB — Claude chỉ *ra lệnh* cho hệ thống của bạn. Bạn kiểm soát hoàn toàn những gì Claude được phép làm.

---

### SLIDE 11 — Demo: Inventory Agent (placeholder)

**Heading:** Demo — Agent kiểm tra tồn kho CraziGoods

**Nội dung:**
- Agent nhận câu hỏi tự nhiên từ nhân viên mua hàng
- Tự động gọi API tồn kho → so sánh với lệnh sản xuất đang mở → đề xuất có cần tạo purchase order không
- Toàn bộ logic nằm trong tools definition, không cần hardcode từng case

**Note cho designer:** Slide này chủ yếu là placeholder cho live demo. Có thể để một screenshot mockup UI hoặc chỉ cần text "[ Live Demo ]" với visual đơn giản. Presenter sẽ switch sang màn hình demo thực tế.

---

### SLIDE 12 — Tổng kết

**Heading:** Recap — 4 thứ bạn có thể làm ngay hôm nay

**Nội dung (dạng 4 card hoặc 4 điểm lớn):**

1. **CLAUDE.md** — Tạo file này cho project đang làm, bắt đầu với 3–5 dòng convention cơ bản nhất
2. **`/context` & `/compact`** — Dùng khi thấy Claude bắt đầu "lẫn" trong session dài
3. **Caveman** — Cài `claude install-skill JuliusBrussee/caveman`, gõ `/caveman` khi cần tiết kiệm token
4. **Agents** — Nếu bạn đang build feature nào cần query data → thử wrap nó thành tool cho Claude

**Note cho designer:** Layout 2x2 grid card trông sẽ clean hơn danh sách dọc.

---

### SLIDE 13 — Q&A

**Heading:** Câu hỏi?

**Subtitle:** Hoặc: tool nào trong team mình nên build thành agent đầu tiên?

**Note cho designer:** Slide đơn giản, có thể thêm QR code hoặc link repo caveman để mọi người scan ngay: `https://github.com/JuliusBrussee/caveman`

---

## Ghi chú chung cho Claude Design

- **Consistency:** Giữ color palette và typography nhất quán xuyên suốt tất cả slides
- **Code blocks:** Dùng monospace font, dark background, syntax highlighting nếu có thể
- **Vietnamese text:** Đảm bảo font hỗ trợ tiếng Việt đầy đủ (dấu, ký tự đặc biệt)
- **Flow diagram (Slide 10):** Đây là slide quan trọng nhất về mặt kỹ thuật — ưu tiên clarity hơn decoration
- **Slide 11 (Demo):** Giữ đơn giản, đây chỉ là transition sang live demo
- **Navigation:** Thêm số slide ở góc dưới để presenter dễ theo dõi
