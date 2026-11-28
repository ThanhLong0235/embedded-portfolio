# Bùi Thanh Long — Embedded Hardware & Firmware R&D Engineer

[![Live Portfolio Website](https://img.shields.io/badge/Live_Portfolio-thanhlong0235.github.io%2Fembedded--portfolio-10b981?style=for-the-badge)](https://thanhlong0235.github.io/embedded-portfolio/)
[![Email](https://img.shields.io/badge/Email-buithanhlong0235%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:buithanhlong0235@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ThanhLong0235-181717?style=for-the-badge&logo=github)](https://github.com/ThanhLong0235)

> **Website Portfolio:** **[https://thanhlong0235.github.io/embedded-portfolio/](https://thanhlong0235.github.io/embedded-portfolio/)**

---

## Giới Thiệu | Summary

- **Tiếng Việt:** Kỹ sư R&D Phần cứng & Firmware Nhúng (**3 năm chính thức + 1 năm thực tập**), trực tiếp phát triển **30+ dự án & mẫu bo mạch thương mại – công nghiệp**. Làm chủ trọn quy trình từ thiết kế Schematic, Layout PCB 2 lớp đến lập trình Firmware **Bare-metal / FreeRTOS**, đo kiểm tải và bàn giao hồ sơ SMT hàng loạt.
- **English:** Full-cycle Embedded Hardware & Firmware R&D Engineer (**3 yrs full-time + 1 yr internship**) with hands-on delivery across **30+ commercial & industrial projects** — owning schematic capture, 2-layer EMC-hardened PCB layout, deterministic **Bare-metal / FreeRTOS** firmware, bench validation, and mass-production SMT release.

---

## Năng Lực Cốt Lõi | Core Capabilities

| Chuyên môn / Domain | Kỹ năng thực chiến / Key Capabilities |
| :--- | :--- |
| **Analog Front-End, Differential Sensing & Audio** | Đo cầu vi sai / loadcell & `RTD` bằng `Sigma-Delta ADC` 16/24-bit tích hợp `PGA`; cảm biến công nghiệp `4–20mA / 0–10V` & dòng/áp cách ly; `Op-Amp` lọc/khuếch đại tín hiệu, low-side shunt amp, tách xung `BEMF`, `RF LNA`; âm thanh `I2S DAC`, `Class-D / Class-AB` speaker amps, pre-amp & phát giọng nói/MP3/đa âm. |
| **Power Electronics, Motor Drives & Dimmers** | Nguồn `AC-DC` & `DC-DC` buck/boost cách ly/không cách ly, `LDO`; quản lý sạc xả solar & pin; bảo vệ ngược cực/inrush `MOSFET`, `TVS/ESD/PTC/EMI`/cách ly quang; điều khiển `DC PWM` cầu H `MOSFET`, `BLDC / FOC` 3 pha, `IGBT / Thyristor`, dimmer cắt pha AC điểm không `TRIAC / Thyristor` đa kênh & `SSR`; bo mạch máy pha cà phê 1–3 Group, máy sấy & điều nhiệt công nghiệp, máy điện phân (electrolyzers) & ô tô `12V/24V`. |
| **Embedded Buses & Industrial Fieldbus** | `I2C` (gồm I2C cách ly & DMA), `SPI / SPI-DMA`, `UART` (DMA idle-line, CRC/ACK-NACK), `1-Wire`; `RS-485 Modbus RTU` cách ly (Master/Slave), `CAN Bus`, ngõ vào/ra `24V PLC DI/DO` cách ly quang; mạng `Ethernet` & `Modbus TCP`, `USB Device CDC`, `Type-C` & cầu `USB-UART` cách ly. |
| **IoT Wireless, Embedded WebServer & HMI** | `Wi-Fi`, `BLE`, `LoRa`, `Sub-GHz RF (433 MHz) / 2.4 GHz RF`, `RFID/UHF`, Gateway `4G LTE` (PPPoS/SMS) dự phòng đa kênh; `HTTP & AsyncWebServer` nhúng, `WebSockets`, `SPIFFS/LittleFS`, SoftAP provisioning, CSV/JSON API, `MQTT TLS (X.509)`, `OTA`; màn hình cảm ứng đồ thị sóng `HMI`, ma trận LED `HUB75` & LCD, ghi log `SD FatFs` & `USB CSV`. |
| **Firmware, RTOS & Control Algorithms** | `Bare-metal` & đa nhiệm `FreeRTOS` trên `STM32`, `ESP32/ESP8266`, `WCH RISC-V`, `Nuvoton 8051`, `STM8`, `PIC`, `AVR`; thu thập `ADC+DMA`, `PWM` lệch pha & bù đồng bộ, Input Capture, điều khiển vòng kín `PID`, phản hồi Hall/Encoder/Flowmeter, FSM công nghiệp/robot; watchdog, Flash/EEPROM kèm `CRC`, Bootloader tùy biến & xác thực `XTEA`. |
| **Schematic, 2-Layer PCB, EMC & SMT DFM** | Schematic phân cấp & mô hình 3D xếp tầng (`Altium Designer`, `KiCad`), Layout PCB 2 lớp; phân vùng mass, khe hở cao áp `220VAC`, đi dây vi sai & trở kháng (`USB`, `Ethernet`, `RF`), thermal via stitching, cách ly điện; DRC không lỗi & hồ sơ SMT (`BOM`, `Gerber`, `Pick & Place`, `NC Drill` tròn/rãnh, panel `V-cut / mouse-bite`). |

---

## Công Nghệ | Tech Stack

- **MCUs & SoCs:** `STM32` (`G4 / F4 / F1 / L0 / G0`), `ESP32 / ESP32-S3 / C3 / C5 / ESP8266`, `WCH RISC-V`, `Nuvoton 8051`, `STM8S / STM8L`, `AVR / PIC`
- **Firmware, RTOS & Control:** `Embedded C (C99/C11)`, `C++`, `FreeRTOS`, `Bare-metal`, `STM32 HAL / LL`, `ESP-IDF / PlatformIO`, `ADC + DMA`, `PID & Phase-Shifted PWM`, `Bootloader / OTA`
- **Analog, Power & Audio:** `Differential AFE & PGA ADC`, `Op-Amp & RF LNA`, `4–20mA / 0–10V / RTD`, `I2S DAC & Class-D/AB Audio`, `DC PWM / H-Bridge / BLDC`, `AC Phase-Cut Dimmer (TRIAC/Thyristor)`, `IGBT / SSR / Isolated DC-DC`, `Solar & Battery Charging`, `TVS / ESD / Opto Isolation`
- **Buses & Industrial Fieldbus:** `I2C / Isolated I2C`, `SPI-DMA / UART / 1-Wire`, `RS-485 Modbus RTU`, `CAN Bus`, `Ethernet / Modbus TCP`, `USB CDC / Type-C`, `24V PLC DI/DO`
- **IoT Wireless, WebServer & HMI:** `Wi-Fi / BLE / LoRa / Sub-GHz RF`, `4G LTE (PPPoS/SMS) / RFID-UHF`, `Embedded WebServer / WebSocket`, `MQTT TLS (X.509) / HTTP`, `SPIFFS / LittleFS / SoftAP`, `Touch HMI / HUB75 / SD FatFs`
- **EDA, Toolchains & Lab Bring-up:** `Altium Designer (2L & Panel)`, `KiCad`, `STM32CubeIDE / Keil MDK-ARM / IAR`, `Proteus`, `SWD / SWIM / ICSP Debug`, `Oscilloscope & Logic Analyzer`, `Python Tooling`, `Git`

---

## Hình Ảnh Tiêu Biểu | Visual Highlights

> **[Xem thêm tại đây](https://thanhlong0235.github.io/embedded-portfolio/)**

| Từ Thiết Kế 3D Altium Đến Mạch Thật |
| :---: |
| <img src="assets/media/cad-to-hardware-bringup.jpg" width="460" alt="CAD to Hardware Bring-Up" /> |

---

## Tinh Thần Học Hỏi & Phát Triển | Continuous Learning & Growth

- **Tiếng Việt:** Không dừng lại ở những giải pháp quen thuộc, tôi luôn chủ động tìm hiểu kiến trúc phần cứng – firmware mới, đào sâu tối ưu độ ổn định và liên tục thử sức với các dự án R&D mới đa dạng lĩnh vực để nâng cao năng lực kỹ thuật mỗi ngày.
- **English:** Never settling for familiar solutions, I actively study emerging hardware/firmware architectures, refine system reliability, and continuously take on new R&D projects across diverse domains to sharpen my engineering craft.

---

## Liên Hệ | Contact

- **Email:** [buithanhlong0235@gmail.com](mailto:buithanhlong0235@gmail.com)
- **Web:** [thanhlong0235.github.io/embedded-portfolio](https://thanhlong0235.github.io/embedded-portfolio/)
- **GitHub:** [@ThanhLong0235](https://github.com/ThanhLong0235)
