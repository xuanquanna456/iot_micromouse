## **Dòng ngược (Back-feed) qua `U3 (MP1584EN)` & sốc dòng nạp `660µF` lên USB (`U1.38`):**

- Chân `5V (U1.38)` của Blue Pill nối thẳng `VBUS` cổng Micro-USB không có diode chặn.
- Khi **`SW3` TẮT + cắm USB:** USB nạp trực tiếp `C1 = 330µF` (vượt 33× giới hạn `10µF` chuẩn USB VBUS) và cấp ngược `5V` vào `U3.3 (OUT+)` → dòng rò ngược qua cuộn cảm & thân MOSFET nội của MP1584EN ra `/VBAT_SW`, nạp tiếp `C3 = 330µF` (tổng **`660µF`**) và bơm `~4.3V` sang `U9.1 (VM)`.
- Khi **`SW3` BẬT + cắm USB:** xung đột trực tiếp giữa Buck `+5V` và nguồn USB máy tính.
- **Giải pháp:** Chèn **1 diode Schottky** (`SS34`/`1N5819`: Anode ở `+5V`, Cathode ở `U1.38`) hoặc jumper 2 chân cách ly `U1.38`. Diode vừa chặn 100% back-feed, vừa hạ áp vào LDO Blue Pill xuống `~4.7V` (giảm ~18% nhiệt LDO).
## **Nguy cơ quá tải & quá nhiệt LDO `3.3V` trên Blue Pill (`+3V3`):**
    - Tổng dòng `+3V3` đạt **~160 mA trung bình**, **đỉnh ~240–260 mA**.
    - Với `RT9193-33` (`SOT-23-5`, 300 mA max, θJA≈220–250 ∘C/W\theta_{JA} \approx 220\text{–}250\ ^\circ\text{C/W}θJA​≈220–250 ∘C/W): Ploss=(5.0−3.3)×0.25=0.425 W⇒ΔT≈94–106 ∘CP_{\text{loss}} = (5.0 - 3.3) \times 0.25 = 0.425\text{ W} \Rightarrow \Delta T \approx 94\text{–}106\ ^\circ\text{C}Ploss​=(5.0−3.3)×0.25=0.425 W⇒ΔT≈94–106 ∘C (sát ngưỡng ngắt nhiệt). Nếu trúng bo clone dùng `XC6206 / 662K` (tối đa chỉ **`200 mA`**), đường `+3V3` sẽ sụt áp và reset MCU giữa đường chạy.
## **Thiếu bảo vệ pin LiPo 2S & tụ lọc `+3V3`:**
    - Không có cầu chì/PTC `3A` (ngắn mạch LiPo 2S có thể xả 20–50A gây cháy nổ), không có chống ngược cực, không có TVS/ESD.
    - Jack `BT1` (`JST-PH 2.0mm`) chỉ định mức **`2.0 A`** trong khi dòng stall 2× N20 + Buck đạt `2.65–3.45 A`.
    - Toàn bộ lưới `+3V3` trên main PCB chưa có tụ decoupling (`10µF` + `100nF`) gần cụm 4× `VL53L0X` và `U9.VCC`.




## **TỔNG HỢP PHÂN LOẠI 4 MỨC**

### **`[CRITICAL]` — Bắt buộc sửa trước khi qua PCB**

1. **12/25 linh kiện BOM chưa gán Footprint (`Footprint = ""`)**: `C1..C4`, `R1..R4`, `D1..D2`, `SW1..SW2` trong test2.kicad_sch — sẽ báo lỗi và bỏ trống linh kiện khi cập nhật sang `test2.kicad_pcb`.

### **`[WARNING]` — Nguy cơ hỏng mạch, treo I2C, quá nhiệt hoặc nhầm khi lắp ráp**

1. **Back-feed qua `U3 (MP1584EN)` & sốc dòng nạp `660µF` lên cổng USB + tranh chấp nguồn USB/Buck tại `U1.38`** → cần chèn diode Schottky chặn ngược (`SS34`/`1N5819`) hoặc jumper 2 chân giữa `+5V` và `U1.38`.
2. **Nguy cơ quá tải/quá nhiệt LDO `3.3V` nội trên Blue Pill** (đỉnh `~240–260 mA`, `ΔT ≈ 94–106 °C`, rủi ro sập nguồn nếu trúng bo clone dùng `662K` `200 mA`) → nên thêm LDO `3.3V ≥ 500 mA` riêng hoặc kiểm tra kỹ mã LDO thật + đo `VL53L0X` luân phiên.
3. **Thiếu cầu chì/PTC `3A` và chống ngược cực cho pin LiPo 2S (`BT1`) + Jack `JST-PH` không có rãnh khóa trên silkscreen & giới hạn dòng `2.0A`**.
4. **Tổng trở kéo lên I2C quá nhỏ (`~0.94–1.21 kΩ`, dòng sink `~3.5 mA > 3.0 mA`)** khi lắp `R3/R4 = 4.7kΩ` cùng `GY-521` và `4× VL53L0X` → đánh dấu `R3, R4` là `DNP` (hoặc `10kΩ`) và đo kiểm tổng trở thực tế.
5. **Cấp `+3V3` vào `U4.1 (GY-521 VCC)` qua LDO nội gây sụt áp dropout** → chuyển sang `+5V` (kèm quy tắc debug 3 dây ST-Link không để `+5V = 0V` khi cấp `3.3V`).
6. **Thiếu tụ decoupling lưới `+3V3`** (`10µF` + `2× 100nF`) và **thiếu tụ dập nhiễu chổi than `2× 100nF`** sát motor `M1, M3` (nguy cơ kích hoạt lỗi treo `I2C1 BUSY` — STM32F103 Errata 2.14.7/2.15.7).
7. **Rủi ro thư viện & cơ khí:** Thiếu `fp-lib-table` cục bộ trong thư mục `test2/`; chữ `"COMP/BTN ->"` trên HC-05_ZS040_6P.kicad_mod xoay `90°` làm mũi tên chỉ sai hướng; `VL53L0X_Module` vẽ nằm phẳng; cần đo thước kẹp thực tế `SW3`, `U9`, `U3`, và thứ tự 6 dây motor N20 trước khi xuất Gerber.
8. **Ràng buộc Firmware bắt buộc:** Giới hạn PWM tối đa `~70–75%` cho motor N20 6V chạy nguồn `8.4V`; cấu hình `XSHUT_1..4` dạng `GPIO_MODE_OUTPUT_OD`; viết hàm khôi phục bus `I2C1` (9 xung `SCL`); không nâng `U9.VCC` lên `5V` vì `PB5 (STBY)` không chịu 5V (`non-FT`).

### **`[OPTIMIZE]` — Tối ưu BOM, đo kiểm & sẵn sàng layout PCB**

1. **Thêm cầu chia áp đo pin 2S vào `PA2` (`U1.7`, đang trống):** `20kΩ` + `10kΩ` + `100nF` (`2.80V` tại `8.4V`) để bảo vệ sụt áp LiPo `<6.8V` và bù điện áp cho PID tốc độ.
2. **Tạo sẵn 3 Netclass trong test2.kicad_pro** (hiện chỉ có `Default` `0.2mm`, không chịu được dòng `2–3A`):
    - `POWER_HIGH` (`1.2–1.5 mm`, via `0.8/0.4 mm`, clearance `0.3 mm`): `Net-(BT1-+7.4V)`, `/VBAT_SW`, `/M_L1`, `/M_L2`, `/M_R1`, `/M_R2`.
    - `POWER_LOGIC` (`0.5–0.8 mm`, via `0.6/0.3 mm`): `+5V`, `+3V3` (đổ đồng `GND` nguyên mảng 2 lớp, tách vùng dòng motor khỏi vùng I2C/IMU).
    - `SIGNAL` (`0.25 mm`, clearance `0.2 mm`): toàn bộ net tín hiệu.
3. **Bổ sung Test Point & cải thiện nhỏ:** Thêm Test Point (`VBAT_SW`, `+5V`, `+3V3`, `GND`, `I2C_SCL`, `I2C_SDA`); thêm trở kéo xuống `10kΩ` trên `STBY`; giảm `R1` xuống `330Ω–470Ω`; thêm `2× 100nF` chống dội song song `SW1/SW2`; nối `U1.1 (VBAT)` lên `+3V3`.
4. **Hoàn thiện bản vẽ & chất lượng ERC:** Điền Title Block, đổi `M3 → M2`, ghi chú hướng lắp cho `U5..U8`, kéo thêm đoạn dây đệm nhỏ cho 7 ký hiệu `#PWR` đang đặt sát chân, và sửa `pintype` từ `passive` sang đúng `power_in/power_out/input/output` trên các symbol custom.

### **`[PASS]` — Các hạng mục đã đạt chuẩn**

- `run_erc` (0 lỗi), `validate_schematic` (hợp lệ), `lint_offgrid` (0 lỗi lưới `1.27 mm`), `list_floating_labels` (0), `find_orphaned_wires` (0), `check_schematic_legibility` (0 lỗi đọc), 0 lỗi typo net, 0 chân quên gắn `No-Connect`.
- Kết nối logic chuẩn: UART1 nối chéo đúng (`PA9↔RXD`, `PA10↔TXD`); I2C1 song song 5 cảm biến đúng (`MPU6050 AD0=GND` → `0x68` + 4 kênh `XSHUT` tách địa chỉ `VL53L0X`); phân bổ Timer phần cứng tối ưu không xung đột (`TIM2`, `TIM3`, `TIM4_CH3/CH4`, `EXTI3/EXTI8`).
- Tách đúng `VM = VBAT_SW` và `VCC = +3V3` trên `TB6612FNG`; nối đủ mọi chân `GND`/`3V3`; phân cực `C1, C3, D1, D2` đúng 100%; `SW3` cắt đầu dương pin ngắt sạch toàn mạch.
- Pinout các footprint chủ chốt (`BluePill`, `MP1584EN`, `TB6612FNG`, `GY-521`, 6 pad `HC-05`) khớp chuẩn phần cứng tham chiếu.

---

## **DANH SÁCH VIỆC CẦN SỬA THEO THỨ TỰ ƯU TIÊN**

1. **[Ưu tiên 1 — CRITICAL]** Gán Footprint chuẩn KiCad cho **12 linh kiện rời** (`C1..C4`, `R1..R4`, `D1..D2`, `SW1..SW2`), bổ sung điện áp `330uF 16V` cho `C1/C3` và màu LED cho `D1/D2`.
2. **[Ưu tiên 2 — WARNING]**
    - Chèn diode Schottky chặn ngược (`SS34`/`1N5819`) hoặc jumper cách ly giữa `+5V` và `U1.38 (Blue Pill 5V)`.
    - Chuyển `U4.1 (GY-521 VCC)` sang `+5V`; đánh dấu `R3, R4` là `DNP` (hoặc `10kΩ`).
    - Bổ sung tụ decoupling `+3V3` (`10µF` + `2× 100nF`) và `2× 100nF` dập nhiễu motor; cân nhắc thêm PTC `3A` bảo vệ pin LiPo 2S và LDO `3.3V ≥ 500 mA` ngoài.
    - Tạo `fp-lib-table` cục bộ trong `test2/`, sửa nhãn mũi tên silkscreen trên `HC-05_ZS040_6P.kicad_mod` và thêm rãnh khóa silkscreen cho `LiPo_2S_7V4_JST_PH.kicad_mod`.
3. **[Ưu tiên 3 — OPTIMIZE]** Thêm cầu chia áp đo pin `PA2` (`20kΩ/10kΩ + 100nF`), cấu hình 3 Netclass trong `test2.kicad_pro`, thêm Test Point, trở `10kΩ` trên `STBY`, giảm `R1` xuống `330Ω–470Ω`, đổi `M3 → M2` và điền Title Block.