# ArduPilot ChibiOS Firmware Guide for Custom Flight Controller

## 1. Scope dan Tujuan Dokumen

Dokumen ini mendefinisikan standar internal untuk pengembangan, modifikasi, dan pemeliharaan firmware ArduPilot berbasis ChibiOS pada custom flight controller tim riset. Fokus utama adalah pemahaman arsitektur firmware, alur boot, konfigurasi board, serta integrasi sensor dan peripheral sesuai schematic aktual. Dokumen ini bukan panduan penggunaan ArduPilot secara umum dan tidak mencakup tuning flight control.

## 2. Arsitektur ArduPilot dan Peran ChibiOS

ArduPilot menggunakan ChibiOS sebagai RTOS dan HAL utama untuk target STM32. ChibiOS menyediakan:

- Hardware Abstraction Layer (HAL) untuk GPIO, SPI, I2C, UART, CAN, ADC, PWM
- Kernel RTOS (scheduler, thread, mutex, semaphore)
- Startup code dan linker script dasar

ArduPilot membangun lapisan di atas ChibiOS melalui AP_HAL_ChibiOS. Semua akses hardware harus melalui AP_HAL, bukan langsung ke API ChibiOS, kecuali pada kode board support level. Loop utama flight stack berjalan sebagai task dengan prioritas tinggi yang dijadwalkan oleh ChibiOS.

## 3. Struktur Repository ArduPilot

Struktur direktori utama yang relevan untuk firmware custom board:

- `ArduCopter/`, `ArduPlane/`, `ArduRover/`: aplikasi flight stack
- `libraries/AP_HAL/`: antarmuka HAL umum
- `libraries/AP_HAL_ChibiOS/`: implementasi HAL berbasis ChibiOS
- `libraries/AP_BoardConfig/`: konfigurasi board runtime
- `libraries/AP_InertialSensor/`: driver IMU
- `libraries/AP_Baro/`: driver barometer
- `Tools/`: utilitas build, script waf
- `Tools/ardupilotwaf/`: konfigurasi build system
- `libraries/AP_HAL_ChibiOS/hwdef/`: definisi board (hwdef.dat)

Custom board harus memiliki direktori sendiri di `libraries/AP_HAL_ChibiOS/hwdef/`.

## 4. Boot Flow Firmware pada Flight Controller

Alur boot firmware STM32 dengan ArduPilot:

1. ROM bootloader STM32 mengeksekusi reset vector
2. Jika BOOT0 low, lompat ke flash internal
3. ArduPilot bootloader (opsional, jika digunakan) menginisialisasi clock minimal dan USB/UART
4. Aplikasi utama ArduPilot dimuat
5. Startup ChibiOS:
   - Setup stack dan heap
   - Inisialisasi system clock
   - Init HAL
6. AP_HAL_ChibiOS melakukan init board:
   - GPIO
   - Clock peripheral
   - DMA
7. Sensor dan peripheral diinisialisasi
8. Scheduler ArduPilot mulai menjalankan task flight stack

Kesalahan pada clock, flash wait state, atau pin SWD akan menyebabkan board tidak bisa diprogram ulang.

## 5. Setup Build Environment

Lingkungan build yang direkomendasikan:

- OS: Linux (Ubuntu 22.04/24.04)
- Compiler: arm-none-eabi-gcc (versi sesuai rekomendasi ArduPilot)
- Python 3.x
- Package tambahan: git, make, g++, pkg-config

Setup toolchain dilakukan melalui script resmi ArduPilot:

```bash
Tools/environment_install/install-prereqs-ubuntu.sh -y
```

Pastikan `arm-none-eabi-gcc --version` sesuai dengan yang diuji oleh ArduPilot untuk menghindari masalah link atau optimasi.

## 6. Clone Repository dan Target Board

Clone repository ArduPilot:

```bash
git clone https://github.com/ArduPilot/ardupilot.git
cd ardupilot
git submodule update --init --recursive
```

Buat direktori board custom:

```bash
mkdir libraries/AP_HAL_ChibiOS/hwdef/FC_CUSTOM_V1
```

Nama direktori board akan digunakan sebagai identifier build target.

## 7. Membaca Schematic untuk Firmware Development

Schematic digunakan untuk:

- Menentukan pin MCU ke peripheral eksternal
- Menentukan bus (SPI/I2C/UART/CAN)
- Menentukan supply domain sensor (3V3, 5V)
- Menentukan interrupt line (EXTI)

Firmware engineer harus menandai:

- SPI instance dan chip select IMU
- I2C bus untuk barometer dan magnetometer
- UART untuk GPS, telemetry, debug
- Timer dan channel untuk PWM output
- Pin safety switch, LED, buzzer

Semua informasi ini diterjemahkan langsung ke `hwdef.dat`.

## 8. Board Configuration (hwdef.dat)

File `hwdef.dat` mendefinisikan:

- MCU type dan package
- Clock source dan frekuensi
- Mapping pin ke fungsi
- Peripheral yang diaktifkan
- Flash layout

Perubahan `hwdef.dat` mempengaruhi code generation ChibiOS dan linker script. Kesalahan definisi dapat menyebabkan firmware tidak boot.

## 9. Pin Mapping dan Peripheral Configuration

Pin mapping mengikuti format:

```text
PA5 SPI1_SCK
PB4 SPI1_MISO
PB5 SPI1_MOSI
```

Peripheral diaktifkan secara eksplisit:

```text
SPI1
I2C1
USART2
```

Timer PWM didefinisikan dengan mapping channel ke output motor atau servo. DMA harus diperhatikan untuk SPI berkecepatan tinggi.

## 10. Sensor Integration

Integrasi sensor dilakukan melalui:

- Definisi bus dan CS di `hwdef.dat`
- Aktivasi driver di build
- Parameter runtime (INS_*, BARO_*)

IMU utama harus memiliki jalur SPI dedikasi dan interrupt data ready. Barometer biasanya I2C atau SPI dengan prioritas lebih rendah.

## 11. Build dan Compile Firmware

Build menggunakan waf:

```bash
./waf configure --board FC_CUSTOM_V1
./waf copter
```

Output firmware berada di:

```text
build/FC_CUSTOM_V1/bin/
```

File `.elf` digunakan untuk debugging, `.apj` atau `.bin` untuk upload.

## 12. Upload Firmware ke MCU

Metode upload:

- USB DFU
- UART bootloader
- SWD (ST-Link)

Contoh upload via USB DFU:

```bash
./Tools/scripts/uploader.py build/FC_CUSTOM_V1/bin/arducopter.apj
```

Untuk board baru, SWD wajib tersedia untuk recovery.

## 13. Examples

### 13.1 Contoh hwdef.dat

```text
MCU STM32F765xx
BOARD FC_CUSTOM_V1
OSCILLATOR_HZ 8000000
FLASH_SIZE_KB 2048

PA5 SPI1_SCK
PB4 SPI1_MISO
PB5 SPI1_MOSI
PC4 SPI1_CS

PB6 I2C1_SCL
PB7 I2C1_SDA

PA2 USART2_TX
PA3 USART2_RX

SPI1
I2C1
USART2
```

### 13.2 Contoh SPI IMU Configuration

```text
# IMU over SPI1
SPIDEV imu SPI1 DEVID1 PC4 MODE3 8*MHZ
```

### 13.3 Contoh Barometer Configuration

```text
# Barometer over I2C1
I2CDEV baro I2C1
```

### 13.4 Contoh Command Build dan Upload

```bash
./waf configure --board FC_CUSTOM_V1
./waf copter
./Tools/scripts/uploader.py build/FC_CUSTOM_V1/bin/arducopter.apj
```
