# STM32 Nucleo-G491RE Setup with Arduino IDE

This repository is a straightforward guide for setting up and programming an STM32 Nucleo board (specifically the Nucleo-G491RE, though the same steps apply to other Nucleo boards such as the F401) using the Arduino IDE instead of STM32CubeIDE.

## Contents

- `readme.md` - This setup guide.
- `images/` - Screenshots showing each Arduino IDE setting.
- `test_programs/LD2_sos.ino` - Simple blink test on the onboard LED pin (`PA5`).
- `test_programs/hello_stm32.ino` - Display test using `MD_Parola`, `MD_MAX72xx`, and `SPI` with four 8x8 MAX7219 matrices (`CLK=PA5`, `DATA=PA7`, `CS=PB6`).

## Prerequisites

1. Install the Arduino IDE from https://www.arduino.cc/en/software.
2. Install STM32CubeProgrammer from https://www.st.com/en/development-tools/stm32cubeprog.html to get the ST-Link drivers and flashing utilities.

## Setup Steps

### 1. Add the STM32 Board Manager URL

1. Open the Arduino IDE.
2. Go to File > Preferences (or Arduino IDE > Settings on macOS).
3. In Additional Boards Manager URLs, paste:

```text
https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json
```

4. Click OK.

![Additional Boards Manager URLs](images/additional_boards.png)

### 2. Install the STM32 Board Package

1. Go to Tools > Board > Boards Manager.
2. Search for `STM32`.
3. Install `STM32 MCU based boards` by STMicroelectronics. This can take a few minutes because it downloads the compiler toolchain.

![Boards Manager STM32](images/stm32_board_manager.png)

### 3. Select the Board

1. Go to Tools > Board > STM32 MCU based boards and select `Nucleo-64` (choose the matching series if you are using a different Nucleo board).

![Board Series Selection](images/board_series_select.png)

2. Go to Tools > Board part number and select `Nucleo G491RE`.

![Board Part Number](images/board_part_number.png)

### 4. Choose the Upload Method

1. Go to Tools > Upload method.
2. Select `STM32CubeProgrammer (SWD)` or `OpenOCD`. OpenOCD over ST-Link is usually dependable on Nucleo boards.

![Upload Method Configuration](images/upload_method.png)

## Uploading a First Sketch

1. Plug the Nucleo board in over USB.
2. Open either `File > Examples > 01.Basics > Blink` or `test_programs/LD2_sos.ino`.
3. Click Upload.

For `test_programs/hello_stm32.ino`, install the `MD_Parola` and `MD_MAX72xx` libraries in the Arduino IDE first.
