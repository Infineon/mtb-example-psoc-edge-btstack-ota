# PSOC&trade; Edge MCU: BTstack OTA

This code example demonstrates an over-the-air (OTA) firmware update via a Bluetooth&reg; interface using the Arm&reg; Cortex&reg; M33 CPU on Infineon's PSOC&trade; Edge MCU coupled with AIROC&trade; CYW55513/CYW55512 in the ModusToolbox&trade; environment.

In this example, the host – typically a PC – establishes a Bluetooth&reg; Low Energy (BLE) connection with the target PSOC&trade; Edge device. On the next reboot, MCUboot-based Edge Protect Bootloader handles image verification and upgrades. The upgrade can either be overwrite-based or swap-based.

- In an overwrite-based upgrade, the new image from the secondary slot is simply copied to the primary slot after a successful validation – with no way to revert the upgrade if the new image is inoperable

- In a swap-based upgrade, images in the primary and secondary slots are swapped. The upgrade can be reverted if the new image does not confirm its operation

This code example has a three project structure: CM33 secure, CM33 non-secure, and CM55 projects. All three projects are programmed to the external QSPI flash and executed in Execute in Place (XIP) mode. The extended boot launches the Edge Protect Bootloader from RRAM and the Edge Protect Bootloader launches the CM33 secure project from a fixed location in the external flash, which then configures the protection settings and launches the CM33 non-secure application. CM33 non-secure application handles the OTA task and enables the CM55 CPU.

The extended boot launches the Edge Protect bootloader present in RRAM from a fixed location. The bootloader then configures the external QSPI flash in XIP mode, validates all the three applications, and launches the cm33 secure application (*proj_cm33_s*). The cm33 secure application launches the cm33 non-secure application (*proj_cm33_ns*), which is responsible for DFU operations. Additionally, CM33 non-secure application enables the CM55 CPU and launches the CM55 application.

In the default configuration of the code example, secure boot and secure updates are is disabled. To learn more about how to enable these features, refer [AN237857: Edge Protect Bootloader for PSOC&trade; Edge](https://www.infineon.com/AN237857)

This example has been tested with the following (out-of-box) configurations:

1. Device lifecycle - Development
2. Secure Boot - Disabled

To know more about the OTA library usage, see the README files of *ota-update* and *ota-bootloader-abstraction* libraries.

[View this README on GitHub.](https://github.com/Infineon/mtb-example-psoc-edge-btstack-ota)

[Provide feedback on this code example.](https://yourvoice.infineon.com/jfe/form/SV_1NTns53sK2yiljn?Q_EED=eyJVbmlxdWUgRG9jIElkIjoiQ0UyMzk4MjAiLCJTcGVjIE51bWJlciI6IjAwMi0zOTgyMCIsIkRvYyBUaXRsZSI6IlBTT0MmdHJhZGU7IEVkZ2UgTUNVOiBCVHN0YWNrIE9UQSIsInJpZCI6InZhc3VtYS5uYXJheWFuYUBpbmZpbmVvbi5jb20iLCJEb2MgdmVyc2lvbiI6IjIuMy4wIiwiRG9jIExhbmd1YWdlIjoiRW5nbGlzaCIsIkRvYyBEaXZpc2lvbiI6Ik1DRCIsIkRvYyBCVSI6IklDVyIsIkRvYyBGYW1pbHkiOiJQU09DIn0=)

See the [Design and implementation](docs/design_and_implementation.md) for the functional description of this code example.


## Requirements

- [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) v3.7 or later (tested with v3.9)
- Board support package (BSP) minimum required version: 1.4.0
- Programming language: C
- Associated parts: All PSOC&trade; Edge E84 MCU parts
- Python (tested with v3.13.7)


## Supported toolchains (make variable 'TOOLCHAIN')

- GNU Arm&reg; Embedded Compiler v14.2.1 (`GCC_ARM`) – Default value of `TOOLCHAIN`
- Arm&reg; Compiler v6.22 (`ARM`)
- IAR C/C++ Compiler v9.70.4 (`IAR`)
- Arm&reg; Toolchain for Embedded v22.1 (`LLVM_ARM`)


## Supported kits (make variable 'TARGET')

- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC2`) – Default value of `TARGET`
- [PSOC&trade; Edge E84 Evaluation Kit](https://www.infineon.com/KIT_PSE84_EVAL) (`KIT_PSE84_EVAL_EPC4`)
- [PSOC&trade; Edge E846 Evaluation Kit](https://www.infineon.com/KIT_PSE846_EVAL) (`KIT_PSE846_EVAL_EPC2`)


## Hardware setup

This example uses the board's default configuration. See the kit user guide to ensure that the board is configured correctly.

Ensure the following jumper and pin configuration on board:
- The BOOT SW pin (P17.6) is in the LOW/OFF position
- J20 and J21 are in the tristate/not connected (NC) position (for the PSOC&trade; Edge E84 Evaluation Kit)
- All SW8 DIP switches in OFF position (for the PSOC&trade; Edge E846 Evaluation Kit)


## Software setup

See the [ModusToolbox&trade; tools package installation guide](https://www.infineon.com/ModusToolboxInstallguide) for information about installing and configuring the tools package.

Install a terminal emulator if you do not have one. Instructions in this document use [Tera Term](https://teratermproject.github.io/index-en.html).

This example requires no additional software or tools.


## Operation

<details><summary><b>Add the Edge Protect Bootloader to application</b></summary>

1. Add *proj_bootloader* to this code example as a first step. Follow steps 2 to 9 in the **Operation** section of the [Edge Protect Bootloader](https://github.com/Infineon/mtb-example-edge-protect-bootloader) code example's *README.md* file

  > **Note:**
  > 1. [Edge Protect Bootloader](https://github.com/Infineon/mtb-example-edge-protect-bootloader) *README.md* describes how to add the bootloader to **Basic Secure App**. Add it to **this** code example instead
  > 2. (For the `LLVM_ARM` compiler) **Edge Protect Bootloader** does not support `LLVM_ARM`. In the *proj_bootloader* directory, edit the *Makefile* to force other supported compilers for EPB (for example: `TOOLCHAIN=GCC_ARM`)

</details>

<details><summary><b>Configure the memory map</b></summary>

2. Configure the memory map: this code example bundles a custom *design.modus* file compatible with the Edge Protect Bootloader. Hence, you need not make any further customizations here to use EPB and this project together

</details>

<details><summary><b>Build and program the bootloader and application </b></summary>

3. Open the *common.mk* file in the root of the application and set the `COMBINE_SIGN_JSON` variables to the configurator-generated *boot_with_bldr.json* file as shown here:

    ```
    COMBINE_SIGN_JSON?=./bsps/TARGET_$(TARGET)/config/GeneratedSource/boot_with_bldr.json
    ```

4. Ensure IMG_TYPE is set to BOOT as shown below

    ```
     IMG_TYPE=BOOT
    ```

5. Build and program the application. See [Using the code example](docs/using_the_code_example.md) for instructions on creating a project, opening it in various supported IDEs, and performing tasks, such as building, programming, and debugging the application within the respective IDEs

6. After programming, the application starts automatically. Confirm "PSOC Edge MCU : BTSTACK OTA Application" is displayed on the UART terminal

   **Figure 1. Terminal output on program startup**

   ![](images/terminal-ota-ble.png)

</details>

<details><summary><b>Build the application image for the overwrite update</b></summary>

To perform the updates, build the image in update mode as described:

7. Open the *common.mk* file and set `IMG_TYPE` to `UPDATE` as shown:

    ```
     IMG_TYPE=UPDATE
    ```

8. In the same *common.mk* file, ensure `UPDATE_TYPE?=` is set to `overwrite`. This code example is configured to work in **overwrite** mode in its default configuration

      ```
      UPDATE_TYPE?=overwrite
      ```

  > **Note:** When you set the `IMG_TYPE` to `UPDATE`, the `COMBINE_SIGN_JSON` variable is set automatically in *common.mk*, depending on the value of `UPDATE_TYPE`

9. Clean and build the application; **do not program** the application. See [Using the code example](docs/using_the_code_example.md) for instructions on creating a project, opening it in various supported IDEs, and performing tasks such as cleaning and building the application.

</details>

<details><summary><b>Perform the update</b></summary>

10. Open the shell command window and navigate to the *<My_BTSTACK_OTA_example>/scripts/* directory

  > **Note:** On Windows, use the command line modus-shell program provided in the ModusToolbox&trade; installation instead of a standard Windows command line application. You can access it by typing "modus-shell" in the search box on the Windows menu

11. Reset your kit, and once you see the message **Device name: 'Infineon OTA Device'** on the terminal window, immediately execute the following command in the shell command window:

    ```
    ./WsOtaUpgrade.exe /file ./../build/ota-update.tar
    ```

  > **Note:**
  > 1. the *ota-update.tar* file is generated in the *<My_BTSTACK_OTA_example>/build/* directory when the code example is compiled with `IMG_TYPE?=UPDATE`
  > 2.  See [btsdk-peer-apps-ota](https://github.com/Infineon/btsdk-peer-apps-ota) for more information on the btsdk peer applications

12. When the command above is executed, a new window opens, as shown below. Select **Infineon OTA Device** > **OK**

 **Figure 2. Select Infineon OTA Device**

![](images/infineon-ota-device.png)

13. After device selection, **Start** the image transfer for the firmware upgrade

 **Figure 3.Start firmware upgrade**

 ![](images/ws_ota_upgrade.png)


 **Figure 4. Terminal output for firmware transfer**

![](images/ota_ble_download_start.png)


14.  After successful transfer, you will see the success message on the window. Application will issue a *DEVICE RESET* on successful download of the application

 **Figure 5. Firmware transfer successful**

 ![](images/ble-transfer-success.png)


 **Figure 6. Terminal output for firmware transfer completed**

 ![](images/ota_ble_download_complete.png)


15. On next reset, the Edge Protect Bootloader will validate the images in the secondary slot, copy them to the primary slot, and boot the application

 **Figure 7. Terminal output for image validation**

 ![](images/bootloader_image_validation.png)


16. After a successful image upgrade, observe the following display message on the terminal window. Verify the application version is for the upgraded image:

 **Figure 8. Upgrade image**

 ![](images/terminal-upgrade-image.png)


**Figure 9. Terminal output for booting upgrade image**

 ![](images/bootloader_launching_next_app.png)

</details>

<details><summary><b>Update by SWAP</b></summary>

17. Open *common.mk* and set `IMG_TYPE` to `BOOT` and `UPDATE_TYPE` to `swap` as shown:

    ```
     IMG_TYPE=BOOT
    ```

    ```
    UPDATE_TYPE?=swap
    ```

  > **Note:** When you select the `IMG_TYPE` to `UPDATE`, `COMBINE_SIGN_JSON` variable is set automatically in the *common.mk* file, depending on the value of `UPDATE_TYPE`

18. Navigate to **Memory** tab in the Device Configurator and confirm the **swap_scratch** and **swap_status** regions exist, as shown below:

**Figure 10. Terminal output for configuring Memory for swap**

 ![](images/swap_update_memconfig.png)

19. Navigate to **Solutions** > **Edge Protect Bootloader Solution** and set **UPDATE_TYPE** to **swap**

**Figure 11. Terminal output for configuring bootloader solution for swap**

 ![](images/swap_update_config_bootloader_solution.png)

20. Build and program the application. See [Using the code example](docs/using_the_code_example.md) for instructions on creating a project, opening it in various supported IDEs, and performing tasks, such as building, programming, and debugging the application within the respective IDEs

21. To perform the updates, repeat the steps described in the [Performing the updates](#Performing the updates) section of the document. Observe the console logs for a successful update

</details>

<details><summary><b>Configure the memory map</b></summary>

2. Configure the memory map: this code example bundles a custom *design.modus* file compatible with the Edge Protect Bootloader. Hence, you need not make any further customizations here to use EPB and this project together

</details>
## Related resources

Resources  | Links
-----------|----------------------------------
Application notes  | [AN235935](https://www.infineon.com/AN235935) – Getting started with PSOC&trade; Edge E84 MCU on ModusToolbox&trade; software
Code examples  | [Using ModusToolbox&trade;](https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software) on GitHub
Device documentation | [PSOC&trade; Edge E84 MCU datasheet](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm/psoc-edge-e84#Documents) <br> [PSOC&trade; Edge E84 MCU reference manuals](https://www.infineon.com/products/microcontroller/32-bit-psoc-arm-cortex/32-bit-psoc-edge-arm/psoc-edge-e84#Documents)
Development kits | Select your kits from the [Evaluation board finder](https://www.infineon.com/cms/en/design-support/finder-selection-tools/product-finder/evaluation-board)
Libraries  | [mtb-dsl-pse8xxgp](https://github.com/Infineon/mtb-dsl-pse8xxgp) – Device support library for PSE8XXGP <br> [mtb-dsl-pse8x6](https://github.com/Infineon/mtb-dsl-pse8x6) – Device support library for PSE8X6 <br> [retarget-io](https://github.com/Infineon/retarget-io) – Utility library to retarget STDIO messages to a UART port <br> [serial-memory](https://github.com/Infineon/serial-memory) - Serial Flash Middleware for External memory interface <br> [DFU](https://github.com/Infineon/dfu) – Device Firmware Update Middleware (DFU MW) <br> [emusb-device](https://github.com/Infineon/emusb-device) – USB Device stack for embedded applications
Tools  | [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) – ModusToolbox&trade; software is a collection of easy-to-use libraries and tools enabling rapid development with Infineon MCUs for applications ranging from wireless and cloud-connected systems, edge AI/ML, embedded sense and control, to wired USB connectivity using PSOC&trade; Industrial/IoT MCUs, AIROC&trade; Wi-Fi and Bluetooth&reg; connectivity devices, XMC&trade; Industrial MCUs, and EZ-USB&trade;/EZ-PD&trade; wired connectivity controllers. ModusToolbox&trade; incorporates a comprehensive set of BSPs, HAL, libraries, configuration tools, and provides support for industry-standard IDEs to fast-track your embedded application development

<br>


## Other resources

Infineon provides a wealth of data at [www.infineon.com](https://www.infineon.com) to help you select the right device, and quickly and effectively integrate it into your design.


## Document history

Document title: *CE239820 – PSOC&trade; Edge MCU: BTstack OTA*

 Version | Description of change
 ------- | ---------------------
 1.x.0   | New code example <br> Early access release
 2.0.0   | GitHub release
 2.1.0   | Updated design files to fix ModusToolbox&trade; v3.7 build warnings
 2.2.0   | Updated to support btstack-integration v7.X <br> Updated Makefile to improve functionality
 2.3.0   | Added support for KIT_PSE846_EVAL_EPC2
<br>


All referenced product or service names and trademarks are the property of their respective owners.

The Bluetooth&reg; word mark and logos are registered trademarks owned by Bluetooth SIG, Inc., and any use of such marks by Infineon is under license.

PSOC&trade;, formerly known as PSoC&trade;, is a trademark of Infineon Technologies. Any references to PSoC&trade; in this document or others shall be deemed to refer to PSOC&trade;.

---------------------------------------------------------

(c) 2025-2026, Infineon Technologies AG, or an affiliate of Infineon Technologies AG. All rights reserved.
This software, associated documentation and materials ("Software") is owned by Infineon Technologies AG or one of its affiliates ("Infineon") and is protected by and subject to worldwide patent protection, worldwide copyright laws, and international treaty provisions. Therefore, you may use this Software only as provided in the license agreement accompanying the software package from which you obtained this Software. If no license agreement applies, then any use, reproduction, modification, translation, or compilation of this Software is prohibited without the express written permission of Infineon.
<br>
Disclaimer: UNLESS OTHERWISE EXPRESSLY AGREED WITH INFINEON, THIS SOFTWARE IS PROVIDED AS-IS, WITH NO WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, ALL WARRANTIES OF NON-INFRINGEMENT OF THIRD-PARTY RIGHTS AND IMPLIED WARRANTIES SUCH AS WARRANTIES OF FITNESS FOR A SPECIFIC USE/PURPOSE OR MERCHANTABILITY. Infineon reserves the right to make changes to the Software without notice. You are responsible for properly designing, programming, and testing the functionality and safety of your intended application of the Software, as well as complying with any legal requirements related to its use. Infineon does not guarantee that the Software will be free from intrusion, data theft or loss, or other breaches (“Security Breaches”), and Infineon shall have no liability arising out of any Security Breaches. Unless otherwise explicitly approved by Infineon, the Software may not be used in any application where a failure of the Product or any consequences of the use thereof can reasonably be expected to result in personal injury.
