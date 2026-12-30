# BMP280 Drivers for Linux: Userspace and Kernel

Two drivers for the Bosch **BMP280** temperature and pressure sensor, both written from the datasheet with no vendor library:

| | Userspace driver | Kernel driver |
|---|---|---|
| Folder | `userspace_driver/` | `kernel_driver/` |
| Language | C, a normal Linux program | C, a loadable kernel module |
| How it reaches the sensor | `/dev/i2c-1` through the `i2c-dev` interface | The kernel's I2C subsystem, bound through the device tree |
| How you read values | Run the program, it prints them | Read files under `/sys/bus/iio/devices/` |
| Framework | None | Linux IIO (Industrial I/O) |

I wrote the userspace driver first to learn the sensor: identify the chip, read its factory calibration, configure it, and turn raw ADC values into real units with integer maths. I then moved the same logic into the kernel as an IIO driver, so the sensor appears as a standard Linux device instead of a program you have to run.

## Hardware

- A BMP280 breakout board
- A Raspberry Pi, with the sensor on I2C bus 1. The kernel driver's overlay targets the BCM2712 chip, which is the Raspberry Pi 5.

### Wiring (Raspberry Pi 40-pin header)

| BMP280 pin | Raspberry Pi pin |
|------------|------------------|
| VCC / VIN  | 3.3 V (pin 1)    |
| GND        | GND (pin 6)      |
| SDA        | GPIO 2 / SDA (pin 3) |
| SCL        | GPIO 3 / SCL (pin 5) |
| SDO        | GND, for address `0x76` |

The sensor's I2C address is `0x76` when SDO is tied to GND and `0x77` when tied to VCC. Many breakout boards already pull SDO low, so check yours. If yours uses `0x77`, change `BMP280_I2C_ADDR` in `userspace_driver/bmp280.h`, and the `76` and `reg = <0x76>` in `kernel_driver/bmp280-overlay.dts`. Power the chip from 3.3 V.

Check that the sensor is visible before running either driver:

```bash
sudo apt install -y i2c-tools build-essential
i2cdetect -y 1        # you should see 76 in the grid
```

## Shared design

Both drivers follow the same steps:

1. Read the chip ID register `0xD0` and check it is `0x58` (BMP280).
2. Read the 24 bytes of factory calibration data at `0x88`–`0x9F` and decode the twelve trim values.
3. Write `ctrl_meas` (`0xF4`) to start measuring.
4. Read the 6 data bytes from `0xF7`–`0xFC` in one burst. Each value is 20 bits: `msb << 12 | lsb << 4 | xlsb >> 4`.
5. Compensate the temperature first. This produces `t_fine`, which the pressure formula needs. Then compensate the pressure, using Bosch's 32-bit integer formula for temperature and 64-bit integer formula for pressure.

| Register | Address | Purpose |
|----------|---------|---------|
| `id` | `0xD0` | Chip ID, `0x58` on a BMP280 |
| `ctrl_meas` | `0xF4` | Oversampling and power mode |
| `config` | `0xF5` | Standby time and IIR filter |
| `press_msb` … `temp_xlsb` | `0xF7`–`0xFC` | Raw pressure and temperature |
| calibration | `0x88`–`0x9F` | 12 factory trim values |

---

## Userspace driver

Opens `/dev/i2c-1`, selects the sensor at `0x76`, configures it (temperature and pressure oversampling x1, normal mode, standby 0.5 ms, IIR filter off) and prints the result.

### Build and run

```bash
cd userspace_driver
make
./bmp280_test
```

If you get a permission error opening `/dev/i2c-1`, run with `sudo` or add your user to the `i2c` group (`sudo usermod -aG i2c $USER`, then log out and back in).

The program prints the chip ID, the `CTRL_MEAS` and `CONFIG` registers as read back, the raw pressure and temperature, then temperature in °C and pressure in Pa and hPa.

### API (`userspace_driver/bmp280.h`)

All functions return `0` on success and `-1` on failure.

| Function | Description |
|----------|-------------|
| `bmp280_read_reg(dev, reg, &value)` | Read one register |
| `bmp280_read_regs(dev, reg, buf, len)` | Read `len` consecutive registers |
| `bmp280_write_reg(dev, reg, value)` | Write one register |
| `bmp280_read_calibration(dev)` | Load the factory trim values into `dev->calib` |
| `bmp280_configure(dev)` | Write `ctrl_meas` (oversampling, normal mode) |
| `bmp280_configure_filter(dev)` | Write `config` (standby time, IIR filter) |
| `bmp280_read_measurements(dev, &raw_p, &raw_t)` | Read raw 20-bit pressure and temperature |
| `bmp280_compensate_temperature(dev, raw_t, &t)` | Raw temperature to 0.01 °C, updates `t_fine` |
| `bmp280_compensate_pressure(dev, raw_p, &p)` | Raw pressure to Pa (call after the temperature step) |

---

## Kernel driver

A Linux IIO driver. Instead of a program that opens `/dev/i2c-1`, the kernel itself finds the sensor, sets it up and exposes it as an IIO device.

### How it fits together

1. **Device tree overlay** (`bmp280-overlay.dts`) adds a node to the `i2c1` bus: `bmp280@76` with `compatible = "alghazali,bmp280"` and `reg = <0x76>`.
2. **The module** (`bmp280_driver.c`) lists that compatible string in its `of_device_id` table, so the kernel calls its `probe()` when it finds the node.
3. **`probe()`** reads the chip ID, rejects anything other than `0x58`, reads and decodes the calibration data, writes `ctrl_meas = 0x27` (temperature x1, pressure x1, normal mode), and registers an IIO device with a temperature channel and a pressure channel.
4. **`read_raw()`** runs whenever userspace reads a channel. It reads the 6 data bytes with one SMBus block read, compensates them, and returns the result in IIO's units: temperature in millidegrees Celsius, pressure in kilopascals.

The driver uses its own compatible string and device name (`bmp280_custom`), so it stays separate from the BMP280 driver that ships with the kernel.

### Build and load

You need the kernel headers for the kernel you are running (`uname -r` shows which) and the device tree compiler (`sudo apt install device-tree-compiler`). The code uses the single-argument `probe()` form, so it needs a reasonably recent 6.x kernel.

```bash
cd kernel_driver
make                                   # builds bmp280_driver.ko

# Compile the overlay and install it
dtc -@ -I dts -O dtb -o bmp280.dtbo bmp280-overlay.dts
sudo cp bmp280.dtbo /boot/firmware/overlays/
# add this line to /boot/firmware/config.txt, then reboot:
#   dtoverlay=bmp280

sudo insmod bmp280_driver.ko
dmesg | tail                           # shows the probe messages and chip ID
```

### Reading values

Each IIO device appears under `/sys/bus/iio/devices/`. The number in `iio:deviceX` can differ, so check which one is yours:

```bash
cat /sys/bus/iio/devices/iio:device*/name        # look for bmp280_custom
cat /sys/bus/iio/devices/iio:device0/in_temp_input       # millidegrees Celsius
cat /sys/bus/iio/devices/iio:device0/in_pressure_input   # kilopascals
```

### Compensation and units

Temperature compensation returns hundredths of a degree (`2734` is 27.34 °C), which the driver multiplies by 10 to give IIO's millidegrees. Pressure compensation returns a Q24.8 fixed-point number in pascals; the driver shifts it right by 8 to get whole pascals, then splits it into kilopascals plus a fractional part, as IIO expects.

---

## Project layout

```
.
├── userspace_driver/
│   ├── bmp280.h            # registers, structs, declarations
│   ├── bmp280.c            # driver implementation
│   ├── main.c              # example program
│   └── Makefile
├── kernel_driver/
│   ├── bmp280_driver.c     # IIO kernel module
│   ├── bmp280-overlay.dts  # device tree overlay for i2c1
│   ├── Makefile
│   └── .gitignore
├── .gitignore
└── README.md
```

## Roadmap

**Userspace driver**
- [x] Remove the debug prints from the library so it returns data only
- [ ] Add a short delay before the first measurement after configuring
- [ ] Write `config` before `ctrl_meas`, as the datasheet recommends
- [ ] Use a combined write-then-read I2C transaction (repeated start) for register reads
- [ ] Add forced mode for low-power, on-demand readings

**Kernel driver**
- [ ] Replace `pr_info`/`pr_err` with `dev_info`/`dev_err` and drop the calibration dump from `probe()`
- [ ] Add a mutex around measurements, since `t_fine` is shared between reads
- [ ] Expose oversampling and filter settings as IIO attributes
- [ ] Write a device tree binding document for `alghazali,bmp280`
- [ ] Port the register layer to an STM32 HAL so the same logic runs bare-metal

## References

- [BMP280 datasheet (Bosch Sensortec)](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp280/)
- [Linux I2C dev-interface](https://www.kernel.org/doc/html/latest/i2c/dev-interface.html)
- [Linux IIO subsystem](https://www.kernel.org/doc/html/latest/driver-api/iio/index.html)
