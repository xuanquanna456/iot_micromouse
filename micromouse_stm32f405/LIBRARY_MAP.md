# Bản đồ Thư viện KiCad 10.0 & LCSC BOM — Half-Size Micromouse (`STM32F405RGT6`)

Dự án KiCad 10.0 tại: `micromouse_stm32f405.kicad_pro`  
Chuẩn thi đấu: **Best Project 2026 – Bảng Đại học (Half-Size Micromouse)** (`16×16` ô, kích thước tối đa `125×125 mm`, vô hiệu hóa truyền thông không dây khi thi đấu).  
Nguồn linh kiện & datasheet chính thức: **LCSC** (trừ động cơ & module `HC-08` mua ngoài).  
Lộ trình vẽ schematic từng chặng & kết quả mô phỏng trước (điện + KiCad 10 ERC): xem **`SCHEMATIC_ROADMAP.md`**.

> **Lưu ý BOM 1S rút gọn (`38` dòng LCSC duy nhất / `116` linh kiện; hoặc `37` dòng / `109` linh kiện nếu bỏ Chặng 7 `VL53L0X`):** Các giá trị `20 kΩ` (`C4184`), `4.7 µF` (`C19666`), `0.10 Ω` (`C25334`) và `JST-SH` (`C160390`) đã được **loại khỏi BOM đặt mua 1S chính** (dùng `10 kΩ/10 kΩ` cho `VBAT_ADC`, gộp `4.7 µF → 10 µF C19702`, chốt `0.20 Ω C25335` chống sụt áp 1S, dùng header `2.54 mm`). Toàn bộ 5 vị trí `PWR_FLAG` và quy tắc ERC đã được chạy kiểm chứng 0 lỗi / 0 cảnh báo trên KiCad 10.0.8!

---

## Cách sử dụng nhanh trong KiCad 10.0

> **[Cập nhật All-in-One & Global Libraries]:** Toàn bộ **47 symbol** (phủ **100% 38 mã linh kiện LCSC của cả 7 chặng**) đã được gom sẵn vào duy nhất thư viện **`Micromouse_Custom`** (và đã nạp vào cả **Thư viện tổng Global Libraries** lẫn Project Libraries), gắn sẵn `Footprint`, `MPN`, `LCSC` và link `Datasheet`. Khi bấm `A`, bạn chỉ cần mở mục **`Micromouse_Custom`** là có đủ hết linh kiện (riêng ký hiệu nguồn `GND`, `+3.3V`, `PWR_FLAG` vẫn bấm `P` trong thư viện `power`). *Nếu đang mở KiCad, hãy đóng và mở lại để KiCad nạp bảng thư viện mới.*

1. Mở trực tiếp `micromouse_stm32f405.kicad_pro` bằng **KiCad 10.0** (đã cấu hình sẵn `sym-lib-table` và `fp-lib-table` bằng đường dẫn tương đối `${KIPRJMOD}`).
2. Mở `micromouse_stm32f405.kicad_sch` (sheet trống khổ A3 đã có khung tên) → nhấn phím **`A`** (Add Symbol) → thư viện **`Micromouse_Custom`** đã được ghim sẵn đầu danh sách cùng toàn bộ thư viện chuẩn KiCad 10.
3. Toàn bộ symbol trong **`Micromouse_Custom`** đã được gán sẵn `Footprint`, mã `LCSC`, `MPN` và link `Datasheet` LCSC. Khi vẽ xong schematic, chỉ cần nhấn **Update PCB from Schematic (`F8`)**.
4. Board khởi đầu `micromouse_stm32f405.kicad_pcb` được cấu hình sẵn stackup **4 lớp** (`F.Cu / In1.Cu [GND] / In2.Cu [+3.3V] / B.Cu`, dày `1.0 mm` (bắt buộc chọn `PCB Thickness = 1.0 mm` khi đặt JLCPCB để khớp khe cắm `1.30 mm` của 3 board con đứng `STAND_HOST_04/06`), quy tắc DRC `0.127 mm` clearance / `0.15 mm` track tối thiểu, tương thích JLCPCB & QFN-24 pitch `0.4 mm`), khung viền mẫu `55×55 mm` (đường chéo `77.8 mm < 78 mm` để quay đầu 180° trong ô Half-Size — có thể chỉnh sửa tự do).

---

## 1. Linh kiện chính (Core ICs, Cảm biến & Truyền thông)

| # | Linh kiện | LCSC Code | Datasheet LCSC | Thư viện & Symbol (`Add Symbol`) | Footprint KiCad 10 | Ghi chú kỹ thuật quan trọng |
|---|---|---|---|---|---|---|
| 1 | **STM32F405RGT6** (MCU) | **`C15742`** | [C15742](https://www.lcsc.com/product-detail/C15742.html) | **Built-in:** `MCU_ST_STM32F4:STM32F405RGTx` | `Package_QFP:LQFP-64_10x10mm_P0.5mm` | Bắt buộc tụ `2.2 µF` low-ESR (`C23630`) nối `VCAP_1` (pin 31) & `VCAP_2` (pin 47) xuống GND. |
| 2 | **MPU-6500** (IMU 6-axis) | **`C50278`** | [C50278](https://www.lcsc.com/product-detail/C50278.html) | **Custom:** `Micromouse_Custom:MPU-6500` | `Micromouse_Custom:MPU-6500_QFN-24_3x3mm_P0.4mm_NoEP` *(built-in tương đương: `Sensor_Motion:InvenSense_QFN-24_3x3mm_P0.4mm`)* | **Chỉ dùng chân 1..24 — KHÔNG hàn Exposed Pad (EP) & KHÔNG đi dây/via dưới bụng IC** theo TDK `PS-MPU-6500A-01` Sec 8.4.2. Pin 10 `REGOUT` → `0.1 µF` GND; Pin 19 `RESV_DNC` để hở; Pin 20 `RESV_GND` nối GND. Kèm 3D STEP `MPU-6500.step`. |
| 3 | **DRV8833PWPR** (Motor Driver) | **`C50506`** | [C50506](https://www.lcsc.com/product-detail/C50506.html) | **Built-in:** `Driver_Motor:DRV8833PWP` | `Package_SO:HTSSOP-16-1EP_4.4x5mm_P0.65mm_EP3.4x5mm_Mask2.46x2.31mm_ThermalVias` | **KHÔNG copy lỗi Mushak:** Pin 14 `VINT` chỉ nối tụ `2.2 µF` (`C23630`) xuống GND + gắn **`PWR_FLAG`** lên net `DRV8833_VINT` (do symbol built-in khai báo chân 14 là `power_in`) — tuyệt đối KHÔNG nối `VM`! Pin 11 `VCP` nối tụ `10 nF` (`C1589`) tới `VM`. Hàn pad nhiệt 17 xuống GND. |
| 4 | **AS5600-ASOT** (×2 Encoder từ) | **`C499458`** | [C499458](https://www.lcsc.com/product-detail/C499458.html) | **Custom:** `Micromouse_Custom:AS5600` | `Micromouse_Custom:AS5600_SOIC-8_3.9x4.9mm_P1.27mm` *(hoặc built-in `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm`)* | Địa chỉ I2C cố định `0x36` → dùng 2 bus riêng (`I2C1` + `I2C2`, max `400 kHz` trên STM32F405). Chế độ `3.3V`: nối tắt Pin 1 `VDD5V` với Pin 2 `VDD3V3` (+ `1 µF` & `100 nF`). Kèm 3D STEP `AS5600.stp`. |
| 5 | **VL53L0CXV0DH/1** (ToF LGA-12) | **`C91199`** | [C91199](https://www.lcsc.com/product-detail/C91199.html) | **Built-in:** `Sensor_Distance:VL53L0CXV0DH1` | **`OptoDevice:ST_VL53L0X`** *(chuẩn 4.4×2.4 mm + STEP)* hoặc mặc định `Sensor_Distance:ST_VL53L1x` | Lắp trên board con đứng 90° (`STAND_HOST_06`/`STAND_SLAVE_06`). Chân 8 `DNC` để hở, đưa `XSHUT` (5) và `GPIO1` (7) về MCU. |
| 6 | **PT26-51B/TR8** (×4 Phototransistor 940nm) | **`C55976`** | [C55976](https://www.lcsc.com/product-detail/C55976.html) | **Custom:** `Micromouse_Custom:PT26-51B/TR8` | `Micromouse_Custom:Everlight_PT26-51B_SideLooker` | Chiếu ngang (`Lens → -Y`). **ĐÃ XÁC MINH (`DPT-0000077 Rev.4`):** Pin 1 = Emitter (`E`, Trái), Pin 2 = Collector (`C`, Phải - vạch sơn xanh lá); pad `0.90×1.40 mm`, khe trong `1.60 mm`. |
| 7 | **IR26-51C/L110/TR8** (×4 IR LED 940nm) | **`C55975`** | [C55975](https://www.lcsc.com/product-detail/C55975.html) | **Custom:** `Micromouse_Custom:IR26-51C/L110/TR8` | `Micromouse_Custom:Everlight_IR26-51C_SideLooker` | Chiếu ngang (`Lens → -Y`), góc hẹp 20°. **ĐÃ XÁC MINH (`DIR-0000251 Rev.4`):** Pin 1 = Anode (`A`, Trái), Pin 2 = Cathode (`K`, Phải - vạch sơn xanh lá); pad `0.90×1.40 mm`, khe trong `1.60 mm`. |
| 8a | **DMN3065LW-7** (N-MOSFET đơn — **CHỐT CHÍNH**, Qty 5) | **`C150506`** | [C150506](https://www.lcsc.com/product-detail/C150506.html) | **Custom:** `Micromouse_Custom:DMN3065LW-7` | `Package_TO_SOT_SMD:SOT-323_SC-70` | **CHỐT CHÍNH (thay mã lỗi `DMN3065DW-7`).** Diodes Inc `30V 4A`, `Rds(on) ≤ 85 mΩ @ 2.5V`, `1=G, 2=S, 3=D` (đã sửa lỗi ngược chân `Q_NMOS_DGS` của Mushak). Dùng **5 con** (4× IR TX + 1× Buzzer), mắc **low-side** (Source → GND, Drain → tải, Gate qua `100 Ω` + `10 kΩ` pull-down). |
| 8b | AO3400A *(Dự phòng tùy chọn LCSC — FET đơn SOT-23)* | **`C20917`** | [C20917](https://www.lcsc.com/product-detail/C20917.html) | **Built-in:** `Transistor_FET:AO3400A` | `Package_TO_SOT_SMD:SOT-23` | Phương án dự phòng dễ hàn tay hơn (`30V 5.7A`, `1=G, 2=S, 3=D`). |
| 8c | BSS138DW-7-F *(Dự phòng tùy chọn LCSC — FET kép SOT-363)* | **`C154900`** | [C154900](https://www.lcsc.com/product-detail/C154900.html) | **Custom:** `Micromouse_Custom:BSS138DW-7-F` *(hoặc built-in `Transistor_FET:Q_Dual_NMOS_S1G1D2S2G2D1`; tham khảo thêm `DMN2004DWK-7`)* | `Package_TO_SOT_SMD:SOT-363_SC-70-6` | Phương án dự phòng FET kép 6 chân (`50V 200mA`, chỉ cần 2 chip cho 4 kênh IR LED). Unit A: `1=S, 2=G, 6=D`; Unit B: `4=S, 5=G, 3=D`. |
| 9 | **HC-08** (BLE 4.0 UART — *mua ngoài LCSC*) | Header: **`C2718488`** *(BLE LCSC alt: `C2909085` HLK-B40 / `C411314` E104-BT02)* | [C2718488](https://www.lcsc.com/product-detail/C2718488.html) | **Custom:** `Micromouse_Custom:HC-08_4Pin` *(hoặc `HC-08_6Pin`)* | `Micromouse_Custom:HC-08_Header_1x04_P2.54mm` *(hoặc `HC-08_Header_1x06_P2.54mm` / `HC-08_JST_SH_1x04_P1.00mm`)* | **Bắt buộc luật Best Project 2026:** cắm rời qua header + ngắt nguồn `VCC_BLE` bằng jumper (`C492401`) hoặc công tắc `MSK12C02` (`C431540`) để vô hiệu hóa hoàn toàn trước khi thi. |

---

## 2. Khối Nguồn & Bảo vệ (100% LCSC Verified)

| Chức năng | MPN | LCSC Code | Datasheet LCSC | Thư viện & Symbol (`Add Symbol`) | Footprint KiCad 10 | Ghi chú |
|---|---|---|---|---|---|---|
| **1S ULDO — CHỐT CHÍNH (Pin 1S LiPo)** | `AP2112K-3.3TRG1` | **`C51118`** | [C51118](https://www.lcsc.com/product-detail/C51118.html) | **Custom (có sẵn mã LCSC):** `Micromouse_Custom:AP2112K-3.3` *(hoặc built-in `Regulator_Linear:AP2112K-3.3`)* | `Package_TO_SOT_SMD:SOT-23-5` | **CHỐT CHÍNH.** `600 mA`, dropout `~125 mV @ 300 mA`, chạy ổn định pin LiPo 1S (`3.5–4.2V`). Đấu chân: `1:VIN, 2:GND, 3:EN → nối VIN, 4:NC (để hở), 5:VOUT`; gắn tụ gốm `1 µF–10 µF` ở cả đầu vào và đầu ra. |
| 1S ULDO dự phòng 1 | `ME6211C33M5G-N` | **`C82942`** | [C82942](https://www.lcsc.com/product-detail/C82942.html) | `Regulator_Linear:ME6211C33M5` | `Package_TO_SOT_SMD:SOT-23-5` | `500 mA`, giá rẻ phổ biến. |
| 1S ULDO dự phòng 2 | `TLV75533PDBVR` | **`C404027`** | [C404027](https://www.lcsc.com/product-detail/C404027.html) | `Regulator_Linear:TLV75533PDBV` | `Package_TO_SOT_SMD:SOT-23-5` | `500 mA`, TI low-dropout. |
| 1S Buck-Boost cao cấp | `TPS63001DRCR` + `SWPA3015S2R2MT` | **`C28060`** + **`C43389`** | [C28060](https://www.lcsc.com/product-detail/C28060.html) | `Regulator_Switching:TPS63001` + `Device:L` | `Package_SON:Texas_DRC0010J_ThermalVias` + `Inductor_SMD:L_Sunlord_SWPA3015S` | `1.8–5.5V → 3.3V 1.2A`, miễn nhiễm sụt áp động cơ 1S. |
| 2S Sync Buck *(nếu dùng pin 2S + motor 6V)* | `AP63203WU-7` + `SWPA4020S3R3MT` | **`C780769`** + **`C83424`** | [C780769](https://www.lcsc.com/product-detail/C780769.html) | `Regulator_Switching:AP63203WU` + `Device:L` | `Package_TO_SOT_SMD:TSOT-23-6` + `Inductor_SMD:L_Sunlord_SWPA4020S` | `3.8–32V → 3.3V 2A`, hiệu suất ~90%, không nóng như AMS1117. |
| *(KHÔNG khuyên dùng 1S)* | `AMS1117-3.3` | **`C6186`** | [C6186](https://www.lcsc.com/product-detail/C6186.html) | `Regulator_Linear:AMS1117-3.3` | `Package_TO_SOT_SMD:SOT-223-3_TabPin2` | Dropout `1.1–1.3V` → sập nguồn dưới `4.5V` (lỗi trên pin 1S LiPo!). |
| **Bảo vệ ngược cực + Công tắc nguồn (Topology B)** | `AO3401A` (×2 back-to-back) | **`C15127`** | [C15127](https://www.lcsc.com/product-detail/C15127.html) | `Transistor_FET:AO3401A` | `Package_TO_SOT_SMD:SOT-23` | P-MOSFET `-30V -4A`. Mắc 2 con đấu lưng chung Source (`S-S`), chung Gate kéo lên Source qua `100 kΩ` (`C25803`), kéo Gate xuống GND bằng công tắc `MSK12C02` (`C431540`). |
| **Công tắc gạt SMD (Gate / BLE VCC)** | `MSK12C02` | **`C431540`** | [C431540](https://www.lcsc.com/product-detail/C431540.html) | **Custom:** `Micromouse_Custom:SW_SPDT_MSK12C02` | `Button_Switch_SMD:SW_SPDT_Shouhan_MSK12C02` | Symbol custom đã gồm đủ chân `1, 2 (COM), 3` và `SH` (nối GND). Max `50 mA` — chỉ đóng cắt Gate MOSFET hoặc `VCC_BLE`, không tải trực tiếp dòng motor! |

---

## 3. Thạch anh, Nút nhấn, Còi, Đầu nối & Linh kiện phụ trợ (LCSC Verified)

| Hạng mục | MPN | LCSC Code | Datasheet LCSC | Thư viện & Symbol (`Add Symbol`) | Footprint KiCad 10 | Ghi chú |
|---|---|---|---|---|---|---|
| **Thạch anh HSE 25 MHz** *(Khuyên dùng)* | `X322525MOB4SI` (`CL=12pF`) | **`C9006`** | [C9006](https://www.lcsc.com/product-detail/C9006.html) | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | JLCPCB Basic; ghép 2 tụ `20 pF` (`C1648`). |
| Thạch anh HSE 8 MHz *(tùy chọn)* | `X32258MSB4SI` (`CL=20pF`) | **`C2682774`** | [C2682774](https://www.lcsc.com/product-detail/C2682774.html) | `Device:Crystal_GND24` | `Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm` | Cần tụ tải `30–33 pF`. |
| **Nút nhấn SMD (×3: NRST, START, MODE)** | `TS-1187A-B-A-B` (5.1×5.1mm) | **`C318884`** | [C318884](https://www.lcsc.com/product-detail/C318884.html) | `Switch:SW_Push` | `Button_Switch_SMD:SW_Push_1P1T_XKB_TS-1187A` | Native KiCad 10 footprint (`pads 1,1,2,2`), khớp hoàn toàn `SW_Push`. |
| **Công tắc DIP 2 bit chọn mode** | `DSHP02TS-S` | **`C319052`** | [C319052](https://www.lcsc.com/product-detail/C319052.html) | `Switch:SW_DIP_x02` | `Button_Switch_SMD:SW_DIP_SPSTx02_Slide_KingTek_DSHP02TS_W7.62mm_P1.27mm` | Chọn mode Explore / Speed Run / Calibration không cần nạp lại code (Luật 2026). |
| **Còi từ SMD thụ động (Khuyên dùng LCSC)** | `MLT-8530` (8.5×8.5×3.0mm) | **`C94599`** | [C94599](https://www.lcsc.com/product-detail/C94599.html) | **Custom:** `Micromouse_Custom:MLT-8530` | `Buzzer_Beeper:MagneticBuzzer_CUI_CMT-8504-100-SMT` | `2.5–4.5 V_o-p, 2.7 kHz, 16 Ω`. **Cấp nguồn từ `VBAT_SYS`** (tránh nhiễu cảm kháng lên `+3.3V`), đóng cắt low-side bằng `DMN3065LW-7` (`C150506`) + diode dập xung `1N5819WS`! *(Bản nhỏ hơn trên LCSC: `MLT-5020` `C94598`, `MLT-7525` `C95299`.)* **Xem PRE-FAB CHECK!** |
| **Diode dập xung còi (Flyback Schottky)** | `1N5819WS` (SOD-323, 40V 1A) | **`C191023`** | [C191023](https://www.lcsc.com/product-detail/C191023.html) | `Diode:1N5819WS` | `Diode_SMD:D_SOD-323` | Mắc song song ngược với 2 đầu còi (`Pin 1 Cathode → VBAT_SYS`, `Pin 2 Anode → Drain MOSFET`). |
| **Cuộn lọc nhiễu VDDA (Ferrite Bead)** | `BLM18PG121SN1D` (120Ω@100MHz) | **`C14709`** | [C14709](https://www.lcsc.com/product-detail/C14709.html) | `Device:FerriteBead` | `Inductor_SMD:L_0603_1608Metric` | Lọc nguồn `+3.3V_A` cho chân `VDDA` ADC (gắn **`PWR_FLAG`** trên `+3.3V_A`!). |
| **Jack pin 1S LiPo (`JST-PH` 2P)** | `B2B-PH-K-S(LF)(SN)` | **`C131337`** | [C131337](https://www.lcsc.com/product-detail/C131337.html) | `Connector_Generic:Conn_01x02` | `Connector_JST:JST_PH_B2B-PH-K_1x02_P2.00mm_Vertical` | Nếu dùng 2S LiPo: đổi sang `JST-XH` `C158012` (`Connector_JST:JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical`). |
| Đầu nối 4P nhỏ gọn (`JST-SH` 1.0mm — *tùy chọn, đã rút gọn khỏi BOM chính*) | `BM04B-SRSS-TB(LF)(SN)` | **`C160390`** | [C160390](https://www.lcsc.com/product-detail/C160390.html) | `Connector_Generic_MountingPin:Conn_01x04_MountingPin` *(nếu dùng FP built-in `-1MP`)* hoặc `Connector_Generic:Conn_01x04` *(nếu dùng FP custom)* | `Connector_JST:JST_SH_BM04B-SRSS-TB_1x04-1MP_P1.00mm_Vertical` *(ghép `Conn_01x04_MountingPin` cho pad `MP`)* hoặc `Micromouse_Custom:HC-08_JST_SH_1x04_P1.00mm` *(pad neo không tên, ghép thẳng `Conn_01x04` / `HC-08_4Pin`)* | Tùy chọn nếu muốn làm gọn đầu dây BLE/SWD (BOM chính dùng header 2.54mm). |
| **Header SWD 1×5 (2.54mm)** | `PZ254V-11-05P` | **`C492404`** | [C492404](https://www.lcsc.com/product-detail/C492404.html) | `Connector_Generic:Conn_01x05` | `Connector_PinHeader_2.54mm:PinHeader_1x05_P2.54mm_Vertical` | `3V3, SWDIO, SWCLK, GND, NRST`. |
| **Jumper 1×2 (BLE VCC / BOOT0)** | `PZ254V-11-02P` | **`C492401`** | [C492401](https://www.lcsc.com/product-detail/C492401.html) | `Connector_Generic:Conn_01x02` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | Rút jumper `J_BLE_PWR` trước khi thi để cắt hẳn nguồn `HC-08` (gắn **`PWR_FLAG`** trên `VCC_BLE`!). |
| **Board con đứng 90° (AS5600 / VL53L0X)** | *(PCB-to-PCB Mushak style)* | — | — | `Connector_Generic:Conn_01x04` / `Conn_01x06` | `Micromouse_Custom:STAND_HOST_04` & `STAND_SLAVE_04` / `STAND_HOST_06` & `STAND_SLAVE_06` | Hàn vuông góc mạch con encoder `AS5600` (4 pin) và `VL53L0X` (6 pin) — **yêu cầu PCB dày `1.0 mm`** (khe cắm rộng `1.30 mm`). |
| **Chân hàn / Khuyết khung động cơ** | *(Tham khảo Mushak coreless)* | — | — | `Connector_Generic:Conn_01x02` | `Micromouse_Custom:motor` *(hoặc `PinHeader_1x02`)* | Chỉnh sửa lại `Edge.Cuts` theo đúng đường kính động cơ thực tế. |
| **LED 0603 (an toàn 3.3V)** | Xanh lá `19-217/G7C-AN1P2/6T` (`Vf 1.7–2.4V`), Đỏ `KT-0603R`, Vàng `19-213/Y2C` | **`C2986030`** (G), **`C2286`** (R), **`C72038`** (Y) | [C2986030](https://www.lcsc.com/product-detail/C2986030.html) | `Device:LED` | `LED_SMD:LED_0603_1608Metric` | Tránh LED xanh lá `Vf ≥ 3.1V` (`C72043`/`C12624`) vì rất tối ở nguồn `3.3V`. |
| **Điện trở 0603 (±1% — 6 giá trị rút gọn)** | `47Ω` (`C23182`), `100Ω` (`C22775`), `470Ω` (`C23179`), `2.2kΩ` (`C4190`), `10kΩ` (`C25804`), `100kΩ` (`C25803`) | Xem cột bên | — | `Device:R` | `Resistor_SMD:R_0603_1608Metric` | Đã rút gọn `20kΩ` (`VBAT_ADC` dùng `10kΩ/10kΩ`, tăng +50% độ phân giải ADC 1S!). *(Symbol `R_0603_4k7` `C23162` vẫn giữ trong `Micromouse_Custom` nếu cần tinh chỉnh.)* |
| **Điện trở shunt DRV8833 `ISEN` (1206 — CHỐT CHÍNH)** | `0.20Ω 0.25W` (`1206W4F200LT5E`, `I_chop = 1.0 A/motor`, `P = 0.20W ≤ 0.25W`) | **`C25335`** | [C25335](https://www.lcsc.com/product-detail/C25335.html) | `Device:R` | `Resistor_SMD:R_1206_3216Metric` | **Bắt buộc cho pin 1S:** mô phỏng cho thấy `0.10Ω` (`C25334`) gây sụt áp `>1.0V` làm sập `AS5600` & quá công suất `0.40W > 0.25W`. |
| **Tụ gốm MLCC Samsung (7 giá trị rút gọn)** | `20pF` (`C1648`), `10nF` (`C1589`), `100nF` (`C1591`), `1µF` (`C15849`), `2.2µF` (`C23630`), `10µF` (`C19702`), `47µF 1206` (`C96123`) | Xem cột bên | — | `Device:C` | `Capacitor_SMD:C_0603_1608Metric` (`C_1206_3216Metric` cho `47µF`) | Đã gộp `4.7µF` vào `10µF` (`C19702`, hợp chuẩn `AN4488` & `VL53L0X`). `10nF` là **`C1589`** (không nhầm `C1588` = `1nF`). |
| **Lỗ bắt ốc M2** | Standoff M2 | — | — | `Mechanical:MountingHole` | `MountingHole:MountingHole_2.2mm_M2` | Gắn đế trượt PTFE & cố định khung. |
| *(Tham khảo Mushak — Không có trên LCSC)* | `SMT-0440-T-R` / `TL1015AF160QG` | Non-LCSC | — | `Micromouse_Custom:SMT-0440-T-R` / `Micromouse_Custom:TL1015AF160QG` | `Micromouse_Custom:XDCR_SMT-0440-T-R` / `SW_TL1015AF160QG` | Giữ lại kèm 3D STEP để tham khảo nếu mua DigiKey; đặt LCSC nên dùng `MLT-8530` (`C94599`) & `TS-1187A` (`C318884`). |

---

## 4. ⚠️ KIỂM TRA BẮT BUỘC TRƯỚC KHI XUẤT GERBER (PRE-FAB CHECK)

Trước khi gửi nhà máy gia công PCB (JLCPCB / PCBWay), hãy tải PDF trực tiếp từ trang LCSC của các mã sau và đối chiếu bằng mắt trên PCB Editor:

1. **`PT26-51B/TR8` (`C55976`) & `IR26-51C/L110/TR8` (`C55975`) — ĐÃ XÁC MINH:**
   - Đã đối chiếu trực tiếp PDF gốc Everlight LCSC (`DPT-0000077 Rev.4` & `DIR-0000251 Rev.4`): `Everlight_PT26-51B_SideLooker` (`1=E` Trái, `2=C` Phải vạch xanh) và `Everlight_IR26-51C_SideLooker` (`1=A` Trái, `2=K` Phải vạch xanh); cả hai dùng pad **`0.90 × 1.40 mm`**, khe hở trong **`1.60 mm`** (tâm `±1.25 mm`) và thấu kính hướng `-Y`.
2. **`MLT-8530` (`C94599`)** *(hoặc `MLT-5020` `C94598` / `MLT-7525` `C95299`)*:
   - Đối chiếu vị trí 2 chân cuộn dây (`1: +`, `2: -`) so với 2 pad neo cơ khí (`3, 4: NC`) trong bản vẽ đáy của PDF LCSC `C94599` so với footprint `Buzzer_Beeper:MagneticBuzzer_CUI_CMT-8504-100-SMT` (4 pad góc tại `(±3.5, ±3.5) mm`).
3. **`MPU-6500` (`C50278`):**
   - Giữ nguyên vùng **KEEPOUT** ở mặt `F.Cu` (và không đặt via/đồng bên dưới bụng IC ở lớp kế tiếp) theo `PS-MPU-6500A-01` Sec 8.4.2; không phủ kem hàn vào giữa bụng IC.
4. **`HC-08` (module mua ngoài):**
   - Đo lại thứ tự 4 chân (`RXD, TXD, GND, VCC`) và kiểm tra xem board breakout HC-08 thực tế nhận `3.3V` hay `5V` (có LDO trên board hay không) trước khi cấp nguồn.
