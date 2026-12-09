![Aldec, Inc.](https://www.aldec.com/images/content/corporate/Corporate_Logo_Aldec_Crescent.png)

# How to Create a Vitis 2025.1 Application with Aldec Platforms

## Table of Contents
- [Instructions](#instructions)
  - [Install Sysroot and Common Images](#install_sysroot)
  - [Create an Application Project](#create_a_project_application)

## <a id="instructions"></a>Instructions

### <a id="install_sysroot"></a>Install Sysroot and Common Images

A sysroot is required to cross-compile applications. Follow these steps to download and install it:

1. Download the **ZYNQMP common image** file from the [AMD Download Page](https://account.amd.com/en/forms/downloads/xef.html?filename=xilinx-zynqmp-common-v2025.1_05221048.tar.gz).

2. Unpack the downloaded archive. The package contains the common images and the sysroot installer:
   ```bash
   tar -xzf xilinx-zynqmp-common-v2025.1_05221048.tar.gz
   ```

3. Install the sysroot:
   ```bash
   cd xilinx-zynqmp-common-v2025.1
   ./sdk.sh -y -d .
   ```

4. Verify that the sysroot is available in the `xilinx-zynqmp-common-v2025.1/sysroots/cortexa72-cortexa53-amd-linux/` directory.

---

### <a id="create_a_project_application"></a>Create an Application Project

Once the sysroot is installed, create an application project in Vitis:

1. Launch the Vitis Unified IDE.

2. Select **File -> New Component -> Application** *(or open **View -> Examples** and click **Create System Project from Template** if starting from an AMD example such as `vadd`)*.

3. **Name and Location:** Enter the component name and project location, then click **Next**.

4. **Select Platform:** Click **Add repository** (or the **+** icon), browse to the Aldec platform directory, select the platform, and click **Next**.

5. **Select Domain** Select the Linux domain targeting cortex-a53, then click Next.

6. **Sysroot & Linux Images:** Specify the paths from [Install Sysroot and Common Images](#install_sysroot):
   - **Sysroot:** `<path>/xilinx-zynqmp-common-v2025.1/sysroots/cortexa72-cortexa53-amd-linux`
   - **RootFS:** `<path>/xilinx-zynqmp-common-v2025.1/rootfs.ext4`
   - **Kernel Image:** `<path>/xilinx-zynqmp-common-v2025.1/Image`
   
   Click **Next**.

7. **Add Source Files:** Add your application source files (or leave blank to add them later), then click **Next**.

8. **Summary:** Review the configuration summary and click **Finish**.

9. In the **Flow** panel, select the **Hardware** build target and build the component.

10. Copy the built files to an SD card and boot the Aldec TySOM board.

    For example, if you selected the **Hardware** build configuration for a project named `vadd_test`, the output files are located in:
    `vadd_test/build/hw/package/sd_card/`

    By default, this directory does not include the root filesystem. Use `sd_card.img` from `vadd_test/build/hw/package/` to flash the memory card, as it contains both the boot and root filesystem partitions.

    Flash the memory card using [Balena Etcher](https://etcher.balena.io/), `dd`, or a similar imaging tool. For more details, refer to the [AMD Vitis Documentation](https://docs.amd.com/r/2025.1-English/ug1701-vitis-accelerated-embedded/Running-an-Application-on-the-Board).

    > **Note:** After making subsequent modifications to the project, rebuild it and update the SD card's boot partition with the updated files from `vadd_test/build/hw/package/sd_card/`.