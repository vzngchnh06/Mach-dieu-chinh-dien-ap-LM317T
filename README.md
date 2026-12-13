# Mạch điều chỉnh điện áp tuyến tính sử dụng IC LM317T

Thiết kế sơ đồ nguyên lý, chạy mô phỏng kiểm tra hoạt động và thiết kế mạch in (PCB Layout) 1 lớp trên phần mềm **Proteus Design Suite**.

---

## 1. Hình ảnh thiết kế

### Sơ đồ nguyên lý (Schematic)
![Sơ đồ nguyên lý LM317T](Images/schematic.png)

### Mô hình mạch in 3D (PCB Layout)
![Mạch in 3D LM317T](Images/pcb-3d.png)

---

## 2. Nguyên lý & Tính toán thông số

Mạch sử dụng IC ổn áp tuyến tính **LM317T** cho phép điều chỉnh điện áp đầu ra liên tục thông qua cầu phân áp gồm điện trở cố định $R_1$ và biến trở $R_2$:

$$V_{out} = 1.25 \times \left(1 + \frac{R_2}{R_1}\right) + I_{adj} \cdot R_2$$

* **Điện áp đầu vào ($V_{in}$):** Nguồn DC (cao hơn điện áp đầu ra tối đa tối thiểu $3\text{V}$ để đảm bảo sụt áp trên IC).
* **Dải điện áp đầu ra ($V_{out}$):** Điều chỉnh linh hoạt từ $1.25\text{V}$ đến mức điện áp thiết kế nhờ biến trở tinh chỉnh.

---

## 3. Danh sách linh kiện chính (BOM)

| STT | Tên linh kiện | Giá trị / Mã hiệu | Chức năng |
| :-: | :--- | :--- | :--- |
| 1 | IC ổn áp tuyến tính | LM317T | Ổn định và điều chỉnh điện áp đầu ra |
| 2 | Điện trở phân áp | $240\,\Omega$ | Tạo dòng tham chiếu ổn định cho chân ADJ |
| 3 | Biến trở điều chỉnh | $5\,\text{k}\Omega$ | Thay đổi tỉ số phân áp để chỉnh $V_{out}$ |
| 4 | Tụ lọc đầu vào | $100\,\mu\text{F}$ / $0.1\,\mu\text{F}$ | Lọc nhiễu nguồn đầu vào |
| 5 | Tụ lọc đầu ra | $10\,\mu\text{F}$ / $1\,\mu\text{F}$ | Giảm gợn sóng và cải thiện đáp ứng quá độ |
| 6 | Diode bảo vệ | 1N4007 | Chống dòng xả ngược từ tụ đầu ra về IC khi ngắt nguồn |

---

## 4. Cấu trúc thư mục
* `Hardware/`: File dự án gốc vẽ trên Proteus (`.pdsprj`).
* `Images/`: Ảnh xuất sơ đồ nguyên lý và bản vẽ mạch in 3D.
