# Appliance Flasher Architecture

This document describes the "Touchless DFU" firmware update process, enabling a Linux-based host (like an Orange Pi or Mission Computer) to orchestrate firmware updates for the flight controller without requiring physical access to the BOOT button.

## Overview

The "Appliance Flasher" workflow allows a host computer to trigger the flight controller to enter its native ROM bootloader via software, detect the resulting USB state change, and apply a new firmware image using standard DFU tools.

### The 5-Phase Workflow

1.  **Phase 1 (Normal Mode)**: The host talks to the FC over the standard MSP (MultiWii Serial Protocol) link.
2.  **Phase 2 (Trigger)**: The host sends an `MSP_REBOOT` command with the DFU flag.
3.  **Phase 3 (Transition)**: The FC reboots and re-enumerates as an `STM32 Device in DFU Mode`.
4.  **Phase 4 (Flash)**: The host uses `dfu-util` to write the new firmware image.
5.  **Phase 5 (Run)**: The FC reboots into the new firmware and returns to normal MSP mode.

---

## Technical Details

### 1. Triggering DFU Mode via MSP

To initiate the transition, the host sends an `MSP_REBOOT` packet (Command ID 68) with a 1-byte payload set to `1`.

**Firmware Implementation:**
The command is handled in `src/main/fc/fc_msp.c`:
```c
static mspResult_e mspFcRebootCommand(sbuf_t *src, mspPostProcessFnPtr *mspPostProcessFn)
{
    // ...
    const bool bootloaderMode = (sbufReadU8(src) != 0);
    *mspPostProcessFn = bootloaderMode ? mspRebootDfuFn : mspRebootNormalFn;
    // ...
}
```

### 2. Startup Persistence

When iNav reboots with a DFU request, it stores a marker in a persistent RAM location (RTC Backup Register 1 on most STM32 chips) before resetting.

**Code Reference:**
*   **Marker Definition**: `RESET_BOOTLOADER_REQUEST_ROM` in `src/main/drivers/persistent.h`
*   **Startup Check**: `checkForBootLoaderRequest()` in `src/main/drivers/system.c`

```c
void checkForBootLoaderRequest(void)
{
    uint32_t bootloaderRequest = persistentObjectRead(PERSISTENT_OBJECT_RESET_REASON);

    if (bootloaderRequest != RESET_BOOTLOADER_REQUEST_ROM) {
        return;
    }

    // Jump to ST System Bootloader ROM
    volatile isrVector_t *bootloaderVector = (isrVector_t *)systemBootloaderAddress();
    __set_MSP(bootloaderVector->stackEnd);
    bootloaderVector->resetHandler();
}
```

### 3. Bootloader Addresses

The `systemBootloaderAddress()` varies by MCU and is defined in the architecture-specific drivers (e.g., `src/main/drivers/system_stm32h7xx.c`):

*   **STM32H743/H750**: `0x1FF09800`
*   **STM32F405**: `0x1FFF0000`
*   **STM32F722/F745**: `0x1FF00000`

---

## Host-Side Implementation (Linux/Orange Pi)

### Device Detection
Monitor the USB bus for ID changes. On the Orange Pi, you can use `lsusb` or `udev` rules.

*   **Runtime ID**: `0483:5740` (STMicroelectronics Virtual COM Port)
*   **DFU Mode ID**: `0483:df11` (STM Device in DFU Mode)

### Flashing with `dfu-util`
Once the device is in DFU mode, use the following command to flash a binary image:

```bash
sudo dfu-util -a 0 -s 0x08000000:leave -D inav_9.0.0_BOARD.bin
```
*   `-a 0`: Targets the Internal Flash.
*   `-s 0x08000000`: Specifies the start address of the application space.
*   `:leave`: Instructs the device to reboot into the application after the transfer is complete.

---

## Safety Considerations

> [!IMPORTANT]
> **Arming Check**: iNav will reject the `MSP_REBOOT` command if the aircraft is armed. Ensure the host-side software checks for arming status before attempting a reboot to avoid surprising the pilot.

> [!TIP]
> **Full Chip Erase**: When upgrading between major iNav versions, it is standard practice to perform a full chip erase to avoid configuration conflicts. `dfu-util` can perform an erase-only run before the flash if needed.
