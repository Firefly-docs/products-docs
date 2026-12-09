# Quick Start

## Power On [step]

The image below shows the power connector of the AIO-3572Q38. Connect the power adapter to this connector (subject to the power adapter included with the product):

<center><img alt="AIO-3572Q38 power connector" src="../../../../common_img/quick_start/dc_12v_bare_board.png" width="202"></center>

<Callout title="Cannot power on?" type="warn">If the device has an auto_pwr DIP switch, it must be set to ON before power-on. If the device cannot power on, first check whether the switch is set to ON. The switch position in the image below is correct:</Callout>

<center><img alt="auto_pwr DIP switch correct position example" src="../../../../common_img/quick_start/auto_pwr.png" width="1018"></center>

AIO-3572Q38 boots as soon as power is connected. The boot logo appears during startup:

<Callout title="Note" type="info">Some platforms may have no boot logo — refer to your actual display.</Callout>

<center><img alt="Firefly" src="../../../../common_img/quick_start/firefly_logo.png" width="1006"></center>

The system enters the desktop after booting completes.

## System Login [step]

<CodeBlockTabs defaultValue="Linux">
  <CodeBlockTabsList>
    <CodeBlockTabsTrigger value="Linux">Linux</CodeBlockTabsTrigger>
  </CodeBlockTabsList>

  <CodeBlockTab value="Linux">
    The image below shows the Linux system of AIO-3572Q38 (GNOME desktop) as an example. Please refer to the actual display for other platforms or graphics frameworks:

    <img alt="Linux desktop" src="../../../../rk3572_img/AIO-3572Q38/quick_start_linux_desktop.jpg" width="800">

    ### 1. Account and Password

    | Platform | Account | Password |
    |---|---|---|
    | Rockchip | `firefly` | `firefly` |
    | Sophgo | `linaro` | `linaro` |
    | Qualcomm | `firefly` | `firefly` |
    | NVIDIA | `nvidia` | `nvidia` |
    | SpacemiT | `firefly` | `firefly` |

    Root passwords are not set by default on these firmwares: run `sudo passwd root` after login to set one. If a firmware has set a root password, it is the same as the normal user password of that platform.

    ### 2. Choose a Login Method

    - **MIPI display + mouse and keyboard**: open a terminal on the desktop to start development
    - **Debug UART**: log in to the command line through the J3 debug UART at 1500000 baud. For details, refer to [Debug Usage](../hardware_usage/usb_to_ttl.md)
    - **ADB**: connect through the Type-C interface. For details, refer to [ADB Usage](../hardware_usage/android_adb_use.md)
    - For the locations of the debug interfaces, refer to the debug / adb chapters in Hardware Usage
    - A few headless products (such as the 3576Q38 and 1126BQ38 series) must be accessed through the debug serial port or ADB

    ### 3. SSH Remote Login (Optional)

    SSH is a common network login method. The device uses a dynamic IP by default. Log in through one of the methods above first, configure a static IP for the device, and then connect with SSH:

    ```text
    ssh firefly@<device static IP>
    ```

    ### 4. Application Development

    For Linux application development, refer to the community document [Ubuntu/Debian Development Guide](https://community.t-firefly.com/docs/software/os-guide/Ubuntu-Debian/ubuntu-login).

    <Callout title="Do not run a full system upgrade" type="warn">

    Do not run `sudo apt-get upgrade`, `sudo apt full-upgrade`, or `sudo do-release-upgrade`. These are embedded products with highly customized kernels and operating systems; running upgrade is very likely to break system dependencies and cause system malfunctions.

    </Callout>

  </CodeBlockTab>

</CodeBlockTabs>

## Application Development Collections [step]

### Application Software Development Collection

The application software development collection diagram is as follows; click the link below to enter:

<center><img alt="Application software development collection" src="../../../../rk3572_img/common/app_dev_collection_en.png" width="800"></center>

<center>[Application Software Development Collection](https://community.t-firefly.com/docs#software-os-guide)</center>

### AI Development Collection

The AI development collection diagram is as follows:

<center><img alt="AI development collection" src="../../../../rk3572_img/common/ai_dev_collection_en.png" width="800"></center>

<center>[AI Development Collection](https://community.t-firefly.com/docs#ai)</center>

<Callout title="Tip: LlamaPi" type="idea">

LlamaPi is a large-model deployment and management tool developed by the Firefly AI team, supporting Linux systems only. It targets edge devices with LLM inference capability, helping users deploy and manage open-source large models locally and provide inference capability to third-party applications through an OpenAI-compatible API for fast local AI deployment.

</Callout>

## System and BSP Development [step]

For system and BSP development (source code, compilation, firmware flashing), refer to the Software Development chapters:

- [Compile Linux firmware](../software_development/linux/linux_compile.md)
