# STM32F407VET6 Education Kit — Rev 1.0

![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?style=flat-square&logo=kicad)
![MCU](https://img.shields.io/badge/MCU-STM32F407VET6-03234B?style=flat-square&logo=stmicroelectronics)
![PCB](https://img.shields.io/badge/PCB-4%20Layers%20%7C%2096%C3%9772mm-2E7D32?style=flat-square)
![Lab](https://img.shields.io/badge/Lab-HCMUT%20MLIoT%20Lab-2E7D32?style=flat-square)

> **Bo mạch phát triển & thực hành hệ thống nhúng tích hợp đa ngoại vi công nghiệp** — được thiết kế trên nền tảng **STM32F407VET6 (ARM Cortex-M4F)** với cấu trúc **PCB 4 lớp (96 × 72 mm)**, tích hợp sẵn mạch nạp/gỡ lỗi Onboard Debugger, Ethernet 10/100 Mbps, Dual CAN Bus, ADC chính xác 24-bit, MicroSD SDIO 4-bit, màn hình OLED và các cảm biến môi trường.

<p align="center">
  <img src="docs/images/pcb_3d_iso.png" alt="STM32F407VET6 Education Kit 3D Isometric View" width="85%">
</p>

---

## 1. Hình ảnh 3D Bo mạch PCB

| Mặt trên (Top View) | Mặt dưới (Bottom View) |
| :---: | :---: |
| ![Mặt trên PCB](docs/images/pcb_3d_top.png) | ![Mặt dưới PCB](docs/images/pcb_3d_bottom.png) |
| *Phân vùng chức năng: Nguồn, Debugger, MCU, Ethernet, Dual CAN, ADC 24-bit, OLED & Cảm biến* | *Đường mạch tín hiệu, via stitching, thạch anh 25 MHz, MOSFET Buzzer & Logo MLIOT LAB* |

---

## 2. Kiến trúc hệ thống (System Architecture)

![Kiến trúc hệ thống](sys_arch.png)

---

## 3. Chi tiết các khối chức năng & Ngoại vi

### 3.1. Vi điều khiển trung tâm (Core MCU)
- **Vi điều khiển:** `STM32F407VET6` (ARM Cortex-M4F tích hợp FPU & DSP, xung nhịp tối đa 168 MHz, 512 KB Flash, 192 KB SRAM, vỏ `LQFP-100`).
- **Hệ thống xung nhịp:**
  - Thạch anh chính **HSE 8 MHz** (`Y1`) cho hệ thống PLL 168 MHz.
  - Thạch anh thời gian thực **LSE 32.768 kHz** (`Y2`) dạng SMD 3215 cho bộ RTC nội.
- **Lọc nguồn & Khởi động:**
  - Đường nguồn Analog `+3V3_A` (VDDA) được tách lọc riêng qua **Ferrite Bead `FB1` (600 Ω @ 100 MHz)** nhằm giảm nhiễu số lên bộ ADC/DAC nội.
  - Công tắc gạt DIP `SW1` chọn chế độ `BOOT0` thuận tiện cho việc nạp bootloader/DFU.
  - Tụ decoupling `100 nF` & tụ `2.2 µF` (VCAP) bố trí sát từng cặp chân nguồn của MCU.

### 3.2. Hệ thống nguồn đa cấp & Chuyển mạch tự động
Bo mạch hỗ trợ **cấp nguồn linh hoạt** từ cả cổng **USB Type-C (5V)** lẫn **Jack nguồn ngoài DC 12V (`J3`)**:
- **Bảo vệ đầu vào 12V:** Cầu chì tự phục hồi `F1` (Polyfuse 1812) chống quá dòng + mạch chống ngược cực tổn hao thấp sử dụng P-MOSFET `Q1` (`AO3401A`) kết hợp Diode Zener `D1` (8.2 V) bảo vệ điện áp cực Gate.
- **Hạ áp 12V → 5V:** IC Buck đồng bộ `U6` (`AP63205WU`, dòng tải 2A) đi kèm cuộn cảm công suất Coilcraft `XAL6030` (`L1` = 4.7 µH) tạo nguồn `+5V_EXT`.
- **Tự động chuyển nguồn (Power MUX):** IC `U5` (`TPS2116DRL`) tự động ưu tiên và chuyển mạch mượt mà giữa nguồn ngoài `+5V_EXT` và nguồn USB `+5V_DBG_USB` sang đường `+5V_SYS`, tránh hiện tượng xung đột nguồn khi cắm đồng thời USB và Adapter.
- **Hạ áp 5V → 3.3V:** IC Buck đồng bộ `U7` (`AP63203WU`, dòng tải 2A) cùng cuộn cảm `L2` (3.9 µH) cấp nguồn `+3V3` hiệu suất cao, ít tỏa nhiệt cho toàn bộ bo mạch.

### 3.3. Mạch nạp & Gỡ lỗi tích hợp (Onboard Debugger)
- Tích hợp sẵn vi điều khiển `U4` (`STM32F103C8T6`, thạch anh 8 MHz `Y3`, LDO độc lập `U2` `AMS1117-3.3`) hoạt động như một mạch nạp **ST-Link / CMSIS-DAP** trực tiếp qua cổng **USB Type-C (`J1`)**.
- Bảo vệ cổng USB với IC chống tĩnh điện ESD `U3` (`USBLC6-2SC6`), cầu chì tự phục hồi `F_DBG_USB1` (`Ihold ≈ 500 mA`) và điện trở định cấu hình `CC1/CC2` (`5.1 kΩ`).
- Hỗ trợ header `J2` (5-pin) để nạp/cập nhật firmware cho mạch nạp, cùng cụm **3 Jumper cách ly (`JP1`, `JP2`, `JP3`)** cho `SWDIO`, `SWCLK`, `NRST` giúp người dùng dễ dàng tách mạch nạp ngoài hoặc sử dụng mạch nạp onboard cho board khác.

### 3.4. Kết nối Ethernet 10/100 Mbps (RMII)
- Sử dụng IC thu phát lớp vật lý (PHY) **`LAN8720A`** (`U15`, vỏ `VQFN-24` có pad tản nhiệt nối thermal vias xuống mặt phẳng GND) giao tiếp với STM32F407 qua chuẩn **RMII** (giảm số chân I/O so với MII).
- Cổng RJ45 công nghiệp **Würth Elektronik `WE-RJ45 7499410213`** (`T1`) tích hợp sẵn biến áp cách ly (Magnetics) và đèn LED trạng thái Link/Activity.
- Thạch anh **25 MHz** (`Y5`), điện trở chuẩn `RBIAS` chính xác **12.1 kΩ 1%** và bộ điện trở phối hợp trở kháng **49.9 Ω 1%**, kèm tách biệt đất vỏ (`CHASSIS_GND`).

### 3.5. Truyền thông công nghiệp Dual CAN Bus
Bo mạch cung cấp **2 kênh CAN độc lập**, rất phù hợp để thực hành mạng truyền thông ô tô/công nghiệp hoặc test loopback giữa 2 node ngay trên cùng 1 board:
- **Kênh CAN1 (Tích hợp sẵn trên MCU):** Transceiver `U11` (`SN65HVD230`) + diode bảo vệ ESD chuyên dụng cho bus CAN `D6` (`PESD2CAN`) + header `J7` (`CAN_H`, `CAN_L`, `GND`).
- **Kênh CAN2 (Mở rộng qua SPI2):** IC điều khiển CAN độc lập `U12` (`MCP2515` + thạch anh 16 MHz `Y4`) + Transceiver `U13` (`SN65HVD230`) + ESD `D7` (`PESD2CAN`) + header `J8`.
- **Cấu hình phần cứng linh hoạt:** Tích hợp jumper đóng/ngắt **điện trở đầu cuối 120 Ω** (`JP4`, `JP6`) và jumper chọn chế độ **High-Speed / Standby (`RS`)** (`JP5`, `JP7`) cho cả 2 kênh.

### 3.6. Bộ chuyển đổi ADC chính xác 24-bit (Precision ADC)
- Sử dụng IC **`TI ADS1220`** (`U14`, TSSOP-16) — bộ ADC Delta-Sigma 24-bit độ nhiễu thấp, tích hợp PGA và nguồn tham chiếu nội, giao tiếp qua bus `SPI2` (kèm tín hiệu ngắt `ADC_EXT_DRDY_N`).
- Nguồn analog `ADC_AVDD` được lọc riêng qua Ferrite Bead `FB2`.
- Đưa ra header `J14` (6-pin) với **4 kênh đầu vào `AIN0`–`AIN3`** (hỗ trợ cấu hình 4 kênh đơn cực hoặc 2 kênh vi sai) có sẵn mạch lọc RC chống nhiễu đầu vào — lý tưởng để đo loadcell, thermocouple, cảm biến cầu Wheatstone hoặc tín hiệu mV.

### 3.7. Lưu trữ thẻ nhớ MicroSD (SDIO 4-bit)
- Khe cắm thẻ MicroSD đẩy-nhả **Hirose `DM3AT-SF-PEJM5`** (`J6`) kết nối trực tiếp vào bộ ngoại vi **SDIO 4-bit** (`D0`–`D3`, `CK`, `CMD`) của STM32F407VET6 kèm điện trở kéo lên chuẩn, cho phép đọc/ghi dữ liệu tốc độ cao (FATFS / Data Logger).

### 3.8. Hiển thị OLED & Cảm biến tích hợp
- **Màn hình OLED 0.96"** (`U10` — `DM-OLED096-636`) gắn trực tiếp trên board qua bus `I2C1`.
- **Cảm biến ánh sáng số** (`U8` — Broadcom `APDS-9306-065`, vỏ DFN-6 siêu nhỏ) giao tiếp `I2C1`.
- **Cảm biến nhiệt độ & độ ẩm** (`U9` — `DHT11`) giao tiếp 1-Wire (`DHT_DATA`).

### 3.9. I/O cơ bản & Header mở rộng Analog / Timer (`J16`)
- **Tương tác người dùng:** 4 LED chỉ thị (`D2`–`D5`), 3 nút nhấn người dùng (`SW3`–`SW5`), 1 nút Reset (`SW2`) và còi **Buzzer** (`BZ1`) được kích bằng xung PWM (`TIM3_BUZZER`) qua **N-MOSFET công suất `Q2` (`BUK9832-55A`)**.
- **Header mở rộng 2×12 (`J16`):** Gom toàn bộ các ngoại vi thực hành điều khiển vào một thanh cắm duy nhất có in ký hiệu rõ ràng trên lớp Silkscreen:
  - Giao tiếp: `I2C1`, `USART1`
  - Timer & Điều khiển động cơ: **Quadrature Encoder** (`TIM4_ENC_A/B` có sẵn điện trở pull-up), **Input Capture** (`TIM2_CAPTURE`), **4 kênh PWM** (`TIM1_CH1`–`CH4` đi qua bộ lọc RC)
  - Tín hiệu tương tự: **3 kênh ADC nội** (`ADC_IN0/9/10`) và **2 kênh DAC 12-bit** (`DAC_OUT1/2`).

---

## 4. Kỹ thuật thiết kế PCB 

### 4.1. Thông số kỹ thuật bo mạch

| Thông số | Giá trị |
| :--- | :--- |
| **Phần mềm thiết kế** | KiCad 10.0 |
| **Kích thước bo mạch** | 96 × 72 mm |
| **Số lớp đồng** | 4 lớp (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) |
| **Vật liệu & Độ dày** | FR-4 (εr = 4.5), tổng độ dày **1.6 mm** |
| **Độ dày lớp đồng** | 1 oz (`0.035 mm`) trên cả 4 lớp |
| **Cấu trúc điện môi** | Prepreg `0.1 mm` / Core `1.24 mm` / Prepreg `0.1 mm` |
| **Mật độ thiết kế** | 180 linh kiện (footprints), 342 vias, 2.214 đoạn mạch |
| **Via tiêu chuẩn** | Tín hiệu: `0.6 / 0.3 mm` · Nguồn chính: `0.7 / 0.35 mm` |
| **Quy tắc khe hở tối thiểu** | Track ≥ `0.2 mm` · Clearance `0.2 mm` · Copper-to-Edge `0.5 mm` |

### 4.2. Cấu trúc phân lớp (4-Layer Stackup)

| Lớp | Vai trò chính |
| :--- | :--- |
| **L1 — `F.Cu` (Top)** | Bố trí linh kiện chính, đi dây tín hiệu tốc độ cao (RMII, SDIO, SPI, USB), phủ đồng GND kèm **7 vùng Keepout** chống nhiễu cho các khu vực nhạy cảm. |
| **L2 — `In1.Cu` (Inner 1)** | **Mặt phẳng tham chiếu GND liên tục (Solid GND Plane)** — đảm bảo đường hồi tiếp (return path) ngắn nhất và kiểm soát trở kháng cho các bus tốc độ cao ở lớp Top. |
| **L3 — `In2.Cu` (Inner 2)** | Phân phối các nhánh nguồn (`+3V3`, `+5V_SYS`, `+12V`) kết hợp phủ đồng GND bổ trợ. |
| **L4 — `B.Cu` (Bottom)** | Đi dây tín hiệu phụ, linh kiện mặt đáy (thạch anh `Y5`, MOSFET `Q2`, tụ lọc), phủ đồng GND và đồ họa silkscreen/logo **MLIOT LAB**. |

---

## 5. Bảng tra cứu ngoại vi

### 5.1. Bảng cấu hình Jumper & Công tắc

| Ký hiệu | Khối | Chức năng |
| :---: | :--- | :--- |
| **`SW1`** | Core MCU | Công tắc gạt chọn mức `BOOT0` (`+3V3` / `GND`). |
| **`SW2`** | Debugger / Reset | Nút nhấn Reset (`F103_NRST`). |
| **`SW3` – `SW5`** | Basic I/O | 3 nút nhấn người dùng (`GPIO_BTN1_N` – `BTN3_N`, tích cực mức thấp). |
| **`JP1` / `JP2` / `JP3`** | Onboard Debugger | Đóng để nối `SWDIO` / `SWCLK` / `NRST` từ mạch nạp tích hợp sang `STM32F407VET6`; mở để dùng mạch nạp ngoài. |
| **`JP4` / `JP6`** | Dual CAN | Đóng để bật **điện trở đầu cuối 120 Ω** cho bus `CAN1` (`JP4`) và `CAN2` (`JP6`). |
| **`JP5` / `JP7`** | Dual CAN | Jumper 3 chân chọn chế độ `RS` cho `SN65HVD230`: nối `1-2` (GND) cho chế độ **High-Speed**, nối `2-3` để MCU điều khiển Standby/Slope. |

### 5.2. Bảng các cổng & Header ngoại vi

| Ký hiệu | Loại kết nối | Tín hiệu chính |
| :---: | :--- | :--- |
| **`J1`** | USB Type-C 16-pin | Cấp nguồn 5V + giao tiếp USB Onboard Debugger |
| **`J2`** | Pin Header 1×5 | Cổng SWD nạp firmware cho `STM32F103C8T6` (`+3V3_DBG`, `SWDIO`, `SWCLK`, `NRST`, `GND`) |
| **`J3`** | DC Barrel Jack | Ngõ vào nguồn ngoài `12V DC` |
| **`J6`** | MicroSD Slot | Khe cắm thẻ nhớ giao tiếp `SDIO 4-bit` |
| **`J7` / `J8`** | Pin Header 1×3 | Ngõ ra bus `CAN1` / `CAN2` (`CAN_H`, `CAN_L`, `GND`) |
| **`J14`** | Pin Header 1×6 | Ngõ vào ADC 24-bit `ADS1220` (`AIN0`, `AIN1`, `GND`, `AIN2`, `AIN3`, `GND`) |
| **`J16`** | Pin Header 2×12 | Mở rộng tổng hợp: `+3V3`, `GND`, `I2C1`, `USART1`, `TIM4_ENC_A/B`, `TIM2_CAP`, `TIM1_PWM1..4`, `ADC1..3`, `DAC1..2` |
| **`T1`** | RJ45 (WE-7499410213) | Cổng mạng Ethernet 10/100 Mbps tích hợp Magnetics & LED |

---

## 6. Cấu trúc thư mục dự án

```text
STM32F407VET6_EducationKIT/
├── docs/
│   └── images/                              # Ảnh render 3D PCB cho tài liệu
├── STM32F407VET6_Minimum_System.kicad_pro   # File dự án KiCad 10 & cấu hình Netclass/DRC
├── STM32F407VET6_Minimum_System.kicad_pcb   # File thiết kế PCB 4 lớp
├── STM32F407VET6_Minimum_System.kicad_dru   # Quy tắc DRC tùy biến (Custom Design Rules)
├── STM32F407VET6_Minimum_System.csv         # Bảng danh mục linh kiện (BOM)
├── schematic/                               # Sơ đồ nguyên lý phân cấp (Hierarchical Schematics)
│   ├── STM32F407VET6_Minimum_System.kicad_sch
│   ├── power.kicad_sch
│   ├── onboard_debugger.kicad_sch
│   ├── ethernet.kicad_sch
│   ├── can_communication.kicad_sch
│   ├── precision_adc.kicad_sch
│   ├── storage_sdio.kicad_sch
│   ├── sensor.kicad_sch
│   ├── analog_timer.kicad_sch
│   └── basic_io.kicad_sch
└── imported_lib/                            # Thư viện Footprint, Symbol & mô hình 3D (.step) tùy chỉnh
```

---

## 7. Tác giả

- **Thiết kế phần cứng & PCB:** Nguyễn Huy Nhật
- **Đơn vị:** MLIOT LAB
- **Phiên bản phần cứng:** `REV 1.0`
