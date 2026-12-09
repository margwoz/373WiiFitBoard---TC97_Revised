<table>
  <tr>
    <td valign="middle" width="200">
      <img src="images/SwayPlay.png" alt="SwayPlay Logo" width="200" />
    </td>
    <td valign="middle">
      <h1> SwayPlay: A Weight Controlled Labyrinth Game </h1>
       <h3> University of Michigan EECS 373, Team 12 </h3>
    </td>
  </tr>
</table>

## Project Description

The Weight Controlled Labyrinth is an interactive embedded system that allows a user to control a physical maze using their body weight and movement. The system uses a fitness board equipped with four load cells to measure the user's weight distribution and determine their movement, which is then transmitted wirelessly to a microcontroller controlling the labyrinth.

The labyrinth interprets the incoming movement data to control two motors responsible for rotating the maze along its roll and pitch axes. A state machine manages the different stages of gameplay, including tare, ready, movement, and end states. During gameplay, the system calculates the required motor direction and number of steps, dynamically controls motor speed using timers, and tracks the labyrinth's current position.

The goal of the project is to create a physical, responsive labyrinth that translates a user's weight shifting into real-time mechanical movement. The project combines embedded programming, load-cell sensing, wireless communication, motor control, timers, and state-machine design into a single interactive system.

## Table of Contents

1. [Required Software & Hardware](#1-required-software--hardware)  
   - 1.1. [Software](#11-software)  
   - 1.2. [Hardware](#12-hardware)
       -   1.2.1. [System Hardware Requirements](#121-system-hardware-requirements)  
       -   1.2.1. [Hardware System Architecture](#122-hardware-system-architecture)  

2. [Running the Project](#2-running-the-project)  
    -  2.1. [Flashing the Microcontrollers](#21-flashing-the-microcontrollers)  
    -  2.2. [Taring the Fitness Board](#22-taring-the-fitness-board)  

3. [Feature List](#3-feature-list)  

4. [How to Play](#4-how-to-play)  

5. [System Architecture](#5-system-architecture)  
   - 5.1. [Fitness Board System Architecture](#51-fitness-board-system-architecture)  
   - 5.2. [Labyrinth System Architecture](#52-labyrinth-system-architecture)  

6. [Frequently Asked Questions (FAQs)](#6-frequently-asked-questions-faqs)  

7. [Repository Structure](#7-repository-structure)  

8. [Acknowledgements](#8-acknowledgements)

# 1. Required Software & Hardware

In order to run this project successfully, there are several highly specific software and hardware requirements that must be met. This section details these requirements.

## 1.1 Software

In order to run, edit, and compile this code you will need to have **STM32CubeIDE 2.0.0** installed. This software can be obtained for free from ST Microcontroller: [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)

> **NOTE:** If you are a non-Mac user, you will need to install a second software package to launch and edit the configuration of your microcontroller. You will need to download **STM32CubeMX**, which can be obtained for free from ST Microcontroller: [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)

## 1.2 Hardware

This project was run entirely on a custom embedded system architecture, and as such, has many hardware requirements that must be met in order to recreate our exact functionality. This section details the individual components used, as well as information on how to assemble the components together to recreate the final system.

> **NOTE:** This project was housed inside of a Nintendo Wii Fit Board with the original load cells intact. All other Nintendo electronics were removed and replaced. In order to replicate this project as explained here, you will need to use a Nintendo Wii Fit Board or another commercial fitness board with load cells in the feet.

### 1.2.1 System Hardware Requirements

You will need:

- [50 kg load cells](https://www.sparkfun.com/load-sensor-50kg-generic.html?utm_source=google&utm_medium=cpc&utm_campaign=Generic+%7C+PMax&utm_term=%7Badtype%7D&utm_content=Full+Catalog&gad_source=1&gad_campaignid=17479024039&gbraid=0AAAAADsj4ETyYfBOpwrX5B2uTW5jI4Cfc&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBAj3ts9YJfZeduyZHr8q_wScV8URSl9Us3On0wUJGgY0wKRI9Tja9BoC1PQQAvD_BwE) (Nintendo branding if using a Wii Fit Board), x4
- [HX711 amplifiers](https://www.adafruit.com/product/5974?gad_source=1&gad_campaignid=23986111167&gbraid=0AAAAADx9JvTPpvqCom2IFwv6n6RB0D6Q2&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBDpnHkuJhdQOR5Xc7hAtJedq1tsxxqCJJUXb8rmrlipXm7B6V8gnehoCB3MQAvD_BwE), x4
- [ESP32-C6 with wireless communication capabilities via Wi-Fi](https://www.aliexpress.us/item/3256810409880776.html?src=google&snpsid=1&snps=y&src=google&albch=shopping&acnt=752-015-9270&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=_oDc8nzq&gclsrc=aw.ds&albagn=888888&ds_e_adid=825435095663&ds_e_matchtype=search&ds_e_device=c&ds_e_network=g&ds_e_product_group_id=2441360046239&ds_e_product_id=en3256810409880776&ds_e_product_merchant_id=5551326180&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=24264690609&albag=200652701215&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=24264690609&gbraid=0AAAAA_eFwRBU4OWa1wq5Ozi22KfaN8pRZ&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBBMferFCDHo6BLvBjmNXk-I7ficoQiBmRE5uKC6--hHleujxvvGRNBoCErMQAvD_BwE&gatewayAdapt=glo2usa), x2
- [STM32F401RE microcontroller](https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-F401RE/4695525?gclsrc=aw.ds&gad_source=1&gad_campaignid=24216345527&gbraid=0AAAAADrbLljXY40-E9Yr51fs2PaH7L5cr&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBO6vPhE5p4pk0F9ge2Z0sQpjHZCfRTfFXx9klRUWgiFhlZtH4dd-cxoCyL8QAvD_BwE), x1
- [STM32L4R5ZITXP microcontroller](https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-L4R5ZI/7807685?gclsrc=aw.ds&gad_source=1&gad_campaignid=24216345527&gbraid=0AAAAADrbLljXY40-E9Yr51fs2PaH7L5cr&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBCR71Fh9lnxCDtzw_oeIQbuDZOtzk4naTgMD7mWIKltLTkUzp1D2xRoCHy0QAvD_BwE), x1
- [Stepper motors (200 steps/rev)](https://www.sparkfun.com/stepper-motor-32-oz-in-200-steps-rev-1200mm-wire.html?utm_source=google&utm_medium=cpc&utm_campaign=Generic+%7C+PMax&utm_term=%7Badtype%7D&utm_content=Brand&gad_source=1&gad_campaignid=17479024039&gbraid=0AAAAADsj4ETyYfBOpwrX5B2uTW5jI4Cfc&gclid=CjwKCAiA8t7YBhB2EiwAzCSaBAzjBKbQakhhm1dQpdZXXa6z9cYqHDgJyuJn-JoJX8v1c-toFH5wXxoCtv0QAvD_BwE), x2
- [MAX7219 4×8×8 LED matrix display](https://www.amazon.com/HiLetgo-MAX7219-Arduino-Microcontroller-Display/dp/B07FFV537V/ref=pd_lpo_d_sccl_2/146-6670170-4398537?pd_rd_w=5bU2R&content-id=amzn1.sym.4c8c52db-06f8-4e42-8e56-912796f2ea6c&pf_rd_p=4c8c52db-06f8-4e42-8e56-912796f2ea6c&pf_rd_r=5HQHY2EKVPB3TH4T62CY&pd_rd_wg=m9tBL&pd_rd_r=5a84c964-ff1f-40bc-8641-33425fc5c6bb&pd_rd_i=B07FFV537V&psc=1), x1
- [IR beam break sensor (50 cm)](https://www.dfrobot.com/product-2388.html?srsltid=AY6E961tfiw7zGPnOr_Ih_mdU2VXBHvwmS2gleyds1XtcUBbfMbZ1sHB), x1
- [Audio jack enabled speaker]([https://www.google.com/search?q=old+speaker+w%2F+anm+auidio+jack&rlz=1C1YTUH_enUS1070US1071&oq=old+speaker+w%2F+anm+auidio+jack&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIJCAEQIRgKGKABMgkIAhAhGAoYoAEyCQgDECEYChigATIJCAQQIRgKGKsCMgkIBRAhGAoYqwIyCQgGECEYChirAjIHCAcQIRiPAjIHCAgQIRiPAtIBCDQzNjNqMGo3qAIAsAIA&sourceid=chrome&source=chrome.ob&ie=UTF-8#sv=CAYSsgUSACKtBQoUMTA2OTQ0ODY5MDkwMTQ0NTE4MjQaEzc5MzI2NDQ1Nzc1MTIzNzU2NTYiEzc5MzI2NDQ1Nzc1MTIzNzU2NTZKAmhnoAEd6gFCVmludGFnZSBTb255IFNycy1wMyBTcGVha2VyIFdhbGttYW4gTWluaSAzLjVtbSBBdXggVGVzdGVkIFNwZWFrZXJzggIUMTg0NDUwODE5MDM2NjAxMzE2ODaqAh5vbGQgc3BlYWtlciB3LyBhbm0gYXVpZGlvIGphY2uyAiISHm9sZCBzcGVha2VyIHcvIGFubSBhdWlkaW8gamFjayAB0AIA2gKHA0VxSUNDdUlCUVVSRVlsZGxXa3N0TjNoMVMxTjBOak14U2xSQlFWOWFSalZmTFVGdk0ySnljVU5QWkZKdVQwdFNYMk5GWVVsSE1rRlJiVU5VUjFJdFNHRnRWazAzVVdOclpEVmpaRVZwYkZkQ1FubFNZbFI0UjNkSGFGSnBZMjlZVEZNM05rRTVjWEJ5U1RZd0xYaE1jbXR2YjBkbE5UTTVha0ZKUkVaNWRVZGZPRUpQZVdGbE0zWXROR1pZVTBKME9HbFhNRGN6U0RSbVVsOHlSRnBHU2t4UlIxaERVVlV5WjAxVmFucDViRTVMWW1sR2RETjBiWGxMV2xKSUxVZElSMEpTVlRaNVRXNXpkRlJMYm1KSFNUTmFMVFJ0YWpWbFpuWjZSVVJ0TFVOa1dXbFNiMnN5WnhJWFNHOUZXV0ZmWlV0RWMxTnBOVTV2VUY5TVpYYzRRVmthSWtGSVRqQkZOMGMzUzNOVllXcEVhREJMZFdoWGRXSmxkRkZ4WjJGU1ZYWnRia0XiAjBBSFA3dWY0eU16ei1fRERVWHpJdkJSZGVEVjlaT0l3RDdBOjE3OTY3NjgwMzI1ODLwAgAglsTQkwc](https://www.amazon.com/dp/B07LB9XX63?plpRedirect=mhFallback&ref=clp_hp_h_pc)), x1
- [PCM5102A Aux Stereo Digital Audio DAC Decoder](https://www.amazon.com/dp/B0HQCQXQ93?ie=UTF8&adgrpid=202657892292&tag=smgglusdsadts-20&hvocijid=2030604714990893544--&lv=shuf&hvadid=812934250720&hvptwo=&hvtargid=kwl-2484167636399&hvpone=&plpRedirect=mhFallback&hvrand=2030604714990893544&hydadcr=12249_13715849_2515211&hvcampaign=23942116274&hvext=441486696402&ref_=&channelId=500&hvnetw=g&hvlocphy=9016851&hvlocint=&hvpos=&ASIN=B0HQCQXQ93&hvdev=c&s=bazaar&hvexpln=0&language=en_US&hvqmt=a&mcid=&hvdvcmdl=), x1
  
Once all of the hardware is gathered, you will need to solder/connect components together to create the physical board and maze systems. Detailed instructions on how to do so can be found in the following repository: [SwayPlay Hardware Configuration Guide](https://github.com/margwoz/SwayPlay-A-Weight-Controlled-Laybrinth-Game-Hardware-Setup)

### 1.2.2 Hardware System Architecture

Once connected, the final hardware system architecure is as follows:
![Final System Hardware Architecture](images/FinalHardwareSystemArchitecture.png)

# 2. Running the Project

Once you’ve configured the hardware and have the required software installed, actually running the project can be done in two steps.

## 2.1 Flashing the Microcontrollers

In order to get the code running, it must first be flashed to its respective microcontroller. The process for flashing the microcontroller is identical for both, and as such, will only be demonstrated once.

Use the following steps to flash your microcontroller:

1. Download the Driver folder associated with the microcontroller you’re flashing. (xyz for abc, abc for xyz)
2. Open **STM32CubeIDE**.
3. Click the blue **Create/Import STM32 Project** button.
![FSTM32CubeIDE Landing Page](images/ImportButton.png)
4. Select **STM32CubeMX/STM32CubeIDE Project** from the dropdown.
5. Click **Next**.
6. Select the downloaded file as the import source.
7. Click **Finish**.

![Import files](images/BuildAndRun.gif)

At this point, the project should be open in your application. Once open, do the following:

1. Connect your microcontroller to your device via USB cable.
2. Select **Project** from the menu bar.
3. Select **Build All** from the dropdown.
4. Fix any compile errors that appear on the terminal. If set up correctly, you should get the following output when buidling your code.
![BuildingYourCode](images/BuildCode.gif)
6. Click **Run** from the menu bar.
7. Click **Run As** and select **STM32 [your microcontroller] C/C++ Application**.
8. Disconnect your microcontroller.

Congratulations, your microcontroller is now flashed! As long as your microcontroller is powered, it will run the code you just flashed to it. For this project, we used a phone charger to power the microcontrollers, but other power options exist.

## 2.2 Taring the Fitness Board

Once you have flashed the fitness board code to your microcontroller, the only thing left to do is to tare the fitness board.

Use the following steps to tare the fitness board:

1. Power on the fitness board and labyrinth.
2. Set the fitness board on the surface on which it will be used.
3. Leave the fitness board powered on for 30 seconds and wait for the maze display to show **"TARE"** before stepping onto the board.
4. Once **"TARE"** is displayed, step onto the board.
5. Wait for the maze display to switch to a timer.
6. Shift your weight slightly to ensure the labyrinth is responsive.
7. Step off the board and ensure **"TARE"** is shown again.
   
![FTare Examples](images/TAREExample.jpg)

Congratulations, your fitness board and labyrinth are now tared and connected. The system can now be used at will so long as it remains consistently powered. If it loses power, repeat this process before use.

# 3. Feature List

- Center of Mass Tracking
- Wireless Communication Via Wi-Fi
- Timed Gameplay
- Taring Abilities to Reset Between Users
- Automatic Centering/Reset

# 4. How to Play

1. Once [tared](#22-taring-the-fitness-board), slowly step onto the fitness board.
2. Slowly shift your bodyweight to guide the marble to the finishing position.
3. Step off the board, retrieve the marble from the finishing position, and view your time.

# 5. System Architecture

This section serves to highlight how the fitness board and maze interact at a software level, with a specific emphasis placed on the maze side control logic.

## 5.1 Fitness Board System Architecture

![software overview](images/BoardSysArch.png)

## 5.2 Labyrinth System Architecture

![Maze state contorl](images/MazeSysArch.png)

# 6. Frequently Asked Questions (FAQs)

### Can I use the same `.ioc` files with a different microcontroller?

No. In order to use the `.ioc` files included in this repository, you must have the exact same microcontroller as used in this project. The `.ioc` file is specific to the pinout of the specific microcontroller, and as such, must be adjusted to match whatever microcontroller is being used in the project.

### How can I tell if my load cells are working before trying to tare them?

You can modify the `main.c` file associated with the fitness board to print readings locally instead of transmitting them. You can do this using the `printf` function by replacing the line of code that transmits information via UART with a call to `printf` instead. See this [guide](https://community.st.com/stm32-mcus-products-25/how-to-setup-printf-to-print-message-to-console-29347) for best practices regarding `printf` in STM32CubeIDE.

### How can I tell if wireless communication is set up correctly?

You can use the Arduino terminal or `printf` function to view what is being sent across channels. See this [guide](https://www.pleasedontcode.com/blog/debugging-the-esp32-via-wi-fi) for tips and tricks for debugging wireless communication.

### My STM microcontroller won’t flash. What should I do?

If your microcontroller won’t flash, first try swapping out your USB cable. Sometimes the buggy connection is from the cable and isn’t reflective of a problem with the microcontroller itself.

If this doesn’t work, try flashing an empty program with no pins configured. If the failed flash is due to a configuration conflict, wiping the existing configuration completely can fix the issue.

Lastly, if neither of these two fixes work, you might need to replace your microcontroller.

# 7. Repository Structure

```text
.
├── FittnessBoard/
│   ├── src
│   │   ├── main.c              # Main fitness board control loop; reads sensors, computes CoM, wirelessly transmits to maze
│   │   └── hx711.c             # Driver for HX711 load cell amplifiers
│   └── inc
│   |   ├── main.h
│   |    └── hx711.h
|   |___ FitnessBoard.ioc       #Configuration file for board side microcontroller
|
└── Maze/
    ├── src
    │   ├── main.c              # Maze state machine control logic, manages motor control, timer, and wireless communication
    │   └── MAX7219Driver.c     # Driver for MAX7219 4×8×8 LED matrix display controller
    └── inc
    |    ├── main.h
    |    ├── MAX7219Driver.h
    |    └── audio.h             # Stores the audio files for sound cues for game
    |___ maze_test.ioc           #Configuration file for laybrinth side microcontroller
```

# 8. Acknowledgements

This project was completed in fulfillment of the final project assignment for **EECS 373 at the University of Michigan** in the W26 semester.

Authors on this project are:

- [Achal Khatri](https://github.com/akkik27)
- [Andrew Leonard](https://github.com/andrewleonard3)
- [Jackson Seifferly](https://github.com/jseifferly)
- [Margaret Wozniak](https://github.com/margwoz)
