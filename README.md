# Mạch điều chỉnh điện áp tuyến tính sử dụng IC LM317T

Đồ án môn học **Đồ án 1** – Ngành Công nghệ kỹ thuật Điện tử - Viễn thông (Trường Đại học Mở Hà Nội).  
Dự án thực hiện trọn vẹn quy trình từ tính toán lý thuyết, vẽ sơ đồ nguyên lý, mô phỏng và thiết kế mạch in (PCB) trên **Proteus**, đến thi công phíp đồng thủ công và đo đạc kiểm chứng thực tế.

---

## 1. Tổng quan & Sơ đồ khối hệ thống

Mạch sử dụng nguồn cấp đầu vào từ Adapter **9V / 1A**, cho phép điều chỉnh điện áp đầu ra một chiều (DC) ổn định trong dải **1,25V – 6,48V** phục vụ thử nghiệm các mạch số và vi điều khiển.

> **Sơ đồ khối:**  
> `[Nguồn vào 9V/1A]` ➔ `[Chỉnh lưu KBL410 & Lọc thô]` ➔ `[Ổn áp tuyến tính LM317T]` ➔ `[Lọc nhiễu & LED báo]` ➔ `[Ngõ ra Vout]`

* **Khối nguồn vào & Chỉnh lưu:** Cọc đấu nối Domino 2 chân kết hợp cầu diode **KBL410** giúp chỉnh lưu toàn sóng và bảo vệ chống cắm ngược cực nguồn, đi qua tụ hóa **1000µF/25V** và tụ gốm **100nF (104)** để san phẳng gợn sóng.
* **Khối ổn áp tuyến tính:** Vi mạch **LM317T** kết hợp điện trở cố định **220Ω** và biến trở xoay **100kΩ** tại chân điều chỉnh (`ADJ`).
* **Khối lọc tinh & Hiển thị:** Hai tụ hóa **10µF/25V** triệt tiêu nhiễu ngõ ra, kèm LED đơn 5mm (qua trở hạn dòng **1kΩ**) báo trạng thái hoạt động.

---

## 2. Hình ảnh thiết kế & Mô phỏng

### Sơ đồ nguyên lý (Proteus ISIS)
![Sơ đồ nguyên lý LM317T](Images/schematic.png)

### Bố trí linh kiện & Đi dây mạch in (Proteus ARES)
![Layout mạch in LM317T](Images/pcb-layout.png)

### Mô hình 3D bo mạch hoàn chỉnh
![Mô hình 3D LM317T](Images/pcb-3d.png)

---

## 3. Tính toán thông số kỹ thuật

### Công thức điện áp ngõ ra
Điện áp đầu ra của IC LM317T được xác định qua cầu phân áp tại chân `ADJ`:

$$V_{out} = V_{ref} \times \left(1 + \frac{RV_1}{R_2}\right) + I_{ADJ} \cdot RV_1$$

* Trong đó: $V_{ref} = 1,25\text{V}$ (điện áp tham chiếu nội), $R_2 = 220\,\Omega$ (duy trì dòng tải tối thiểu $\approx 5,6\text{mA}$ giúp IC ổn định), $RV_1 = 100\,\text{k}\Omega$, và $I_{ADJ} \approx 50\,\mu\text{A}$ (rất nhỏ nên có thể bỏ qua).
* Với nguồn vào $9\text{V}$ qua cầu chỉnh lưu KBL410 (sụt áp $\approx 1,4\text{V}$ còn $7,6\text{V}$) và độ sụt áp tối thiểu trên LM317T khoảng $1,5\text{V} - 2\text{V}$, điện áp ngõ ra thực tế đạt tối đa khoảng **6,48V**.

### Công suất tiêu tán nhiệt
Khi cấp tải dòng $I_{\text{tải}} = 0,5\text{A}$ ở mức áp ra thấp nhất $V_{out} = 1,25\text{V}$:

$$P = (V_{in} - V_{out}) \times I_{\text{tải}} = (7,6 - 1,25) \times 0,5 = 3,175\text{W}$$

---

## 4. Danh sách linh kiện (BOM)

| STT | Tên linh kiện | Thông số kỹ thuật | Số lượng |
| :-: | :--- | :--- | :-: |
| 1 | IC ổn áp tuyến tính | LM317T (vỏ TO-220) | 1 |
| 2 | Cầu chỉnh lưu | KBL410 (4A / 1000V) | 1 |
| 3 | Biến trở xoay | 100kΩ | 1 |
| 4 | Điện trở cố định | 220Ω | 1 |
| 5 | Điện trở hạn dòng LED | 1kΩ | 1 |
| 6 | Tụ hóa lọc nguồn thô | 1000µF / 25V | 1 |
| 7 | Tụ gốm lọc nhiễu cao tần | 100nF (mã 104) | 1 |
| 8 | Tụ hóa lọc ngõ ra | 10µF / 25V | 2 |
| 9 | LED báo nguồn | LED đơn 5mm | 1 |
| 10 | Cọc đấu nối dây | Domino 2 chân | 2 |
| 11 | Phíp đồng 1 mặt | Kích thước 5 × 8 cm | 1 |

---

## 5. Quy trình thiết kế PCB & Thi công thực tế

* **Tiêu chuẩn thiết kế mạch in 1 lớp (Bottom Copper):**
  * Độ rộng đường mạch công suất (`VCC`, `GND`, `Vout`): **T50 – T70** ($1,27\text{mm} - 1,77\text{mm}$) để chịu tải lên tới $1,5\text{A}$ và hạn chế sụt áp; đường tín hiệu `ADJ`: **T30** ($0,76\text{mm}$).
  * Khoảng cách an toàn (Clearance): **25th** ($0,6\text{mm}$), đi dây vát góc $45^\circ$ tránh đọng axit khi ăn mòn thủ công.
  * Bố trí linh kiện theo luồng dòng điện từ trái sang phải, chừa không gian mép trên cho cánh tản nhiệt của IC LM317T.
* **Gia công phần cứng:** In laser tỷ lệ 1:1 (chế độ *Normal*) lên giấy decal nhiệt $\rightarrow$ ủi nhiệt lên phíp đồng $5 \times 8\text{cm}$ $\rightarrow$ ngâm ăn mòn bằng dung dịch $\text{FeCl}_3$ $\rightarrow$ khoan lỗ ($0,8\text{mm}$ và $1,2\text{mm}$), hàn linh kiện và kiểm tra thông mạch bằng VOM.

---

## 6. Kết quả đo đạc thực nghiệm

So sánh thông số giữa tính toán lý thuyết, mô phỏng trên Proteus và đo đạc thực tế bằng đồng hồ vạn năng số (VOM) với nguồn cấp Adapter 9V/1A:

| Thông số kỹ thuật | Lý thuyết tính toán | Mô phỏng Proteus | Kết quả thực tế |
| :--- | :---: | :---: | :---: |
| **Điện áp ngõ vào** *(sau chỉnh lưu)* | 7,60 V | 7,46 V | **7,99 V** |
| **Điện áp ngõ ra thấp nhất** ($V_{out\min}$) | 1,25 V | 1,25 V | **1,285 V** |
| **Điện áp ngõ ra lớn nhất** ($V_{out\max}$) | 6,10 – 6,50 V | 6,43 V | **6,48 V** |

---

## 7. Đánh giá kỹ thuật & Hướng cải tiến

* **Phân tích hạn chế thực tế:** Do nguồn vào sau chỉnh lưu đạt $7,99\text{V}$ nên mức áp ra tối đa $6,48\text{V}$ chỉ tương ứng với khoảng $900\,\Omega$ trên biến trở $100\text{k}\Omega$ (chiếm chưa tới $1\%$ góc xoay), khiến việc vặn tinh chỉnh điện áp khá nhạy. Ngoài ra, phiên bản hiện tại chưa gắn tản nhiệt nhôm, diode bảo vệ xả ngược và đồng hồ hiển thị áp số.
* **Hướng nâng cấp phiên bản tiếp theo:**
  1. Thay biến trở $100\text{k}\Omega$ bằng biến trở tinh chỉnh nhiều vòng trị số nhỏ hơn (**5kΩ – 10kΩ**) để dải điều chỉnh tuyến tính và mượt mà hơn.
  2. Bổ sung phiến nhôm tản nhiệt kèm keo tản nhiệt cho LM317T để vận hành ổn định ở dòng tải cao (tới $1,5\text{A}$).
  3. Lắp thêm 2 diode bảo vệ chống dòng xả ngược (`Vout` $\rightarrow$ `Vin` và `ADJ` $\rightarrow$ `Vout`) cùng module LED 7 đoạn đo áp mini ở ngõ ra.

---

## 8. Cấu trúc thư mục

* `Hardware/`: Tệp thiết kế nguyên lý và mạch in gốc trên Proteus (`.pdsprj`).
* `Images/`: Hình ảnh sơ đồ nguyên lý, layout mạch in 2D và mô hình 3D.
* `Docs/`: Báo cáo chi tiết Đồ án 1 (`.docx` / `.pdf`).

---

## Nhóm thực hiện
* **Vũ Ngọc Chính** – Sinh viên ngành Công nghệ kỹ thuật Điện tử - Viễn thông, Trường Đại học Mở Hà Nội.
* **Nguyễn Minh Anh** – Đồng thực hiện đồ án.
* **Giảng viên hướng dẫn:** Th.S Nguyễn Mạnh Hùng.
