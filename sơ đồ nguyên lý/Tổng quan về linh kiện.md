		
## **Phần A — Tổng hợp linh kiện đã rút gọn theo Docs mới (Bản gọn chuẩn `Micromouse_UET` + Half-Size)**

So với bản nháp cũ nhiều đồ phụ, danh sách linh kiện cốt lõi trên mạch hiện đã **rút gọn sạch sẽ còn 10 nhóm chính**:

| STT | Linh kiện trên mạch                                                                                                                   | SL  | Tên Symbol trong KiCad 10                                                                              | Vai trò ngắn gọn                                                         |
| --- | ------------------------------------------------------------------------------------------------------------------------------------- | --- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| 1   | **STM32F103C8T6 (Blue Pill)**                                                                                                         | 1   | `Micromouse_Modules:STM32F103C8T6_BluePill`                                                            | Bộ não trung tâm (đọc cảm biến, chạy PID + Flood Fill)                   |
| 2   | **Module Bluetooth HC-05** _(rào cái 6P ZS-040 rút rời khi thi)_                                                                      | 1   | `Micromouse_Modules:HC-05_ZS040_6P`                                                                    | Gửi log debug PID về laptop (rút ra khi vào sân thi)                     |
| 3   | **Pin Tattu R-Line V1.0 2S 7.4V 550mAh 95C → Jack `XT30-M` (khớp `XT30U-F`)**                                                         | 1   | `Micromouse_Modules:LiPo_2S_7V4_XT30` _(footprint `Connector_AMASS:AMASS_XT30U-M_1x02_P5.0mm_Vertical`)_ | Cổng cấp nguồn pin 2S (`7.4V`, đầy `8.4V`)                               |
| 4   | **Công tắc nguồn chính `MTS-102` (≥ 3A)**                                                                                             | 1   | `Micromouse_Modules:Switch_Toggle_MTS102_SPDT`                                                         | Ngắt/mở điện toàn xe an toàn (thay cho công tắc nhỏ `SS12D00`)           |
| 5   | **Mạch hạ áp Buck `MP1584EN`**                                                                                                        | 1   | `Micromouse_Modules:Buck_MP1584EN_Module`                                                              | Hạ áp pin `7.4–8.4V` xuống đúng **`5.00V`** nuôi STM32                   |
| 6   | **IMU `MPU6050` (`GY-521`)**                                                                                                          | 1   | `Micromouse_Modules:IMU_MPU6050_GY521_Module`                                                          | Cảm biến con quay hồi chuyển đo góc quay `90°/180°`                      |
| 7   | **4× Cảm biến Laser `VL53L0X` (bản 6 chân có `XSHUT`)**                                                                               | 4   | `Micromouse_Modules:VL53L0X_Module`                                                                    | 4 "mắt" đo khoảng cách tường trái / trước-trái / trước-phải / phải       |
| 8   | **Driver động cơ `TB6612FNG`**                                                                                                        | 1   | `Micromouse_Modules:TB6612FNG_Module`                                                                  | Cầu H đôi nhận lệnh yếu từ STM32 để kéo dòng mạnh cho 2 motor            |
| 9   | **2× Motor N20 6V 500RPM + Hall Encoder (6P)**                                                                                        | 2   | `Micromouse_Modules:Motor_N20_Encoder_UET`                                                             | 2 động cơ bánh xe + cảm biến đếm vòng quay (`~11.14 xung/mm`)            |
| 10  | **Linh kiện cơ bản:** Nút nhấn `6×6mm` (2), LED (1–2), Trở `10kΩ` / `4.7kΩ` / `1kΩ`, Tụ hóa `330µF/16V` (2), Tụ gốm `100nF` (vài con) | Bộ  | Có sẵn trong KiCad (`Switch:SW_Push`, `Device:LED`, `Device:R`, `Device:C_Polarized`, `Device:C`)      | Bấm nút chọn chế độ, báo đèn, kéo áp I2C và lọc nhiễu/chống sụt áp nguồn |

> **Các món đã rút gọn/để tùy chọn (chưa cần vẽ để mạch thật gọn):**
> 
> - **Mạch nạp `ST-Link V2`:** Là thiết bị cắm ngoài vào 4 chân SWD có sẵn ở đuôi bo Blue Pill → không cần hàn chết lên PCB.
> - **OLED 0.96", Còi chíp, Công tắc phụ `SS12D00`, Cầu chia áp đo pin (`20k + 10k`), Header USB-TTL riêng:** Đã rút gọn khỏi BOM chính Mục 3.1 & Mục 10 _(chính 4 chân giữa của rào 6P `HC-05 ZS-040` khi rút `HC-05` ra là cắm dây USB-TTL vào được luôn; sau này xong 6 chặng nếu bạn muốn bổ sung thêm món nào thì chèn thêm rất dễ)_.

---

## **Phần B — Bản đồ Lộ trình 6 Chặng tự học & tự vẽ Sơ đồ nguyên lý**

Ta sẽ đi đúng **6 chặng** khớp 1-1 với Mục 10 trong Docs (từ đơn giản → đến hoàn chỉnh). **Xong và kiểm tra đạt chặng nào mới mở chặng tiếp theo:**

|Chặng|Tên khối mạch|Linh kiện sẽ học & mắc|Bạn sẽ hiểu được gì sau chặng này|
|---|---|---|---|
|**1**|**Bộ não trung tâm & Cổng nạp**|`STM32F103C8T6_BluePill` + hiểu `ST-Link V2`|Cách STM32 nhận `5V` → tự tạo `3.3V`, phân biệt chân nguồn / chân tín hiệu / chân **cấm dùng**|
|**2**|**Debug & Tương tác cơ bản**|`HC-05_ZS040_6P` + 2 Nút nhấn (`Mode`, `Start`) + LED & Trở|Nguyên lý truyền tin `UART` (nối chéo `TX ↔ RX`), nguyên lý `INPUT_PULLUP` của nút nhấn, trở hạn dòng cho LED|
|**3**|**Khối Nguồn Pin 2S**|Jack `XT30-M` + Công tắc `MTS-102` + Buck `MP1584EN` + Tụ `330µF` & `100nF` + LED báo nguồn|Cách dòng điện đi từ pin `7.4V` qua công tắc → Buck `5V`, vai trò của tụ hóa vs tụ gốm, cách đánh nhãn `VBAT_SW`|
|**4**|**Cảm biến góc quay & Bus I2C**|`IMU_MPU6050_GY521` + 2 Điện trở kéo lên|Nguyên lý **Bus I2C** mắc song song (`PB6 = SCL`, `PB7 = SDA`), tại sao cần điện trở kéo lên (`Pull-up`)|
|**5**|**Mảng 4 mắt Laser dò tường**|4× `VL53L0X_Module`|Cách 4 cảm biến dùng chung 2 dây I2C mà không "nói đè nhau" nhờ 4 chân `XSHUT` (`PA4, PA5, PB0, PB1`)|
|**6**|**Khối Động cơ & Encoder + Tổng kiểm ERC**|`TB6612FNG` + Tụ lọc `VM` + 2× `Motor_N20_Encoder_UET` + `PWR_FLAG`|Tách nguồn lực `VM (7.4V)` và nguồn logic `VCC (3.3V)`, PWM chỉnh tốc độ, đọc xung Encoder phần cứng (`TIM2`, `TIM3`) và chạy **ERC = 0 lỗi**|
## BẮT ĐẦU CHẶNG 1: Bộ não trung tâm — `STM32F103C8T6` (Blue Pill) & Cách cấp điện / nạp code**

### **1. Chặng 1 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- **STM32F103C8T6** là **bộ não của cả con xe**: nó không tự quay bánh xe và cũng không tự nhìn thấy tường, mà nhận thông tin từ các cảm biến (mắt, tai) rồi ra lệnh cho mạch cầu H điều khiển bánh xe (tay, chân).
- Giống như cơ thể người cần **mạch máu nuôi não trước** rồi mới gắn tay chân: ở Chặng 1, bạn cần nắm rõ **STM32 ăn điện ở chân nào**, **xuất điện ở chân nào**, **nạp code bằng đường nào**, và **chân nào tuyệt đối không được đụng vào**.

---

### **2. Nhận diện linh kiện & 4 quy tắc sống còn của Blue Pill**

|Nhóm trên Blue Pill|Chân cụ thể trên Symbol `STM32F103C8T6_BluePill`|Công dụng & Nguyên lý dễ hiểu|
|---|---|---|
|**Cấp nguồn vào (`+5V`)**|Chân **`38 (5V)`**|Nguồn **`5.00V`** từ mạch hạ áp Buck (Chặng 3) đi vào đây. Trên bo Blue Pill có sẵn một chip ổn áp nhỏ (LDO) tự hạ `5V` xuống **`3.3V`** để nuôi chip STM32.|
|**Nguồn ra (`+3V3`)**|Chân **`18 (3V3)`** và **`40 (3V3)`**|Đầu ra **`3.3V`** ổn định từ bo Blue Pill — ta sẽ lấy đường `+3V3` này đi nuôi IMU, 4 con Laser VL53L0X, phần logic của TB6612FNG và mắt đọc Encoder.|
|**Đất chung (`GND`)**|Chân **`19 (GND)`**, **`20 (GND)`**, **`39 (GND)`**|Mốc **`0V`** chung của cả mạch (như ống thoát nước chung — mọi linh kiện trên xe **bắt buộc** phải nối chung `GND` thì mới "hiểu" được tín hiệu của nhau).|
|**Cổng nạp `SWD` (trên đuôi bo thật)**|4 chân bẻ ngang ở đuôi bo: `3V3`, `SWDIO`, `SWCLK`, `GND` _(không nằm trong 40 chân 2 bên)_|Khác với ESP32 cắm USB là nạp được, STM32 Blue Pill nạp code qua mạch **`ST-Link V2`** cắm trực tiếp vào 4 chân này ở đuôi bo.|
|**Các chân CẤM / NÊN TRÁNH**|`1 (VBAT)`, `2 (PC13)`, `3–4 (PC14–15)`, `17 (NRST)`, `28–29 (PA11, PA12)`, `30–32 (PA15, PB3, PB4)`|- `PA13/PA14`: dùng cho nạp code SWD.  <br>- `PB3, PB4, PA15`: mặc định dính cổng debug JTAG, mới dùng rất dễ lỗi.  <br>- `PC13`: dính đèn LED xanh có sẵn trên bo; `PC14/15`: dính thạch anh đồng hồ.  <br>- `PA11/12`: dính cổng USB; `NRST`: nút reset; `VBAT`: nuôi đồng hồ RTC.|

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 1?**

- **Cắm thẳng pin `7.4V` vào chân `5V` hoặc `3V3`:** Cháy chip ổn áp LDO và chết luôn chip STM32 ngay lập tức! (Chỉ được đưa đúng **`+5V`** vào chân `38 (5V)`).
- **Quên nối 1 trong 3 chân `GND` hoặc quên nối chung `GND` giữa các khối:** Mạch chập chờn, cảm biến đọc toàn số rác hoặc không giao tiếp được.
- **Lấy nhầm chân `PB3/PB4/PA15` làm chân cảm biến:** Code chạy lúc được lúc không vì mặc định STM32 giữ các chân này cho JTAG.

---

### **4. Thực hành: Tự vẽ Chặng 1 trên KiCad 10 (mất ~3 phút)**

Bạn tạo **1 project KiCad mới** dành riêng cho xe thật (ví dụ lưu trong `c:\Users\DELL\Desktop\Micromouse\micromouse_stm32\`), mở **Schematic Editor** và làm đúng 4 bước:

1. **Đặt Bộ não `U1`:**
    - Bấm phím **`A`** → gõ `STM32F103C8T6_BluePill` (trong thư viện **`Micromouse_Modules`**) → đặt vào **chính giữa trang giấy**.
2. **Nối 3 đường nguồn cho `U1`:** _(Bấm phím **`P`** để lấy Power Symbol, phím **`W`** để kéo dây xanh ngắn khoảng 2–3 ô lưới rồi nối vào đầu chân)_
    - Chân **`38 (5V)`** → nối ký hiệu **`+5V`**
    - Chân **`18 (3V3)`** và **`40 (3V3)`** → nối ký hiệu **`+3V3`**
    - Chân **`19 (GND)`**, **`20 (GND)`**, **`39 (GND)`** → nối ký hiệu **`GND`**
3. **Đánh dấu "bỏ trống có chủ đích" vào các chân CẤM/TRÁNH:**
    - Bấm phím **`Q`** (dấu **`X`** No-Connect) → chấm vào đầu các chân không dùng tới:
        - Cạnh trái `U1`: **`1 (VBAT)`**, **`2 (PC13)`**, **`3 (PC14)`**, **`4 (PC15)`**, **`17 (NRST)`**
        - Cạnh phải `U1`: **`28 (PA11)`**, **`29 (PA12)`**, **`30 (PA15)`**, **`31 (PB3)`**, **`32 (PB4)`**
    - _(Những chân còn lại như `PA0..PA10`, `PB0..PB1`, `PB5..PB15` cứ để trống đó — ta sẽ lần lượt nối ở Chặng 2 → Chặng 6!)_
4. **Lưu bài:** Bấm **`Ctrl + S`**.

---

### **Điều kiện qua Chặng 1**

Sau khi vẽ xong và bấm **`Ctrl + S`**, bạn nhắn lại cho mình (kèm tên thư mục/file mới nếu tạo ngoài `micromouse_stm32`, hoặc hỏi ngay nếu thấy chỗ nào chưa hiểu về các chân nguồn/SWD). Mình sẽ **kiểm tra file Schematic giúp bạn**, xác nhận chuẩn 100% rồi ta mới mở khóa sang **Chặng 2 (Bluetooth `HC-05` + Nút nhấn + LED)**!

Nối nguồn +5V (đầu vào chân `38`) cùng chân `39 (GND)` và `40 (3V3)` ở đỉnh cạnh phải:
![](zAnh/file-20261203192124905.png)
Nối nguồn +3V3 (đầu ra chân `18`) và 2 chân `GND` (`19`, `20`) ở đáy cạnh trái:
![](<zAnh/file-20261202221737415.png>)
Toàn cảnh `U1` sau khi chuẩn hóa 40 chân (dấu `X` là các chân không sử dụng):
![](<zAnh/file-20261202221737423.png>)
Chân **`38 (5V)`** chỉ **nhận `5V` đi vào** từ mạch hạ áp Buck `U3`, đưa qua con chip ổn áp (LDO) gắn sẵn trên bo Blue Pill để hạ xuống **`3.3V`** nuôi vi điều khiển STM32 và **phát `3.3V` ra** ở chân `18 (3V3)` và `40 (3V3)`.
**Tận dụng 2 đầu để chia tải theo cụm (đường dây sẽ cực ngắn):**
- **Từ đầu chân `40 (3V3)` (phía trên / đầu SWD):** rẽ nhánh cấp cho cụm cảm biến ở nửa trên xe (`MPU6050`, `4× VL53L0X`, điện trở kéo lên `R3, R4`).
- **Từ đầu chân `18 (3V3)` (phía dưới / đầu USB):** rẽ nhánh cấp cho cụm nửa dưới (`VCC` của `TB6612FNG` và nguồn `3V3` cho `2× Hall Encoder M1, M3`).
-> Chặng 2
# **MỞ KHÓA CHẶNG 2: Debug & Tương tác cơ bản (`HC-05` + 2 Nút nhấn + LED trạng thái)**

### **1. Chặng 2 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- Ở Chặng 1, bộ não `STM32` đã có điện nhưng đang **"bị nhốt trong phòng kín"** — nó không nói ra được nó đang nghĩ gì, và bạn cũng không ra lệnh cho nó chạy/đổi chế độ được.
- Chặng 2 gắn thêm **"loa + mic" (`HC-05`)** để xe gửi số liệu PID về laptop lúc tập, gắn **"2 công tắc gọi việc" (`Mode`, `Start`)** để bạn bấm chọn chế độ ngay trên sân thi (vì luật cấm cắm máy tính nạp lại code), và **"1 đèn tín hiệu" (`LED`)** để nhìn biết xe đang sẵn sàng hay đang chạy chế độ nào.

---

### **2. Nhận diện từng linh kiện & Nguyên lý mắc**

|Linh kiện|Symbol KiCad 10|Nó làm gì (dễ hiểu)|Nguyên lý mắc bắt buộc phải nhớ|
|---|---|---|---|
|**Bluetooth `HC-05`** _(hàn rào cái 6P đứng rút rời — bản `ZS-040`)_|`Micromouse_Modules:HC-05_ZS040_6P`|Truyền/nhận dữ liệu không dây qua chuẩn **UART** về laptop lúc tập PID. **Vào sân thi rút ra khỏi rào cắm** là đúng luật 100%.|**Nguyên tắc nối chéo "Miệng ↔ Tai":**  <br>- Chân **`TX`** (_Transmit_ = Miệng nói) của bên này phải nối vào **`RX`** (_Receive_ = Tai nghe) của bên kia.  <br>- `VCC_5V` nối **`+5V`** (bo HC-05 tự hạ áp nội xuống `3.3V` cho chip bên trong, nên dây `TXD/RXD` của nó xuất mức `3.3V` — nối thẳng vào STM32 an toàn!).|
|**2× Nút nhấn `6×6mm`** (`Mode`, `Start`)|`Switch:SW_Push`|Nhấn tay để đổi chế độ (_Search / Speed / Calib_) hoặc bắt đầu chạy.|**Nguyên tắc `INPUT_PULLUP` nội:**  <br>- 1 chân nối vào chân STM32, chân kia nối **`GND`**.  <br>- Trong code ta bật điện trở kéo lên nội của STM32: bình thường chưa bấm = `3.3V (HIGH)`; lúc bấm tay = nối tụt xuống `GND (LOW)` → **không cần thêm điện trở ngoài!**|
|**1× LED báo trạng thái**|`Device:LED`|Chớp/sáng báo trạng thái xe (ví dụ: nháy chậm = chờ bấm Start, sáng đứng = đang chạy Speed Run).|**Có phân cực (`+` / `-`):** Đáy tam giác là cực dương **Anode (`+`)**, đầu mũi tên có vạch ngang là cực âm **Cathode (`-`)**. Dòng điện chỉ chảy xuôi theo chiều mũi tên tam giác từ `+` → `-`.|
|**1× Điện trở hạn dòng `1kΩ`**|`Device:R`|"Đoạn ống nước thu hẹp" hãm dòng điện lại để không làm cháy LED và không làm quá tải chân STM32.|Mắc **nối tiếp** giữa chân STM32 và cực dương LED (`+`). Theo định luật Ohm: $I = \frac{3.3\text{V} - 2.0\text{V}}{1000\,\Omega} \approx 1.3\text{ mA}$ — đủ sáng rõ, siêu bền cho STM32.|

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 2?**

- **Nối thẳng `TX ↔ TX` và `RX ↔ RX`:** Giống 2 người cùng nói vào miệng nhau — không cháy mạch nhưng màn hình máy tính sẽ **trắng trơn, không nhận được 1 chữ nào**.
- **Quên điện trở `R1` nối tiếp với LED (nối thẳng chân STM32 vào LED → `GND`):** Dòng điện tăng vọt không phanh → **cháy LED** hoặc **chết luôn chân GPIO** của STM32!
- **Lắp ngược chiều LED (`+` nối `GND`):** Đèn không bao giờ sáng (nhưng không cháy vì LED chặn dòng ngược).

---

### **4. Thực hành: Tự vẽ Chặng 2 trên `test2.kicad_sch` (mất ~5 phút)**

#### Bước 1: Gắn 5 nhãn Net Label (phím **`L`**) vào `U1 (STM32F103C8T6_BluePill)`

_(Mỗi chân kéo 1 đoạn dây xanh ngắn bằng phím `W` rồi đặt nhãn `L` vào đầu dây cho đẹp)_

| Chân trên `U1` | Tên chân            | Gắn nhãn Net Label (gõ chính xác) | Dùng cho linh kiện          |
| -------------- | ------------------- | --------------------------------- | --------------------------- |
| **`26`**       | `PA9` _(UART1_TX)_  | **`MCU_TX`**                      | Sang chân `RXD` của `HC-05` |
| **`27`**       | `PA10` _(UART1_RX)_ | **`MCU_RX`**                      | Sang chân `TXD` của `HC-05` |
| **`8`**        | `PA3`               | **`BTN_MODE`**                    | Nút nhấn 1 (`Mode`)         |
| **`25`**       | `PA8`               | **`BTN_START`**                   | Nút nhấn 2 (`Start`)        |
| **`15`**       | `PB10`              | **`LED_STAT`**                    | LED báo trạng thái          |

#### Bước 2: Mắc khối Bluetooth **`HC-05`** (đặt sang một góc trống bên phải `U1`)

1. Bấm **`A`** → chọn `Micromouse_Modules:HC-05_ZS040_6P`.
2. Nối đủ 6 chân (4 chân giữa dùng chính + chấm `X` vào 2 chân ngoài cùng):
    - Chân **`1 (EN)`** → chấm dấu **`X`** No-Connect (phím `Q`)
    - Chân **`2 (VCC_5V)`** → **`+5V`** (phím `P`)
    - Chân **`3 (GND)`** → **`GND`** (phím `P`)
    - Chân **`4 (TXD)`** → nhãn **`MCU_RX`** _(nhớ: TX của HC-05 nối vào RX của MCU!)_
    - Chân **`5 (RXD)`** → nhãn **`MCU_TX`** _(RX của HC-05 nối vào TX của MCU!)_
    - Chân **`6 (STATE)`** → chấm dấu **`X`** No-Connect (phím `Q`)

#### Bước 3: Mắc **2 Nút nhấn** (`Mode` và `Start`)

1. Bấm **`A`** → gõ `SW_Push` (trong thư viện `Switch`) → đặt **2 cái** cạnh nhau.
2. **Nút 1 (Mode):** 1 chân gắn nhãn **`BTN_MODE`**, chân còn lại nối **`GND`** (phím `P`).
3. **Nút 2 (Start):** 1 chân gắn nhãn **`BTN_START`**, chân còn lại nối **`GND`** (phím `P`). _(Bạn có thể nhấp đúp vào chữ `SW_Push` để đổi tên hiển thị thành `Mode` và `Start` cho dễ đọc!)_

#### Bước 4: Mắc **LED báo trạng thái + Trở `1kΩ`**

1. Bấm **`A`** → lấy 1 con **`Device:R`** (nhấp đúp đổi giá trị `R` thành **`1k`**) và 1 con **`Device:LED`**.
2. Nối thành 1 hàng nối tiếp theo đúng thứ tự:
    
    text
    
    [Nhãn LED_STAT] ─── [Trở 1k] ───►|─── [GND]
    
                                   (LED)
    
                             đáy(+)   mũi tên(-)
    
    _(Kiểm tra kỹ chiều mũi tên của LED phải **chĩa về phía `GND`**!)_

#### **Bước 5: Lưu bài (`Ctrl + S`)**

---

### **Điều kiện qua Chặng 2**

Sau khi vẽ xong và bấm **`Ctrl + S`**, bạn nhắn **`"check"`** (hoặc hỏi ngay nếu có chỗ nào lấn cấn về cách nối chéo `TX/RX` hay chiều LED). Mình kiểm tra đạt chuẩn Chặng 2 xong ta sẽ sang **Chặng 3: Khối Nguồn Pin 2S (Jack `XT30-M` + Công tắc `MTS-102` + Buck `MP1584EN` + Tụ lọc + LED báo nguồn)**!
### Lí do không nối TX với TX, RX với RX

### **1. Ý nghĩa tên chân**
- **`TX` / `TXD`** (_Transmit_): Chân **PHÁT** dữ liệu — tưởng tượng như **"cái miệng"** dùng để nói ra.
- **`RX` / `RXD`** (_Receive_): Chân **THU** dữ liệu — tưởng tượng như **"cái tai"** dùng để nghe vào.
### **2. Tại sao phải nối chéo (`TX ↔ RX`)?**
Để 2 thiết bị nói chuyện được với nhau thì **miệng bên này phải nói vào tai bên kia**:
- **`HC-05` Chân 4 (`TXD`) → `MCU_RX` (`PA10`):** Khi `HC-05` nhận lệnh từ laptop và **nói ra** ở chân `TXD`, thì `STM32` phải dùng chân **nghe** (`RX` = `PA10`) để nhận.
- **`STM32` `MCU_TX` (`PA9`) → `HC-05` Chân 5 (`RXD`):** Khi `STM32` **gửi** số liệu PID ra ở chân `TX` (`PA9`), thì `HC-05` phải dùng chân **nghe** (`RXD`) để nhận rồi bắn Bluetooth về laptop.
### **3. Nếu nối thẳng (`TX ↔ TX`, `RX ↔ RX`) thì sao?**
- Không bị cháy mạch, nhưng giống như **hai người úp miệng vào nhau cùng nói và úp tai vào nhau cùng nghe** → màn hình Serial Monitor / Teleplot sẽ **im lìm, không nhận được dữ liệu nào**.
> **Mẹo nhớ khi đặt tên nhãn:** Nhãn `MCU_TX` và `MCU_RX` được đặt theo **vai trò của STM32** (_MCU phát_ và _MCU thu_). Vì vậy sang bên `HC-05` bạn cứ ghép ngược chữ `T` với `R`: `TXD → MCU_RX`, `RXD → MCU_TX`.

Khối Bluetooth `HC-05` nối chéo UART (`TXD → MCU_RX`, `RXD → MCU_TX`):
![](zAnh/hc05_uart_test2.png)
Phần SW(Switch)
![](<zAnh/file-20261202221737451.png>)
Đổi tên sw thành mode và start để đánh dấu
![](<zAnh/file-20261202221737459.png>)
Đáy tam giác của LED D1 là đầu +, đầu còn lại là đầu -
# **MỞ KHÓA CHẶNG 3: Khối Nguồn Pin 2S (Trái tim cấp điện toàn xe)**

### **1. Chặng 3 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- Pin LiPo **Tattu R-Line V1.0 2S 550mAh 95C** có điện áp **`7.4V`** (lúc sạc đầy lên tới **`8.4V`**) — giống như **đường ống nước áp suất rất mạnh** để đẩy 2 động cơ chạy khỏe.
- Nhưng bộ não `STM32` chỉ chịu được **`5V`** (đưa `8.4V` thẳng vào là cháy chip ngay!). Vì vậy Chặng 3 đóng vai trò như **trạm van giảm áp + bể dự trữ nước**:
    - Có **van khóa tổng** (`MTS-102`) để tắt/mở điện toàn xe trong 1 cái gạt.
    - Có **van giảm áp** (`Buck MP1584EN`) hạ `7.4–8.4V` xuống đúng **`5.00V`** sạch sẽ nuôi `STM32` và `HC-05`.
    - Có **2 tụ lọc** (`330µF` + `100nF`) giữ dòng điện êm ru không bị sụt áp khi động cơ đề-pa.

---

### **2. Nhận diện từng linh kiện & Nguyên lý mắc**

|Linh kiện|Symbol KiCad 10|Nó làm gì (dễ hiểu)|Lưu ý sống còn|
|---|---|---|---|
|**Jack Pin 2S `XT30-M` (khớp `XT30U-F`)**|`Micromouse_Modules:LiPo_2S_7V4_XT30`|Cổng cắm dây xả pin Tattu R-Line V1.0 2S (`1: GND` cạnh vát, `2: +7.4V` cạnh phẳng).|Pin 2S đầy là `8.4V`, dòng xả `95C` rất lớn nên tuyệt đối không để `+` chạm `−`. _(Đã đảo chuẩn cực AMASS `1:− / 2:+`; vẫn luôn đo VOM kiểm lại trước khi cắm pin thật)._|
|**Công tắc nguồn `MTS-102` (≥ 3A)**|`Micromouse_Modules:Switch_Toggle_MTS102_SPDT`|"Cầu dao tổng" ngắt mở nguồn pin cho toàn bộ xe. Chịu dòng ≥ 3A nên không bị chảy nhựa khi 2 motor đề-pa.|Có **3 chân (`1: A`, `2: COM`, `3: B`)**: chân **`2 (COM)` ở giữa** sẽ chạm sang `1` hoặc `3` tùy chiều gạt. Ta dùng `1` và `2` làm công tắc Bật/Tắt, còn chân `3` bỏ trống (đánh dấu **`X`**).|
|**Mạch hạ áp Buck `MP1584EN`**|`Micromouse_Modules:Buck_MP1584EN_Module`|Giảm áp từ `7.4–8.4V` xuống đúng **`5.00V`** hiệu suất cao, ít tỏa nhiệt.|Phân biệt rõ **`IN+ / IN-`** (đầu vào pin `7.4V`) và **`OUT+ / OUT-`** (đầu ra **`+5V`**). _(Ngoài đời phải đo đồng hồ vạn năng chỉnh đúng `5.00V` trước khi cắm STM32!)_|
|**Tụ hóa `330µF 16V`**|`Device:C_Polarized`|**"Bể nước dự trữ trên mái nhà":** Khi motor đề-pa bất ngờ kéo sụt áp pin, tụ xả điện tức thì giữ đường `+5V` đứng yên, tránh STM32 tự khởi động lại giữa mê cung.|**CÓ PHÂN CỰC (`+` / `-`)!** Chân có dấu **`+`** (nét thẳng) nối **`+5V`**, chân cong (âm `-`) nối **`GND`**. _Lắp ngược cực tụ hóa ngoài đời có thể phồng/nổ tụ!_|
|**Tụ gốm `100nF` (`104`)**|`Device:C`|**"Màng lọc rác siêu mịn":** Tụ hóa to phản ứng chậm với nhiễu tần số cao; tụ gốm nhỏ cực nhạy sẽ dập sạch các gai nhiễu lăn tăn trên đường `+5V`.|**Không phân cực** (xoay đầu nào cũng được), mắc song song cạnh tụ hóa giữa **`+5V`** và **`GND`**.|
|**Đèn LED báo nguồn + Trở `1kΩ`**|`Device:LED` + `Device:R`|Nhìn phát biết ngay công tắc đã bật và mạch Buck đã có **`+5V`** hay chưa (với `5V`, dòng qua LED $I \approx 3\text{ mA}$, sáng rõ và bền).|Nhớ chiều LED vừa học ở Chặng 2: **đáy tam giác (`2 / A`)** nối vào trở `1k`, **đầu mũi tên (`1 / K`)** nối xuống **`GND`**.|

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 3?**

- **Nối cả 3 chân công tắc (`1` vào `+`, `3` vào `GND`):** Khi gạt công tắc sang bên `3` sẽ gây **chập thẳng dương pin xuống mass** → bốc khói cháy dây/nổ pin! Do đó chân `3 (B)` **bắt buộc để trống (dấu `X`)**.
- **Quên bỏ qua bước đánh nhãn `VBAT_SW` sau công tắc:** Ở Chặng 6 nếu lấy nguồn động cơ _trước_ công tắc thì gạt tắt công tắc rồi động cơ vẫn có điện; lấy _sau_ công tắc (`VBAT_SW`) thì gạt tắt là ngắt sạch toàn xe!
- **Bỏ 2 tụ `330µF` & `100nF`:** Xe đứng yên test thì chạy ngon, nhưng vừa tăng tốc hoặc phanh gấp là STM32 bị sụt áp tự reset giữa sân thi.

---

### **4. Thực hành: Tự vẽ Chặng 3 trên `test2.kicad_sch` (mất ~5 phút)**

Bạn chọn một vùng trống gọn gàng ở **góc trên-trái hoặc dưới-trái** trang giấy (tách riêng với `U1` cho sơ đồ thoáng đẹp) và mắc theo sơ đồ dòng chảy từ trái sang phải:

text

                                 VBAT_SW (nhãn L)

[Pin +7.4V] ──► [1:A  SW_PWR  2:COM] ──●──► [1:IN+   Buck    3:OUT+] ──●──●──●──► (+5V)

[Pin GND]   ──► (GND)      [3:B = X]        [2:IN-]  MP1584  [4:OUT-]  │  │  │

                                               │                │     [+] │ [R2 1k]

                                             (GND)            (GND)  [C1] [C2] │

                                                                    330uF 100nF ▼ (D2 LED)

                                                                      [-] │    │

                                                                     (GND)(GND)(GND)

#### **Từng bước chi tiết trong KiCad 10:**

1. **Lấy 3 module nguồn từ thư viện `Micromouse_Modules`** (phím **`A`**):
    - **`LiPo_2S_7V4_XT30`** (Jack pin 2S `XT30-M`, footprint `Connector_AMASS:AMASS_XT30U-M_1x02_P5.0mm_Vertical`)
    - **`Switch_Toggle_MTS102_SPDT`** (Công tắc nguồn chính)
    - **`Buck_MP1584EN_Module`** (Mạch hạ áp 5V)
2. **Nối tầng đầu vào Pin `7.4V` (trước Buck):**
    - Chân **`1 (GND)`** của Jack pin → ký hiệu **`GND`** (phím `P`).
    - Chân **`2 (+7.4V)`** của Jack pin → kéo dây xanh (`W`) vào chân **`1 (A)`** của công tắc `MTS-102`.
    - Chân **`3 (B)`** của công tắc `MTS-102` → chấm dấu **`X`** No-Connect (phím **`Q`**).
    - Chân **`2 (COM)`** của công tắc `MTS-102` → kéo dây xanh (`W`) vào chân **`1 (IN+)`** của Buck `MP1584EN`.
	    - Bấm phím **`L`** gắn nhãn **`VBAT_SW`** lên đoạn dây nối giữa `2 (COM)` và `1 (IN+)` _(để dành Chặng 6 lấy nguồn 7.4V cho động cơ!)_.
    - Chân **`2 (IN-)`** và chân **`4 (OUT-)`** của Buck `MP1584EN` → nối **`GND`** (phím `P`).
3. **Nối tầng đầu ra `+5V` (sau Buck):**
    - Từ chân **`3 (OUT+)`** của Buck `MP1584EN` → kéo 1 đường dây xanh đi sang phải rồi gắn ký hiệu **`+5V`** (phím `P`). _(Nhờ ký hiệu `+5V`, nó tự động cấp điện tới chân `38 (5V)` của STM32 và chân `2 (VCC_5V)` của HC-05 ZS-040!)_
4. **Mắc song song 2 tụ lọc và 1 nhánh LED báo nguồn trên đường `+5V` đó:**
    - Lấy **`Device:C_Polarized`** → đổi giá trị thành **`330uF`** → chân **`+` (chân 1)** nối lên dây **`+5V`**, chân **`-` (chân 2)** nối **`GND`**.
    - Lấy **`Device:C`** → đổi giá trị thành **`100nF`** → 1 chân nối dây **`+5V`**, chân kia nối **`GND`**.
    - Lấy **`Device:R`** (đổi thành **`1k`**) + **`Device:LED`**: nối từ **`+5V`** → **`R (1k)`** → **đáy tam giác (`2 / A`)** của LED → **đầu mũi tên (`1 / K`)** của LED → **`GND`**.
5. **Lưu bài (`Ctrl + S`).**

---

### **Điều kiện qua Chặng 3**

	Vẽ xong và bấm **`Ctrl + S`**, bạn nhắn **`"check"`** (hoặc hỏi ngay nếu có gì khó hiểu về công tắc 3 chân / tụ hóa / `VBAT_SW`). Chặng 3 đạt chuẩn 100% là ta mở khóa sang **Chặng 4: Cảm biến góc quay `MPU6050` & Nguyên lý Bus `I2C1`**!

![](<zAnh/file-20261202221737470.png>)
Pin lipo 7.4V (max 8.4v) - đầu GND gắn symbol gnd, đầu 7.4V là đầu cấp điện nối đến công tắc MTS102 ở đầu A, đầu B sử dụng đánh dấu X, đầu COM là đầu ra nối đến đầu IN+ của Buck
IN- và OUT- nối với GND, đầu OUT+ được chuyển về +5V để cấp điện cho đầu +5V của STM32, LED D2, tụ hóa, ... có gắn SYMBOL +5V
![](<zAnh/file-20261202221737479.png>)
Tụ hóa C1(330uF) được cấp điện qua đầu symbol +5V của Buck
Tụ gốm C2(100nF) cũng được cấp điện tương tự
Điện trở R2(1k) được cấp điện +5V nối đến đáy tam giác của LED D2 và đầu - gắn symbol GND
![](<zAnh/file-20261202221737492.png>)
Dòng điện sẽ tương tự như ảnh nếu không dùng symbol +5V
Label VBAT_SW sẽ là nguồn +7,4V để nối với động cơ
# **MỞ KHÓA CHẶNG 4: Cảm biến góc quay `MPU6050` (`GY-521`) & Nguyên lý Bus `I2C1`**

### **1. Chặng 4 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- **`MPU6050` giống như "hệ thống tiền đình (tai trong)" của xe:** Khi xe quay `90°` hay `180°` trong mê cung, bánh xe có thể bị trượt nhẹ trên mặt sàn MDF trơn khiến đếm vòng bánh bị lệch. Con quay hồi chuyển (Gyroscope) bên trong `MPU6050` đo trực tiếp tốc độ góc xoay để xe biết chính xác mình đã xoay được đúng `90.0°` chưa!
- **Bus `I2C` giống như "1 hành lang lớp học chỉ có 2 sợi dây chung (`SCL` và `SDA`)":**
    - Thay vì mỗi cảm biến tốn hàng chục dây về STM32, cả **1 con `MPU6050`** (Chặng 4) và **4 con Laser `VL53L0X`** (Chặng 5) đều mắc **SONG SONG** chung vào đúng 2 sợi dây này của STM32 (**`PB6 = SCL`**, **`PB7 = SDA`**).
    - Mỗi thiết bị có một **"số phòng" (địa chỉ I2C)** riêng (ví dụ `MPU6050` là **`0x68`**) nên STM32 chỉ cần gọi đúng số phòng trên hành lang là nói chuyện riêng được!

---

### **2. Nhận diện từng linh kiện & Nguyên lý mắc**

|Linh kiện|Symbol KiCad 10|Nó làm gì (dễ hiểu)|Nguyên lý mắc bắt buộc phải nhớ|
|---|---|---|---|
|**IMU `MPU6050` (`GY-521`)**|`Micromouse_Modules:IMU_MPU6050_GY521_Module`|Đo góc quay Yaw (`90°/180°`) và gia tốc của xe qua Bus **`I2C1`**.|- **`1 (VCC)`** → **`+3V3`**, **`2 (GND)`** → **`GND`**.  <br>- **`3 (SCL)`** → **`I2C_SCL`** _(dây nhịp đồng hồ)_, **`4 (SDA)`** → **`I2C_SDA`** _(dây dữ liệu)_.  <br>- **`7 (AD0)`** → nối **`GND`** để khóa cứng địa chỉ I2C ở **`0x68`** (trùng mặc định mọi thư viện).  <br>- **`5 (XDA)`, `6 (XCL)`, `8 (INT)`**: không dùng → chấm dấu **`X`** (phím `Q`).|
|**2× Điện trở kéo lên `4.7kΩ`** _(Pull-up I2C)_|`Device:R` (đổi thành `4.7k`)|**"2 chiếc lò xo nhẹ kéo dây lên mức cao `3.3V`".**|Chuẩn I2C thiết kế theo kiểu _Open-Drain_: các chip chỉ **kéo dây xuống `0V`**, chứ không tự đẩy lên `3.3V` (để 2 chip có lỡ nói trùng nhau cũng không bị chập cháy!). Khi chip thả tay, **2 điện trở kéo lên mắc từ `+3V3` vào `I2C_SCL` và `I2C_SDA`** sẽ tự kéo điện áp bật lại mức **`3.3V`**.|

> **Mẹo thực tế khi hàn PCB thật sau này:** Các module bán sẵn (`GY-521` và `VL53L0X`) thường đã gắn sẵn trở kéo lên nhỏ trên bo. Trên sơ đồ nguyên lý ta **vẫn luôn vẽ sẵn 2 điện trở kéo lên `4.7k`** cho đúng chuẩn kỹ thuật; đến lúc hàn thật lên bo, nếu cả 5 module đã đủ mạnh rồi thì ta có thể bỏ trống không cần hàn 2 con này (hoặc hàn `10kΩ` có sẵn trong BOM) — cực kỳ linh hoạt!

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 4?**

- **Nối nhầm `SCL ↔ SDA` (tráo chéo như UART):** Khác với UART phải nối chéo `TX ↔ RX`, **I2C bắt buộc nối THẲNG**: `SCL → SCL`, `SDA → SDA`. Tráo nhầm là I2C Scanner không tìm thấy cảm biến nào!
- **Gõ lệch 1 ký tự ở tên nhãn (ví dụ `I2C-SDA` thay vì `I2C_SDA`):** KiCad coi là 2 đường dây hoàn toàn tách biệt → cảm biến bị hở dây không giao tiếp được.
- **Để hở chân `7 (AD0)` không nối `GND`:** Địa chỉ I2C có thể bị nhảy loạn giữa `0x68` và `0x69` khi bị nhiễu.

---

### **4. Thực hành: Tự vẽ Chặng 4 trên `test2.kicad_sch` (mất ~4 phút)**

text

                             +3V3         +3V3

                              │            │

                          [R3 4.7k]    [R4 4.7k]

                              │            │

U1 Pin 34 (PB6) ──[I2C_SCL]───●────────────┼────► [3: SCL]

                                           │      [4: SDA] ◄──●── [I2C_SDA] ── U1 Pin 35 (PB7)

                                                  [1: VCC] ◄── (+3V3)

                                                  [2: GND] ──► (GND)

                                                  [7: AD0] ──► (GND)

                                           [5:XDA, 6:XCL, 8:INT] = dấu X

#### **Từng bước chi tiết trong KiCad 10:**

1. **Gắn 2 nhãn I2C lên `U1 (STM32F103C8T6_BluePill)`:**
    - Chân **`34 (PB6)`** → kéo đoạn dây ngắn (`W`) → gắn nhãn **`I2C_SCL`** (phím `L`).
    - Chân **`35 (PB7)`** → kéo đoạn dây ngắn (`W`) → gắn nhãn **`I2C_SDA`** (phím `L`).
2. **Đặt và nối 2 Điện trở kéo lên (`Pull-up`):**
    - Bấm **`A`** → lấy 2 con **`Device:R`**, đổi giá trị cả 2 con thành **`4.7k`**.
    - **Trở 1 (`R3`):** 1 đầu nối **`+3V3`** (phím `P`), đầu kia gắn nhãn **`I2C_SCL`**.
    - **Trở 2 (`R4`):** 1 đầu nối **`+3V3`** (phím `P`), đầu kia gắn nhãn **`I2C_SDA`**.
3. **Đặt và nối `MPU6050`:**
    - Bấm **`A`** → vào **`Micromouse_Modules`** → chọn **`IMU_MPU6050_GY521_Module`** → đặt vào vùng trống mới (bên trên hoặc bên phải, chừa chỗ cạnh nó cho 4 con Laser Chặng 5 dùng chung bus I2C).
    - Nối đủ 8 chân:
        - **`1 (VCC)`** → **`+3V3`** (phím `P`)
        - **`2 (GND)`** → **`GND`** (phím `P`)
        - **`3 (SCL)`** → nhãn **`I2C_SCL`** _(nhớ dấu gạch dưới `_`!)_
        - **`4 (SDA)`** → nhãn **`I2C_SDA`** _(nhớ dấu gạch dưới `_`!)_
        - **`7 (AD0)`** → **`GND`** (phím `P`)
        - **`5 (XDA)`**, **`6 (XCL)`**, **`8 (INT)`** → chấm dấu **`X`** No-Connect (phím `Q`).
4. **Lưu bài (`Ctrl + S`).**

---

### **Điều kiện qua Chặng 4**

Vẽ xong và bấm **`Ctrl + S`**, bạn nhắn **`"check"`** (hoặc hỏi ngay nếu muốn hiểu sâu hơn về I2C / Pull-up / `AD0`). Đạt chuẩn Chặng 4 xong là ta sang **Chặng 5: 4 cảm biến Laser `VL53L0X` & cơ chế `XSHUT`**!
![](<zAnh/file-20261202221737504.png>)
Gắn nhãn SCL và SDA ở stm32 sẽ nối nó với nhãn ở IMU và 2 điện trở R3 R4(4.7k)
Đầu +3V3 của stm32 nối với đầu +3V3 ở điện trở, tạo thành 2 mạch song song như thế này:
![](<zAnh/file-20261202221737511.png>) **Đây là ví dụ**
Điện trở trong hành lang SCL và SDA đã được 2 điện trở R3 R4 kéo lên 4.7k để nối với cảm biến laser 
# **MỞ KHÓA CHẶNG 5: Mảng cảm biến tường — 4× Laser `VL53L0X` & Cơ chế `XSHUT`**

### **1. Chặng 5 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- **4 cảm biến Laser `VL53L0X` giống như "4 đôi mắt đo khoảng cách siêu chính xác"** (nhìn tường Trái, Trước-trái, Trước-phải, Phải). Bên trong mỗi con có tia laser hồng ngoại vô hình bắn vào tường rồi tính thời gian ánh sáng dội lại (_Time of Flight_) để ra đúng khoảng cách tính bằng `mm`.
- **Tại sao cần thêm chân `XSHUT` dù đã có Bus I2C?**
    - Cả 4 con `VL53L0X` đều dùng chung 2 sợi dây hành lang **`I2C_SCL`** và **`I2C_SDA`** giống `MPU6050` ở Chặng 4.
    - Rắc rối là lúc xuất xưởng, **cả 4 con đều mang CÙNG 1 tên gọi (địa chỉ I2C mặc định `0x29`)**! Giống 4 bạn học sinh cùng tên "Minh" ngồi chung hành lang: khi STM32 gọi `"Minh ơi, phía trước có tường không?"`, cả 4 con cùng đồng thanh trả lời đè lên nhau!
    - **Chân `XSHUT` (_Shutdown_) giống như nút tắt/bật từng bạn một:** Lúc mới bật xe, STM32 kéo cả 4 chân `XSHUT` xuống `0V` (tắt hết 4 con) → bật riêng con 1 lên đổi địa chỉ thành **`0x30`** → bật con 2 đổi thành **`0x31`** → con 3 thành **`0x32`** → con 4 thành **`0x33`**. Xong xuôi, cả 5 cảm biến (`MPU6050: 0x68` + `4× VL53L0X: 0x30..0x33`) sống hòa thuận trên cùng 2 sợi dây I2C!

---

### **2. Nhận diện linh kiện & Nguyên lý mắc**

|Chân `VL53L0X_Module`|Nối vào đâu|Lý do / Công dụng|
|---|---|---|
|**`1 (VIN)`**|**`+3V3`** (phím `P`)|Cấp nguồn `3.3V` từ `STM32` (cùng mức điện áp với bus I2C).|
|**`2 (GND)`**|**`GND`** (phím `P`)|Nối đất chung với cả mạch.|
|**`3 (SCL)`**|Nhãn **`I2C_SCL`**|Mắc **SONG SONG** chung dây nhịp đồng hồ với `MPU6050` và `PB6`.|
|**`4 (SDA)`**|Nhãn **`I2C_SDA`**|Mắc **SONG SONG** chung dây dữ liệu với `MPU6050` và `PB7`.|
|**`5 (GPIO1)`**|Dấu **`X`** No-Connect (phím `Q`)|Chân báo ngắt khi đo xong — mình đọc chủ động theo chu kỳ nên không dùng.|
|**`6 (XSHUT)`**|Nhãn **RIÊNG** (`XSHUT_1` → `XSHUT_4`)|**Mỗi con 1 dây riêng về STM32** để lần lượt đánh thức & đổi địa chỉ lúc khởi động.|

> **Lưu ý quan trọng:** Bạn **KHÔNG cần mắc thêm điện trở kéo lên `4.7k`** cho 4 con này nữa! Hai con `R3`, `R4` ở Chặng 4 đã kéo lên cho **toàn bộ** hành lang `I2C_SCL / I2C_SDA` rồi.

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 5?**

- **Copy-Paste ra 4 con nhưng quên đổi tên nhãn `XSHUT_1` thành `XSHUT_2, 3, 4`:** Cả 4 con bị nối chập vào 1 chân `PA4` → bật tắt cùng lúc, không đổi địa chỉ riêng được!
- **Mắc thêm 4 cặp trở kéo lên nữa:** Tổng trở trên bus I2C bị kéo tụt quá nhỏ → chip không kéo nổi dây xuống `0V`, làm treo luôn cả `MPU6050` lẫn 4 con Laser!

---

### **4. Thực hành: Tự vẽ Chặng 5 trên `test2.kicad_sch` (mất ~3 phút nhờ mẹo Copy-Paste!)**

#### **Bước 1: Gắn 4 nhãn `XSHUT` lên cạnh trái của `U1 (STM32F103C8T6_BluePill)`**

|Chân trên `U1`|Tên chân|Gắn nhãn Net Label (phím `L`)|Vị trí mắt trên xe sau này|
|---|---|---|---|
|**`9`**|`PA4`|**`XSHUT_1`**|Mắt Trái / Chéo trái|
|**`10`**|`PA5`|**`XSHUT_2`**|Mắt Trước-trái|
|**`13`**|`PB0`|**`XSHUT_3`**|Mắt Trước-phải|
|**`14`**|`PB1`|**`XSHUT_4`**|Mắt Phải / Chéo phải|

#### Bước 2: Vẽ chuẩn **1 con `VL53L0X` đầu tiên** rồi nhân bản ra 4 con

1. Bấm **`A`** → vào **`Micromouse_Modules`** → chọn **`VL53L0X_Module`** → đặt ở vùng trống gần `MPU6050`.
2. Nối đủ 6 chân cho con đầu tiên:
    - `1 (VIN)` → **`+3V3`**
    - `2 (GND)` → **`GND`**
    - `3 (SCL)` → nhãn **`I2C_SCL`**
    - `4 (SDA)` → nhãn **`I2C_SDA`**
    - `5 (GPIO1)` → dấu **`X`** (phím `Q`)
    - `6 (XSHUT)` → nhãn **`XSHUT_1`**
3. **Mẹo vẽ nhanh 3 con còn lại:**
    - Kéo chuột bôi đen chọn **trọn cả cụm con 1** (gồm symbol + `+3V3`, `GND`, các nhãn và dấu `X`).
    - Bấm **`Ctrl + C`** rồi **`Ctrl + V`** dán ra thêm **3 cụm** xếp thành lưới `2×2` hoặc hàng ngang gọn gàng.
    - **Bước quan trọng nhất:** Nhấp đúp vào nhãn **`XSHUT_1`** ở 3 con mới dán và đổi lần lượt thành **`XSHUT_2`**, **`XSHUT_3`**, **`XSHUT_4`**!
4. **Lưu bài (`Ctrl + S`).**

---

### **Điều kiện qua Chặng 5**

Vẽ xong và bấm **`Ctrl + S`**, bạn nhắn **`"check"`**. Đạt chuẩn Chặng 5 là ta bước vào **chặng cuối cùng — Chặng 6 (Khối Động cơ `TB6612FNG` + 2× Motor N20 Encoder + Tổng kiểm ERC = 0 lỗi)**!
![](<zAnh/file-20261202221737517.png>)
**Chân `XSHUT` (_Shutdown_) giống như nút tắt/bật từng bạn một:** Lúc mới bật xe, STM32 kéo cả 4 chân `XSHUT` xuống `0V` (tắt hết 4 con) → bật riêng con 1 lên đổi địa chỉ thành **`0x30`** → bật con 2 đổi thành **`0x31`** → con 3 thành **`0x32`** → con 4 thành **`0x33`**. Xong xuôi, cả 5 cảm biến (`MPU6050: 0x68` + `4× VL53L0X: 0x30..0x33`) sống hòa thuận trên cùng 2 sợi dây I2C!
![](<zAnh/file-20261202221737524.png>)
Mỗi con có 1 dây riêng XSHUT, tránh bật tất cả gây nhiễu, đầu +3V3 được cấp điện từ stm32, còn hành lang SCL và SDA vẫn chung với IMU
# **MỞ KHÓA CHẶNG 6 (CHẶNG CUỐI): Khối Động cơ `TB6612FNG` + 2× Motor N20 Encoder & Chốt ERC**

### **1. Chặng 6 đóng vai trò gì? (Hiểu bằng phép so sánh)**

- **Tại sao STM32 không nối thẳng vào 2 động cơ được?**
    - Mỗi chân STM32 chỉ đẩy ra được dòng rất nhỏ (~`20 mA` ở `3.3V`) — giống như **người chỉ huy cầm bộ đàm**, không đủ sức tự đẩy cả chiếc xe nặng. Nếu nối thẳng motor vào chân STM32 sẽ cháy chip ngay lập tức!
    - **`TB6612FNG` giống như "2 người lực sĩ (2 cầu H)"**: nghe lệnh cực nhẹ từ STM32 (dùng nguồn logic **`VCC = 3.3V`**), rồi đóng/mở dòng điện khỏe từ pin (**`VM = 7.4V`** lấy từ **`VBAT_SW`** sau công tắc Chặng 3) để đẩy 2 bánh xe quay tới, quay lùi, tăng tốc hay phanh gấp!
- **2× Hall Encoder ở đuôi motor giống như "đồng hồ công-tơ-mét điện tử":**
    - Đếm từng phần nhỏ vòng quay bánh xe (`~11.14 xung / mm` với bánh `Ø24 mm`) và biết bánh đang quay tiến hay lùi để PID giữ xe chạy thẳng tắp giữa hành lang!

---

### **2. Nhận diện từng linh kiện & Nguyên lý mắc**

|Linh kiện|Symbol KiCad 10|Công dụng từng nhóm chân|Nguyên lý sống còn phải nhớ|
|---|---|---|---|
|**Driver `TB6612FNG`**|`Micromouse_Modules:TB6612FNG_Module`|**16 chân chia làm 3 tầng rõ rệt:**  <br>- **Tầng nguồn lực:** `1 (VM)` → **`VBAT_SW`** (`7.4V` sau công tắc).  <br>- **Tầng nguồn logic:** `2 (VCC)` → **`+3V3`**; cả 3 chân `3, 8, 16 (GND)` → **`GND`**.  <br>- **7 chân nhận lệnh từ STM32:** `AIN1/AIN2` & `BIN1/BIN2` (chọn chiều tiến/lùi/phanh), `PWMA/PWMB` (chân ga chỉnh tốc độ), `STBY` (bật/ngủ chip cầu H).  <br>- **4 chân công suất ra motor:** `4 (AO1), 5 (AO2)` ra Motor Trái; `7 (BO1), 6 (BO2)` ra Motor Phải.|**Tách tuyệt đối 2 tầng điện áp:**  <br>- `VM` **bắt buộc** nối `VBAT_SW` (`7.4V` sau công tắc), tuyệt đối không lấy từ `+5V`/`+3V3` của STM32.  <br>- `VCC` nối **`+3V3`** (khớp mức logic STM32).  <br>- Phải nối đủ **cả 3 chân `GND`** (`3, 8, 16`).|
|**Tụ lọc nguồn lực `VM`** (`C3 = 330uF` + `C4 = 100nF`)|`Device:C_Polarized` (`330uF`) + `Device:C` (`100nF`)|Đặt song song giữa **`VBAT_SW`** và **`GND`** ngay sát chân `1 (VM)` của `TB6612FNG`.|Cấp dòng xung đột ngột khi 2 motor đề-pa/đảo chiều và triệt nhiễu chổi than dội ngược về mạch Buck & STM32. _(Nhớ chiều tụ hóa `C3`: `+` lên `VBAT_SW`, `-` xuống `GND`!)_|
|**2× Motor N20 Encoder (6P thực tế đã đo)**|**`Micromouse_Modules:Motor_N20_Encoder_UET`** _(chọn đúng bản có đuôi `_UET`!)_|6 dây chuẩn thực tế:  <br>- `1 (M1)`, `6 (M2)`: 2 dây lực vào motor.  <br>- `2 (GND)`, `5 (VCC_3V3)`: nguồn `3.3V` nuôi mắt từ Hall.  <br>- `3 (C1_ENC_A)`, `4 (C2_ENC_B)`: 2 kênh xung lệch pha 90° đo quãng đường & chiều quay.|**Cắm đúng 2 cặp chân Timer phần cứng STM32:**  <br>- Motor Trái → **`PA0, PA1`** (**`TIM2`**)  <br>- Motor Phải → **`PA6, PA7`** (**`TIM3`**)  <br>Nhờ dùng đúng 2 Timer phần cứng này, STM32 tự đếm xung ngầm siêu nhanh không bao giờ bị hụt xung!|

> **Cảnh báo chọn đúng Symbol Motor:** Trong thư viện có 2 bản `Motor_N20_Encoder` (bản cũ) và **`Motor_N20_Encoder_UET`** (bản mới đã cập nhật đúng thứ tự chân đo thực tế: `2 = GND`, `5 = VCC_3V3`). Bạn **bắt buộc chọn `Motor_N20_Encoder_UET`** nhé!

---

### **3. Điều gì xảy ra nếu mắc sai ở Chặng 6?**

- **Nối `VM` của `TB6612FNG` vào `+5V` (đầu ra Buck) thay vì `VBAT_SW` (`7.4V`):** Motor chạy yếu hơn, đồng thời mỗi lúc kẹt bánh/đề-pa sẽ kéo sập luôn đường `5V` làm STM32 reset liên tục!
- **Quên nối `STBY` (để hở hoặc nối `GND`):** Chip `TB6612FNG` ngủ im re — dù code xuất PWM 100% bánh xe vẫn đứng bất động.
- **Đảo nhầm chân `2 (GND)` và `5 (VCC_3V3)` trên jack 6P motor:** Cháy cảm biến Hall ở đuôi động cơ N20 ngay khi cấp điện.

---

### **4. Thực hành: Tự vẽ Chặng 6 trên `test2.kicad_sch` (mất ~6 phút)**

### Bước 1: Gắn nốt **11 nhãn** lên `U1 (STM32F103C8T6_BluePill)` & chấm `X` cho 2 chân dư cuối cùng

**Nhóm 4 chân Encoder (cạnh trái `U1`):** 

| Chân `U1` | Tên chân | Gắn nhãn Net Label (`L`) | Ghi chú                      |
| --------- | -------- | ------------------------ | ---------------------------- |
| **`5`**   | `PA0`    | **`ENCODER_L_A`**        | Encoder Trái kênh A (`TIM2`) |
| **`6`**   | `PA1`    | **`ENCODER_L_B`**        | Encoder Trái kênh B (`TIM2`) |
| **`11`**  | `PA6`    | **`ENCODER_R_A`**        | Encoder Phải kênh A (`TIM3`) |
| **`12`**  | `PA7`    | **`ENCODER_R_B`**        | Encoder Phải kênh B (`TIM3`) |

**Nhóm 7 chân điều khiển `TB6612FNG` (cạnh phải `U1`):**

|Chân `U1`|Tên chân|Gắn nhãn Net Label (`L`)|Ghi chú|
|---|---|---|---|
|**`36`**|`PB8`|**`PWMA`**|Tốc độ Motor Trái (`TIM4_CH3`)|
|**`37`**|`PB9`|**`PWMB`**|Tốc độ Motor Phải (`TIM4_CH4`)|
|**`21`**|`PB12`|**`AIN1`**|Chiều quay Trái 1|
|**`22`**|`PB13`|**`AIN2`**|Chiều quay Trái 2|
|**`23`**|`PB14`|**`BIN1`**|Chiều quay Phải 1|
|**`24`**|`PB15`|**`BIN2`**|Chiều quay Phải 2|
|**`33`**|`PB5`|**`STBY`**|Bật/tắt mạch cầu H|

**2 chân còn dư duy nhất trên `U1`:** Chấm dấu **`X`** (phím **`Q`**) vào chân **`7 (PA2)`** và **`16 (PB11)`** _(để toàn bộ 40/40 chân của `U1` không còn chân nào bị bỏ ngỏ!)_.

---

#### Bước 2: Đặt và nối **`TB6612FNG_Module`** + 2 tụ lọc `VM`

1. Bấm **`A`** → vào **`Micromouse_Modules`** → chọn **`TB6612FNG_Module`**.
2. Nối nguồn & tụ lọc cạnh chân `1 (VM)`:
    - **`1 (VM)`** → gắn nhãn **`VBAT_SW`** _(nối thông sang sau công tắc `MTS-102` ở Chặng 3!)_
    - Mắc song song **1 tụ hóa `Device:C_Polarized` (`330uF`)** _(chân `+` vào `VBAT_SW`, chân `-` vào `GND`)_ và **1 tụ gốm `Device:C` (`100nF`)** _(giữa `VBAT_SW` và `GND`)_ ngay cạnh chân `VM`.
    - **`2 (VCC)`** → **`+3V3`** (phím `P`)
    - **`3 (GND)`**, **`8 (GND)`**, **`16 (GND)`** → **`GND`** (phím `P`)
3. Nối **7 chân điều khiển** (gắn đúng 7 nhãn ở Bước 1):
    - `9 (PWMA)` → **`PWMA`** | `10 (AIN2)` → **`AIN2`** | `11 (AIN1)` → **`AIN1`** | `12 (STBY)` → **`STBY`**
    - `13 (BIN1)` → **`BIN1`** | `14 (BIN2)` → **`BIN2`** | `15 (PWMB)` → **`PWMB`**
4. Nối **4 chân đầu ra động cơ** (chú ý thứ tự `BO2` ở chân 6 và `BO1` ở chân 7!):
    - **`4 (AO1)`** → nhãn **`M_L1`**
    - **`5 (AO2)`** → nhãn **`M_L2`**
    - **`7 (BO1)`** → nhãn **`M_R1`**
    - **`6 (BO2)`** → nhãn **`M_R2`**

---

#### Bước 3: Đặt và nối **2 Động cơ `Motor_N20_Encoder_UET`**

1. Bấm **`A`** → vào **`Micromouse_Modules`** → chọn **`Motor_N20_Encoder_UET`** → đặt **2 cái** cạnh `TB6612FNG` (có thể đổi tên hiển thị thành `Motor_Left` và `Motor_Right` cho dễ phân biệt).
2. Nối đủ 6 chân cho từng motor:

|Chân `Motor_N20_Encoder_UET`|Motor Trái (`M1`)|Motor Phải (`M3`)|
|---|---|---|
|**`1 (M1)`**|Nhãn **`M_L1`**|Nhãn **`M_R1`**|
|**`2 (GND)`**|**`GND`** (phím `P`)|**`GND`** (phím `P`)|
|**`3 (C1_ENC_A)`**|Nhãn **`ENCODER_L_A`**|Nhãn **`ENCODER_R_A`**|
|**`4 (C2_ENC_B)`**|Nhãn **`ENCODER_L_B`**|Nhãn **`ENCODER_R_B`**|
|**`5 (VCC_3V3)`**|**`+3V3`** (phím `P`)|**`+3V3`** (phím `P`)|
|**`6 (M2)`**|Nhãn **`M_L2`**|Nhãn **`M_R2`**|

---

#### Bước 4: Gắn **`PWR_FLAG`** để chuẩn bị chốt ERC sạch sẽ!

- Bấm phím **`P`** → gõ **`PWR_FLAG`** → đặt **2 cái**:
    - 1 cái nối chạm vào đường dây **`+5V`** (ví dụ ở đầu ra Buck `U3`).
    - 1 cái nối chạm vào đường dây **`GND`**. _(Công dụng: báo cho trình kiểm tra tự động ERC của KiCad biết lưới `+5V` và `GND` có nguồn pin thật cấp điện từ bên ngoài!)_
- Bấm **`Ctrl + S`** để lưu toàn bộ kiệt tác!

---

### **Điều kiện hoàn thành toàn bộ Lộ trình 6 Chặng**

Lưu xong (`Ctrl + S`), bạn nhắn **`"check"`** — mình sẽ kiểm tra chéo **từng chân một của toàn bộ 40 chân STM32 + tất cả 6 khối mạch** và hướng dẫn bạn chốt **ERC = 0 lỗi** để hoàn tất trọn vẹn Sơ đồ nguyên lý xe Micromouse STM32 Half-Size!

![](zAnh/file-20261203083538275.png)
VBAT_SW nối thẳng với đầu ra SW3 của pin lipo 2S, đầu ra 7.4V đảm bảo cung cấp đủ điện cho TB6612FNG, trên đó mắc song song tụ hóa 330uF và tụ gốm 100nF
- **`C3 (330µF)` (tụ hóa, có phân cực `+ / -`)**: Mắc song song giữa `VBAT_SW` và `GND` ngay sát `VM`. Đóng vai trò **"bình dự trữ điện"** xả bù tức thì khi 2 motor đề-pa kéo dòng đột ngột. _(Cực `+` lên `VBAT_SW`, cực `-` xuống `GND`.)_
- **`C4 (100nF)` (tụ gốm, không phân cực)**: Mắc song song cạnh `C3`. Lọc các **gai nhiễu tần số cao** do chổi than motor và xung PWM tạo ra, không cho nhiễu dội ngược về mạch Buck và STM32.
![](zAnh/file-20261203085118471.png)
Đầu `+3V3` nối với đầu ra `+3V3` của STM32 để cấp nguồn logic, còn `STBY` nối từ chân `33 (PB5)` của STM32 để bật/ngủ mạch cầu H.

2 động cơ `Motor_N20_Encoder_UET` (`M1` Trái và `M3` Phải) nối dây lực `M_L1/M_L2`, `M_R1/M_R2` và 4 dây Hall Encoder `ENCODER_L/R_A/B`:
![](zAnh/motors_n20_test2.png)

2 cờ `PWR_FLAG` gắn vào `+5V` và `GND` để KiCad xác nhận nguồn cấp ngoài (chốt ERC = 0 lỗi, 0 cảnh báo):
![](zAnh/pwr_flag_test2.png)

