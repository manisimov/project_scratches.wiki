# AVR
Toolchain is [here](https://blog.zakkemble.net/avr-gcc-builds/)

or older [here](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers)

or

`sudo apt-get install gcc-avr`

# Cortex-M
Toolchain is [here](https://developer.arm.com/)

or

`sudo apt-get install gcc-arm-none-eabi`

CMSIS packs: https://developer.arm.com/tools-and-software/embedded/cmsis/cmsis-packs

QEMU

    qemu-system-arm -s -S -cpu cortex-m0 -machine lm3s811evb -kernel stm32l053xx.elf
 
    gdb >>> target remote localhost:1234

# RX62N
Toolchain is [here](https://gcc-renesas.com/).

Before installing toolchain:

`sudo apt-get install libc6-i386`

`sudo apt-get install lib32stdc++6`

`sudo apt-get install lib32z1`


SEGGER J-Link tools:

`sudo dpkg -i JLink_Linux_V672_x86_64.deb`
