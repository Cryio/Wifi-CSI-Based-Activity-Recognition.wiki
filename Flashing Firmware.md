### Definition

Flashing firmware refers to uploading firmware to the ESP32 device that configures the device to capture and send Channel State Information (CSI) data.


#### Steps for Flashing ESP32 with CSI Firmware

**Step 1: Set Up ESP-IDF**

Install ESP-IDF v4.3 on your development environment. ESP-IDF includes the necessary tools and drivers to interface with the ESP32.

Environment Setup: Follow the setup guide to add ESP-IDF to your system path and configure the necessary dependencies.


**Step 2: Clone ESP32 CSI Toolkit**

Clone the ESP32 CSI toolkit repository to get the source code for CSI firmware.

Run 
```
git clone https://github.com/StevenMHernandez/esp32-csi-tool
```


**Step 3: Configure the Project**

Navigate to the toolkit folder and configure the project with idf.py menuconfig.
1. Open a Terminal:
		Navigate to the ESP32 CSI Toolkit directory where the project was cloned.
			```
```
cd ESP32-CSI-Tool
```

```
cd ./active_sta # For Active Station (Typically used as the CSI-TX)
OR
cd ./active_ap # For Active Access Point (Typically used as the CSI-RX)
OR
cd ./passive # For Passive CSI collection (Used as a passive-RX)
```

2. Run idf.py menuconfig:
		Start the configuration tool by running:

```
idf.py menuconfig
```

It is important to notice that these configurations are project specific and will not automatically be copied between sub-projects. So for example, if changes are made in the Wi-Fi password in _Active CSI collection (AP)_, then updates are to be done to the configuration in the _Active CSI collection (Station)_ project as well.

The following configurations are important for this project:

1. `Serial flasher config > 'idf.py monitor' baud rate > Custom Baud Rate`
2. `Serial flasher config > Custom baud rate value > 921600` This allows more data to be transmitted on the Serial port
3. `Component config > Common ESP32-related > Channel for console output > Custom UART`
4. `Component config > Common ESP32-related > UART console baud rate > 921600`
5. `Component config > Wi-Fi > WiFi CSI(Channel State Information)` (Press space to select)
6. `Component config > FreeRTOS > Tick rate (Hz) > 1000`
7. `ESP32 CSI Tool Config > ****` all options in this menu can be specified per your experiment requirements.

**NOTE:** For some systems, other baud rates may be required. Good options to try are `921600`, `1000000`, `1152000`, `1500000`, and `1552000`.  
**The higher baud rate the better! Baud rate is extremely important to achieve high sampling rates without lag**

**Flash ESP32**

Run the following command from within one of the sub-project's directories.

```
idf.py flash monitor
```

This will flash the ESP32 and once completed, will print incoming data from the freshly programmed ESP32's serial port. To exit monitoring, use `ctrl+]`

**Collecting CSI Data**

There are two methods to collect CSI data. If your ESP32 has an SD card on board (such as the TTGO T8 V1.7 ESP32), the ESP32 will automatically detect the SD card and automatically output CSI data to a simple csv file.

If the device does not have an SD card or you wish to collect the data directly from the Serial port on your computer, you can run the following command:

```
# macOS or Linux
idf.py monitor | grep "CSI_DATA" > my-experiment-file.csv

# Windows
idf.py monitor | findstr "CSI_DATA" > my-experiment-file.csv 
```

Because the clocks on the ESP32 are not synchronized with any real world time, it can be difficult to sync this data with other external data sources or sensors. To help with this, we can pass output first through a python script which appends a timestamp from your computer.

```
idf.py monitor | python ../python_utils/serial_append_time.py > my-experiment-file.csv

```

