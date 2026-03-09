# Detecting ESP32 on Linux

Here's how to verify your ESP32 is properly detected and drivers are set up on Linux (including Raspberry Pi OS).

## 1. Check if the Device is Detected

Plug in the ESP32, then run:

```bash
lsusb
```

You should see one of the following, depending on your board's USB-to-serial chip:

| Output | Chip | Common boards |
|--------|------|--------------|
| `Silicon Labs CP210x` | CP210x | Most standard ESP32 dev boards |
| `QinHeng Electronics CH340` | CH340/CH341 | Cheap/clone ESP32 boards |
| `Future Technology Devices FT232` | FTDI FT232 | Some Espressif DevKitC boards |

If **nothing shows up** after plugging in, try a different USB cable — many cables are charge-only and have no data lines.

## 2. Check for the Serial Device

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

You should see something like:
- `/dev/ttyUSB0` — CP210x and CH340 boards
- `/dev/ttyACM0` — Some FTDI-based boards

You can also watch the device appear in real-time when you plug it in:

```bash
dmesg | tail -20
```

A successful detection looks like:

```
[12345.678] usb 1-1.2: new full-speed USB device number 4 using xhci_hcd
[12345.890] usb 1-1.2: New USB device found, idVendor=10c4, idProduct=ea60
[12345.890] CP 210x USB to UART Bridge Controller converter now attached to ttyUSB0
```

## 3. Driver Status

Most modern Linux kernels (4.x+) include the required drivers built-in. You can verify:

| Chip | Kernel Module | Check command |
|------|--------------|---------------|
| CP210x | `cp210x` | `lsmod \| grep cp210x` |
| CH340/CH341 | `ch341` | `lsmod \| grep ch341` |
| FTDI | `ftdi_sio` | `lsmod \| grep ftdi` |

If the module is not loaded automatically, load it manually:

```bash
sudo modprobe cp210x   # or ch341, ftdi_sio
```

To make it load on boot:

```bash
echo "cp210x" | sudo tee -a /etc/modules
```

## 4. Fix Permission Issues (Very Common)

If the device appears in `/dev/ttyUSB0` but your script fails with `Permission denied`, add your user to the `dialout` group:

```bash
sudo usermod -aG dialout $USER
```

Then **log out and back in** (or reboot) for the change to take effect. Verify with:

```bash
groups $USER
# Should include: dialout
```

> **Note:** `record_both.py` opens the serial port at `/dev/ttyUSB0`. If you see a `PermissionError` or `serial.SerialException`, this is almost always the cause.

## 5. Test the Connection

Before running the capture scripts, test that serial communication works:

```bash
# Using screen (press Ctrl+A then K to quit)
sudo screen /dev/ttyUSB0 1000000

# Or using minicom
minicom -D /dev/ttyUSB0 -b 1000000

# Or using picocom
picocom -b 1000000 /dev/ttyUSB0
```

> **Important:** This project uses a baud rate of **1,000,000** (1 Mbaud), not the typical 115200. Make sure to specify the correct rate.

If the ESP32 firmware is running, you should see `CSI_DATA,...` lines scrolling through the terminal.

## 6. Using Python to Verify

You can also test the serial port directly in Python:

```python
import serial

port = serial.Serial('/dev/ttyUSB0', baudrate=1000000, timeout=1)
for _ in range(5):
    line = port.readline().decode('utf-8', errors='ignore').strip()
    print(line)
port.close()
```

If you see lines containing `CSI_DATA`, the ESP32 is correctly connected and transmitting.

## Quick Checklist if it's Not Working

- [ ] Try a different USB cable — many cables are charge-only with no data lines
- [ ] Try a different USB port on your computer
- [ ] Press the **BOOT/EN** button on the ESP32 while connecting
- [ ] Run `dmesg | tail -30` immediately after plugging in to see any error messages
- [ ] Check that your user is in the `dialout` group (`groups $USER`)
- [ ] Confirm baud rate is `1000000` (not `115200`) in your terminal or script
- [ ] Check the device file exists: `ls /dev/ttyUSB*`
- [ ] Confirm the CSI firmware is flashed to the ESP32 — a factory/blank ESP32 outputs nothing useful

## Port Configuration in the Project

The serial port is hardcoded in `data_capture/record_both.py`:

```python
SERIAL_PORT = '/dev/ttyUSB0'
BAUD_RATE = 1000000
```

If your device appears at a different path (e.g., `/dev/ttyUSB1` or `/dev/ttyACM0`), update these values accordingly.

## Hardware Reference

- [ESP32 DevKit Datasheet](esp32-devkit.pdf) — Official pinout, electrical characteristics, and specifications for the ESP32 development board used in this project.
