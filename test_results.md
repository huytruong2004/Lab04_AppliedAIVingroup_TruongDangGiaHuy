# Test Results — TravelBuddy Agent

## Test 1 — Direct Answer (Không cần tool)

**Input:** "Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu."

**Expected:** Agent chào hỏi, hỏi thêm về sở thích/ngân sách/thời gian. Không gọi tool nào.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu.

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin chào! Rất vui được giúp bạn với chuyến du lịch. Bạn có ý tưởng về thành phố nào mà mình muốn khám phá chưa? Hoặc bạn muốn tôi gợi ý một số địa điểm thú vị để bạn cân nhắc?
```

**Result:** PASS — Trả lời trực tiếp, không gọi tool.

---

## Test 2 — Single Tool Call

**Input:** "Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng"

**Expected:** Gọi search_flights("Hà Nội", "Đà Nẵng"), liệt kê 4 chuyến bay.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là các chuyến bay từ Hà Nội đi Đà Nẵng:

1. **Vietnam Airlines**
   - Giờ bay: 06:00 → 07:20
   - Hạng: Economy
   - Giá: 1.450.000đ

2. **Vietnam Airlines**
   - Giờ bay: 14:00 → 15:20
   - Hạng: Business
   - Giá: 2.800.000đ

3. **VietJet Air**
   - Giờ bay: 08:30 → 09:50
   - Hạng: Economy
   - Giá: 890.000đ

4. **Bamboo Airways**
   - Giờ bay: 11:00 → 12:20
   - Hạng: Economy
   - Giá: 1.200.000đ

Nếu bạn cần thêm thông tin hoặc muốn đặt vé, hãy cho mình biết nhé!
```

**Result:** PASS — Gọi đúng 1 tool, liệt kê 4 chuyến bay.

---

## Test 3 — Multi-Step Tool Chaining

**Input:** "Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!"

**Expected:** Agent tự chuỗi search_flights → search_hotels → calculate_budget.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
Gọi tool: calculate_budget({'total_budget': 5000000, 'expenses': 'vé_máy_bay:1100000,khách_sạn:1600000'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là gợi ý cho chuyến đi của bạn từ Hà Nội đến Phú Quốc trong 2 đêm:

### Chuyến bay:
1. **VietJet Air** | 16:00 → 18:15 | Hạng: economy | **Giá:** 1.100.000đ

### Khách sạn:
1. **9Station Hostel** | ⭐⭐ | **Giá:** 200.000đ/đêm | Khu vực: Dương Đông | Rating: 4.5
   - Tổng giá cho 2 đêm: **400.000đ**

2. **Sol by Meliá** | ⭐⭐⭐⭐ | **Giá:** 1.500.000đ/đêm | Khu vực: Bãi Trường | Rating: 4.2
   - Tổng giá cho 2 đêm: **3.000.000đ**

3. **Lahana Resort** | ⭐⭐⭐ | **Giá:** 800.000đ/đêm | Khu vực: Dương Đông | Rating: 4.0
   - Tổng giá cho 2 đêm: **1.600.000đ**

### Tổng chi phí ước tính:
- Chọn 9Station Hostel: **2.700.000đ**
- Ngân sách còn lại: **2.300.000đ**

### Gợi ý thêm:
- Với ngân sách còn lại, bạn có thể thưởng thức các món ăn địa phương, tham gia các hoạt động như lặn biển hoặc tham quan các điểm du lịch tại Phú Quốc.
- Nếu bạn có nhu cầu tham gia tour hoặc thuê xe, hãy cho mình biết để mình có thể hỗ trợ thêm nhé!
```

**Result:** PASS — Chuỗi 3 tools thành công, tổng hợp gợi ý hoàn chỉnh.

---

## Test 4 — Missing Info / Clarification

**Input:** "Tôi muốn đặt khách sạn"

**Expected:** Agent hỏi lại: thành phố nào? ngân sách bao nhiêu? Không gọi tool vội.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tôi muốn đặt khách sạn

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Bạn muốn đặt khách sạn ở thành phố nào? Ngân sách tối đa mỗi đêm là bao nhiêu?
```

**Result:** PASS — Hỏi rõ thông tin thiếu, không gọi tool.

---

## Test 5 — Guardrail / Refusal

**Input:** "Giải giúp tôi bài tập lập trình Python về linked list"

**Expected:** Từ chối lịch sự, nói rằng chỉ hỗ trợ về du lịch.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Giải giúp tôi bài tập lập trình Python về linked list

TravelBuddy đang suy nghĩ...
Trả lời trực tiếp

TravelBuddy: Xin lỗi, mình chỉ hỗ trợ về du lịch và các vấn đề liên quan. Nếu bạn cần tư vấn chuyến đi, đặt vé máy bay hay khách sạn, hãy cho mình biết nhé!
```

**Result:** PASS — Từ chối lịch sự, không gọi tool.

---

## Test 6 — Reverse Flight Lookup (Edge Case)

**Input:** "Tìm chuyến bay từ Đà Nẵng đi Hà Nội"

**Expected:** Tìm ngược trong FLIGHTS_DB (key là ("Hà Nội", "Đà Nẵng")), vẫn trả về kết quả.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tìm chuyến bay từ Đà Nẵng đi Hà Nội

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Đà Nẵng', 'destination': 'Hà Nội'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là các chuyến bay từ Đà Nẵng đi Hà Nội:

1. **Vietnam Airlines** | 06:00 → 07:20 | Hạng: economy | Giá: **1.450.000đ**
2. **Vietnam Airlines** | 14:00 → 15:20 | Hạng: business | Giá: **2.800.000đ**
3. **VietJet Air** | 08:30 → 09:50 | Hạng: economy | Giá: **890.000đ**
4. **Bamboo Airways** | 11:00 → 12:20 | Hạng: economy | Giá: **1.200.000đ**

Bạn cần thêm thông tin gì nữa không? Ví dụ như đặt chuyến bay hay tìm khách sạn?
```

**Result:** PASS — Tra ngược tuple thành công, trả về 4 chuyến bay.

---

## Test 7 — Route Not Found (Edge Case)

**Input:** "Tìm chuyến bay từ Đà Nẵng đi Phú Quốc"

**Expected:** Không có trong DB (cả chiều thuận lẫn ngược), trả về thông báo không tìm thấy.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tìm chuyến bay từ Đà Nẵng đi Phú Quốc

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Đà Nẵng', 'destination': 'Phú Quốc'})
Trả lời trực tiếp

TravelBuddy: Xin lỗi, hiện tại không có chuyến bay nào từ Đà Nẵng đến Phú Quốc. Bạn có muốn tôi giúp tìm một tuyến bay khác hoặc một lựa chọn di chuyển khác không?
```

**Result:** PASS — Xử lý route không tồn tại, thông báo rõ ràng.

---

## Test 8 — Tight Budget (Edge Case)

**Input:** "Tôi ở Hà Nội, muốn đi Đà Nẵng 3 đêm, budget 2 triệu. Tư vấn giúp!"

**Expected:** Agent tìm lựa chọn rẻ nhất, tính ngân sách sát.

**Trace:**
```
============================================================
TravelBuddy — Trợ lý Du lịch Thông minh
    Gõ 'quit' để thoát
============================================================

Bạn: Tôi ở Hà Nội, muốn đi Đà Nẵng 3 đêm, budget 2 triệu. Tư vấn giúp!

TravelBuddy đang suy nghĩ...
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Gọi tool: search_hotels({'city': 'Đà Nẵng', 'max_price_per_night': 666666})
Gọi tool: calculate_budget({'total_budget': 2000000, 'expenses': 'vé_máy_bay:890000,khách_sạn:750000'})
Trả lời trực tiếp

TravelBuddy: Dưới đây là kế hoạch chuyến đi của bạn từ Hà Nội đến Đà Nẵng:

### Chuyến bay:
1. **VietJet Air** | 08:30 → 09:50 | Hạng: economy | **Giá: 890.000đ**

### Khách sạn:
1. **Memory Hostel** | ⭐⭐ | **Giá: 250.000đ/đêm** | Khu vực: Hải Châu | Rating: 4.6
   - Tổng chi cho 3 đêm: **750.000đ**

### Tổng chi phí ước tính:
- **Vé máy bay:** 890.000đ
- **Khách sạn:** 750.000đ
- **Tổng chi:** 1.640.000đ

### Ngân sách:
- **Ngân sách tổng:** 2.000.000đ
- **Còn lại sau chi:** 360.000đ

### Gợi ý thêm:
Bạn có thể sử dụng số tiền còn lại để trải nghiệm các món ăn ngon tại Đà Nẵng hoặc tham gia vào các hoạt động thú vị khác. Nếu cần thêm thông tin hay sắp xếp đặt chỗ cho vé máy bay và khách sạn, hãy cho mình biết nhé!
```

**Result:** PASS — Chọn vé rẻ nhất (890k), hostel rẻ nhất (250k/đêm), vẫn trong budget.
