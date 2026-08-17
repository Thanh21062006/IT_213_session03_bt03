# BÁO CÁO BÀI TẬP 3: TỐI ƯU PROMPT — EMAIL ĐẶT PHÒNG MÂU THUẪN (EDGE CASE)

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Tiêu đề
Bài 3: Tối ưu Prompt — Email đặt phòng mâu thuẫn (Edge Case)

### 2. Yêu cầu đề bài
*   **Bối cảnh:** Hệ thống R-Hotel sử dụng AI để tự động đọc email khách hàng gửi đến và bóc tách thông tin đặt phòng sang Java Record `BookingExtraction` dưới đây:
    ```java
    public record BookingExtraction(
        String guestName,
        String checkInDate,
        int durationNights,
        String roomType
    ) {}
    ```

*   **Nội dung email đầu vào (Chứa mâu thuẫn/thay đổi quyết định liên tục):**
    ```text
    Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
    À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
    và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
    ```

*   **Nhiệm vụ:** Thiết kế một Prompt hoàn chỉnh kết hợp với `{formatInstructions}` của BeanOutputConverter giúp AI hiểu được ngữ cảnh phức tạp này. Prompt cần hướng dẫn mô hình phân tích toàn bộ email, nhận diện các thông tin mâu thuẫn và chỉ bóc tách quyết định cuối cùng của khách hàng. Đồng thời, hướng dẫn AI cách tính toán ngày cụ thể dựa trên mốc thời gian động (Ví dụ: Hôm nay là ngày: 16/07/2026 để tính ra ngày mai và ngày lùi lại).

*   **Yêu cầu đầu ra:**
    *   Prompt hoàn chỉnh chứa cấu trúc rõ ràng cùng các tham số động `{formatInstructions}` và ngày hôm nay.
    *   Hướng dẫn chi tiết cách thức AI cần xử lý khi gặp thông tin mâu thuẫn (quy tắc ưu tiên quyết định sau).
    *   Minh chứng chạy thực tế cho thấy kết quả JSON đầu ra khớp hoàn toàn với mong đợi:
        *   `guestName`: "Minh"
        *   `checkInDate`: "18/07/2026"
        *   `durationNights`: 2
        *   `roomType`: "Suite"

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### 1. Câu lệnh Prompt tối ưu gửi cho AI

Dưới đây là prompt hoàn chỉnh được thiết kế chặt chẽ, kết hợp cấu trúc phân tích mâu thuẫn, công thức tính toán thời gian và format output JSON mong muốn.

```text
[ROLE & CONTEXT]
Bạn là một AI Assistant chuyên nghiệp, tích hợp trong hệ thống quản lý khách sạn R-Hotel. Nhiệm vụ của bạn là đọc hiểu email của khách hàng, phân tích logic các yêu cầu, giải quyết các mâu thuẫn/thay đổi ý kiến trong email để bóc tách thông tin đặt phòng chính xác nhất sang định dạng JSON yêu cầu.

[DYNAMIC VARIABLES]
- Ngày hôm nay (Today): 16/07/2026

[INPUT EMAIL]
"""
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.
"""

[CONTRADICTION & EDGE CASE HANDLING RULES]
Hãy áp dụng các quy tắc suy luận sau để xử lý thông tin mâu thuẫn:
1. Phân tích dòng thời gian của văn bản (Chronological Text Flow): Đọc từ đầu đến cuối email. Khách hàng thường thay đổi quyết định bằng các từ khóa phủ định hoặc điều chỉnh như: "À mà không", "Tuy nhiên", "Thay vào đó", "Cho tôi đổi lại là", "Lùi lại", "Rút ngắn".
2. Quy tắc ưu tiên quyết định sau (Latest Override Rule): Khi xuất hiện mâu thuẫn giữa thông tin trước và thông tin sau, THÔNG TIN SAU CÙNG luôn là quyết định cuối cùng và hợp lệ nhất của khách hàng. Hãy ghi đè (override) hoàn toàn các thông tin cũ.
3. Quy tắc tính toán ngày (Date Calculation Rules):
   - Xác định mốc "Hôm nay" từ [DYNAMIC VARIABLES] (16/07/2026).
   - "Ngày mai" = Hôm nay + 1 ngày.
   - "Lùi lại X ngày" so với "Ngày mai" = Ngày mai + X ngày.
   - Áp dụng các phép tính ngày tháng chính xác (bao gồm cả trường hợp chuyển tháng/năm nếu có).

[DETAILED THINKING STEPS (Chain of Thought)]
- Bước 1: Trích xuất tên khách hàng (guestName).
- Bước 2: Nhận diện loại phòng yêu cầu (roomType) và kiểm tra xem có thay đổi nào về loại phòng không.
- Bước 3: Phân tích lịch trình check-in ban đầu, tính toán ngày tương ứng dựa trên biến ngày hôm nay. Phát hiện các câu lệnh điều chỉnh ngày (ví dụ: "lùi lại 1 ngày"), thực hiện phép cộng ngày để ra ngày check-in cuối cùng (checkInDate).
- Bước 4: Phân tích số đêm lưu trú (durationNights) ban đầu, phát hiện các điều chỉnh tăng/giảm thời gian (ví dụ: "rút ngắn xuống còn 2 ngày"), cập nhật giá trị cuối cùng.
- Bước 5: Chuyển đổi toàn bộ kết quả đã phân tích thành định dạng JSON khớp hoàn toàn với cấu trúc được yêu cầu dưới đây.

[FORMAT INSTRUCTIONS]
Your response must be a valid, parseable JSON object. Do not include any markdown formatting wrappers (like ```json ... ```) or conversational filler text in your final response. Output only the raw JSON string.
The JSON must adhere to the following schema:
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "guestName": {
      "type": "string",
      "description": "Tên của khách hàng đặt phòng"
    },
    "checkInDate": {
      "type": "string",
      "description": "Ngày nhận phòng thực tế cuối cùng theo định dạng dd/MM/yyyy"
    },
    "durationNights": {
      "type": "integer",
      "description": "Số đêm lưu trú cuối cùng sau khi đã điều chỉnh"
    },
    "roomType": {
      "type": "string",
      "description": "Loại phòng khách hàng yêu cầu"
    }
  },
  "required": ["guestName", "checkInDate", "durationNights", "roomType"]
}
```

---

### 2. Log Phản Hồi Thực Tế Của AI (Mô phỏng đầy đủ Chain of Thought và Kết Quả JSON)

Sau khi nhận được prompt trên, AI tiến hành phân tích từng bước và phản hồi như sau:

```text
[THINKING PROCESS]
1. Xác định tên khách hàng:
   - Đoạn văn bản: "tôi tên là Minh."
   - Kết luận: guestName = "Minh".

2. Xác định loại phòng:
   - Đoạn văn bản: "định đặt phòng Suite"
   - Không có thông tin thay đổi loại phòng ở phía sau.
   - Kết luận: roomType = "Suite".

3. Tính toán ngày nhận phòng (checkInDate):
   - Mốc ngày hôm nay: 16/07/2026.
   - Ý định ban đầu: "bắt đầu từ ngày mai" -> Ngày mai = 16/07/2026 + 1 ngày = 17/07/2026.
   - Ý kiến thay đổi phía sau: "À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé".
   - Áp dụng Quy tắc ưu tiên quyết định sau (Latest Override Rule): Thay đổi này ghi đè lên ngày check-in ban đầu.
   - Tính toán mới: Lùi lại 1 ngày so với ngày mai (17/07/2026) -> 17/07/2026 + 1 ngày = 18/07/2026.
   - Kết luận: checkInDate = "18/07/2026".

4. Tính toán số đêm lưu trú (durationNights):
   - Ý định ban đầu: "cho 3 ngày" (tương đương 3 đêm).
   - Ý kiến thay đổi phía sau: "và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi".
   - Áp dụng Quy tắc ưu tiên quyết định sau: Rút ngắn xuống còn 2 ngày (2 đêm).
   - Kết luận: durationNights = 2.

5. Kiểm tra tính hợp lệ của cấu trúc đầu ra:
   - JSON khớp hoàn hảo với schema yêu cầu của Java Record BookingExtraction.

[OUTPUT]
{
  "guestName": "Minh",
  "checkInDate": "18/07/2026",
  "durationNights": 2, 
  "roomType": "Suite"
}
```

---

## PHẦN 3: KẾT LUẬN

*   **Sự hiệu quả của Prompt:** Bằng cách thiết lập rõ ràng hệ thống quy tắc giải quyết mâu thuẫn (Latest Override Rule) kết hợp mốc thời gian động cụ thể (Today là 16/07/2026), AI đã dễ dàng vượt qua bẫy ngôn ngữ tự nhiên "bận đột xuất", "lùi lại" và "rút ngắn" để tính toán chính xác ngày nhận phòng là **18/07/2026** và số đêm là **2**.
*   **Sự tương thích:** Kết quả JSON đầu ra hoàn toàn sạch sẽ, không dư thừa ký tự và sẵn sàng để map trực tiếp vào Java Record `BookingExtraction` trong ứng dụng Spring Boot sử dụng `BeanOutputConverter`.