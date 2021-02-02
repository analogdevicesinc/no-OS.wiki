**NOTE:** This build guide is valid for the projects found in the `/projects` folder.

### Prerequisites

Before generating the binaries, it is required to define some paths that are mandatory when using the provided Makefile. Those paths give access to certain utilities and compilers that come with the carrier's SDK and are used in the building process.

Supposing the SDK is installed on `C:` drive, the folders would be organized in a similar structure:

```
C:\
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
Use the following commands in a regular `cmd` shell to prepare your shell PATH for building no-OS projects:

***Intel***
```shell
> .\no-OS\tools\scripts\platform\altera\environment.bat C:\intelFpga 18.1
```

***Xilinx***
```shell
> C:\Xilinx\SDK\2018.3\settings64.bat
```
For more information, consult [the Xilinx documentation](https://www.xilinx.com/support/answers/47821.html).
Note that Xilinx SDK versions 2018.3 or earlier don't properly set up the PATH so that you may use `make` command provided with the SDK. If this is the case, please manually add the following to your Windows PATH or install `make` for Windows of your choice:
```
C:\Xilinx\SDK\2018.3\gnuwin\bin
```

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `If using PowerShell instead of cmd, open another shell instance after running the above scripts`

### Compiling the sources

Go in the project directory that should be built.
```shell
> cd .\no-OS\projects\adrv9009\
```

It should contain make-related files and source files:
```shell
.\no-OS\projects\adrv9009\
├── Makefile
├── profiles
├── src
└── src.mk
```
Copy the generated hardware files (`.hdf` for Xilinx, `.sof` and `.sopcinfo` for Intel) in the project folder and build the project.

***Intel***
```shell
.\no-OS\projects\adrv9009\
├── Makefile
├── profiles
├── src
├── src.mk
├── system_bd.sopcinfo
└── adrv9009_a10gx.sof

> make LEGACY_BUILD=y
```

***Xilinx***
```shell
.\no-OS\projects\adrv9009\
├── Makefile
├── profiles
├── src
├── src.mk
└── system_top.hdf

> make
```

The build process creates a `build\` directory in the project folder which contains the generated SDK project. You may copy this whole directory elsewhere and use it as the starting point for your own custom project.
```shell
build
├── app
├── bsp
├── obj
├── release.elf
└── tmp
```

Once the `.elf` file has been generated under `build\`, make sure the board is powered on, JTAG cable connected and use the following command to upload the program to the board:

```shell
> make run
```

If you choose to work with the IDE, you may open the generated SDK project with the XSDK:
```
# Xilinx:
> xsdk -workspace=build
```