# Tổng hợp linh kiện Micromouse STM32F405 (Half-Size — Best Project 2026)

> **Nguồn đối chiếu:** Đồng bộ 100% với `micromouse_stm32f405.kicad_sch`, `AS5600.kicad_sch`, `VL53L0X.kicad_sch` (`123` ký hiệu linh kiện trên mạch = `38` mã LCSC có trong schematic [`115` linh kiện gồm cả `J8` `C2832269`] + `2` pad hàn động cơ `J4, J5` + `6` đầu nối board con đứng `J7, J9, J10, J11, J12, J15` + phụ kiện nắp jumper `C100114` ⇒ tổng **`39` mã LCSC** + **`3` linh kiện mua ngoài Shopee/Lazada + nam châm**).

## Các điểm đã sửa & bổ sung so với bản nháp cũ
1. **Sửa sai mã còi (`BZ1`):** Đổi từ `SMT-0440-T-HT-R` (`C3812211`, gói `4×4 mm` không vừa footprint) sang đúng **`MLT-8530` (`C94599`, gói `8.5×8.5 mm`)** khớp gói `8.5×8.5 mm` trên schematic (cần đối chiếu bản vẽ pad đáy PDF `C94599` với footprint `CMT-8504` trước khi đặt mạch).
2. **Sửa khái niệm tụ & tránh mua trùng:** Schematic **không có tụ hóa (Electrolytic)** — toàn bộ `36` tụ đều là **tụ gốm MLCC SMD**. Tách `2` tụ bulk `47 µF 1206` (`C2, C3`, `C96123`) ra khỏi mục LDO sang bảng Tụ gốm để không đặt nhầm 2 lần.
3. **Bổ sung đầy đủ linh kiện bị thiếu:** Thêm `2` LED màu `D7` Đỏ (`C2286`) & `D8` Vàng (`C72038`), `6` mã điện trở SMD (`10 kΩ`, `2.2 kΩ`, `100 Ω`, `47 Ω`, `470 Ω`, `100 kΩ`), và `6` mã tụ gốm MLCC (`100 nF`, `1 µF`, `10 µF`, `2.2 µF`, `10 pF`, `10 nF`).
4. **Chuẩn hóa số lượng theo schematic:** `D1, D6 = 2` LED xanh (`C2986030`), `J2, J6 = 2` header `1×2` (`C492401`, bổ sung `J6` ngắt nguồn Bluetooth `HC-05` khi thi), `SW3, SW4 = 2` nút nhấn (`C318884`), `Q1, Q2 = 2` MOSFET (`C110499`), `Q3, Q4, Q5, Q6, Q7 = 5` MOSFET (`C150506`), `U5, U6 = 2` encoder (`C499458`), `D2, D3, D4, D5 = 4` LED phát IR (`C55975`), `Q8, Q9, Q10, Q11 = 4` mắt thu IR (`C55976`).
5. **Rút gọn công tắc để tối ưu diện tích PCB (`50 × 54 mm`):** Đã bỏ nút Reset cứng `SW2` (dùng `SW1` tắt/bật nguồn hoặc `/NRST` qua `J3` ST-Link; vẫn giữ nguyên `R5 = 10 kΩ` và `C20 = 100 nF`) và DIP Switch 2-bit `SW5` (`DSHP02TS-S`, `C319052`), giữ lại `SW1` (nguồn), `SW3` (`START`), `SW4` (`MODE`).
6. **Nâng cấp MOSFET nguồn LiPo 1S (`Q1, Q2`):** Đổi từ `AO3401A` (`C15127`) sang **`DMP2035U-7` (`C110499`, `23 mΩ`, SOT-23)** để giảm hơn 50% sụt áp trên hệ nguồn 1S (đã đồng bộ 100% giữa Schematic và PCB).

---

## 1. Linh kiện mua ngoài LCSC (Shopee / Lazada / Cửa hàng VN)

| STT | Tên linh kiện & Link | Ký hiệu (Refs) | SL mạch | Gợi ý mua | Ghi chú |
| :-: | :--- | :--- | :-: | :-: | :--- |
| 1 | [Pin LiPo 3.7V 1S 300mAh 25C (Lazada)](https://www.lazada.vn/products/pdp-i2357260371-s11455065546.html?c=&channelLpJumpArgs=&clickTrackInfo=query%253Alipo%252B1s%252B300%252Bmah%252B20%252Bc%253Bnid%253A2357260371%253Bsrc%253ALazadaMainSrp%253Brn%253A6da542c1dd29d85e43e019af8c8eb4a7%253Bregion%253Avn%253Bsku%253A2357260371_VNAMZ%253Bprice%253A26000%253Bclient%253Adesktop%253Bsupplier_id%253A200165679963%253Bsession_id%253A%253Bbiz_source%253Ah5_internal%253Bslot%253A9%253Butlog_bucket_id%253A470687%253Basc_category_id%253A12908%253Bitem_id%253A2357260371%253Bsku_id%253A11455065546%253Bshop_id%253A1890600%253BtemplateInfo%253A107883_E%2523-1_A3_C%2523&freeshipping=1&fs_ab=2&fuse_fs=&lang=vi&location=Qu%E1%BA%A3ng%20Ninh&price=2.6E%204&priceCompare=skuId%3A11455065546%3Bsource%3Alazada-search-voucher%3Bsn%3A6da542c1dd29d85e43e019af8c8eb4a7%3BoriginPrice%3A26000%3BdisplayPrice%3A26000%3BisGray%3Afalse%3BsinglePromotionId%3A-1%3BsingleToolCode%3A-1%3BvoucherPricePlugin%3A0%3Btimestamp%3A1797254282355&ratingscore=5.0&request_id=6da542c1dd29d85e43e019af8c8eb4a7&review=1&sale=12&search=1&source=search&spm=a2o4n.searchlist.list.9&stock=1) | Cắm vào `J1` | 1 | 2–3 | Kiểm tra đầu giắc pin có khớp chuẩn cái **JST-PH 2.0mm 2P** (`J1`) không; nếu khác chuẩn cần mua thêm dây giắc cái `JST-PH 2.0mm` để bấm lại. Mua 2–3 viên để thay giữa các lượt thi. |
| 2 | [Module Bluetooth HC-05 (Shopee)](https://shopee.vn/product/16504852/27850377380?ctm_event_id=4237665819&utm_campaign=VN_COM_SEM_SHOPPING_NB_SP&utm_content=27850377380&utm_medium=cpc&utm_source=coccoc.com&utm_term=489613972) | Cắm vào `J8` | 1 | 1 | Cắm qua đế cái `1×6` (`C2832269`). **Lưu ý 1S:** breakout `HC-05` cần `3.6–6.0V` (dễ tụt áp khi pin 1S tải nặng; ưu tiên `HC-08`/`HLK-B40` 3.3V nếu cần ổn định ở áp thấp). **Bắt buộc rút hẳn module khỏi `J8` khi thi đấu** (tránh cấp nguồn ngược qua `PA2` theo luật Best Project 2026). |
| 3 | [Motor Coreless 612 3.7V 15000RPM (Shopee - gói 2 cái)](https://shopee.vn/2-c%C3%A1i-%C4%91%E1%BB%99ng-c%C6%A1-coreless-612-6x12mm-3.7v-15000rpm-tr%E1%BB%A5c-0.8mm-kde2580-i.49119859.1650649177?xptdk=33493024-3250-474a-8eb2-dafce2e69bc7) | `J4, J5` (`Motor_Pads` hàn trực tiếp) | 2 | 2–4 | Trục `0.8 mm`; link Shopee bán theo gói 2 cái (nên mua 1–2 cặp dự phòng). |
| 4 | **Nam châm đĩa cực đường kính cho Encoder `AS5600`** *(phụ kiện cơ khí ngoài schematic, chưa có link)* | Gắn đầu trục đối diện `U5, U6` | 2 | 4 | **Bắt buộc** chọn loại **nam châm từ hóa theo đường kính (Diametrically Magnetized)**, ví dụ `D6×2.5 mm` N35/N52 (nam châm từ hóa dọc trục thông thường sẽ **không** đọc được góc). |

> **Tham khảo đặt PCB + VL53L0X qua LCSC:** [Bài tham khảo đặt VL53L0X + mạch PCB (Cộng đồng Arduino VN)](https://www.facebook.com/groups/congdongarduinovn/posts/4935000486786592/)

---

## 2. IC chính, Cảm biến, MOSFET, Diode, Còi, Cầu chì & Thạch anh (LCSC — 15 mã)

| STT | Tên linh kiện & Link LCSC                                                                                     | Mã LCSC   | Ký hiệu (Refs)       | SL mạch | Gợi ý mua | Công dụng / Ghi chú                                                 |
| :-: | :------------------------------------------------------------------------------------------------------------ | :-------- | :------------------- | :-----: | :-------: | :------------------------------------------------------------------ |
|  1  | [STM32F405RGT6 (LQFP-64)](https://www.lcsc.com/product-detail/C15742.html)                                    | `C15742`  | `U2`                 |    1    |     2     | Vi điều khiển chính ARM Cortex-M4 168 MHz                           |
|  2  | [DRV8833PWPR (HTSSOP-16-EP)](https://www.lcsc.com/product-detail/C50506.html)                                 | `C50506`  | `U3`                 |    1    |     2     | Driver cầu H kép điều khiển 2 động cơ DC                            |
|  3  | [TDK InvenSense MPU-6500 (QFN-24 3×3mm)](https://www.lcsc.com/product-detail/C50278.html)                     | `C50278`  | `U4`                 |    1    |     2     | Cảm biến IMU 6 trục (Gia tốc + Gyro qua SPI)                        |
|  4  | [ams OSRAM AS5600-ASOT (SOIC-8)](https://www.lcsc.com/product-detail/C499458.html)                            | `C499458` | `U5, U6`             |    2    |     3     | 2 IC Encoder từ 12-bit (kênh trái/phải qua I2C)                     |
|  5  | [ST VL53L0CXV0DH/1 (Optical LGA-12)](https://www.lcsc.com/product-detail/C91199.html)                         | `C91199`  | `U7`                 |    1    |     2     | Cảm biến laser ToF đo khoảng cách phía trước                        |
|  6  | [Diodes AP2112K-3.3TRG1 (SOT-23-5)](https://www.lcsc.com/product-detail/C51118.html)                          | `C51118`  | `U1`                 |    1    |     2     | IC nguồn LDO 3.3V / 600 mA (`VBAT_SYS → +3V3`)                      |
|  7  | [Everlight IR26-51C/L110/TR8 (940nm Side-Looking)](https://www.lcsc.com/product-detail/C55975.html)           | `C55975`  | `D2, D3, D4, D5`     |    4    |    6–8    | 4 LED phát hồng ngoại 940 nm góc 20° (`1=A`, `2=K` chấm xanh)       |
|  8  | [Everlight PT26-51B/TR8 (940nm Side-Looking)](https://www.lcsc.com/product-detail/C55976.html)                | `C55976`  | `Q8, Q9, Q10, Q11`   |    4    |    6–8    | 4 Phototransistor thu IR đồng bộ (`1=E`, `2=C` chấm xanh)           |
|  9  | [Diodes DMP2035U-7 (P-MOSFET SOT-23, 23mΩ)](https://www.lcsc.com/product-detail/C110499.html)                              | `C110499`  | `Q1, Q2`             |    2    |     5     | `Q1` chống ngược cực pin, `Q2` đóng cắt nguồn mềm theo `SW1`        |
| 10  | [Diodes DMN3065LW-7 (N-MOSFET SOT-323/SC-70)](https://www.lcsc.com/product-detail/C150506.html)               | `C150506` | `Q3, Q4, Q5, Q6, Q7` |    5    |    10     | `Q3, Q4, Q5, Q6` kích xung 4 LED IR; `Q7` kích còi `BZ1`            |
| 11  | [Guangdong Hottech 1N5819WS (Schottky SOD-323)](https://www.lcsc.com/product-detail/C191023.html)             | `C191023` | `D9`                 |    1    |     5     | Diode dập xung ngược (flyback) bảo vệ cho còi `BZ1`                 |
| 12  | [Jiangsu Huaneng MLT-8530 (Buzzer SMD 8.5×8.5mm)](https://www.lcsc.com/product-detail/C94599.html)            | `C94599`  | `BZ1`                |    1    |     2     | Còi thụ động SMD 8.5×8.5 mm (**PRE-FAB CHECK:** đối chiếu PDF `C94599` với footprint `CMT-8504` trước khi đặt mạch vì thứ tự pad `1–2` vs `1–4` / 3-pad có thể khác nhau)        |
| 13  | [Littelfuse 0466004.NRHF (Cầu chì SMD 4A 1206 Fast-Acting)](https://www.lcsc.com/product-detail/C187596.html) | `C187596` | `F1`                 |    1    |     5     | Bảo vệ quá dòng tổng ngay sau giắc pin `J1`                         |
| 14  | [muRata BLM18PG121SN1D (Ferrite Bead 0603 120Ω@100MHz)](https://www.lcsc.com/product-detail/C14709.html)      | `C14709`  | `FB1`                |    1    |     5     | Lọc nhiễu cao tần cho nguồn analog `+3V3_A` (`VDDA` STM32)          |
| 15  | [YXC X322516MLB4SI (Thạch anh 16 MHz 3225 4-Pin, CL=9pF)](https://www.lcsc.com/product-detail/C13738.html)    | `C13738`  | `Y2`                 |    1    |     3     | Thạch anh ngoại HSE cho STM32 (dùng cùng tụ tải `C18, C19 = 10 pF`) |

---

## 3. LED báo hiệu, Nút nhấn, Công tắc & Đầu nối / Header (LCSC — 10 mã)

| STT | Tên linh kiện & Link LCSC | Mã LCSC | Ký hiệu (Refs) | SL mạch | Gợi ý mua | Công dụng / Ghi chú |
| :-: | :--- | :--- | :--- | :-: | :-: | :--- |
| 16 | [EVERLIGHT 19-217/G7C-AN1P2/6T (LED Xanh lá 0603)](https://www.lcsc.com/product-detail/C2986030.html) | `C2986030` | `D1, D6` | 2 | 10 | `D1` báo nguồn `+3V3`, `D6` trạng thái 1 (`/LED_STAT1`) |
| 17 | [Hubei KENTO KT-0603R (LED Đỏ 0603)](https://www.lcsc.com/product-detail/C2286.html) | `C2286` | `D7` | 1 | 10 | LED báo lỗi (`/LED_ERR`, qua `R34`) |
| 18 | [EVERLIGHT 19-213/Y2C-CQ2R2L/3T(CY) (LED Vàng 0603)](https://www.lcsc.com/product-detail/C72038.html) | `C72038` | `D8` | 1 | 10 | LED trạng thái 2 (`/LED_STAT2`, qua `R33`) |
| 19 | [SHOU HAN MSK12C02 (Công tắc gạt nguồn SPDT SMD)](https://www.lcsc.com/product-detail/C431540.html) | `C431540` | `SW1` | 1 | 3 | Công tắc bật/tắt nguồn robot |
| 20 | [XKB Connection TS-1187A-B-A-B (Nút nhấn SMD)](https://www.lcsc.com/product-detail/C318884.html) | `C318884` | `SW3, SW4` | 2 | 5 | `SW3` (START), `SW4` (MODE) *(đã bỏ `SW2` Reset)* |
| 21 | [JST B2B-PH-K-S(LF)(SN) (Giắc pin PH 2.0mm 1×2 Đứng)](https://www.lcsc.com/product-detail/C131337.html) | `C131337` | `J1` | 1 | 3 | Giắc cắm nguồn pin LiPo 1S trên PCB |
| 22 | [XFCN PZ254V-11-02P (Header đực 1×2 2.54mm)](https://www.lcsc.com/product-detail/C492401.html) | `C492401` | `J2, J6` | 2 | 5 | `J2` (`BOOT0` cứu chip) + `J6` (ngắt nguồn `HC-05` đúng luật thi 2026) |
| 23 | [XFCN PZ254V-11-05P (Header đực 1×5 2.54mm)](https://www.lcsc.com/product-detail/C492404.html) | `C492404` | `J3` | 1 | 3 | Cổng nạp/debug `ST-LINK V2` (`3V3, SWDIO, SWCLK, GND, NRST`) |
| 24 | [XFCN PM254V-11-06-H85 (Đế cắm cái 1×6 2.54mm)](https://www.lcsc.com/product-detail/C2832269.html) | `C2832269` | `J8` | 1 | 3 | Đế cái tháo lắp nhanh module Bluetooth `HC-05` |
| 25 | [BOOMELE 2.54 (Nắp chụp Jumper 2.54mm)](https://www.lcsc.com/product-detail/C100114.html) | `C100114` | Đi kèm `J2, J6` *(phụ kiện)* | 2 | 5–10 | 1 nắp cho `J6` (cấp nguồn `HC-05` lúc debug, rút khi thi) + 1 nắp cho `J2` (cứu chip `BOOT0`) |

---

## 4. Điện trở SMD (LCSC — 7 mã, tổng `40` con trên mạch)

| STT  | Tên linh kiện & Link LCSC                                                                                                    | Mã LCSC    | Ký hiệu (Refs)                                                   | SL mạch | Gợi ý mua | Công dụng / Ghi chú                                               |
| :--: | :--------------------------------------------------------------------------------------------------------------------------- | :--------- | :--------------------------------------------------------------- | :-----: | :-------: | :---------------------------------------------------------------- |
| 26.1 | [Milliohm HoLRT1206-1W-200mR-1% (0.20 Ω 1W ±1% 1206)](https://www.lcsc.com/product-detail/C5127778.html)                     | `C5127778` | `R9, R10`                                                        |    2    |     5     | Điện trở shunt giới hạn dòng cho `DRV8833` (`AISEN, BISEN`)       |
| 26.2 | [UNI-ROYAL 0603WAF1002T5E (10 kΩ ±1% 0603)](https://www.lcsc.com/product-detail/C25804.html)                                 | `C25804`   | `R3, R4, R5, R6, R7, R8, R11, R15, R19, R23, R27, R35, R37, R38` |   14    |    50     | Phân áp pin (`R3, R4`), pull-up `NRST`/`nFAULT`/`IMU_nCS`/`VL53L0X` (`R5, R8, R27, R37, R38`), pull-down `BOOT0`/`nSLEEP`/Gate MOSFET (`R6, R7, R11, R15, R19, R23, R35`) |
| 26.3 | [UNI-ROYAL 0603WAF2201T5E (2.2 kΩ ±1% 0603)](https://www.lcsc.com/product-detail/C4190.html) | `C4190`    | `R14, R17, R21, R25, R39, R40, R41, R42, R43, R44`               |   10    |    50     | 4 trở tải mắt thu IR + 6 trở kéo lên I2C (`AS5600` ×2, `VL53L0X`) |
| 26.4 | [UNI-ROYAL 0603WAF1000T5E (100 Ω ±1% 0603)](https://www.lcsc.com/product-detail/C22775.html)                                 | `C22775`   | `R12, R16, R20, R24, R36`                                        |    5    |    20     | Trở hạn dòng chân Gate cho 5 N-MOSFET `Q3, Q4, Q5, Q6, Q7`        |
| 26.5 | [UNI-ROYAL 0603WAF470JT5E (47 Ω ±1% 0603)](https://www.lcsc.com/product-detail/C23182.html)                                  | `C23182`   | `R13, R18, R22, R26`                                             |    4    |    20     | Trở hạn dòng xung phát cho 4 LED IR `D2, D3, D4, D5`              |
| 26.6 | [UNI-ROYAL 0603WAF4700T5E (470 Ω ±1% 0603)](https://www.lcsc.com/product-detail/C23179.html)                                 | `C23179`   | `R2, R32, R33, R34`                                              |    4    |    20     | Trở hạn dòng cho 4 LED báo hiệu `D1, D6, D7, D8`                  |
| 26.7 | [UNI-ROYAL 0603WAF1003T5E (100 kΩ ±1% 0603)](https://www.lcsc.com/product-detail/C25803.html)                                | `C25803`   | `R1`                                                             |    1    |    20     | Trở kéo lên `/PWR_GATE` cho mạch công tắc mềm `Q1, Q2`            |

---

## 5. Tụ điện gốm MLCC SMD (LCSC — 7 mã, tổng `36` tụ trên mạch)

> **Lưu ý:** Schematic **không sử dụng tụ hóa (Electrolytic)**; toàn bộ `36` tụ trên mạch đều là tụ gốm MLCC SMD. Mục `28. Tụ hóa` ở bản nháp cũ đã được lược bỏ và gom chuẩn vào bảng dưới đây.

| STT | Tên linh kiện & Link LCSC | Mã LCSC | Ký hiệu (Refs) | SL mạch | Gợi ý mua | Công dụng / Ghi chú |
| :-: | :--- | :--- | :--- | :-: | :-: | :--- |
| 27.1 | [Samsung CL10B104KB8NNNC (100 nF 50V X7R ±10% 0603)](https://www.lcsc.com/product-detail/C1591.html) | `C1591` | `C1, C6, C7, C8, C9, C10, C11, C12, C14, C20, C21, C26, C27, C28, C33, C34, C36, C39, C42` | 19 | 50 | Tụ decoupling/bypass cho MCU, IMU, AS5600, VL53L0X, DRV8833, Reset |
| 27.2 | [Samsung CL10A105KB8NNNC (1 µF 50V X5R ±10% 0603)](https://www.lcsc.com/product-detail/C15849.html) | `C15849` | `C15, C24, C25, C37, C38` | 5 | 20 | Lọc nguồn `+3V3_A` (`C15`), lọc cục bộ `+3V3` cụm IR (`C24, C25`) & 2 mạch con `AS5600` (`C37, C38`) |
| 27.3 | [Samsung CL10A106KP8NNNC (10 µF 10V X5R ±10% 0603)](https://www.lcsc.com/product-detail/C19702.html) | `C19702` | `C4, C5, C13, C35` | 4 | 20 | Tụ lọc vào/ra LDO `AP2112K` (`C4, C5`), lọc nguồn MCU (`C13`) & cảm biến (`C35`) |
| 27.4 | [Samsung CL10A225KO8NNNC (2.2 µF 16V X5R ±10% 0603)](https://www.lcsc.com/product-detail/C23630.html) | `C23630` | `C16, C17, C23` | 3 | 20 | Tụ lõi `VCAP_1, VCAP_2` của STM32 (`C16, C17`) + tụ `VINT` của `DRV8833` (`C23`) |
| 27.5 | [Samsung CL31A476MPHNNNE (47 µF 10V X5R ±20% 1206)](https://www.lcsc.com/product-detail/C96123.html) | `C96123` | `C2, C3` | 2 | 10 | 2 tụ bulk chống sụt áp trên đường `VBAT_SYS` (cấp động cơ/DRV8833) |
| 27.6 | [Samsung CL10C100JB8NNNC (10 pF 50V C0G ±5% 0603)](https://www.lcsc.com/product-detail/C1634.html) | `C1634` | `C18, C19` | 2 | 20 | 2 tụ tải cho thạch anh `Y2` (`16 MHz`) |
| 27.7 | [Samsung CL10B103KB8NNNC (10 nF 50V X7R ±10% 0603)](https://www.lcsc.com/product-detail/C1589.html) | `C1589` | `C22` | 1 | 20 | Tụ bơm điện áp (`VCP`) của `DRV8833` |

---

## 6. Ghi chú vận hành thực tế

- **Cứu chip STM32 khi bị khóa SWD (`J2` + `SW1`):** Tắt nguồn bằng `SW1` → cắm nắp jumper vào `J2` (`BOOT0`) → bật lại `SW1` (hoặc reset qua chân `/NRST` trên cổng SWD `J3`) → nạp lại/xóa chip → tắt nguồn và rút nắp jumper `J2`.
- **Ngắt Bluetooth khi vào thi (`J6` / `J8` — Luật Best Project 2026):** **Bắt buộc rút nắp jumper `J6` VÀ rút hẳn module `HC-05` khỏi đế `J8`** trước khi thi (tránh rò nguồn nuôi ngược qua chân `PA2` theo luật Best Project 2026).
- **Cụm nút điều khiển tại sân (Luật Best Project 2026 cấm nạp lại code sau khi công bố mê cung):**
  - `SW4` (`MODE` — `PD2`): bấm chuyển chế độ (hiển thị qua 3 LED `D6` Xanh `/LED_STAT1`, `D7` Đỏ `/LED_ERR`, `D8` Vàng `/LED_STAT2` và tiếng bíp còi `BZ1`).
  - `SW3` (`START` — `PA10`): xác nhận bắt đầu chạy.
  - Reset nhanh toàn bộ robot bằng công tắc nguồn `SW1`.
