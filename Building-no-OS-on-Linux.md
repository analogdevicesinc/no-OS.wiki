**NOTE:** This build guide is valid for the projects found in the `/projects` folder. 

Please visit https://wiki.analog.com/resources/fpga/no-os_make/software_setup for building other projects from the no-OS repository.
 
### Build Prerequisites

Prior to building a no-OS project, it is required to set up some environment variables so that the build process may find the necessary tools (compiler, linker, SDK etc.).

Use the following commands to prepare your environment for building no-OS projects:

#### Intel

Assuming the SDK is installed at this path:

```shell
/path/to/intel
└── intelFPGA
    └── 18.1
```

```shell
$ source no-OS/tools/scripts/platform/intel/environment.sh /path/to/intel/intelFPGA 18.1
```

#### Xilinx

Assuming the SDK is installed at this path:

```shell
/path/to/xilinx
└── Xilinx
    ├── DocNav
    ├── Downloads
    ├── SDK
    │   ├── 2017.4
    │   └── 2018.3
    ├── Vivado
    │   ├── 2017.4
    │   └── 2018.3
    └── xic
```

```shell
$ source /path/to/xilinx/Xilinx/SDK/2018.3/settings64.sh
```

For more information, consult the [Xilinx documentation](https://www.xilinx.com/support/answers/47821.html).

#### STM32
Download your relevant STM32Cube package by cloning from STMicroelectronics github repo:
```shell
$ cd /path/to/stm32cube
$ git clone https://github.com/STMicroelectronics/STM32CubeF4.git
$ tree .
/path/to/stm32cube
├── STM32CubeF0
├── STM32CubeF4
├── STM32CubeL0
└── STM32CubeL1
```
```shell
$ export STM32CUBE=/path/to/stm32cube
```

### Building a project

Go in the project directory that should be built.

```shell
$ cd no-OS/projects/adrv9009/
$ ls
Makefile  profiles  src  src.mk
```
#### Intel
Copy the `.sof` and `.sopcinfo` in the project folder.

```shell
$ ls
Makefile  profiles  src  src.mk  system_bd.sopcinfo  adrv9009_a10gx.sof	
$ make

# Alternatively you may select a .sopcinfo file explicitly by:
$ make HARDWARE=path/to/system_bd.sopcinfo
```

#### Xilinx

Copy the `.hdf` in the project folder.

```shell
$ ls
Makefile  profiles  src  src.mk system_top.hdf
$ make

# Alternatively you may select an .hdf file explicitly by:
$ make HARDWARE=path/to/file.hdf
```

#### STM32
```shell
$ make PLATFORM=stm32
```

The build process creates a `build/` directory in the project folder:

```shell
$ tree build -L 1
build
├── app
├── bsp
├── obj
├── release.elf
└── tmp
```

### Debugging/Running

Once the .elf file has been generated, make sure the board is powered on, JTAG cable connected and use the following commands to upload the program to the board or debug:

#### Intel

Upload binary to target:
```shell
$ make run
```

#### Xilinx
Upload binary to target:
```shell
$ make run
```

Launch XSDK to be able to debug graphically:
```shell
$ xsdk -workspace=build
```

#### STM32
In order to run/debug on STM32 from command line, the makefile targets make use of the STM32CubeIDE modified version of `openocd` and a stock `arm-none-eabi-gdb`. Make sure you have them installed.

Assuming you've installed the STM32CubeIDE to `/opt/stm32cubeide` directory, use (and possibly adapt) the following commands:
```shell
$ export OPENOCD_BIN=/opt/stm32cubeide/plugins/com.st.stm32cube.ide.mcu.externaltools.openocd.linux64_1.5.0.202011040924/tools/bin
$ export OPENOCD_SCRIPTS=/opt/stm32cubeide/plugins/com.st.stm32cube.ide.mcu.debug.openocd_1.5.0.202011091203/resources/openocd/st_scripts
```

Now you may run/debug with:
```shell
$ make PLATFORM=stm32 run
$ make PLATFORM=stm32 debug
```
