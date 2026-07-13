Welcome to the **no-OS** wiki, Analog Devices' bare-metal software framework.

no-OS started as a result of customers' need to configure ADI's hardware components from bare-metal software environments. What began as a request for software drivers has grown into a complete framework that generates full applications, highly customizable according to users' requirements. It provides:

- **Platform-agnostic device drivers** for ADI components that run without an operating system.
- **A hardware abstraction layer** so the same driver works across Xilinx, Intel, Maxim, STM32, ADuCM3029, Raspberry Pi Pico and more.
- **Ready-to-build project examples** you can flash to supported evaluation boards to get started quickly.

> **Note:** We are migrating the no-OS documentation from [wiki.analog.com](https://wiki.analog.com/resources/no-os) to the [GitHub Pages site](https://analogdevicesinc.github.io/no-OS/). New content lives there — please prefer it over the older wiki pages.

### Getting started

New to no-OS? Follow these steps:

1. **Clone the repository** with the `--recursive` flag to pull in all submodules:

   ```
   git clone --recursive https://github.com/analogdevicesinc/no-OS
   ```

2. **Set up your toolchain and build** by following the [Build Guide](https://analogdevicesinc.github.io/no-OS/build_guide.html) for your platform.

3. **Pick a project** from the [projects list](https://analogdevicesinc.github.io/no-OS/projects_doc.html) that matches your evaluation board, then build and flash it.

4. **Explore the drivers** you need in the [drivers list](https://analogdevicesinc.github.io/no-OS/drivers_doc.html).

### Documentation

Full documentation is hosted at [analogdevicesinc.github.io/no-OS](https://analogdevicesinc.github.io/no-OS/):

- [Build Guide](https://analogdevicesinc.github.io/no-OS/build_guide.html) — set up your toolchain and build no-OS for your platform.
- [Projects list](https://analogdevicesinc.github.io/no-OS/projects_doc.html) — ready-to-build example projects, grouped by application area.
- [Drivers list](https://analogdevicesinc.github.io/no-OS/drivers_doc.html) — reference documentation for every no-OS device driver.
- [Drivers guide](https://analogdevicesinc.github.io/no-OS/drivers_guide.html) — how no-OS drivers are structured and how to create or port one.
- [Contributing](https://analogdevicesinc.github.io/no-OS/contributing.html) — submission checklist and coding style for pull requests.

Code documentation is automatically generated using Doxygen and is available at [no-OS GitHub Pages](https://analogdevicesinc.github.io/no-OS/doxygen/).

### Support

Feel free to ask any question at [EngineerZone](https://ez.analog.com/linux-device-drivers/microcontroller-no-os-drivers/f/q-a).
