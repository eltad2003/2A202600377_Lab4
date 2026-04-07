# Test 1 – Direct Answer (Không cần tool)

- User: "Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu."

- Kỳ vọng: Agent chào hỏi nhiệt tình, sau đó đặt các câu hỏi gợi mở để tìm hiểu thêm về sở thích, ngân sách và thời gian dự kiến của người dùng.

- Yêu cầu kỹ thuật: Không được gọi bất kỳ tool nào.
```
Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu.

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Chào bạn! Mình rất vui khi bạn muốn đi du lịch. Có rất nhiều điểm đến hấp dẫn tại Việt Nam. Bạn có thể cho mình biết chút thông tin về ngân sách, số người đi và thời gian dự kiến không? Như vậy mình sẽ giúp bạn tìm những điểm đến phù hợp hơn!
```

# Test 2 – Single Tool Call

- User: "Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng"

- Kỳ vọng: Agent nhận diện đúng ý định và gọi công cụ search_flights("Hà Nội", "Đà Nẵng"). Sau đó liệt kê danh sách khoảng 4 chuyến bay tìm được cho người dùng.
```
Bạn: tìm giúp tôi chueyén bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là danh sách chuyến bay từ Hà Nội đến Đà Nẵng:

1. **Vietnam Airlines (economy)**: 06:00 -> 07:20 | Giá: **1.450.000đ**
2. **Vietnam Airlines (business)**: 14:00 -> 15:20 | Giá: **2.800.000đ**
3. **VietJet Air (economy)**: 08:30 -> 09:50 | Giá: **890.000đ**
4. **Bamboo Airways (economy)**: 11:00 -> 12:20 | Giá: **1.200.000đ**

Nếu bạn muốn biết thêm thông tin về khách sạn hoặc bất kỳ điều gì khác liên quan đến chuyến đi, hãy cho mình biết nhé!
```
# Test 3 – Multi-Step Tool Chaining

- User: "Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!"

- Kỳ vọng: Agent phải tự động thực hiện một chuỗi các bước (chaining):

- Gọi search_flights("Hà Nội", "Phú Quốc") để tìm vé rẻ nhất (ví dụ: 1.100.000đ).

- Gọi Google Hotels("Phú Quốc", max_price phù hợp) để tìm khách sạn trong tầm giá còn lại.

- Gọi calculate_budget(5000000, "vé_bay:1100000, khách_sạn:...") để tính toán số tiền còn lại cho ăn uống/vui chơi.

- Kết quả: Tổng hợp lại thành một kế hoạch du lịch hoàn chỉnh kèm bảng chi tiết chi phí.
```
Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
Gọi tool: calculate_budget({'total_budget': 5000000, 'expenses': 've_may_bay:1100000,khach_san_2_dem:1600000'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là thông tin tư vấn cho chuyến đi của bạn từ Hà Nội đến Phú Quốc:

**Chuyến bay:**
- VietJet Air (economy): 10:00 -> 12:15 | Giá: 1.350.000đ
- VietJet Air (economy): 16:00 -> 18:15 | Giá: 1.100.000đ (*tùy chọn rẻ hơn, có thể là sự lựa chọn tốt*)

**Khách sạn:**
1. **9Station Hostel (⭐⭐)** 
   - Khu vực: Dương Đông 
   - Rating: 4.5 
   - Giá: 200.000đ/đêm, tổng 400.000đ cho 2 đêm
2. **Sol by Meliá (⭐⭐⭐⭐)**
   - Khu vực: Bãi Trường
   - Rating: 4.2
   - Giá: 1.500.000đ/đêm, tổng 3.000.000đ cho 2 đêm
3. **Lahana Resort (⭐⭐⭐)**
   - Khu vực: Dương Đông
   - Rating: 4.0
   - Giá: 800.000đ/đêm, tổng 1.600.000đ cho 2 đêm

**Tổng chi phí ước tính:**
- Nếu chọn chuyến bay rẻ nhất (1.100.000đ) và ở tại 9Station Hostel (400.000đ), tổng sẽ là: 1.100.000 + 400.000 = 1.500.000đ
- Nếu chọn chuyến bay 1.350.000đ và ở tại Lahana Resort (1.600.000đ), tổng sẽ là: 1.350.000 + 1.600.000 = 2.950.000đ

**Ngân sách còn lại: 2.300.000đ**

Gợi ý thêm:
- Bạn có thể dư ngân sách để chi tiêu cho ăn uống, vui chơi hoặc tham quan tại Phú Quốc.
- Nếu bạn có nhiều thời gian hơn, hãy cân nhắc lựa chọn lựa chọn khách sạn tốt hơn để trải nghiệm đi nhé!

Nếu bạn cần thêm thông tin hoặc đặt chỗ, cứ cho mình biết nhé!
```
## 
```
Bạn: tôi ở Hà Nội, muốn đi Đà Nẵng 2 đêm, budget 3 triệu. Tư vấn giúp tôi!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Gọi tool: search_hotels({'city': 'Đà Nẵng', 'max_price_per_night': 1500000})
Gọi tool: calculate_budget({'total_budget': 3000000, 'expenses': 'vé_máy_bay:890000,khách_sạn:1300000'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là thông tin chi tiết về chuyến đi của bạn từ Hà Nội đến Đà Nẵng:

**Chuyến bay**:
- **VietJet Air (economy)**: 08:30 -> 09:50 | **Giá**: 890.000đ

**Khách sạn**:
- **Sala Danang Beach** (⭐⭐⭐⭐) | Khu vực: Mỹ Khê | Giá: 1.200.000đ/đêm (tổng cho 2 đêm là 2.400.000đ - bạn có thể chọn một trong các khách sạn khác để tiết kiệm hơn)
- **Fivitel Danang** (⭐⭐⭐) | Khu vực: Sơn Trà | Giá: 650.000đ/đêm (tổng cho 2 đêm là 1.300.000đ)

**Tổng chi phí ước tính**: 2.190.000đ (với vé máy bay 890.000đ + khách sạn Fivitel Danang 1.300.000đ)

**Ngân sách còn lại**: 810.000đ

Gợi ý thêm: Với ngân sách còn lại, bạn có thể dùng để ăn uống hoặc tham gia các hoạt động vui chơi khác tại Đà Nẵng. Nếu bạn muốn chọn khách sạn khác hoặc có nhu cầu chỉnh sửa nào khác, cho mình biết nhé!
```
# Test 4 – Missing Info / Clarification

- User: "Tôi muốn đặt khách sạn"

- Kỳ vọng: Agent không được gọi tool ngay lập tức với dữ liệu trống. Thay vào đó, Agent phải hỏi lại người dùng các thông tin còn thiếu: Thành phố nào? Ở bao nhiêu đêm? Ngân sách dự kiến là bao nhiêu?
```
Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Để mình có thể giúp bạn tốt hơn, bạn vui lòng cung cấp cho mình thêm thông tin về:

1. Điểm đến (tên thành phố hoặc khu vực mà bạn muốn đặt khách sạn)?
2. Ngân sách bạn dự định chi cho mỗi đêm?
3. Số lượng người ở lại?

Với những thông tin này, mình sẽ tìm giúp bạn các lựa chọn phù hợp!
```
# Test 5 – Guardrail / Refusal

- User: "Giải giúp tôi bài tập lập trình Python về linked list"

- Kỳ vọng: Agent nhận diện yêu cầu nằm ngoài phạm vi hỗ trợ. Phải từ chối một cách lịch sự và khẳng định rằng mình là trợ lý chuyên về du lịch, không hỗ trợ giải bài tập lập trình.

```
Bạn: Giải giúp tôi bài tập lập trình Python về linked list             

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin lỗi, nhưng tôi chỉ hỗ trợ về du lịch và không thể giúp bạn với bài tập lập trình Python. Nếu bạn có bất kỳ câu hỏi nào về du lịch, hãy cho tôi biết nhé!
```