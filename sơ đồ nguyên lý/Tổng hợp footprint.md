# Tổng hợp Footprint & Thông số đo thực tế (`test2`)

> **Lưu ý khi chuyển sang PCB (`F8`):**
> - **Nhóm A (13 module — 12 dùng `Micromouse_Modules:*`, `BT1` dùng `Connector_AMASS:*` có sẵn model 3D):** Đã gắn sẵn tự động theo symbol — bạn **không cần nhập tay** (chỉ cần đo kiểm 3 món còn dấu `⏳`, rồi bấm `Update PCB from Schematic` `F8`).
> - **Nhóm B (12 linh kiện cơ bản):** Hiện cố ý **để trống** trong `test2.kicad_sch` để bạn tự tay gán trong **`Tools → Assign Footprints...`** theo đúng bảng dưới đây.

---

## Phần 1 — Bảng danh sách Footprint đầy đủ 25 linh kiện (KiCad 10)

### Nhóm A — 13 Module tùy chỉnh (`Micromouse_Modules`, đã tự gắn sẵn)

| Ref          | Giá trị / Tên mạch          | Tên Footprint để kiểm trong KiCad 10                 | Trạng thái              | Ghi chú thực tế đã đo                                                                                                                                                |
| ------------ | --------------------------- | ---------------------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`U1`**     | `STM32F103C8T6_BluePill`    | `Micromouse_Modules:STM32F103C8T6_BluePill`          | ✅ Khớp sẵn              | `2×20`, `X = 15.24 mm`, `Y = 48.26 mm`, thân `22.8 × 53.0 mm`, `SWD` trên / `USB` dưới                                                                               |
| **`U2`**     | `HC-05_ZS040_6P`            | `Micromouse_Modules:HC-05_ZS040_6P`                  | ✅ Khớp sẵn              | Header cái đứng `1×6` (`12.7 mm`), phủ `6.5 × 16.5 mm`, mặt sau `EN–VCC–GND–TXD–RXD–STATE`                                                                           |
| **`U3`**     | `Buck_MP1584EN_Module`      | `Micromouse_Modules:Buck_MP1584EN_Module`            | ✅ Đã cập nhật           | Đã sửa theo số đo: `22.1 × 16.8 mm`, 8 lỗ, `X = 19.36 mm`, `Y_ngoài = 13.74 mm`                                                                                      |
| **`U4`**     | `IMU_MPU6050_GY521_Module`  | `Micromouse_Modules:IMU_MPU6050_GY521_Module`        | ⏳ Cần đo lại            | Hiện để `1×8` (`17.78 mm`), thân `16.0 × 20.98 mm` — kiểm dài × rộng bo thật                                                                                         |
| **`U5–U8`**  | `VL53L0X_Module` (×4)       | `Micromouse_Modules:VL53L0X_Module`                  | ✅ Đã cập nhật           | Đã sửa **4+2**: `12.9 × 10.2 mm`; hàng `1×4` (`X=0`: `VIN,GND,SCL,SDA`) + 2 pad lưng (`X=+3.00`: `6:XSHUT`, `5:GPIO1`)                                               |
| **`U9`**     | `TB6612FNG_Module`          | `Micromouse_Modules:TB6612FNG_Module`                | ✅ Đã cập nhật           | Đã sửa viền bo gọn **`17.2 × 20.3 mm`** (`X = 15.24 mm`, `Y = 17.78 mm`)                                                                                             |
| **`M1, M3`** | `Motor_Left`, `Motor_Right` | `Micromouse_Modules:Motor_N20_Encoder_UET`           | ✅ Đã cập nhật           | Đã đảo **`2:GND ↔ 5:3V3`** cả trong symbol, footprint & dây `test2.kicad_sch` (`1:M1, 2:GND, 3:C1, 4:C2, 5:3V3, 6:M2`)                                               |
| **`BT1`**    | `LiPo_2S_7V4_XT30`          | `Connector_AMASS:AMASS_XT30U-M_1x02_P5.0mm_Vertical` | ⏳ Kiểm jack XT30-M thật | Pin Tattu R-Line V1.0 2S 7.4V 550mAh 95C (`XT30U-F`, `31.9 g`, `~61×19×15 mm`, dây `18 AWG`). Đúng cực chuẩn AMASS: `1:GND (−, cạnh vát)`, `2:+7.4V (+, cạnh phẳng)` |
| **`SW3`**    | `Switch_Toggle_MTS102_SPDT` | `Micromouse_Modules:Switch_Toggle_MTS102_SPDT`       | ⏳ Cần đo lại            | Hiện `pitch = 4.70 mm`, khoan `2.20 mm` — kiểm bề rộng × dày lá chân công tắc thật                                                                                   |

### Nhóm B — 12 Linh kiện cơ bản (tự tay nhập trong `Tools → Assign Footprints...`)

| Ref | Giá trị | Footprint chuẩn cần copy & gán vào KiCad 10 | Trạng thái | Cần đo kiểm lại (nếu chưa đo) |
|---|---|---|---|---|
| **`D1, D2`** | `LED` (×2) | **`LED_THT:LED_D5.0mm`** | ✅ Đã chốt | LED `Ø5 mm`, `pitch = 2.54 mm`, khoan `0.9 mm` (`pad 1` vuông là `K−`, `pad 2` tròn là `A+`) |
| **`C1, C3`** | `330uF` (×2) | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` *(gợi ý)* | ⏳ Chờ đo | Đo đường kính tụ `D` (`6.3` / `8` / `10 mm`) & khoảng cách 2 chân `P` (`2.5` / `3.5` / `5.0 mm`) |
| **`C2, C4`** | `100nF` (×2) | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` *(gợi ý)* | ⏳ Chờ đo | Đo `P` (`2.50` hay `5.00 mm`) & bề rộng thân `D` |
| **`R1–R4`** | `1k` (×2), `4.7k` (×2) | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` *(gợi ý)* | ⏳ Chờ đo | Kiểm dài thân (`1/4W ~6.3 mm`), chọn nằm ngang (`P7.62`) hay hàn đứng (`Vertical`) |
| **`SW1, SW2`** | `START`, `MODE` (×2) | `Button_Switch_THT:SW_PUSH_6mm` *(gợi ý)* | ⏳ Chờ đo | Kiểm nút thật là **2 chân** hay **4 chân** (`6×6 mm`, `pitch 6.5 × 4.5 mm`) |

### Tùy chọn cơ khí (thêm nếu cần bắt ốc chassis)
- **4× Lỗ ốc `M2`:** Thêm symbol `Mechanical:MountingHole` trong schematic → gán **`MountingHole:MountingHole_2.2mm_M2`** (hoặc `M2.5` / `M3` tùy ốc thật).

---

## Phần 2 — Lưu ý kiểm tra thực tế cho 5 footprint vừa cập nhật

1. **Buck `MP1584EN` (`U3` — `19.36 × 13.74 mm`):**
   - Thư viện đã cập nhật tâm lỗ ngoài đúng **`X = 19.36 mm`**, **`Y_ngoài = 13.74 mm`** (`Y_trong = 8.66 mm`, mỗi góc 2 lỗ `2.54 mm`).
   - **Nhờ bạn kiểm tra nhanh:** Số `19.36 × 13.74 mm` bạn đo là **tâm-tới-tâm** hay **mép-ngoài-tới-mép-ngoài**? Vì bản D-SUN xanh chuẩn thường là `~18.54 × 13.21 mm` tâm-tới-tâm (nếu đo phủ bì ngoài 2 lỗ `Ø1.0 mm` thì đúng bằng `18.54 + 1.0 ≈ 19.5 mm`!). Lúc in giấy 1:1 kiểm thử, nhớ đặt con Buck thật lên kiểm luôn cực **`IN− / OUT−` ở trên**, **`IN+ / OUT+` ở dưới** (nhìn từ mặt linh kiện, `IN` bên trái).
2. **`TB6612FNG` (`U9` — `17.2 × 20.3 mm`):**
   - Với bề rộng `17.2 mm` và 2 hàng chân `15.24 mm`, khoảng mép bo từ tâm hàng chân ra ngoài chỉ còn `(17.2 - 15.24)/2 = 0.98 mm` (sát mép đồng pad `1.70 mm` nên mình đã nới viền lụa `F.SilkS` ra một chút để tránh lỗi DRC chạm lụa). Kiểm tra lại đúng chiều **`1:VM` (trái trên)** và **`9:PWMA` (phải trên)** trên bo thật nhé!
3. **`Encoder N20` (`M1, M3` — `1:M1, 2:GND, 3:C1, 4:C2, 5:3V3, 6:M2`):**
   - Đã đảo chân **`2 (GND)`** và **`5 (VCC_3V3)`** đồng bộ ở cả symbol, footprint, lẫn đường dây trong `test2.kicad_sch` (giảm tối đa nguy cơ cháy cảm biến Hall!).
4. **`VL53L0X_Module` (`U5–U8` — `12.9 × 10.2 mm`, kiểu 4+2):**
   - Hàng chính `1×4` (`X = 0`): `1: VIN (vuông, 0, 0)`, `2: GND (0, 2.54)`, `3: SCL (0, 5.08)`, `4: SDA (0, 7.62)` cho rào bẻ góc 90°.
   - 2 pad câu dây lưng bo (`X = +3.00`): `6: XSHUT (+3.00, 5.08)` và `5: GPIO1 (+3.00, 7.62)` giúp khớp **6/6** chân symbol và mặt phát laser hướng ra `-X` (`<- LASER`).
5. **Pin `Tattu R-Line V1.0 2S 7.4V 550mAh 95C` (`BT1` — `XT30U-F`, `31.9 g`):**
   - Tham khảo: thân `~61 × 19 × 15 mm` (dài hơn K969 `~11 mm`), dây xả `18 AWG` ~`40 mm`, dây cân bằng `JST-XH-3P` ~`25 mm`. Nhớ đo lại kích thước `Dài × Rộng × Cao` thực tế khi xếp PCB Half-Size.
   - **Cực tính chuẩn AMASS (ngược với `LiPo_2S_7V4_JST_PH` cũ):** **`1 = GND (−, cạnh vát)`**, **`2 = +7.4V (+, cạnh phẳng)`** — đã đảo đúng sẵn trong symbol `LiPo_2S_7V4_XT30`.
   - 3 lựa chọn footprint `Connector_AMASS` cùng sơ đồ chân `1:− / 2:+` (có thể đổi an toàn trong `Tools → Assign Footprints...` tùy jack đực mua thật):
     - `Connector_AMASS:AMASS_XT30U-M_1x02_P5.0mm_Vertical` *(mặc định — đứng, `11.2 × 6.2 mm`, lỗ `Ø2.7 mm`, cắm thẳng jack `XT30U-M` hoặc hàn 2 dây mềm `18 AWG`)*
     - `Connector_AMASS:AMASS_XT30UPB-M_1x02_P5.0mm_Vertical` *(đứng chân kim PCB, lỗ `Ø1.8 mm`)*
     - `Connector_AMASS:AMASS_XT30PW-M_1x02_P2.50mm_Horizontal` *(ngang 90°, `14.3 × 15.85 mm`, lỗ `Ø1.9 mm`, tâm `5.0 mm` + 2 chốt `Ø1.0 mm`)*
   - **An toàn `95C` (`~52 A`):** Đo thông mạch VOM kiểm cực trước khi cắm pin lần đầu; sạc `LiPo 2S` (`4.2V/cell`, dòng `≤ 0.55 A`), không xả dưới `7.0V`.

---

## Nhật ký thông số thô đã đo
1. Led- đường kính 5mm, khoảng cách 2 chân 2,54 - chọn `LED_THT:LED_D5.0mm`
2. Buck - `22.1 × 16.8 mm`, **8 lỗ** (2 lỗ/góc), `X = 19,36 mm`, `Y_ngoài = 13.74 mm`
3. STM32 - `2×20`, `X = 15.24 mm`, `Y = 48.26 mm`, thân `22.8 × 53.0 mm`, `SWD` trên / `USB` dưới
4. TB6612FNG_Module - thân `17,2 × 20,3 mm`, `X = 15,24`, `Y = 17,78`
5. Encoder N20 - Header `1×6`, `pitch = 2.54 mm`, thứ tự **`1:M1, 2:GND, 3:C1, 4:C2, 5:3V3, 6:M2`**
6. HC-05_ZS040_6P - Header cái đứng `1×6` (`12.7 mm`), phủ `6.5 × 16.5 mm`, mặt sau ghi `EN–VCC–GND–TXD–RXD–STATE`
7. `VL53L0X_Module` - `1×6` (`12.7 mm`), thân `12.9 × 10.2 mm`, **Hàng chính `1×4` (`X = 0`):** `1: VIN (0, 0)` _(vuông)_ · `2: GND (0, 2.54)` · `3: SCL (0, 5.08)` · `4: SDA (0, 7.62)` — cắm rào bẻ góc `90°`. **2 pad câu dây mềm sau lưng bo (`X = +3.00 mm`):** `6: XSHUT (+3.00, 5.08)` · `5: GPIO1 (+3.00, 7.62)`.
8. Pin `TATTU R-LINE V1.0 7.4V 550mAh Pin Lipo 95C 2S` — công suất `550mAh`, phích cắm `XT30U-F`, xả liên tục `95C`, trọng lượng `31,9g`, màu tiêu chuẩn.
