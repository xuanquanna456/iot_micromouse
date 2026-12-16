# Lộ trình Vẽ Schematic Từng Chặng & Mô phỏng Trước — Half-Size Micromouse (`STM32F405RGT6`)

- **Dự án KiCad 10.0:** `micromouse_stm32f405.kicad_pro` (file `micromouse_stm32f405.kicad_sch` đang được giữ **trống sạch 100%** để bạn tự tay vẽ từng chặng và nắm chắc từng khối mạch).
- **Quy chuẩn thi đấu:** **BEST PROJECT 2026 – Bảng Đại học (Half-Size Micromouse)** (`16×16` ô, kích thước tối đa `125×125 mm`, nguồn 1S LiPo `3.7 V`, bắt buộc vô hiệu hóa mọi truyền thông không dây `HC-08` trước khi thi).
- **Tài liệu song hành:** Tra cứu chi tiết thư viện & link LCSC tại `LIBRARY_MAP.md`.
- **Nguyên tắc học theo chặng:** Tài liệu này chốt **BOM 1S rút gọn**, trình bày toàn bộ **kết quả mô phỏng trước (điện học + KiCad 10 ERC dry-run)**, sơ lược lộ trình **7 chặng**, và **chỉ mở hướng dẫn chi tiết Chặng 1**. Sau khi bạn vẽ xong Chặng 1 và chạy ERC đạt `0 errors / 0 warnings`, hãy nhắn tiếp để mở chi tiết **Chặng 2**, rồi lần lượt tới Chặng 7.

---

## 1. BOM 1S Rút gọn Cuối cùng (100% LCSC Verified)

### 1.1. Tối ưu & Cắt giảm so với danh mục tham khảo ban đầu

Từ danh mục tham khảo rộng (`55` dòng LCSC trong `LIBRARY_MAP.md`, trong đó có `42` dòng ứng viên 1S trước khi rút gọn), BOM đặt mua thực tế cho cấu hình **1S LiPo** đã được tinh gọn xuống còn:
- **Đầy đủ 7 chặng (có ToF `VL53L0X`):** **`38` dòng mã LCSC duy nhất / `116` linh kiện** *(+ `2` pad hàn dây động cơ trực tiếp trên PCB `J4, J5` = `118` ký hiệu trên schematic)*.
- **Cấu hình tiêu chuẩn 6 chặng (bỏ Chặng 7 `VL53L0X` tùy chọn):** **`37` dòng mã LCSC duy nhất / `109` linh kiện** *(bỏ `1× VL53L0X + 1× 10 µF + 1× 100 nF + 2× 10 kΩ + 2× 4.7 kΩ`)*.
- **Linh kiện mua ngoài LCSC:** `1×` module BLE `HC-08` (cắm rời qua header `J7`), `2×` động cơ coreless `3.7 V` + nam châm hướng kính cho `AS5600`, `1×` pin 1S LiPo `300–500 mAh ≥ 30C` đầu `JST-PH 2.0 mm`.

**4 điểm cắt giảm đã được chứng minh bằng mô phỏng:**
1. **Bỏ `20 kΩ` (`C4184`):** Cầu chia áp đo pin `VBAT_ADC` đổi từ `20k/10k` sang **`10 kΩ / 10 kΩ` (`C25804`)** → điện áp vào `PA0` đạt `1.50–2.10 V` (trong giới hạn `0–3.3 V`), tăng **+50% độ phân giải ADC** (`1.61 mV/LSB`), trở kháng Thevenin giảm còn `5.0 kΩ`, dòng tiêu thụ chỉ `210 µA` khi bật nguồn.
2. **Bỏ `4.7 µF` (`C19666`):** Gộp toàn bộ vào **`10 µF 10V X5R 0603` (`C19702`)** → khớp khuyến nghị tụ bulk `10 µF` cho `VDD` của ST `AN4488`, đồng thời bù suy giảm điện dung DC-bias ở `3.3 V` (`10 µF 10V 0603 X5R` còn hiệu dụng `~5–6 µF`, đạt chuẩn `≥ 4.7 µF` của `VL53L0X DS11555`) và hoàn toàn ổn định với `AP2112K-3.3` (yêu cầu `≥ 1.0 µF`).
3. **Bỏ `0.10 Ω` (`C25334`) & `JST-SH 1.0 mm` (`C160390`) khỏi BOM chính:** Mô phỏng sụt áp 1S chứng minh `0.10 Ω` vừa vượt định mức công suất `0.25 W` (`0.40 W`), vừa kéo sập nguồn `AS5600` xuống `< 3.0 V` → **chốt duy nhất `0.20 Ω 1206` (`C25335`)**. Đầu nối nạp `SWD` dùng header `1×5 2.54 mm` (`C492404`), `HC-08` dùng header cái `1×4 2.54 mm` (`C2718488`), board con đứng 90° (`AS5600` / `VL53L0X`) hàn trực tiếp kiểu PCB-to-PCB `STAND_HOST_04/06`.
4. **Giữ lại các giá trị tụ chuyên dụng không thể gộp:** `1 µF` (`C15849`: `VDDA`, `2× AS5600`, `2× IR local`), `2.2 µF` (`C23630`: `VCAP_1/2`, `DRV8833 VINT`), `10 nF` (`C1589`: charge pump `DRV8833 VCP`), `47 µF 1206` (`C96123`: `2×` tụ bulk `VBAT_SYS`). Tổng cộng chỉ còn **6 giá trị điện trở `0603` + 1 shunt `1206`** và **6 giá trị tụ `0603` + 1 tụ bulk `1206`**.

### 1.2. Bảng BOM đặt mua LCSC hoàn chỉnh (`38` dòng / `116` linh kiện)

| Nhóm | # | Linh kiện / Giá trị | MPN | Mã LCSC | SL (Đủ 7 chặng) | SL (Bỏ Ch.7) | Chặng sử dụng |
|---|---|---|---|---|---:|---:|---|
| **IC & Bán dẫn** *(11 dòng, 23 cái)* | 1 | MCU ARM Cortex-M4 168 MHz | `STM32F405RGT6` | [C15742](https://www.lcsc.com/product-detail/C15742.html) | 1 | 1 | Chặng 2 (`U2`) |
| | 2 | IMU 6 trục SPI | `MPU-6500` | [C50278](https://www.lcsc.com/product-detail/C50278.html) | 1 | 1 | Chặng 5 (`U4`) |
| | 3 | Driver cầu H kép 1S | `DRV8833PWPR` | [C50506](https://www.lcsc.com/product-detail/C50506.html) | 1 | 1 | Chặng 3 (`U3`) |
| | 4 | ULDO 3.3 V 600 mA | `AP2112K-3.3TRG1` | [C51118](https://www.lcsc.com/product-detail/C51118.html) | 1 | 1 | Chặng 1 (`U1`) |
| | 5 | Encoder từ 12-bit I2C | `AS5600-ASOT` | [C499458](https://www.lcsc.com/product-detail/C499458.html) | 2 | 2 | Chặng 5 (`U5, U6`) |
| | 6 | Cảm biến ToF LGA-12 *(tùy chọn)* | `VL53L0CXV0DH/1` | [C91199](https://www.lcsc.com/product-detail/C91199.html) | 1 | 0 | Chặng 7 (`U7`) |
| | 7 | Phototransistor 940 nm ngang | `PT26-51B/TR8` | [C55976](https://www.lcsc.com/product-detail/C55976.html) | 4 | 4 | Chặng 4 (`Q8..Q11`) |
| | 8 | IR LED 940 nm chiếu ngang | `IR26-51C/L110/TR8` | [C55975](https://www.lcsc.com/product-detail/C55975.html) | 4 | 4 | Chặng 4 (`D2..D5`) |
| | 9 | N-MOSFET Logic 30V 4A SOT-323 | `DMN3065LW-7` | [C150506](https://www.lcsc.com/product-detail/C150506.html) | 5 | 5 | Chặng 4 (`Q3..Q6`), Chặng 6 (`Q7`) |
| | 10 | P-MOSFET -30V -4A SOT-23 | `AO3401A` | [C15127](https://www.lcsc.com/product-detail/C15127.html) | 2 | 2 | Chặng 1 (`Q1, Q2`) |
| | 11 | Diode Schottky dập xung còi | `1N5819WS` | [C191023](https://www.lcsc.com/product-detail/C191023.html) | 1 | 1 | Chặng 6 (`D9`) |
| **Xung, UI & LED** *(9 dòng, 12 cái)* | 12 | Thạch anh 25 MHz 12pF 3225 | `X322525MOB4SI` | [C9006](https://www.lcsc.com/product-detail/C9006.html) | 1 | 1 | Chặng 2 (`Y1`) |
| | 13 | Ferrite Bead 120Ω@100MHz 0603 | `BLM18PG121SN1D` | [C14709](https://www.lcsc.com/product-detail/C14709.html) | 1 | 1 | Chặng 2 (`FB1`) |
| | 14 | Công tắc gạt nguồn SPDT SMD | `MSK12C02` | [C431540](https://www.lcsc.com/product-detail/C431540.html) | 1 | 1 | Chặng 1 (`SW1`) |
| | 15 | Nút nhấn SMD 5.1×5.1 mm | `TS-1187A-B-A-B` | [C318884](https://www.lcsc.com/product-detail/C318884.html) | 3 | 3 | Chặng 2 (`SW2`), Chặng 6 (`SW3, SW4`) |
| | 16 | Công tắc DIP 2 bit SMD | `DSHP02TS-S` | [C319052](https://www.lcsc.com/product-detail/C319052.html) | 1 | 1 | Chặng 6 (`SW5`) |
| | 17 | Còi từ thụ động 2.7 kHz SMD | `MLT-8530` | [C94599](https://www.lcsc.com/product-detail/C94599.html) | 1 | 1 | Chặng 6 (`BZ1`) |
| | 18 | LED Xanh lá 0603 (`Vf 1.7–2.4V`) | `19-217/G7C-AN1P2/6T` | [C2986030](https://www.lcsc.com/product-detail/C2986030.html) | 2 | 2 | Chặng 1 (`D1`), Chặng 6 (`D6`) |
| | 19 | LED Vàng 0603 | `19-213/Y2C` | [C72038](https://www.lcsc.com/product-detail/C72038.html) | 1 | 1 | Chặng 6 (`D7`) |
| | 20 | LED Đỏ 0603 | `KT-0603R` | [C2286](https://www.lcsc.com/product-detail/C2286.html) | 1 | 1 | Chặng 6 (`D8`) |
| **Đầu nối** *(4 dòng, 5 cái)* | 21 | Jack pin 1S LiPo JST-PH 1×2 | `B2B-PH-K-S(LF)(SN)` | [C131337](https://www.lcsc.com/product-detail/C131337.html) | 1 | 1 | Chặng 1 (`J1`) |
| | 22 | Header đực SWD 1×5 2.54 mm | `PZ254V-11-05P` | [C492404](https://www.lcsc.com/product-detail/C492404.html) | 1 | 1 | Chặng 2 (`J3`) |
| | 23 | Header cái HC-08 1×4 2.54 mm | `2.54-1*4P` Female | [C2718488](https://www.lcsc.com/product-detail/C2718488.html) | 1 | 1 | Chặng 6 (`J7`) |
| | 24 | Header jumper 1×2 2.54 mm | `PZ254V-11-02P` | [C492401](https://www.lcsc.com/product-detail/C492401.html) | 2 | 2 | Chặng 2 (`J2`), Chặng 6 (`J6`) |
| **Điện trở** *(7 dòng, 40 cái)* | 25 | `47 Ω` 0603 ±1% | `0603WAF470JT5E` | [C23182](https://www.lcsc.com/product-detail/C23182.html) | 4 | 4 | Chặng 4 (4× hạn dòng IR LED) |
| | 26 | `100 Ω` 0603 ±1% | `0603WAF1000T5E` | [C22775](https://www.lcsc.com/product-detail/C22775.html) | 5 | 5 | Chặng 4 (4× Gate IR), Chặng 6 (1× Gate Buzzer) |
| | 27 | `470 Ω` 0603 ±1% | `0603WAF4700T5E` | [C23179](https://www.lcsc.com/product-detail/C23179.html) | 4 | 4 | Chặng 1 (`R2`), Chặng 6 (3× LED) |
| | 28 | `4.7 kΩ` 0603 ±1% | `0603WAF4701T5E` | [C23162](https://www.lcsc.com/product-detail/C23162.html) | 10 | 8 | Chặng 4 (4× PT), Chặng 5 (4× I2C1/2), Chặng 7 (2× I2C3) |
| | 29 | `10 kΩ` 0603 ±1% | `0603WAF1002T5E` | [C25804](https://www.lcsc.com/product-detail/C25804.html) | 14 | 12 | Ch.1 (2), Ch.2 (2), Ch.3 (2), Ch.4 (4), Ch.5 (1), Ch.6 (1), Ch.7 (2) |
| | 30 | `100 kΩ` 0603 ±1% | `0603WAF1003T5E` | [C25803](https://www.lcsc.com/product-detail/C25803.html) | 1 | 1 | Chặng 1 (`R1` kéo Gate-Source Topology B) |
| | 31 | `0.20 Ω` 1206 ±1% 0.25 W | `1206W4F200LT5E` | [C25335](https://www.lcsc.com/product-detail/C25335.html) | 2 | 2 | Chặng 3 (`R9, R10` `AISEN`/`BISEN`) |
| **Tụ điện** *(7 dòng, 36 cái)* | 32 | `20 pF` 0603 C0G/NP0 50V | `CL10C200JB8NNNC` | [C1648](https://www.lcsc.com/product-detail/C1648.html) | 2 | 2 | Chặng 2 (`C18, C19` tải thạch anh 25 MHz) |
| | 33 | `10 nF` 0603 X7R 50V | `CL10B103KB8NNNC` | [C1589](https://www.lcsc.com/product-detail/C1589.html) | 1 | 1 | Chặng 3 (`C22` charge pump `DRV8833 VCP`) |
| | 34 | `100 nF` 0603 X7R 50V | `CL10B104KB8NNNC` | [C1591](https://www.lcsc.com/product-detail/C1591.html) | 19 | 18 | Ch.1 (3), Ch.2 (7), Ch.3 (1), Ch.5 (5), Ch.6 (2), Ch.7 (1) |
| | 35 | `1 µF` 0603 X5R 50V | `CL10A105KB8NNNC` | [C15849](https://www.lcsc.com/product-detail/C15849.html) | 5 | 5 | Chặng 2 (`VDDA`), Chặng 4 (2× IR), Chặng 5 (2× AS5600) |
| | 36 | `2.2 µF` 0603 X5R 16V | `CL10A225KO8NNNC` | [C23630](https://www.lcsc.com/product-detail/C23630.html) | 3 | 3 | Chặng 2 (`VCAP_1/2`), Chặng 3 (`DRV8833 VINT`) |
| | 37 | `10 µF` 0603 X5R 10V | `CL10A106KP8NNNC` | [C19702](https://www.lcsc.com/product-detail/C19702.html) | 4 | 3 | Chặng 1 (`C4, C5`), Chặng 2 (`C13`), Chặng 7 (1× ToF) |
| | 38 | `47 µF` 1206 X5R 10V | `CL31A476MPHNNNE` | [C96123](https://www.lcsc.com/product-detail/C96123.html) | 2 | 2 | Chặng 1 (`C2, C3` tụ bulk `VBAT_SYS`) |
| **TỔNG** | — | **`38` dòng LCSC (`37` nếu bỏ Ch.7)** | — | — | **116** | **109** | *(+ `2` pad hàn động cơ `J4, J5` = `118` ký hiệu schematic)* |

---

## 2. Kết quả Mô phỏng Trước (Điện học & KiCad 10 ERC Dry-Run)

Toàn bộ thiết kế 7 chặng đã được chạy kiểm chứng trước khi bạn bắt đầu vẽ: **(1)** mô phỏng định lượng điện học + nhiệt học bằng Python và **(2)** dựng schematic dry-run đầy đủ `118` linh kiện / `112` net chạy qua chính công cụ **`kicad-cli.exe` 10.0.8** (`sch erc --severity-all` và `sch export netlist`).

### 2.1. Kết quả Mô phỏng Điện học & Nhiệt học (8/8 Hạng mục ĐẠT)

| # | Hạng mục mô phỏng | Kết quả định lượng | Trạng thái & Quy tắc áp dụng |
|---|---|---|---|
| 1 | **Ngân sách dòng `+3.3V` & nhiệt `AP2112K-3.3` (`C51118`, 600 mA, `R_θJA=184°C/W`, `T_amb=35°C`)** | - Chờ thi đấu (tắt BLE): `87.9 mA`, `V_do=36.6 mV` typ (`58.6 mV` max), `T_j=49.6°C`<br>- Quét mê cung TB (40% duty IR + ToF TB): `158.9 mA`, `V_do=66.2 mV` typ, `T_j=61.3°C`<br>- Xung quét (1 IR ON + ToF VCSEL 40 mA): `206.1 mA`, `V_do=85.9 mV` typ (`137.4 mV` max), `T_j=69.1°C`<br>- **Sự cố xấu nhất** (BLE 25 mA + kẹt cả 4 IR ON 178.4 mA + ToF peak + 4 LED + MCU peak): **`413.5 mA < 600 mA`**, `V_do=172.3 mV` typ (`275.7 mV` max), `P=372.2 mW`, **`T_j=103.5°C < 125°C`** | **ĐẠT.** Ngay cả khi firmware treo kẹt cả 4 đèn IR cùng sáng, LDO vẫn nằm trong giới hạn dòng và nhiệt. |
| 2 | **Còi `MLT-8530` (`C94599`, `16±3 Ω`) nối trên `VBAT_SYS`** | - PWM 2.7 kHz 50% @ `4.2 V`: dòng TB `≤ 80 mA`, toàn bộ xung cảm kháng cách ly khỏi `+3.3V` (chỉ đi qua `VBAT_SYS` + diode `1N5819WS`).<br>- Sự cố kẹt mức HIGH DC (`13 Ω` min @ `4.2 V`): `I_dc = 321.0 mA`, `P_FET = 8.76 mW` (an toàn), nhưng `P_coil = 1.34 W` (nóng cuộn còi). | **ĐẠT.** Quy tắc firmware: chân `PA1` (`BUZZER_PWM`) mặc định ở trạng thái LOW khi không kêu. |
| 3 | **Sụt áp pin 1S LiPo khi kẹt 2 motor & ngưỡng sập `AS5600` (`3.00 V min`)** | - **Với `R_ISEN = 0.20 Ω` (`C25335`, `I_chop = 1.0 A/motor`, `I_tot = 2.20 A`, `P = 0.200 W ≤ 0.25 W`):** Pin 30C tốt (`100 mΩ`) sụt `ΔV = 0.528 V` → tại `OCV = 4.20 V`: `3V3 = 3.300 V`; `3.80 V`: `3.193 V`; **`3.70 V`: `3.093 V [ĐẠT]`**; `3.60 V`: `2.993 V` *(cảnh báo AS5600)*. Pin chai (`150 mΩ`) sụt `0.713 V` → cảnh báo ở `3.80 V`.<br>- **Nếu dùng `0.10 Ω` (`C25334`, `2.0 A/motor`, `I_tot = 4.20 A`, `P = 0.400 W > 0.25 W`):** Sụt `1.008–1.361 V` → **sập `AS5600` (`3V3 = 2.71 V`) ngay ở `OCV = 3.80 V` & quá công suất điện trở!** | **ĐẠT (với `0.20 Ω`).** Bắt buộc: `R_ISEN = 0.20 Ω`, pin 1S `≥ 30C` (`R_int ≤ 100 mΩ`), `2× 47 µF` (`C96123`) trên `VBAT_SYS`, khởi động mềm PWM, và nạp lại pin khi áp hở mạch `VBAT_ADC < 3.75 V`. |
| 4 | **Công tắc nguồn & chống ngược cực Topology B (`2× AO3401A` + `MSK12C02`)** | - `R1 = 100 kΩ` → dòng qua công tắc `MSK12C02` chỉ **`42.0 µA`** (`≪ 50 mA` giới hạn).<br>- Khi OFF hoặc cắm ngược cực pin: dòng rò `≈ 0 µA`, chặn hoàn toàn điện áp âm.<br>- Tại đỉnh `2.20 A`: sụt áp 2 FET nối tiếp `242 mV` typ (`316.8 mV` max), `P_max = 348.5 mW/FET`. | **ĐẠT.** Bảo vệ ngược cực không tổn hao diode Schottky `0.35–0.5 V` và bảo vệ hoàn toàn công tắc SMD nhỏ. |
| 5 | **Tầng phát IR (`DMN3065LW-7` + `IR26-51C` + `47 Ω`)** | - `10 kΩ` pull-down đặt phía MCU trước `100 Ω` → `V_GS = 3.300 V` (`≫ 1.5 V`), `I_LED = 43.5 mA` typ / `44.6 mA` max (`< 65 mA` giới hạn liên tục), `P_R47 = 93.5 mW` liên tục (`23.4 mW` ở 25% duty), `P_FET = 0.17 mW`. | **ĐẠT.** Kênh IR sáng mạnh, ổn định, không cần điện trở công suất lớn. |
| 6 | **Tầng thu IR (`PT26-51B` + `4.7 kΩ`) & đo pin `VBAT_ADC` trên `ADC1 @ 21 MHz`** | - `PT26-51B` mắc Emitter-Follower (`2:C → +3.3V`, `1:E → IR_RX_x` + `4.7 kΩ → GND`): `k_min = 8.72 chu kỳ` → chọn `ADC_SAMPLETIME_15CYCLES` hoặc `28CYCLES` (`0.71–1.33 µs`), chờ `60–80 µs` sau khi bật IR LED để ổn định quang.<br>- `VBAT_ADC` (`10k/10k + 100 nF`): `f_c = 318.3 Hz`, `k_min = 8.97 chu kỳ`, dải đo `1.500–2.100 V` (`1.61 mV/LSB`). | **ĐẠT.** Chống nhiễu tốc độ cao và độ chính xác đo pin tốt hơn +50%. |
| 7 | **Bus `I2C1` / `I2C2` / `I2C3` (`4.7 kΩ`) ở Fast Mode `400 kHz`** | Thời gian tăng cạnh (`spec ≤ 300 ns`): tại `C_bus = 30 pF → 119.5 ns`; `50 pF → 199.1 ns`; `70 pF → 278.8 ns`. | **ĐẠT.** Hoạt động đúng chuẩn Fast Mode 400 kHz của STM32F405 cho cả 2 encoder `AS5600` và ToF `VL53L0X`. |
| 8 | **Thạch anh `25 MHz` (`C9006`, `CL=12 pF`) + `2× 20 pF` (`C1648`) & PLL** | `C_L_eff = 12.5–14.0 pF` (khớp `12 pF`). Cấu hình PLL: `M=25, N=336, P=2 → SYSCLK = 168 MHz`, `Q=7 → USB = 48 MHz`, `APB1 = 42 MHz`, `APB2 = 84 MHz`, `ADC1 = 21 MHz`. | **ĐẠT.** Khởi động dao động tin cậy, đủ xung 168 MHz tối đa. |

### 2.2. Kết quả Dry-Run KiCad 10.0.8 ERC & Danh sách Phòng tránh Lỗi ERC

Thử nghiệm thực tế toàn bộ `118` linh kiện / `112` net trên `kicad-cli.exe 10.0.8`:
- **`kicad-cli sch erc --severity-all --exit-code-violations`:** **EXIT `0` — `0` Errors, `0` Warnings** (toàn bộ `14` custom symbol trong `Micromouse_Custom.kicad_sym` đã qua kiểm tra không cần chỉnh sửa thêm).
- **`kicad-cli sch export netlist --format kicadsexpr`:** **EXIT `0` — `0` cảnh báo đánh số, `118` linh kiện / `112` net, `0` lỗi lệch footprint hoặc thiếu pad.**
- **Kiểm chứng loại trừ (`ablation test`):** Tháo 5 `PWR_FLAG` lập tức sinh đúng `5` lỗi ERC (`power_pin_not_driven`), khẳng định cả 5 vị trí đều cần thiết 1-đối-1.
- **Kiểm chứng độc lập Chặng 1:** Vẽ riêng `17` linh kiện Chặng 1 + `2× PWR_FLAG` + `1× No-Connect (X)` chạy ERC đạt **`0` Errors, `0` Warnings**.

> **CHECKLIST PHÒNG TRÁNH LỖI ERC KICAD 10 (LƯU Ý TRONG SUỐT 7 CHẶNG):**
> 1. **Đúng `5` net BẮT BUỘC gắn `power:PWR_FLAG` (phím `P` → `PWR_FLAG`):**
>    - **Chặng 1:** `GND` *(vì nguồn đi từ đầu nối thụ động `J1`)* và **`VBAT_SYS`** *(vì đi qua 2 MOSFET thụ động `Q1, Q2` trước khi vào chân `VIN` `power_in` của `U1` và `VM` của `U3`)*.
>    - **Chặng 2:** **`+3.3V_A`** *(sau cuộn lọc thụ động `FB1`, cấp cho chân `VDDA` `power_in` của `U2`)*.
>    - **Chặng 3:** **`DRV8833_VINT`** *(⚠️ **BẪY KICAD 10:** symbol built-in `Driver_Motor:DRV8833PWP` khai báo chân `14 (VINT)` là `power_in`! **TUYỆT ĐỐI KHÔNG** nối `VINT` lên `VM` như lỗi cháy IC của Mushak — chỉ nối tụ `2.2 µF` xuống `GND` rồi gắn `PWR_FLAG` lên net `DRV8833_VINT`!)*.
>    - **Chặng 6:** **`VCC_BLE`** *(sau jumper thụ động `J6`, cấp cho chân `VCC` `power_in` của `HC-08_4Pin`)*.
>    - *(Không cần gắn `PWR_FLAG` lên `+3.3V` vì chân `VOUT` của `AP2112K-3.3` đã là `power_out`, cũng không cần trên `VCAP_1/2` vì đã là `power_out`.)*
> 2. **Đúng `16` chân BẮT BUỘC đặt dấu `No-Connect (X)` (phím tắt `Q`):**
>    - **Chặng 1 (`1` chân):** `SW1` (`MSK12C02`) chân `3 (B)` — vị trí công tắc OFF.
>    - **Chặng 2 (`9` chân):** `U2` (`STM32F405RGT6`) các chân chưa dùng: `PC13 (2)`, `PC14 (3)`, `PC15 (4)`, `PA11 (44)`, `PA12 (45)`, `PA15 (50)`, `PB3 (55)`, `PB4 (56)`, `PB9 (62)`.
>    - **Chặng 5 (`6` chân):** `U4` (`MPU-6500`) chân `7 (AUX_CL)` & `21 (AUX_DA)`; `U5, U6` (`AS5600`) mỗi con chân `3 (OUT)` & `5 (PGO)`.
>    - *(Các chân ẩn `NC`/`DNC` bên trong `AP2112K-3.3` [4], `MPU-6500` [1–6, 14–17, 19], `MLT-8530` [3, 4], `VL53L0X` [8] đã khai báo kiểu `no_connect` trong symbol nên tự động 0 cảnh báo.)*
> 3. **Quy tắc đặt Reference (phát hiện từ `kicad-cli sch export netlist`):**
>    - Mọi ký hiệu `Reference` trên schematic KiCad 10 **bắt buộc kết thúc bằng chữ số** (`J1`, `Q1`, `Q2`, `SW1`, `U1`, `R1..R4`, `C1..C7`, `D1`). **Không** đặt `Reference` kết thúc bằng chữ cái như `U_LDO`, `SW_PWR`, `J_BAT` kẻo KiCad báo lỗi annotation khi xuất netlist/cập nhật PCB! Hãy dùng `Tools → Annotate Schematic...` và ghi tên gợi nhớ vào trường `Value` hoặc ghi chú chữ (`T`).

---

## 3. Tổng quan Lộ trình 7 Chặng Vẽ Schematic

| Chặng | Khối chức năng | Số linh kiện LCSC | Nội dung tóm tắt | Trạng thái |
|---|---|---:|---|---|
| **Chặng 1** | **Khối Nguồn 1S LiPo, Bảo vệ ngược cực & Đo pin** | **17** | Jack pin `JST-PH`, mạch công tắc + chống ngược cực Topology B (`2× AO3401A` + `MSK12C02`), tụ bulk `2× 47 µF`, LDO `AP2112K-3.3`, LED nguồn, cầu chia áp `VBAT_ADC` (`10k/10k`). | **🔓 ĐANG MỞ (Chi tiết ở Mục 4)** |
| **Chặng 2** | **Vi điều khiển `STM32F405RGT6`, Clock, Reset, BOOT0 & SWD** | 21 | MCU 64 chân, tụ lọc `VDD/VCAP`, lọc analog `FB1 → +3.3V_A`, thạch anh `25 MHz + 20 pF`, nút `NRST`, jumper `BOOT0`, cổng nạp `SWD 1×5`. | 🔒 Mở sau khi xong Chặng 1 |
| **Chặng 3** | **Khối Điều khiển Động cơ `DRV8833PWPR`** | 8 *(+2 pad motor)* | Cầu H kép `DRV8833`, charge pump `10 nF`, ổn áp nội `VINT 2.2 µF + PWR_FLAG`, 2 shunt `0.20 Ω`, kéo `nSLEEP`/`nFAULT`, 2 cặp pad hàn động cơ. | 🔒 Mở sau khi xong Chặng 2 |
| **Chặng 4** | **Hệ thống 4 Cặp Cảm biến Hồng ngoại (IR)** | 30 | 4 kênh `FL / SL / SR / FR`: mỗi kênh `DMN3065LW-7` đóng cắt low-side + `IR26-51C` (`47 Ω`) + `PT26-51B` Emitter-Follower (`4.7 kΩ`) + `2× 1 µF` lọc cục bộ. | 🔒 Mở sau khi xong Chặng 3 |
| **Chặng 5** | **Cảm biến IMU `MPU-6500` & 2× Encoder Từ `AS5600`** | 15 | `MPU-6500` trên `SPI2` (No-EP, `REGOUT 100 nF`, kéo `nCS`), `2× AS5600` trên `I2C1` và `I2C2` (`400 kHz`, `VDD5V=VDD3V3=+3.3V`, trở kéo `4.7 kΩ`). | 🔒 Mở sau khi xong Chặng 4 |
| **Chặng 6** | **Giao diện Người dùng (UI), Còi & BLE `HC-08` tuân thủ luật 2026** | 18 *(+HC-08 ngoài)* | 2 nút `START`/`MODE` có tụ chống rung, `DIP 2-bit`, 3 LED trạng thái, còi `MLT-8530` + `1N5819WS` trên `VBAT_SYS`, header `HC-08` + jumper ngắt `VCC_BLE`. | 🔒 Mở sau khi xong Chặng 5 |
| **Chặng 7** | **Cảm biến ToF `VL53L0X` *(Tùy chọn mở rộng)*** | 7 | `VL53L0CXV0DH/1` trên `I2C3` (`XSHUT`, `GPIO1`, `10 µF + 100 nF`), lắp vuông góc trên board con `STAND_HOST_06`. | 🔒 Tùy chọn — mở sau Chặng 6 |
| **TỔNG** | **Toàn bộ mạch Micromouse Half-Size 1S** | **116** *(+2 pad)* | **109 linh kiện LCSC nếu bỏ Chặng 7** | — |

---

## 4. HƯỚNG DẪN CHI TIẾT — CHẶNG 1: Khối Nguồn 1S LiPo, Bảo vệ Ngược cực & Đo Pin (`17` linh kiện)

### 4.1. Mục tiêu & Tư duy thiết kế (Hiểu rõ vì sao có từng linh kiện)

Trước khi đặt bất kỳ linh kiện nào vào `micromouse_stm32f405.kicad_sch`, hãy hiểu luồng năng lượng từ trái sang phải của Chặng 1:

```text
[Pin 1S LiPo] ──► J1 (VBAT_RAW) ──► [Q1 ◄─► Q2] (Topology B) ──► VBAT_SYS ──┬──► C2, C3 (2×47µF Bulk) & (Ch.3 Motor, Ch.6 Buzzer)
                      │                 ▲                                   ├──► C4 (10µF) ──► U1 (AP2112K-3.3) ──► +3.3V ──► C5, C6 & R2-D1 (LED PWR)
                   C1 (100nF)     R1(100k) + SW1(MSK12C02)                  └──► R3 (10k) ──► VBAT_ADC (sang PA0 Ch.2) ──► R4 (10k) // C7 (100nF) ──► GND
```

1. **Đầu vào pin (`J1`, `C1`):**
   - `J1` (`B2B-PH-K-S`, `C131337`): Jack pin 1S LiPo phổ biến nhất. **⚠️ Cảnh báo thực tế:** Pin LiPo 1S ngoài thị trường có **2 kiểu đảo dây đỏ/đen** trên jack JST-PH! Bạn vẫn quy ước `Pin 1 = VBAT_RAW (+)`, `Pin 2 = GND (-)`, luôn đo đồng hồ trước khi cắm, và mạch Topology B phía sau sẽ bảo vệ board nếu lỡ cắm ngược.
   - `C1` (`100 nF`, `C1591`): Dập xung nhiễu cao tần ngay đầu jack khi rút/cắm nóng pin.
2. **Công tắc nguồn điện tử + Chống ngược cực Topology B (`Q1`, `Q2`, `R1`, `SW1`):**
   - **Tại sao không đấu công tắc `SW1` (`MSK12C02`) trực tiếp nối tiếp với dây nguồn pin?** Vì `MSK12C02` siêu nhỏ chỉ chịu tối đa **`50 mA`**, trong khi 2 động cơ lúc tăng tốc/kẹt ăn tới **`2.2 A`** — đấu trực tiếp sẽ làm cháy chảy tiếp điểm công tắc ngay lần chạy đầu!
   - **Tại sao không dùng 1 diode Schottky chống ngược cực?** Trên pin 1S LiPo (`3.7 V`), một diode Schottky làm sụt mất `0.35–0.50 V`, đẩy điện áp hệ thống xuống còn `3.2–3.3 V` → sập ngay `AP2112K-3.3` và `AS5600`.
   - **Cách hoạt động của cặp P-MOSFET đấu lưng `Q1 + Q2` (`AO3401A`, chung Source `VBAT_MID`, chung Gate `PWR_GATE`):**
     - **Khi gạt `SW1` sang OFF (`PWR_GATE` để hở):** `R1` (`100 kΩ`) kéo `PWR_GATE` bằng `VBAT_MID` (`V_GS = 0 V`). Diode ký sinh của `Q2` hướng từ `VBAT_SYS → VBAT_MID` (ngược chiều dòng xả pin) nên khóa hoàn toàn → **dòng rò `≈ 0 µA`**, để pin cắm trong xe qua đêm không bị chai.
     - **Khi gạt `SW1` sang ON (`PWR_GATE` kéo xuống `GND` qua chân `2–1` của `SW1`):** Ban đầu dòng mồi đi qua diode ký sinh của `Q1` nạp `VBAT_MID ≈ 3.5 V` → `V_GS(Q1) = -3.5 V` làm `Q1` mở bão hòa, kéo `VBAT_MID = VBAT_RAW` → `Q2` mở bão hòa theo (`R_DS(on) ≈ 55 mΩ/con`), dòng tải `2.2 A` đi thẳng qua 2 MOSFET, còn dòng đi qua công tắc `SW1` chỉ là `4.2 V / 100 kΩ = 42 µA` (`≪ 50 mA`)!
     - **Khi cắm ngược cực pin (`VBAT_RAW = -4.2 V`):** Diode ký sinh của `Q1` phân cực ngược và `V_GS ≥ 0 V` dù `SW1` đang bật hay tắt → **chặn đứng 100% điện áp âm**, cứu toàn bộ MCU, IMU, Driver, Encoder!
3. **Tụ dự trữ chống sụt áp (`C2`, `C3`):**
   - `2× 47 µF 1206` (`C96123`) đặt trên `VBAT_SYS`: làm "bình tích áp cục bộ" gánh xung dòng tức thời khi `DRV8833` đảo chiều hoặc khởi động 2 động cơ, giảm sụt áp đường `VBAT_SYS` và giảm gợn sóng trước đầu vào LDO.
4. **Ổn áp siêu thấp áp rơi `AP2112K-3.3` (`C4`, `U1`, `C5`, `C6`):**
   - `AP2112K-3.3TRG1` (`C51118`): dòng tối đa `600 mA`, điện áp rơi chỉ `~86 mV` lúc quét mê cung (`~125 mV @ 300 mA`), chạy bền bỉ tới tận ngưỡng pin 1S `3.5–3.6 V` (khắc phục hoàn toàn lỗi sập nguồn dưới `4.5 V` của `AMS1117-3.3`).
   - Chân `3 (EN)` **bắt buộc nối lên `VBAT_SYS`** (nếu bỏ trống chân `EN`, LDO sẽ **không bao giờ bật ra `3.3 V`**!).
   - `C4` (`10 µF`) ở đầu vào `VIN`, `C5` (`10 µF`) + `C6` (`100 nF`) ở đầu ra `VOUT`: đảm bảo vòng hồi tiếp ổn áp không tự kích và lọc sạch nhiễu cao tần cho đường `+3.3V`.
5. **Đèn báo nguồn (`R2`, `D1`):**
   - LED Xanh lá `Vf ≈ 2.0 V` (`C2986030`) qua `R2 = 470 Ω` (`C23179`): dòng LED `I ≈ (3.3 - 2.0) / 470 ≈ 2.8 mA` — đủ sáng rõ dưới ánh đèn hội trường mà không hao pin.
6. **Mạch chia áp giám sát pin (`R3`, `R4`, `C7`):**
   - `STM32F405` dùng nguồn `3.3 V`, chân `PA0` chịu tối đa `3.6 V` — nếu nối thẳng `VBAT_SYS` (`4.2 V`) vào `PA0` sẽ **làm hỏng kênh ADC/MCU**.
   - Cầu chia `10 kΩ / 10 kΩ` chia chính xác đôi điện áp: `VBAT_ADC = VBAT_SYS / 2` (`1.50 V` ở `3.0 V` → `2.10 V` ở `4.2 V`). Kết hợp `C7` (`100 nF`) tạo bộ lọc thông thấp `f_c = 318.3 Hz`, loại sạch nhiễu PWM động cơ và cung cấp điện tích tức thời cho tụ lấy mẫu ADC của STM32.

---

### 4.2. Bảng Đấu nối Chính xác Từng Linh kiện Chặng 1 (`17` linh kiện + `2× PWR_FLAG` + `1× No-Connect`)

> **Phím tắt KiCad 10 cần nhớ khi vẽ:** `A` (Add Symbol), `P` (Add Power Symbol: `GND`, `+3.3V`, `PWR_FLAG`), `W` (Draw Wire), `L` (Add Local Label), `Q` (Place No-Connect `X`), `R` (Rotate), `X`/`Y` (Mirror), `E` (Edit Properties — nhập `Reference`, `Value`, `Footprint`), `Ctrl+S` (Lưu).

| STT | Ref | Value (Gợi nhớ) | LCSC | Symbol gọi trong `Micromouse_Custom` (`A`) | Footprint *(đã gán sẵn)* | Đấu nối chính xác từng chân |
|---:|---|---|---|---|---|---|
| 1 | **`J1`** | `JST-PH_1S_BAT` | `C131337` | `Micromouse_Custom:JST-PH_1S_BAT` | `Connector_JST:JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical` | `Pin 1` → **`VBAT_RAW`**<br>`Pin 2` → **`GND`** |
| 2 | **`C1`** | `100nF` | `C1591` | `Micromouse_Custom:C_0603_100nF` | `Capacitor_SMD:C_0603_1608Metric` | `Pin 1` → **`VBAT_RAW`**<br>`Pin 2` → **`GND`** |
| 3 | **`Q1`** | `AO3401A` | `C15127` | `Micromouse_Custom:AO3401A` | `Package_TO_SOT_SMD:SOT-23` | `Pin 3 (D)` → **`VBAT_RAW`** *(cực dương pin)*<br>`Pin 2 (S)` → **`VBAT_MID`** *(nối chung Source với Q2)*<br>`Pin 1 (G)` → **`PWR_GATE`** |
| 4 | **`Q2`** | `AO3401A` | `C15127` | `Micromouse_Custom:AO3401A` | `Package_TO_SOT_SMD:SOT-23` | `Pin 2 (S)` → **`VBAT_MID`** *(nối chung Source với Q1)*<br>`Pin 3 (D)` → **`VBAT_SYS`** *(nguồn sau công tắc)*<br>`Pin 1 (G)` → **`PWR_GATE`** |
| 5 | **`R1`** | `100k` | `C25803` | `Micromouse_Custom:R_0603_100k` | `Resistor_SMD:R_0603_1608Metric` | `Pin 1` → **`VBAT_MID`**<br>`Pin 2` → **`PWR_GATE`** |
| 6 | **`SW1`** | `MSK12C02` | `C431540` | `Micromouse_Custom:SW_SPDT_MSK12C02` | `Button_Switch_SMD:SW_SPDT_Shouhan_MSK12C02` | `Pin 1 (A)` → **`GND`** *(vị trí ON)*<br>`Pin 2 (COM)` → **`PWR_GATE`**<br>`Pin 3 (B)` → **Đặt dấu `No-Connect (X)` (`Q`)** *(vị trí OFF)*<br>`Pin SH` → **`GND`** *(vỏ kim loại chống nhiễu)* |
| 7 | **`C2`** | `47uF` | `C96123` | `Micromouse_Custom:C_1206_47uF` | `Capacitor_SMD:C_1206_3216Metric` | `Pin 1` → **`VBAT_SYS`**<br>`Pin 2` → **`GND`** |
| 8 | **`C3`** | `47uF` | `C96123` | `Micromouse_Custom:C_1206_47uF` | `Capacitor_SMD:C_1206_3216Metric` | `Pin 1` → **`VBAT_SYS`**<br>`Pin 2` → **`GND`** |
| 9 | **`C4`** | `10uF` | `C19702` | `Micromouse_Custom:C_0603_10uF` | `Capacitor_SMD:C_0603_1608Metric` | `Pin 1` → **`VBAT_SYS`** *(đặt sát `U1 Pin 1`)*<br>`Pin 2` → **`GND`** |
| 10 | **`U1`** | `AP2112K-3.3` | `C51118` | `Micromouse_Custom:AP2112K-3.3` | `Package_TO_SOT_SMD:SOT-23-5` | `Pin 1 (VIN)` → **`VBAT_SYS`**<br>`Pin 2 (GND)` → **`GND`**<br>`Pin 3 (EN)` → **`VBAT_SYS`** *(nối trực tiếp vào VIN)*<br>`Pin 4 (NC)` → *(ẩn, tự động `no_connect`)*<br>`Pin 5 (VOUT)` → **`+3.3V`** |
| 11 | **`C5`** | `10uF` | `C19702` | `Micromouse_Custom:C_0603_10uF` | `Capacitor_SMD:C_0603_1608Metric` | `Pin 1` → **`+3.3V`** *(đặt sát `U1 Pin 5`)*<br>`Pin 2` → **`GND`** |
| 12 | **`C6`** | `100nF` | `C1591` | `Micromouse_Custom:C_0603_100nF` | `Capacitor_SMD:C_0603_1608Metric` | `Pin 1` → **`+3.3V`**<br>`Pin 2` → **`GND`** |
| 13 | **`R2`** | `470` | `C23179` | `Micromouse_Custom:R_0603_470R` | `Resistor_SMD:R_0603_1608Metric` | `Pin 1` → **`+3.3V`**<br>`Pin 2` → **`LED_PWR_A`** *(nối sang `D1 Pin 2`)* |
| 14 | **`D1`** | `LED_PWR_Green` | `C2986030` | `Micromouse_Custom:LED_0603_Green` | `LED_SMD:LED_0603_1608Metric` | `Pin 2 (A - Anode)` → **`LED_PWR_A`** *(từ `R2`)*<br>`Pin 1 (K - Cathode)` → **`GND`** *(⚠️ kiểm tra đúng chiều mũi tên hướng xuống `GND`!)* |
| 15 | **`R3`** | `10k` | `C25804` | `Micromouse_Custom:R_0603_10k` | `Resistor_SMD:R_0603_1608Metric` | `Pin 1` → **`VBAT_SYS`**<br>`Pin 2` → **`VBAT_ADC`** |
| 16 | **`R4`** | `10k` | `C25804` | `Micromouse_Custom:R_0603_10k` | `Resistor_SMD:R_0603_1608Metric` | `Pin 1` → **`VBAT_ADC`**<br>`Pin 2` → **`GND`** |
| 17 | **`C7`** | `100nF` | `C1591` | `Micromouse_Custom:C_0603_100nF` | `Capacitor_SMD:C_0603_1608Metric` | `Pin 1` → **`VBAT_ADC`**<br>`Pin 2` → **`GND`** |
| — | `#FLG01` | `PWR_FLAG` | — | `power:PWR_FLAG` *(bấm `P`)* | *(Không có)* | Nối trực tiếp vào đường dây **`GND`** |
| — | `#FLG02` | `PWR_FLAG` | — | `power:PWR_FLAG` *(bấm `P`)* | *(Không có)* | Nối trực tiếp vào đường dây **`VBAT_SYS`** |

### 4.3. Lưu ý Vẽ đẹp & Chạy ERC Chặng 1 Đạt `0 Errors / 0 Warnings`

1. **Cách xoay `Q1` & `Q2` cho dễ nhìn:** Đặt `Q1` bên trái (`Pin 3 (D)` hướng sang trái nối `VBAT_RAW`, `Pin 2 (S)` hướng sang phải nối `VBAT_MID`), đặt `Q2` đối xứng gương ngang (`X`) ngay bên phải (`Pin 2 (S)` hướng sang trái nối thẳng `Q1 Pin 2`, `Pin 3 (D)` hướng sang phải ra `VBAT_SYS`). Hai chân `Pin 1 (G)` nằm cạnh nhau ở phía dưới nối chung vào `PWR_GATE` — nhìn là thấy ngay cấu trúc đấu lưng `S-S` chuẩn sách giáo khoa!
2. **Đặt nhãn `VBAT_ADC` đúng cách để không bị cảnh báo `label_dangling`:** Nối liền dây giữa `R3 Pin 2` — `R4 Pin 1` — `C7 Pin 1`, rồi bấm `L` đặt nhãn **`VBAT_ADC`** trực tiếp trên đoạn dây giữa đó *(không kéo thừa một đoạn dây hở ra ngoài khoảng trống)*. Sang Chặng 2, bạn chỉ cần đặt thêm nhãn `VBAT_ADC` ở chân `PA0` (Pin 14) của `STM32F405RGT6` là 2 chặng tự động thông mạch!
3. **Đóng khung thẩm mỹ (khuyến khích):** Dùng công cụ `Draw Rectangle` (nét đứt màu xám) khoanh gọn toàn bộ Chặng 1 vào góc **trên-trái** tờ A3 và thêm tiêu đề chữ (`T`): **`1. 1S LIPO POWER, REVERSE PROTECTION & VBAT SENSE`**.
4. **Quy trình tự kiểm tra cuối Chặng 1 (Checklist bắt buộc trước khi sang Chặng 2):**
   - [ ] Đủ **`17` linh kiện** (`J1`, `Q1..Q2`, `SW1`, `U1`, `D1`, `R1..R4`, `C1..C7`), mọi `Reference` đều kết thúc bằng chữ số (hoặc chạy `Tools → Annotate Schematic...`).
   - [ ] Cả `17/17` linh kiện đã gán đúng `Footprint` theo bảng mục 4.2 (nhấn `Tools → Assign Footprints...` hoặc kiểm tra nhanh trong `Symbol Fields Table`).
   - [ ] Kiểm tra kỹ chiều **`Q1`** (`D = VBAT_RAW`, `S = VBAT_MID`), **`Q2`** (`S = VBAT_MID`, `D = VBAT_SYS`), **`U1`** (`Pin 3 EN → VBAT_SYS`), và **`D1`** (`Pin 2 Anode → R2`, `Pin 1 Cathode → GND`).
   - [ ] Đã đặt đủ **`2× PWR_FLAG`** (trên `GND` và `VBAT_SYS`) và **`1× No-Connect (X)`** (trên `SW1 Pin 3`).
   - [ ] Nhấn **Inspect → Electrical Rules Checker (`Run ERC`)** → kết quả phải là **`0` Errors, `0` Warnings**!

> **Bước tiếp theo:** Khi bạn vẽ xong Chặng 1 trong `micromouse_stm32f405.kicad_sch` và chạy ERC đạt `0/0` (hoặc gặp bất kỳ cảnh báo ERC nào cần gỡ lỗi), hãy báo lại để chúng ta kiểm tra trực tiếp file `.kicad_sch` của bạn và mở hướng dẫn chi tiết **Chặng 2 (STM32F405RGT6, Clock 25 MHz, Reset, BOOT0 & SWD)**!
