- Use vscode with SDCC compiler installed on the host system
- make all, compiles the project
- make flash flashes the project to the target MCU (the MCU need to be in bootloader mode)
- make clean, cleans the project

The example application outputs periodically a variable value to UART0.Use the deBug adapter to connect to the CH55x MCU and a serial terminal application to observe the debugging output.
