**NOTE:** This build guide is valid for the projects found in the `/projects` folder. 

Please visit https://wiki.analog.com/resources/fpga/no-os_make/software_setup for building other projects from the no-OS repository.
 
### Prerequisites

Before generating the binaries, it is required to define some paths that are mandatory when using the provided Makefile. Those paths give access to certain utilities and compilers that come with the carrier's SDK and are used in the building process.

Supposing the SDK is installed in /tools directory, the folders would be organized in a similar structure:

```
tools
├── intelFPGA
│   └── 18.1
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
Use the following commands to prepare your shell _PATH_ for building no-OS projects:

***Intel***
```shell
$ source no-OS/tools/scripts/platform/intel/environment.sh /tools/intelFPGA 18.1
```

***Xilinx***

```shell
$ source /tools/Xilinx/SDK/2018.3/settings64.sh
```

For more information, consult the [Xilinx documentation](https://www.xilinx.com/support/answers/47821.html).

### Compiling the sources

Go in the project directory that should be built.
```shell
$ cd no-OS/projects/adrv9009/
$ ls
Makefile  profiles  src  src.mk
```
Copy the generated hardware files (`.hdf` for Xilinx, `.sof` and `.sopcinfo` for Intel) in the project folder and build the project.

***Intel***
```shell
$ ls
Makefile  profiles  src  src.mk  system_bd.sopcinfo  adrv9009_a10gx.sof	
$ make

# Alternatively you may select a .sopcinfo file explicitly by:
$ make HARDWARE=path/to/system_bd.sopcinfo
```
***Xilinx***
```shell
$ ls
Makefile  profiles  src  src.mk system_top.hdf
$ make

# Alternatively you may select an .hdf file explicitly by:
$ make HARDWARE=path/to/file.hdf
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

Once the .elf file has been generated, make sure the board is powered on, JTAG cable connected and use the following command to upload the program to the board:
```
$ make run
```

If you choose to work with the IDE, you may open the generated SDK project with the XSDK:
```
# Xilinx:
$ xsdk -workspace=build
```
