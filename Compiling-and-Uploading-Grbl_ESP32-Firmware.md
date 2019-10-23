There are good [instructions on the wiki](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware) at the GitHub repo for Grbl_ESP3. Is is **important** that you select the correct cpu_map.

Cpu_maps configure the firmware for the features and I/O pins of the controller you have. The cpu maps are defined in [cpu_map.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/cpu_map.h). This controler (Grbl_ESP32 Development Controller) uses **CPU_MAP_ESP32**.

In the [config.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/config.h) file you would change this line (near top) **#define CPU_MAP_TEST_DRIVE** to **#define CPU_MAP_ESP32**.

Then follow the compile and upload [instructions](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware). Follow them completely. There are special settings **you must use**.