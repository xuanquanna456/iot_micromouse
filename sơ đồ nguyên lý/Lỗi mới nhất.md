> **Xác minh bản vẽ:** File tải lên (`207,625 bytes`) trùng khớp 100% `SHA-256` với `test2.kicad_sch` trên máy (bản cập nhật mới đã nâng `BT1` lên **XT30**, cập nhật footprint `VL53L0X_Module` dạng đứng 4+2 và `Motor_N20_Encoder_UET` sang `1:M1, 2:GND, 3:C1, 4:C2, 5:3V3, 6:M2`). Toàn bộ số liệu dưới đây đã được **3 chuyên gia phân tích độc lập + 1 vòng kiểm chứng chéo (`verifier`)** đối chiếu trực tiếp với netlist, `test2.kicad_pro` và các file `.kicad_mod` (chưa chỉnh sửa bất kỳ file nào).
>
> **Các hạng mục cốt lõi đã xác minh ĐẠT (An toàn):**
> - **Phân cực bán dẫn & tụ:** `BT1` (`1=GND` cạnh vát `-`, `2=+7.4V` cạnh phẳng `+` — khớp 100% chuẩn Amass XT30), `C1/C3` (`1=+`, `2=-`), `D1/D2` (`2=A`, `1=K`, đã kiểm `(mirror y)`).
> - **Bus & Ngoại vi MCU (`U1` STM32F103C8T6):** UART1 nối chéo đúng (`PA9↔RXD`, `PA10↔TXD`); Encoder phần cứng `TIM2 (PA0/PA1)` & `TIM3 (PA6/PA7)`; PWM `TIM4_CH3/CH4 (PB8/PB9)` không xung đột `I2C1 (PB6/PB7)` khi `I2C1_REMAP = 0`; `U4.7 (AD0)=GND` (`0x68`) không trùng `0x29` của `U5–U8`; `SW1 (EXTI8)` & `SW2 (EXTI3)` không trùng line; thạch anh/BOOT/NRST đã có sẵn trên Blue Pill; công suất điện trở hiện có đều rất dư (`R1 = 1.7 mW`, `R2 = 9.0 mW`, `R3/R4 ≤ 2.3 mW` so với gói 0805 = `125 mW`).

---

## 1. `[Lỗi nghiêm trọng - Bắt buộc sửa]`

### 1.1 Quá tải dòng & quá nhiệt LDO `3.3V` nội trên Blue Pill (`U1`)
- **Designators:** `U1` (pin 18, 40 `3V3`), `U4`, `U5–U8`, `M1`, `M3`, `U9` (pin 2 `VCC`), `R3`, `R4`.
- **Nets:** `+3V3`, `+5V`.
- **Ước lượng định lượng:**
  - Tổng tải trên `+3V3`: STM32 + LED bo (`40–50 mA`) + 4× `VL53L0X` (`80 mA` TB / **`160 mA` đỉnh** khi phát laser đồng thời) + 2× Hall Encoder (`20–40 mA`) + `GY-521` (`8–10 mA`) + `U9.VCC`/I2C/`D1` (`6–10 mA`) = **`155–190 mA` liên tục**, **`260–275 mA` đỉnh**.
  - Tổn hao trên LDO Blue Pill ($\Delta V = 5.0 - 3.3 = 1.7\text{ V}$): $P_{\text{cont}} \approx \mathbf{0.31\text{ W}}$, $P_{\text{peak}} \approx \mathbf{0.46\text{ W}}$.
  - Nhiệt độ tiếp giáp $T_J$ (ở $T_A = 35\ ^\circ\text{C}$):
    - Bản chuẩn **`RT9193-33GB`** (SOT-23-5, $I_{\max} = 300\text{ mA}$, $P_{D,\max} = 0.4\text{ W}$, $\theta_{JA} = 250\ ^\circ\text{C/W}$): $T_{J,\text{cont}} \approx \mathbf{112\ ^\circ\text{C}}$, $T_{J,\text{peak}} \approx \mathbf{150\ ^\circ\text{C}}$ → chạm ngưỡng Thermal Shutdown, reset MCU giữa mê cung.
    - Bản clone **`XC6206 / 662K`** (SOT-23-3, $I_{\max} = 200\text{ mA}$, $P_{D,\max} = 0.25\text{ W}$, $\theta_{JA} \approx 300\ ^\circ\text{C/W}$): **vượt cả giới hạn dòng lẫn công suất** → sập áp/cháy LDO.
- **Phương án sửa:**
  - Thêm **1 IC LDO 3.3V rời Low-Dropout** trên mạch carrier lấy nguồn từ `+5V` tạo rail **`+3V3_EXT`** nuôi toàn bộ ngoại vi (`U5–U8`, `M1.5`, `M3.5`, `U9.2`, pull-up): chọn **`AP2114HA-3.3`** (SOT-223, `1A`, $V_{DO} \approx 0.45\text{ V}$, $\theta_{JA} \approx 90\ ^\circ\text{C/W}$ → tại `150 mA`: $P = 0.255\text{ W}$, $T_J \approx 58\ ^\circ\text{C}$) hoặc **`MCP1825S-3302E`** (kèm tụ `10 µF` X7R vào / `22 µF` X7R ra). *(Tránh dùng `AMS1117-3.3` nếu rail `+5V` có khả năng tụt dưới `4.6V` vì $V_{DO} = 1.1\text{–}1.3\text{ V}$).*
  - **Tuyệt đối tách rời `+3V3_EXT` khỏi `U1.18/40 (+3V3_MCU)`** (và **không nối `U1.1 VBAT` vào `+3V3_EXT`** vì nhiều bo Blue Pill nối nội `VBAT` với `3V3_MCU`) để tránh chập 2 ngõ ra LDO. Khi đó LDO Blue Pill chỉ nuôi STM32 (`~45 mA`, $P \approx 0.064\text{ W}$, $T_J \approx 51\ ^\circ\text{C}$).

### 1.2 Rủi ro quá tải & rò ngược nguồn (Back-powering) khi nạp/debug bằng ST-Link V2 và thiếu Jumper cô lập nguồn
- **Designators:** `U1` (pin 18, 40 `3V3`, pin 38 `5V`, pin 26 `PA9`, pin 27 `PA10`), `U3` (`OUT+`), `C1` (`330µF`), `U2` (`HC-05`), `U4` (`GY-521`), `U5–U8` (`VL53L0X`), `U9` (`VM`).
- **Nets:** `+3V3`, `+5V`, `/VBAT_SW`, `/MCU_TX`, `/MCU_RX`, `/I2C_SCL`, `/I2C_SDA`, `/XSHUT_1..4`.
- **Ước lượng định lượng:**
  - Nếu **chỉ nạp/debug bằng ST-Link V2** (không cắm cổng Type-C vào Blue Pill) thì rủi ro xung đột `USB VBUS ↔ Buck` và inrush `660 µF` lên cổng USB laptop sẽ **không xảy ra trong sử dụng bình thường**.
  - Tuy nhiên, **dùng ST-Link V2 vẫn có 2 bẫy nguồn/back-powering rất dễ gặp** trên sơ đồ hiện tại (cộng thêm rủi ro khi bring-up):
    1. **Nếu cắm đủ 4 dây ST-Link (có dây `3.3V`) lúc `SW3` TẮT (`+5V = 0V`):**
       - **Quá tải ST-Link V2:** Cục ST-Link V2 USB vỏ nhôm phổ thông chỉ cấp được **`~100–150 mA`** ở chân `3.3V`, trong khi `+3V3` hiện đang kéo theo cả `4× VL53L0X + GY-521 + 2× Encoder` (`155–270 mA`) → dễ sụt áp, lỗi nạp hoặc nóng/chết LDO trong ST-Link.
       - **Rò ngược sang `+5V` và chân tín hiệu:** Dòng rò ngược qua body diode của LDO trên Blue Pill từ `3V3` ra `U1.38 (5V)` sẽ đẩy `~2.5–2.7 V` lơ lửng sang `C1 (330 µF)`, `U2 (HC-05)` và `U3`; đồng thời `PA9 (TX)` ở mức HIGH `3.3 V` đẩy dòng ngược qua diode ESD vào `U2.5 (RXD)` khi HC-05 chưa có nguồn `5V` (và nếu đã chuyển `U4 GY-521` sang `+5V`, GY-521 mất nguồn sẽ kéo sụp bus `I2C`).
    2. **Nếu cắm đủ 4 dây ST-Link (có dây `3.3V`) lúc `SW3` BẬT:** Chân `3.3V` của ST-Link V2 **đấu song song trực tiếp với LDO `3.3V` trên Blue Pill** → 2 LDO tranh chấp nguồn với nhau.
    3. **Thiếu jumper cô lập khi bring-up:** Biến trở `MP1584EN` xuất xưởng thường ở `7–12 V`, bật `SW3` lần đầu trước khi chỉnh áp sẽ đốt sạch toàn mạch nếu nối cứng `U3.3 → +5V`.
- **Phương án sửa & cách dùng ST-Link V2 chuẩn nhất:**
  - **Thao tác nạp/debug an toàn nhất:** Rút jumper **`JP_VM`** (ngắt nguồn động cơ) → bật **`SW3`** để mạch tự nuôi bằng pin/nguồn ngoài → **chỉ cắm 3 dây từ ST-Link V2: `SWDIO`, `SWCLK`, `GND`** (bỏ dây `3.3V`).
  - **Trên schematic vẫn nên giữ/bổ sung 4 hạng mục sau:**
    1. **`JP_5V` & `JP_VM`** (header `1×2` ≥ 3A + shunt): `JP_5V` đặt sau tụ lọc đầu ra `U3` (`C1` giảm xuống **`47–100 µF / 16V Low-ESR`**) để chỉnh `MP1584EN` đúng `5.00 V` trước khi đóng tải; `JP_VM` đặt giữa `/VBAT_SW` và `U9.1 (VM)` để cô lập động cơ khi debug trên bàn.
    2. **LDO `3.3V` ngoài (`+3V3_EXT`) tách khỏi `U1.3V3`** (liên kết mục `1.1`): vừa giải quyết quá nhiệt LDO Blue Pill khi chạy mê cung, vừa giúp nếu lỡ nạp bằng `3.3V` ST-Link lúc tắt `SW3` thì ST-Link chỉ phải nuôi riêng chip STM32 (`~45 mA`), không bị quá tải.
    3. **Trở nối tiếp `470 Ω – 1 kΩ` (0805) trên `/MCU_TX`, `/MCU_RX`** (và `1 kΩ` trên `/XSHUT_1..4`) để chặn back-powering vào `U2`/`U5–U8` (giới hạn dòng sự cố $\le 2.7\text{ mA}$, $RC \approx 20\text{ ns} \ll T_{\text{bit}} = 8.68\ \mu\text{s}$ ở 115200 bps).
    4. **1 diode Schottky `D_BP` (`SS14`/`SS34`) ngay trước `U1.38 (5V)`** (Anode tại `+5V`, Cathode tại `U1.38`): rất rẻ và gọn, vừa chặn rò ngược `3.3V → 5V` khi nạp ST-Link lúc tắt pin, vừa phòng an toàn nếu sau này có ai lỡ cắm cáp Type-C vào Blue Pill.

### 1.3 Không có bảo vệ quá dòng (Fuse) & chống ngược cực cho pin LiPo 2S **95C**
- **Designators:** `BT1`, `SW3`, `C3`, `C4`, `U3`, `U9`.
- **Nets:** `Net-(BT1-+7.4V)`, `/VBAT_SW`, `GND`.
- **Ước lượng định lượng:** Pin Tattu R-Line 2S 550mAh **95C** có dòng xả liên tục `52.25 A`, nội trở `~35–50 mΩ` → dòng ngắn mạch $I_{SC} \approx 8.4 / 0.04 \approx \mathbf{160\text{–}210\text{ A}}$, đủ đốt cháy đường mạch và gây thermal runaway pin LiPo ngay tức khắc nếu chập tụ/IC. Ngược cực khi cấp nguồn bench ngoài sẽ nổ ngay `C3` và chết `U3/U9/U1`.
- **Phương án sửa:**
  - Gắn **cầu chì SMD cắt nhanh `4A–5A`** (ví dụ Littelfuse `0451004.MRL` / `0451005.MRL`, 1206, $R \approx 15\text{–}20\text{ m}\Omega$, sụt áp chỉ `~60 mV @ 3A`) hoặc **PTC `I_hold = 3A / I_trip = 6A`** (`MF-MSMF300/16X`) ngay sau `BT1.2 (+7.4V)` trước `SW3`.
  - Thêm **P-MOSFET chống ngược cực** (`AO4407A` hoặc `SI4435`, SOIC-8, `-30V/-12A`, $R_{DS(\text{on})} = 14\text{ m}\Omega$ @ $V_{GS} = -4.5\text{ V}$): Drain về nguồn pin, Source về tải, Gate kéo xuống `GND` qua `100 kΩ` (ở `3A`: tổn hao chỉ $P = 3^2 \times 0.014 = \mathbf{0.126\text{ W}}$, sụt áp `42 mV`, $\Delta T < 10\ ^\circ\text{C}$).

### 1.4 Quá tải điện trở kéo lên bus I2C (dòng $I_{\text{sink}}$ vượt chuẩn `3.0 mA`) & Lỗi Double-LDO trên `U4` (`GY-521`)
- **Designators:** `R3`, `R4` (`4.7k`), `U4` (`GY-521`), `U5–U8` (4× `VL53L0X`), `U1` (`PB6`, `PB7`).
- **Nets:** `/I2C_SCL`, `/I2C_SDA`, `+3V3` (`U4.1`).
- **Ước lượng định lượng:**
  - **Quá tải pull-up I2C:** Song song `R3/R4 (4.7 kΩ)` $\parallel$ `GY-521` (thường `2.2 kΩ` mã `222`, hoặc `4.7 kΩ`) $\parallel$ 4× pull-up high-side `VL53L0X` (`10 kΩ`) **cộng thêm** 4× pull-up low-side `2.8V` (`10 kΩ`) dẫn qua BSS138 khi kéo LOW:
    - Với `GY-521 = 2.2 kΩ` & `VL53L0X = 10 kΩ`: $R_{eq,3.3\text{V}} = 937\ \Omega \Rightarrow I_{\text{sink}}(0.4\text{ V}) = \frac{3.3-0.4}{937} + 4\times\frac{2.8-0.4}{10\text{k}} = \mathbf{4.06\text{ mA}}$ (đỉnh tại `0V` là `4.64 mA`); ngay cả khi `GY-521 = 4.7 kΩ` vẫn đạt **`3.35 mA > 3.0 mA`** (vượt chuẩn I2C Fast Mode 400 kHz UM10204 → nâng $V_{OL}$ lên `0.5–0.8 V`, sát ngưỡng $V_{IL,\max} = 0.6\text{–}0.84\text{ V}$ của VL53L0X 2.8V gây NACK/treo bus).
  - **Double-LDO Dropout trên `U4`:** `GY-521` có LDO `3.3V` nội (`662K`/`RT9193`, $V_{DO} \approx 0.15\text{–}0.30\text{ V}$). Cấp `+3V3` vào `U4.1` làm `VDD_MPU` tụt xuống `~3.0–3.1 V` (gây lệch mức I2C, rò ngược và dễ treo/trôi gyro).
- **Phương án sửa:**
  - Đánh dấu **`R3, R4` là `DNP`** (giữ pad dự phòng), **đồng thời** đo kiểm và gỡ cặp trở `2.2 kΩ` (`222`) trên bo `GY-521` (nếu có) để tổng $R_{eq,\text{tổng}}$ đạt **`1.5–2.2 kΩ`** ($I_{\text{sink}} \approx 1.4\text{–}2.0\text{ mA}$).
  - Chuyển **`U4.1 (GY-521 VCC)` sang `+5V`** để LDO nội GY-521 ra sạch `3.30 V` (bus I2C sau LDO nội vẫn là `3.3V`). **Bắt buộc giữ nguyên `U5–U8 (VL53L0X VIN)` ở `+3V3_EXT`**, tuyệt đối **không** chuyển lên `+5V` vì BSS138 của VL53L0X sẽ kéo I2C lên `5V` làm chết MPU-6050 (chịu tối đa $V_{DD} + 0.5\text{ V} = 3.8\text{ V}$).

### 1.5 Chưa gán Footprint cho 12/25 linh kiện, lỗi lỗ khoan `BT1` (XT30), rủi ro đảo cực cáp `M1/M3` & đường dẫn thư viện cứng
- **Designators:** `C1–C4`, `R1–R4`, `D1–D2`, `SW1–SW2` (trống Footprint); `BT1`; `M1`, `M3`; 12 module trong `Micromouse_Modules`.
- **Nets:** Toàn bộ mạch.
- **Định lượng & Sai khớp thực tế đã xác minh:**
  - **12 linh kiện rời trống `Footprint = ""`** và thiếu thông số điện áp/màu (chặn hoàn toàn Update PCB).
  - **`BT1` (`AMASS_XT30U-M_1x02_P5.0mm_Vertical`):** Đang chọn footprint bản **hàn dây solder-cup** có lỗ **`Ø2.70 mm` / pad `3.80 mm`**. Nếu hàn đầu cắm PCB thật **`XT30UPB-M`** (chân `Ø1.6 mm`) sẽ bị lỏng toác lỗ, dễ bong pad khi rút pin.
  - **`M1`, `M3` (`Motor_N20_Encoder_UET`):** Header 1×6 `2.54 mm` **không có ngàm chống ngược** nhưng chân đối xứng `Pin 2 (GND) ↔ Pin 5 (3V3)` → cắm ngược cáp 180° sẽ **đảo cực trực tiếp cháy Hall encoder**.
  - **Thư viện không portable:** Thư mục `test2/` thiếu `fp-lib-table` và `sym-lib-table` cục bộ, trỏ đường dẫn tuyệt đối sang `c:/Users/DELL/Desktop/Micromouse/micromouse_esp32s3/libs/...`.
- **Phương án sửa:**
  - Thống nhất gán gói **`0805`** (dễ hàn tay tại lab UET & JLCPCB Basic) cho R/C/LED SMD, `CP_Radial_D8.0mm_P3.50mm` cho tụ hóa (`C3 = 330µF 25V Low-ESR`, `C1 = 47–100µF 16V Low-ESR`), `SW_PUSH_6mm` cho `SW1/SW2`.
  - Đổi `BT1` sang `Connector_AMASS:AMASS_XT30UPB-M_1x02_P5.0mm_Vertical` (lỗ **`Ø1.80 mm`**, pad `3.00 mm`) hoặc `AMASS_XT30PW-M_1x02_P2.50mm_Horizontal` (cắm ngang hạ chiều cao).
  - Đổi `M1`, `M3` sang đầu nối có khóa chống ngược (`JST_XH_B6B-XH-A` 2.50mm hoặc `JST_PH_B6B-PH-K` 2.00mm khớp cáp thực tế).
  - Chép `Micromouse_Modules` vào `test2/libs/` và tạo `fp-lib-table`/`sym-lib-table` cục bộ dùng `${KIPRJMOD}/libs/...`.

---

## 2. `[Rủi ro Nhiệt & Dòng điện]`

### 2.1 Quá áp động cơ N20 6V (`8.4V`) & Quá nhiệt Thermal Shutdown trên `U9` (`TB6612FNG`)
- **Designators:** `U9` (pin 1 `VM`, pin 4–7 `AO/BO`), `M1`, `M3`.
- **Nets:** `/VBAT_SW`, `/M_L1`, `/M_L2`, `/M_R1`, `/M_R2`.
- **Ước lượng định lượng:**
  - Pin 2S đầy **`8.4 V` = 140%** áp định mức 6V của N20 → ở 100% PWM, nhiệt trong động cơ tăng $(8.4/6)^2 = \mathbf{1.96\times}$ và dòng stall tăng lên **`1.4–1.6 A/kênh`** (tổng `~3.0 A` qua duy nhất 1 chân header `2.54 mm` `U9.1 VM`).
  - `TB6612FNG` (SSOP-24 không thermal pad, $R_{DS(\text{on},H+L)} = 0.5\text{–}0.7\ \Omega$, $\theta_{JA} \approx 140\ ^\circ\text{C/W}$, $P_{D,\max} = \mathbf{0.89\text{ W}}$, $I_{\text{cont}} = 1.2\text{ A/kênh}$):
    - Chạy thường (`0.4 A/kênh`): $P = 0.16\text{ W}$ ($\Delta T \approx 22\ ^\circ\text{C}$, an toàn).
    - Tải nặng (`1.0 A/kênh`): $P = 2 \times 1.0^2 \times 0.65 = \mathbf{1.30\text{ W}} > 0.89\text{ W} \Rightarrow T_J \approx \mathbf{217\ ^\circ\text{C}}$ → kích hoạt Thermal Shutdown (`150–175 °C`).
    - Kẹt cả 2 bánh (`1.5 A/kênh`): $P = \mathbf{3.15\text{ W}}$.
- **Phương án sửa:** Bắt buộc giới hạn PWM trong firmware $\le 70\text{–}75\%$ khi pin đầy (hoặc bù theo điện áp pin $D_{\max} = 6.0 / V_{\text{BAT}}$) + watchdog encoder tự kéo `/STBY = LOW` nếu kẹt bánh $> 300\text{–}500\text{ ms}$; dán tản nhiệt nhôm nhỏ lên `U9` (hoặc nâng lên `DRV8833` có thermal pad & giới hạn dòng bằng điện trở shunt nếu chạy tốc độ cao).

### 2.2 Công tắc `SW3` (`MTS-102`) chịu xung Inrush `~40 A` và hồ quang tải cảm DC
- **Designators:** `SW3`, `C3` (`330µF`), `C4` (`100nF`).
- **Nets:** `Net-(BT1-+7.4V)`, `/VBAT_SW`.
- **Ước lượng định lượng:** `MTS-102` định mức `6A@125VAC` nhưng với **tải cảm DC** chỉ an toàn khoảng **`1.5–2 A DC`** (trong khi stall 2 motor + Buck đạt `3.5–4.0 A DC`). Khi đóng `SW3`, tổng trở vòng nạp $\approx 0.21\ \Omega$ tạo đỉnh xung $I_{\text{peak}} = 8.4 / 0.21 \approx \mathbf{40\text{ A}}$ ($\tau \approx 69\ \mu\text{s}$), nhanh chóng làm rỗ/dính tiếp điểm.
- **Phương án sửa:** Dùng `SW3` làm công tắc tín hiệu (`< 1 mA`) điều khiển Gate của **P-MOSFET High-Side** (`AO4407A`/`SI4435`) kết hợp RC soft-start (`R_G = 100 kΩ`, `C_GS = 100 nF`, $\tau \approx 10\text{ ms}$) để vừa triệt hồ quang vừa hãm inrush xuống `< 1 A` (hoặc tối thiểu đổi sang công tắc định mức DC $\ge 5\text{ A}$).

### 2.3 Rủi ro quá áp từ biến trở trên `U3` (`MP1584EN`) & tụ đầu ra `C1 = 330 µF` gây hiccup soft-start
- **Designators:** `U3` (`Buck_MP1584EN_Module`), `C1`.
- **Nets:** `/VBAT_SW`, `+5V`.
- **Ước lượng định lượng:** Biến trở vi chỉnh trên D-SUN MP1584EN rất dễ trượt/hở khi xe va tường → đẩy $V_{\text{OUT}}$ vọt lên **`8.4 V`**, đốt cháy ngay LDO Blue Pill (`RT9193` Abs Max `6.0 V`) và HC-05 (`XC6206` Abs Max `6.0 V`). Ngoài ra, `C1 = 330 µF` đòi dòng nạp soft-start `~1.65 A` trong `1 ms` (dễ kích hoạt OCP/hiccup) và khi pin tụt gần `6.5 V` dưới tải motor, MP1584EN cần $V_{\text{IN}} \ge 6.0\text{–}6.2\text{ V}$ để giữ `5.0 V`.
- **Phương án sửa:** Dùng bản **MP1584EN Fixed 5.0V** hoặc tháo biến trở hàn cố định cặp trở 1% (`R_top = 52.3 kΩ`, `R_bot = 10 kΩ` → $V_{\text{out}} = 4.984\text{ V}$); giảm `C1` xuống **`47–100 µF / 16V Low-ESR`** đặt ngay sát `U3.3`.

### 2.4 Chưa cấu hình Netclass trong `test2.kicad_pro` (độ rộng dây mặc định `0.20 mm` quá nhỏ cho dòng 3–4 A)
- **Designators:** `BT1`, `SW3`, `U3`, `U9`, `M1`, `M3`, `C1`, `C3`.
- **Nets:** `Net-(BT1-+7.4V)`, `/VBAT_SW`, `/M_L1..2`, `/M_R1..2`, `+5V`, `+3V3`, `GND`.
- **Ước lượng định lượng (IPC-2221, 1 oz Cu / 35 µm, lớp ngoài, $\Delta T \le 10\ ^\circ\text{C}$):** Đường mặc định `0.20 mm` trong `test2.kicad_pro` chỉ tải được **`0.75 A`** — sẽ quá nhiệt hoặc sụt áp nặng khi motor stall (`3–4 A`).
- **Phương án sửa (tạo sẵn 5 Netclass trước khi layout):**
  - `PWR_MAIN` (`Net-(BT1-+7.4V)`, `/VBAT_SW` — `3–4 A`): rộng **`≥ 2.0–2.5 mm`** (IPC-2221: `3A = 1.37 mm`, `4A = 2.03 mm`), clearance `0.30 mm`, chuyển lớp dùng `≥ 3–4 via` `Ø0.80/0.40 mm`.
  - `MOTOR_OUT` (`/M_L1..2`, `/M_R1..2` — `1.5–2 A`): rộng **`≥ 1.2–1.5 mm`** (IPC-2221: `2A = 0.78 mm`), clearance `0.25–0.30 mm`, `≥ 2 via` `Ø0.80/0.40 mm`.
  - `PWR_LOGIC`: `+5V` rộng **`0.80–1.00 mm`**, `+3V3`/`+3V3_EXT` rộng **`0.50–0.80 mm`**.
  - `SIGNAL_I2C` (`/I2C_SCL`, `/I2C_SDA`): rộng `0.25–0.30 mm`, cách dây motor/PWM/Buck $\ge 1.0\text{ mm}$.
  - `SIGNAL_DEFAULT`: rộng `0.25 mm`, clearance `0.20–0.25 mm`, via `Ø0.60/0.30 mm`.

### 2.5 Quá áp nhẹ trên 4 đường `XSHUT_1..4` (`3.3V` → `2.8V`) & Độ sáng LED `D1` yếu
- **Designators:** `U1` (`PA4`, `PA5`, `PB0`, `PB1`, `PB10`), `U5–U8` (`XSHUT`), `R1` (`1k`), `D1`.
- **Nets:** `/XSHUT_1..4`, `/LED_STAT`.
- **Ước lượng định lượng:**
  - Trên bo tím `GY-VL53L0XV2`, `XSHUT` nối trực tiếp vào lõi `2.8V` (không qua BSS138, pull-up `10 kΩ` lên `2.8V`). Xuất Push-Pull `3.35 V` khi LDO nội `2.75 V` tạo chênh lệch `0.60 V` kích dẫn diode ESD vào rail `2.8V`.
  - `D1` với `R1 = 1 kΩ` ở `3.3V` chỉ đạt `1.3 mA` (LED đỏ) hoặc **`0.3–0.4 mA`** (LED xanh dương/trắng/xanh lá $V_f \approx 2.9\text{–}3.0\text{ V}$ → rất mờ ngoài sân thi).
- **Phương án sửa:** Thêm trở nối tiếp **`1 kΩ`** trên `/XSHUT_1..4` và cấu hình firmware **`GPIO_MODE_OUTPUT_OD`** (kéo LOW để tắt, thả nổi để bo tự kéo lên `2.8V`). Giảm `R1` xuống **`330 Ω – 470 Ω`** (đạt `2.8–3.9 mA`, $P \le 5.1\text{ mW}$).

---

## 3. `[Cảnh báo thiết kế]`

1. **Thiếu hoàn toàn tụ decoupling trên `+3V3` và tụ dập xung/TVS trên `/VBAT_SW` & 2 động cơ (`M1`, `M3`):**
   - **Designators & Nets:** `U2`, `U4`, `U5–U8`, `U9`, `M1`, `M3`; `/VBAT_SW`, `+5V`, `+3V3`, `/M_L*`, `/M_R*`.
   - **Thông số:** Rail `+3V3` hiện có **`0 µF`** trên main PCB trong khi 4× `VL53L0X` tạo xung laser `160 mA`; `TB6612FNG` chỉ chịu `VM` Abs Max = **`15 V`** (xung LC cắm pin có thể vọt tới $2 \times 8.4 = 16.8\text{ V}$).
   - **Khắc phục:** Thêm **`100 nF / 16–50V X7R`** sát chân nguồn `U4`, `U5–U8` (4 cái), `U9.1 (VM)`, `U9.2 (VCC)`, `M1.5`, `M3.5`; thêm **`10 µF + 100 nF`** sát `U2.2 (HC-05)` (đỡ xung phát Bluetooth `80–100 mA`); thêm **TVS đơn hướng `SMBJ9.0A`** ($V_{RWM} = 9.0\text{ V}$, kẹp `< 15 V`) trên `/VBAT_SW` gần `U9.1`; hàn **`100 nF / 50V X7R`** song song trực tiếp 2 cực mỗi động cơ (`/M_L1–M_L2`, `/M_R1–M_R2`) để chặn nhiễu chổi than gây treo `I2C1` (Errata 2.14.7/2.15.7 của STM32F103).
2. **Thiếu pull-down `/STBY`, thiếu chống dội RC cho `SW1/SW2` và lọc nhiễu Encoder (`M1/M3`):**
   - **Designators & Nets:** `U9.12` (`/STBY`, `PB5` — lưu ý `PB5` **không chịu 5V** và là chân `I2C1_SMBA`, cần tắt SMBus trong firmware); `SW1/SW2` (`/BTN_START`, `/BTN_MODE`); `M1/M3` (`/ENCODER_L_A/B`, `/ENCODER_R_A/B` nối `PA0/PA1/PA6/PA7` đều **không chịu 5V**).
   - **Thông số:** Pull-down nội `STBY` rất yếu (`~200 kΩ`) dễ làm xe giật bánh lúc Reset/nạp SWD; pull-up nội nút nhấn yếu (`~40 kΩ`) dễ bị EMI motor kích nhầm; dây encoder đi sát dây PWM motor (`f_enc_max ≈ 3–4.1 kHz`).
   - **Khắc phục:** Thêm `10 kΩ` pull-down trên `/STBY`; thêm `10 kΩ` pull-up + `100 nF` ($\tau = 1\text{ ms}$) cho mỗi nút `SW1/SW2`; thêm lọc RC `1 kΩ + 1 nF` ($f_c = 159\text{ kHz}$, trễ chỉ `1 µs`) + pad pull-up `10 kΩ` (DNP nếu mạch encoder đã có) cho 4 kênh encoder, xác nhận chắc chắn mạch encoder UET chạy tốt ở `3.3V` và bật bộ lọc số `IC1F/IC2F` trong `TIM2/TIM3`.
3. **111 nhãn Silkscreen trên 6/8 Custom Footprints vi phạm DRC (`< 0.80 mm`) & lỗi mũi tên `HC-05`:**
   - **Designators:** `U1`, `U2`, `U4`, `U5–U8`, `U9`, `M1`, `M3` (tổng **111 nhãn** trên PCB cao `0.55–0.75 mm` < `min_text_height = 0.80 mm` của `test2.kicad_pro`, nét `0.12 mm` < chuẩn JLCPCB `0.15 mm`), và `SW3` thiếu nhãn `ON/OFF`.
   - **Lỗi hướng mũi tên:** Trong `HC-05_ZS040_6P.kicad_mod` (dòng 79), chữ `"COMP/BTN ->"` xoay `90°` khiến mũi tên `->` thực tế **chỉ lên `-Y` (về phía chân `EN`)** thay vì sang `+X`!
   - **Khắc phục:** Tăng font silkscreen lên `≥ 0.80–1.00 mm`, stroke `≥ 0.15 mm`, đưa các ký hiệu cực tính/định hướng (`PIN 1`, `USB`, `SWD`, `ON/OFF`, `IN+/OUT+`) ra ngoài courtyard hoặc sang `B.SilkS`; sửa chữ trên `HC-05` bỏ `->` hoặc vẽ mũi tên đồ họa riêng chỉ `+X`.
4. **Kiểm cơ khí & tương thích phần cứng thực tế trước khi xuất Gerber:**
   - **`U5–U8` (`VL53L0X_Module`):** Footprint 4+2 đứng 90° (`1×4` tại `X=0` + `XSHUT/GPIO1` tại `X=+3.00 mm`) **chỉ khớp bản tím GY-VL53L0XV2 có hàn dây câu**, không khớp bản đen GY-530 (1×6 thẳng hàng).
   - **`SW3` (`MTS-102`):** Lỗ tròn `Ø2.20 mm` khá khít với tai hàn dẹt (cân nhắc tăng lên `Ø2.40 mm` hoặc slot oval nếu dùng bản chân dẹt; thu nhỏ nếu dùng bản chân tròn PCB).
   - **`U3` (`Buck_MP1584EN_Module`):** Khoảng cách lỗ hiện là `19.36 × 13.74 mm` (8 lỗ `Ø1.0 mm`) — đo thước kẹp xác nhận đúng lô D-SUN đã mua.
   - **Thiếu lỗ bắt ốc cơ khí (`MountingHole`):** Hiện `0` lỗ bắt ốc; tổng diện tích courtyard riêng các module đã là **`3,072.5 mm²`** — nên khống chế kích thước PCB **≤ 95 × 100 mm** (vừa tối ưu góc cua ô mê cung `180×180 mm` vừa giữ mức giá rẻ `≤ 100×100 mm` trên JLCPCB) và thêm 4 lỗ `MountingHole_2.5mm` / `3.2mm` NPTH.
5. **Thiếu hoàn toàn Test Points (`0 TP`) & lưu ý truy cập Debug:**
   - **Khắc phục:** Bắt buộc cắm `U1, U2, U4, U9` qua **Female Pin Header `2.54 mm`** (rút nóng `U2` khi cần debug `USART1`); thêm tối thiểu **10–12 Test Points** (`TP_VBAT`, `TP_5V`, `TP_3V3_MCU`, `TP_3V3_EXT`, 2× `TP_GND`, `TP_SCL`, `TP_SDA`, `TP_TX`, `TP_RX`, `TP_ENCL_A`, `TP_ENCR_A`, `TP_PWMA`); chừa khoảng trống `≥ 15–20 mm` ở 2 đầu `USB` và `SWD` của `U1`.

---

## 4. `[Đề xuất tối ưu tốt nhất]`

1. **Bổ sung mạch cầu chia áp đo điện áp pin `/VBAT_SW` vào chân `U1.7 (PA2 / ADC1_IN2)` đang bỏ trống:**
   - **Linh kiện đề xuất:** `R_VBAT1 = 20 kΩ (1%, 0805)` + `R_VBAT2 = 10 kΩ (1%, 0805)` + `C_VBAT = 100 nF (X7R, 0805)` xuống `GND` (net `/VBAT_ADC`).
   - **Thông số:** Tại `8.4 V` → $V_{\text{ADC}} = \mathbf{2.80\text{ V}} < 3.3\text{ V}$; tại ngưỡng cắt an toàn `6.6 V` → `2.20 V`; trở kháng nguồn $R_{th} = 6.67\text{ k}\Omega < 10\text{ k}\Omega$ (đạt chuẩn độ chính xác ADC 12-bit STM32F1); $f_c = 239\text{ Hz}$; dòng tĩnh chỉ `0.28 mA` (ngắt hoàn toàn khi tắt `SW3`). Giúp bảo vệ xả sâu LiPo 2S và bù điện áp cho vòng PID tốc độ.
2. **Nối ngắt phần cứng `U4.8 (INT)` của MPU-6050 vào `U1.16 (PB11)` & kéo xuống `U2.1 (EN)`:**
   - **Nets:** `/IMU_INT` (`U4.8` ↔ `U1.16 PB11 / EXTI11`, không trùng `EXTI3/EXTI8`), pull-down `10 kΩ` trên `U2.1 (EN)`.
   - **Lợi ích:** Lấy mẫu Gyro bằng ngắt `DRDY` ở `500 Hz – 1 kHz` triệt tiêu jitter thời gian tích phân góc quay (90°/180°/chéo) vượt trội so với polling; kéo xuống `U2.1 (EN)` chặn nguy cơ HC-05 tự nhảy vào AT Mode do nhiễu.
3. **Hợp nhất BOM (BOM Consolidation) tối giản số lượng mã linh kiện:**
   - **1 mã tụ gốm duy nhất:** `100 nF / 50V X7R 0805` cho `C2, C4`, toàn bộ tụ decoupling, tụ dập nhiễu motor, tụ chống dội nút nhấn và lọc ADC.
   - **3 mã điện trở `0805 1%` chủ đạo:** `10 kΩ` (pull-up/down `STBY`, `EN`, `SW1/2`, cầu chia áp dưới + ghép 2×`10k` nối tiếp nếu muốn bỏ luôn mã `20k`), `1 kΩ` (`R2`, nối tiếp `TX/RX`, `XSHUT`, lọc encoder), và `470 Ω` (cho `R1` để `D1` sáng rõ; giữ `R3/R4 = DNP`).
   - **Tụ hóa THT:** `C3 = 330 µF / 25V Low-ESR` (THT hàn tay tránh phí Extended 3 USD trên JLCPCB), `C1 = 47–100 µF / 16V Low-ESR`.
   - Chuẩn hóa lại tên `M1, M3` → `M1, M2` và ghi chú rõ hướng vật lý (`FL, FR, L, R`) cho `U5–U8` (hiện `XSHUT_1..4` đang ánh xạ chéo `U5, U7, U8, U6`).
4. **Chiến lược Layout PCB 2 lớp chống nhiễu & tản nhiệt tối ưu cho Micromouse:**
   - **Ground Plane liên tục ở `B.Cu` (không xẻ rãnh cắt đất):** Phân vùng vật lý gom khối công suất (`BT1 → Fuse → P-MOS → SW3 → C3/C4 → U9 → M1/M2` và `U3`) về **nửa sau board** để dòng hồi tiếp PGND khép vòng tại chỗ; đặt khối logic/cảm biến (`U1, U4, U5–U8, U2`) ở **nửa trước/giữa**; rải GND stitching vias mỗi `5–10 mm` quanh `U3`, `U9` và dọc bus I2C.
   - **Tản nhiệt `U3`, `U9` & LDO `+3V3_EXT`:** Nối đồng cả 2 lỗ mỗi góc của `U3` bằng Copper Pour trên cả `F.Cu` và `B.Cu` (spoke $\ge 0.5\text{ mm}$ hoặc Direct Connect); đổ vùng đồng tản nhiệt cho tab `SOT-223` của LDO `AP2114HA-3.3`; gắn `U3`/`U9` qua female header để có khe đối lưu không khí.
   - **Bố trí cảm biến chuẩn xác:** Đặt `U4 (MPU6050)` ngay **tâm trục 2 bánh xe**, cách xa `≥ 15–20 mm` khỏi `U3`, `U9` và motor N20 (không đi dây công suất dưới bụng `U4`, tránh nhiệt làm trôi gyro bias); đặt 4× `VL53L0X` sát mép `Edge.Cuts` không chắn nón FoV `25°`; đặt ăng-ten `U2 (HC-05)` thoáng ở mép board; đặt `SW1/SW2` phía sau để tay bấm không chắn tia laser khi xuất phát.

