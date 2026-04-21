# 🚀 Trader X AI Pro V1 - Indicator Giao Dịch Chuyên Nghiệp

![Trader X Pro V1 Hero Mockup](hero.png)

Hệ thống Trader X AI Pro V1 không chỉ là một công cụ phân tích, mà là một **Hệ sinh thái giao dịch thông minh** được thiết kế để tối ưu hóa mọi công đoạn từ Phân tích - Xác nhận - Thực thi cho đến Quản lý lệnh.

---

## 🖼️ Ảnh Minh Họa Theo Khung Thời Gian (Timeframe Showcase)

Hệ thống tự động tối ưu hóa dựa trên khung thời gian (Timeframe) bạn đang sử dụng để cung cấp tín hiệu chuẩn xác nhất.

### ⚡ Khung 1 Phút (1M) - Scalping Cực Nhanh
*Dành cho giao dịch cao tần, tận dụng các nhịp sóng nhỏ với độ trễ thấp.*
![Minh họa Scalping 1M](1p.png)

### 📈 Khung 5 Phút (5M) - Day Trading Tiêu Chuẩn
*Kết hợp hoàn hảo giữa cấu trúc sóng Elliott và vùng thanh khoản SMC.*
![Minh họa Day Trading 5M](https://via.placeholder.com/800x450/0f172a/ffffff?text=Trader+X+AI+Pro+-+5M+Day+Trading+Mockup)

### 🌊 Khung 15 Phút (15M) - Swing Trading Ngắn Hạn
*Xác định xu hướng chủ đạo trong ngày và các vùng POI quan trọng.*
![EURUSD 15M Swing Mockup](15p.png)

### 🔭 Khung 1 Giờ (1H) - Macro Trend & Institutional View
*Nhìn nhận bức tranh toàn cảnh của dòng tiền thông minh trên diện rộng.*
![Minh họa Macro 1H](https://via.placeholder.com/800x450/0f172a/ffffff?text=Trader+X+AI+Pro+-+1H+Macro+View+Mockup)

---

## 1. Hệ Thống Phân Tích Đa Tầng (Analysis Engines)

### 🧠 AI Confidence Engine (Lõi Chấm Điểm AI)
- **Scoring System 0-100%:** Hệ thống chấm điểm thời gian thực. Tín hiệu chỉ xuất hiện khi đạt ngưỡng tin cậy đã thiết lập (mặc định >65%).
- **KNN Weight Optimization:** Sử dụng thuật toán lân cận để lọc bỏ các vùng giá có dữ liệu nhiễu cao.
- **Volume Absorption Filter:** Tự động phát hiện các nỗ lực đẩy giá bị hấp thụ bởi "Big Boys" (phát hiện râu nến đột biến đi kèm volume lớn).
- **Multi-Frame Consensus:** Hệ thống tự động kiểm tra sự đồng nhất của xu hướng trên 8 khung thời gian (từ 1m đến Daily).

### 🏛️ SMC Trading Hub 3.0 (Cấu Trúc Thị Trường)
- **Automatic Liquidity Sweeps:** Tự động đánh dấu các điểm quét thanh khoản (Liquidity hunt) bằng ký hiệu **(X)**.
- **Institutional Funding Candle (IFC):** Nhận diện các cây nến có sự tham gia của tổ chức tài chính thông qua độ dài râu nến và vị trí quét thanh khoản.
- **Hidden POI Detection:** Tầm soát các vùng Point of Interest "ẩn" nằm sâu trong râu nến, nơi có tỷ lệ phản ứng giá cực kỳ cao.
- **Unmitigated Zone Extension:** Tự động theo dõi các vùng Cung-Cầu chưa bị chạm tới và kéo dài chúng đến hiện tại.

### 🌊 Elliott AI Engine (Sóng Elliott Tự Động)
- **Auto Wave Recognition:** Tự động vẽ và cập nhật cấu trúc sóng 1-2-3-4-5 và A-B-C.
- **Rule Verification:** Kiểm tra nghiêm ngặt các quy tắc: Sóng 3 không ngắn nhất, Sóng 4 không vi phạm Sóng 1, Sóng 2 không hồi quá 100%.
- **Wave Sentiment labels:** Hiển thị trực quan ý nghĩa từng con sóng (vd: "Sóng 3 - Tăng mạnh", "Sóng 5 - Cuối xu hướng").

---

## 2. Tính Năng Vận Hành & Thực Thi (Execution Features)

### 🎯 Smart Entry & Latch-Lock
- **Anti-Repaint Anchor:** Một khi Anchor tín hiệu đã xuất hiện, nó sẽ được cố định ngay cả khi giá biến động mạnh trên nến hiện tại (nếu bật Latch-Lock).
- **Price Action Confirmation:** Tích hợp các mẫu hình nến PA (PA+, PA-) để xác nhận thêm cho điểm vào lệnh.
- **Real-time Signal Panel:** Bảng điều khiển tổng hợp hiển thị toàn bộ trạng thái hệ thống, giúp trader phản ứng chỉ trong vài giây.

### 🛡️ Risk & Money Management (Quản Trị Rủi Ro)
- **Automatic TP/SL Boxes:** Tự động tính toán và vẽ vùng chốt lời/dừng lỗ ngay khi có tín hiệu.
- **Dynamic Lot Size:** Tính toán chính xác số Lot cần giao dịch dựa trên % rủi ro mong muốn và khoảng cách SL.
- **Multi-TP System:** Hỗ trợ tối đa 4 tầng chốt lời, giúp tối ưu hóa lợi nhuận theo con sóng dài.

---

## 3. Tính Năng Chuyên Biệt Cho Thương Mại (Commercial Features)

### 📸 MKT Mode (Marketing & Backtest)
- **Backtest Transparency:** Khi MKT Mode **TẮT**, hệ thống hiển thị mọi lệnh thua (đánh dấu ❌).
- **Holy Grail Visualization:** Khi MKT Mode **BẬT**, hệ thống sẽ ẩn các lệnh thua, chỉ hiện các chuỗi thắng Neon rực rỡ.
- **Clean Aesthetic UI:** Thiết kế nhãn dán Neon, hiệu ứng đổ bóng và giao diện đậm chất công nghệ.

### ⚡ Performance Optimization
- **KNN Activation Threshold:** Giảm tải cho CPU bằng cách chỉ chạy các tính toán nặng khi cần thiết.
- **Render Range Control:** Cho phép giới hạn số nến render để biểu đồ luôn mượt mà.

---
**Trader X AI Pro V1** - Đỉnh cao hội tụ giữa Công nghệ và Nghệ thuật Giao dịch.
