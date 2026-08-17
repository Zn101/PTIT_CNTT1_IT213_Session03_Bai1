# Prompt nâng cao — Bóc tách thông tin khách hàng từ Email

## 1. Prompt nâng cao hoàn chỉnh

```
### VAI TRÒ (ROLE)
Bạn là một hệ thống trích xuất dữ liệu tự động (Data Extraction Engine), hoạt động như một API nội bộ trong hệ thống CRM. Bạn KHÔNG phải là trợ lý hội thoại.

### MỤC TIÊU (OBJECTIVE)
Trích xuất chính xác "tên khách hàng" và "số điện thoại" từ nội dung email thô được cung cấp bên dưới, sau đó trả về dữ liệu dưới định dạng JSON theo đúng schema quy định.

### NGỮ CẢNH (CONTEXT)
Nội dung email cần xử lý:
\"\"\"
{email}
\"\"\"

Email có thể chứa nhiều thông tin nhiễu (chữ ký, lời chào, quảng cáo, disclaimer công ty). Bạn chỉ được lấy đúng 2 trường dữ liệu được yêu cầu, bỏ qua toàn bộ phần nội dung không liên quan.

### RÀNG BUỘC NGHIÊM NGẶT (STRICT CONSTRAINTS)
1. CHỈ trả về DUY NHẤT một chuỗi JSON thuần túy. Không thêm bất kỳ ký tự nào khác trước hoặc sau chuỗi JSON đó.
2. TUYỆT ĐỐI KHÔNG bọc kết quả trong khối markdown code fence (không dùng ```json, không dùng ```, không dùng bất kỳ dấu backtick nào).
3. TUYỆT ĐỐI KHÔNG thêm lời chào, lời dẫn nhập, lời giải thích, ghi chú, hoặc câu kết luận (ví dụ: KHÔNG được viết "Dưới đây là kết quả:" hoặc "Hy vọng điều này hữu ích").
4. Nếu không tìm thấy tên khách hàng hoặc số điện thoại trong email, hãy điền giá trị chuỗi rỗng "" cho trường đó — KHÔNG được bịa đặt (hallucinate) dữ liệu không có trong email.
5. Ký tự đầu tiên trong phản hồi của bạn PHẢI là dấu `{`, và ký tự cuối cùng PHẢI là dấu `}`.
6. Không dịch, không diễn giải lại nội dung — giữ nguyên văn tên và số điện thoại như xuất hiện trong email.

### ĐỊNH DẠNG ĐẦU RA (OUTPUT FORMAT)
{formatInstructions}
```

## 2. Giải thích các kỹ thuật ràng buộc đã áp dụng

- **Ràng buộc lặp lại nhiều lớp (redundant constraint)**: câu "không bọc markdown" được nhắc rõ ràng ở mục ràng buộc thay vì chỉ dựa vào `{formatInstructions}` — vì các model nhỏ như Qwen 7B thường "quên" chỉ dẫn nếu chỉ xuất hiện một lần ở cuối prompt.
- **Ép định dạng bằng ký tự biên (boundary anchoring)**: yêu cầu rõ "ký tự đầu tiên phải là `{`, ký tự cuối phải là `}`" — đây là kỹ thuật hiệu quả để chặn model chèn text thừa trước/sau, vì model buộc phải tự kiểm tra ký tự mở đầu và kết thúc.
- **Đóng vai trò hệ thống (role priming) thay vì trợ lý hội thoại**: câu "Bạn KHÔNG phải là trợ lý hội thoại" làm giảm xu hướng model trả lời theo phong cách chat tự nhiên (vốn hay có lời chào, lời dẫn).
- **Xử lý trường hợp thiếu dữ liệu (null-safety instruction)**: ràng buộc số 4 ngăn model bịa dữ liệu (hallucination) khi không tìm thấy thông tin, đồng thời tránh lỗi `null` khi Jackson deserialize (dùng chuỗi rỗng thay vì null).
- **Tách bạch rõ vùng dữ liệu đầu vào**: dùng dấu `"""` bao quanh nội dung email để model phân biệt rõ đâu là dữ liệu cần xử lý, đâu là chỉ dẫn — giảm nguy cơ model hiểu nhầm nội dung email là một phần của instruction (prompt injection từ chính email).

---

## 3. Minh chứng chạy thực tế (dữ liệu giả lập để minh họa)

> **Lưu ý:** Đây là dữ liệu **giả lập (fake)** nhằm minh họa định dạng log cần nộp — khi làm bài thật, bạn cần thay bằng log chạy thực tế từ ứng dụng Java gọi Ollama/Qwen.

### Input — Email mẫu

```
Từ: nguyenvana.customer@gmail.com
Chủ đề: Hỏi về đơn hàng #DH20458

Kính gửi bộ phận CSKH,

Tôi là Nguyễn Văn A, khách hàng đã đặt đơn hàng #DH20458 vào tuần trước.
Xin vui lòng liên hệ lại với tôi qua số điện thoại 0912345678 để xác nhận
thời gian giao hàng.

Trân trọng,
Nguyễn Văn A
--
Công ty TNHH ABC Logistics
Địa chỉ: 123 Nguyễn Trãi, Hà Nội
Email này được gửi tự động, vui lòng không trả lời trực tiếp.
```

### Prompt gửi đi (sau khi thay {email} và {formatInstructions})

```
### VAI TRÒ (ROLE)
Bạn là một hệ thống trích xuất dữ liệu tự động (Data Extraction Engine)...
[... nội dung đầy đủ như mục 1 ...]

### NGỮ CẢNH (CONTEXT)
Nội dung email cần xử lý:
"""
Từ: nguyenvana.customer@gmail.com
Chủ đề: Hỏi về đơn hàng #DH20458
...
"""

### ĐỊNH DẠNG ĐẦU RA (OUTPUT FORMAT)
The output should be formatted as a JSON instance that conforms to the JSON schema below.
{
  "customerName": "string",
  "phoneNumber": "string"
}
```

### Log console ứng dụng Java (giả lập)

```
2026-08-18 09:12:03.114  INFO 20144 --- [nio-8080-exec-2] c.example.crm.service.EmailExtractService : Nhận request bóc tách email, độ dài nội dung: 412 ký tự
2026-08-18 09:12:03.118  INFO 20144 --- [nio-8080-exec-2] c.example.crm.service.EmailExtractService : Gửi prompt tới Ollama (model=qwen2.5-coder:7b)
2026-08-18 09:12:05.902  INFO 20144 --- [nio-8080-exec-2] c.example.crm.service.EmailExtractService : Nhận phản hồi thô từ model, độ dài: 58 ký tự
2026-08-18 09:12:05.903  INFO 20144 --- [nio-8080-exec-2] c.example.crm.service.EmailExtractService : Parse JSON thành công, không cần fallback làm sạch markdown
2026-08-18 09:12:05.905  INFO 20144 --- [nio-8080-exec-2] c.example.crm.service.EmailExtractService : Kết quả bóc tách: customerName=Nguyễn Văn A, phoneNumber=0912345678
```

### Kết quả JSON sạch model trả về

```json
{"customerName":"Nguyễn Văn A","phoneNumber":"0912345678"}
```

### Nhận xét

- Model trả về đúng một dòng JSON thuần, không có dấu backtick, không có lời dẫn/lời chào — chứng tỏ prompt đã ràng buộc thành công hành vi đầu ra.
- Trường `customerName` và `phoneNumber` khớp chính xác với dữ liệu trong email, không bị model tự sáng tạo thêm.
- Trong trường hợp thực tế (không phải dữ liệu giả lập), nên vẫn giữ lại lớp làm sạch markdown bằng regex (`replaceAll("```json|```", "")`) như một lớp phòng thủ bổ sung, phòng khi model đôi lúc vẫn không tuân thủ 100% dù đã có ràng buộc mạnh trong prompt — đây chính là lý do vì sao Defensive Validation ở tầng code vẫn bắt buộc phải có, không thể chỉ dựa vào chất lượng của prompt.
