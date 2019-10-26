There are good [instructions on the wiki](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware) at the GitHub repo for Grbl_ESP32. Is is **important** that you select the correct cpu_map.

Cpu_maps configure the firmware for the features and I/O pins of the controller you have. The cpu maps are defined in [cpu_map.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/cpu_map.h). This controler (Grbl_ESP32 Development Controller) uses **CPU_MAP_ESP32**.

In the [config.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/config.h) file you would change this line (near top) **#define CPU_MAP_TEST_DRIVE** to **#define CPU_MAP_ESP32**. 

```C++
#ifndef config_h
#define config_h
#include <Arduino.h>

//#define ESP_DEBUG
#define N_AXIS 3 // Number of axes defined (valid range: 3 to 6) 

// Define CPU pin map and default settings.
// NOTE: OEMs can avoid the need to maintain/update the defaults.h and cpu_map.h files and use only
// one configuration file by placing their specific defaults and pin map at the bottom of this file.
// If doing so, simply comment out these two defines and see instructions below.
#define DEFAULTS_GENERIC
#define CPU_MAP_ESP32 // these are defined in cpu_map.h
```

You also need to check that the version number in the cpu_map is correct.  It looks like **#define CPU_MAP_V3p5**. Check the version number on the silkscreen of your controller. Make sure that is the only one uncommented. Lines are commented by put // in front. See below for reference.

```C++
#ifdef CPU_MAP_ESP32
	// This is the CPU Map for the ESP32 Development Controller
	// https://github.com/bdring/Grbl_ESP32_Development_Controller
	// https://www.tindie.com/products/33366583/grbl_esp32-cnc-development-board-v35/
	
	// Select the version (uncomment one of them)
	//#define CPU_MAP_V3p5 // version 3.5 and earlier
	#define CPU_MAP_V4 // version 4 or higher (in developement) 
	
	#define USE_RMT_STEPS
```

Then follow the compile and upload [instructions](https://github.com/bdring/Grbl_Esp32/wiki/Compiling-the-firmware). Follow them completely. There are special settings **you must use**.