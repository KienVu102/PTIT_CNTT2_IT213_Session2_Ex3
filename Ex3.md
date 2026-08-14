# BÀI LÀM: BÀI 3 - PHÂN TÍCH TÀI CHÍNH & CHI PHÍ AI

---

## 1. TÍNH TOÁN CHI PHÍ LÝ THUYẾT (HÀNG NGÀY VÀ HÀNG THÁNG)

### 1.1. Thống kê tổng số lượng Token
* **Số lượng hóa đơn xử lý:** $10,000$ hóa đơn/ngày.
* **Tổng số Input Tokens hàng ngày:** 
  $$10,000 \times 1,500 \text{ tokens} = 15,000,000 \text{ tokens} = 15 \text{ Million (1M) tokens}$$
* **Tổng số Output Tokens hàng ngày:** 
  $$10,000 \times 500 \text{ tokens} = 5,000,000 \text{ tokens} = 5 \text{ Million (1M) tokens}$$

---

### 1.2. Chi phí Mô hình A (Direct API - DeepSeek Chat)
* **Bảng giá:** Input: $\$0.14 / 1\text{M}$ tokens | Output: $\$0.28 / 1\text{M}$ tokens

* **Chi phí hàng ngày:**
  * Chi phí Input: $15\text{M} \times \$0.14 = \$2.10$
  * Chi phí Output: $5\text{M} \times \$0.28 = \$1.40$
  * **Tổng chi phí 1 ngày (Mô hình A):** $\$2.10 + \$1.40 = \$3.50$ / ngày

* **Chi phí hàng tháng (30 ngày):**
  $$\$3.50 \times 30 = \$105.00 \text{ / tháng}$$

---

### 1.3. Chi phí Mô hình B (API Aggregator - OpenRouter Gemini 2.5 Flash)
* **Bảng giá:** Input: $\$0.075 / 1\text{M}$ tokens | Output: $\$0.30 / 1\text{M}$ tokens

* **Chi phí hàng ngày:**
  * Chi phí Input: $15\text{M} \times \$0.075 = \$1.125$
  * Chi phí Output: $5\text{M} \times \$0.30 = \$1.50$
  * **Tổng chi phí 1 ngày (Mô hình B lý thuyết):** $\$1.125 + \$1.50 = \$2.625$ / ngày

* **Chi phí hàng tháng (30 ngày):**
  $$\$2.625 \times 30 = \$78.75 \text{ / tháng}$$

---

## 2. TÍNH TOÁN CHI PHÍ THỰC TẾ CHO MÔ HÌNH B (CÓ TÍNH TỈ LỆ LỖI/RETRY)

### 2.1. Yếu tố ảnh hưởng
* Tỉ lệ lỗi/mất kết nối của API Aggregator: $0.5\%$.
* Tốn thêm $5\%$ tổng số token đầu vào (Input tokens) hàng ngày do cơ chế Retry.

### 2.2. Tính toán lượng Token điều chỉnh
* **Lượng Input Tokens phát sinh thêm do Retry:**
  $$15,000,000 \times 5\% = 750,000 \text{ tokens} = 0.75\text{M tokens}$$
* **Tổng Input Tokens thực tế:**
  $$15\text{M} + 0.75\text{M} = 15.75\text{M tokens / ngày}$$
* **Tổng Output Tokens:** Giữ nguyên $5\text{M tokens / ngày}$ (do các lượt thất bại không sinh ra đủ response hoàn chỉnh hoặc retry từ đầu).

### 2.3. Chi phí thực tế điều chỉnh cho Mô hình B
* **Chi phí hàng ngày thực tế:**
  * Chi phí Input thực tế: $15.75\text{M} \times \$0.075 = \$1.18125$
  * Chi phí Output thực tế: $5\text{M} \times \$0.30 = \$1.50$
  * **Tổng chi phí thực tế 1 ngày:** $\$1.18125 + \$1.50 = \$2.68125$ / ngày

* **Chi phí hàng tháng thực tế (30 ngày):**
  $$\$2.68125 \times 30 = \$80.4375 \text{ (khoảng } \$80.44 \text{) / tháng}$$

---

## 3. BẢNG SO SÁNH TỔNG HỢP CHI PHÍ

| Chỉ tiêu | Mô hình A (DeepSeek Chat) | Mô hình B (Lý thuyết) | Mô hình B (Thực tế + Retry) |
| :--- | :---: | :---: | :---: |
| **Chi phí Input / ngày** | $\$2.10$ | $\$1.125$ | $\$1.18125$ |
| **Chi phí Output / ngày** | $\$1.40$ | $\$1.50$ | $\$1.50$ |
| **Tổng chi phí / ngày** | **$\$3.50$** | **$\$2.625$** | **$\$2.68125$** |
| **Tổng chi phí / tháng (30 ngày)** | **$\$105.00$** | **$\$78.75$** | **$\$80.4375$** |

> **Chênh lệch tài chính:** Mô hình B thực tế tiết kiệm hơn Mô hình A khoảng **$\$24.56$ / tháng** (tiết kiệm ~23.4% chi phí hoạt động).

---

## 4. PHÂN TÍCH KIẾN TRÚC PHI TÀI CHÍNH (TRADE-OFF ANALYSIS)

Mặc dù Mô hình B tối ưu chi phí hơn về mặt con số, quyết định lựa chọn kiến trúc lâu dài cho hệ thống R-Logistics cần cân nhắc kỹ các yếu tố phi tài chính dưới đây:

### 4.1. Độ trễ (Latency) & Trải nghiệm hệ thống
* **Mô hình A (Direct API):** Kết nối trực tiếp máy chủ R-Logistics $\rightarrow$ DeepSeek API. Giảm bớt 1 chặng trung gian (hop network), giúp phản hồi nhanh hơn, độ trễ ổn định.
* **Mô hình B (API Aggregator):** Kết nối R-Logistics $\rightarrow$ OpenRouter $\rightarrow$ Google Gemini API. Việc đi qua nhà trung gian OpenRouter tạo thêm **Network Latency** và nguy cơ "nghẽn cổ đao" (bottleneck) tại hạ tầng của bên thứ ba.

### 4.2. SLA & Độ ổn định (Reliability)
* **Mô hình A (Direct API):** Làm việc trực tiếp với nhà cung cấp chính thức, hưởng cam kết SLA cao từ nhà phát triển mô hình. Khi có sự cố, việc tra cứu log và nhận hỗ trợ kỹ thuật diễn ra nhanh chóng.
* **Mô hình B (API Aggregator):** Đi kèm rủi ro **Double-Failure Rate** (Sự cố có thể đến từ phía OpenRouter hoặc từ phía Google Gemini). Tỉ lệ lỗi $0.5\%$ gây ra retry không chỉ làm tăng chi phí mà còn làm gián đoạn luồng xử lý tự động hóa hóa đơn của hệ thống R-Logistics.

### 4.3. Phụ thuộc nhà cung cấp (Vendor Lock-in) & Khả năng linh hoạt
* **Mô hình A (Direct API):** Tốn công sức hơn nếu muốn đổi sang nhà cung cấp khác (cần cập nhật lại API Key, SDK và chuẩn định dạng request).
* **Mô hình B (API Aggregator):** **Thắng thế tuyệt đối về tính linh hoạt.** Vì OpenRouter cung cấp chuẩn API tương thích OpenAI, R-Logistics có thể dễ dàng chuyển đổi qua lại giữa hàng trăm mô hình khác nhau (Gemini, Claude, Llama, GPT-4o) chỉ bằng cách đổi tên Model trong cấu hình properties mà không cần sửa code.

### 4.4. Tính bảo mật & Luân chuyển dữ liệu (Data Privacy & Compliance)
* **Mô hình A:** Dữ liệu hóa đơn doanh nghiệp chỉ đi qua 1 bên xử lý duy nhất (DeepSeek).
* **Mô hình B:** Dữ liệu hóa đơn phải truyền qua hạ tầng trung gian của OpenRouter trước khi tới Google. Đối với ngành Logistics xử lý nhiều thông tin nhạy cảm của khách hàng/hóa đơn, việc truyền dữ liệu qua bên thứ ba trung gian cần được kiểm duyệt chính sách bảo mật cẩn trọng.

---

## 5. KẾT LUẬN & ĐỀ XUẤT CỦA KỸ SƯ GIẢI PHÁP

1. **Khuyên dùng Mô hình B (OpenRouter / Gemini 2.5 Flash)** ở giai đoạn hiện tại nếu R-Logistics ưu tiên tối ưu ngân sách và muốn giữ tính linh hoạt cao để thử nghiệm các mô hình AI mới. Mức tiết kiệm ~23.4% là đáng kể khi quy mô hóa đơn tăng lên hàng triệu bản ghi trong tương lai.
2. **Giải pháp giảm thiểu rủi ro cho Mô hình B:**
   * Cấu hình cơ chế **Fallback Mechanism** (Cầu chì chuyển mạch): Nếu OpenRouter gặp sự cố hoặc tỉ lệ lỗi vượt ngưỡng $0.5\%$, ứng dụng Spring Boot sẽ tự động chuyển mạch (fallback) gọi trực tiếp sang Direct API của Gemini hoặc DeepSeek.
   * Áp dụng **Circuit Breaker** (như Resilience4j) để xử lý các lượt Retry thông minh, tránh làm quá tải hệ thống.
