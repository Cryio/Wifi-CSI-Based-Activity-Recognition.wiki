### Definition

Setting up an ESP32 device involves configuring hardware and network settings to collect CSI data for Wi-Fi-based applications like HAR (Human Activity Recognition).


#### Steps for ESP32 Setup as a CSI Source

**Step 1: Hardware Connections**

Connect the ESP32 device to a computer via USB for initial configuration and flashing.

Ensure the device is powered and in programming mode (GPIO0 grounded during startup for some models).
Reference : [Bootmode / Flashmode](https://www.reddit.com/r/esp32/comments/885mzj/what_do_the_boot_and_en_buttons_do/)
ESP32 Guide : [ESP32-Devkit](./esp32-devkit.pdf)

**Step 2: Configure Wi-Fi Settings**

Network Configuration: Set the ESP32 to operate as a Wi-Fi station (STA mode) or access point (AP mode), depending on the network setup.

Target Router SSID and Password: Enter the network credentials where the ESP32 will capture CSI data.

**Step 3: CSI Capture Parameters**

Set parameters in the menuconfig or directly in the code to control aspects like:

CSI Sampling Rate: Defines how frequently CSI data is captured.

Data Mode: Choose between active CSI mode (for detecting moving objects) and passive mode (for environmental monitoring).

**Step 4: Verification and Testing**

Confirm that the ESP32 successfully connects to the Wi-Fi network and starts collecting CSI data.

Use serial monitor tools (e.g., idf.py monitor) to view real-time CSI packets and verify the configuration.
