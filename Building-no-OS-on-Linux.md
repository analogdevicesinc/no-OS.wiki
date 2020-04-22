**NOTE:** This build guide is valid for the projects found in the `/projects` folder. 

Please visit https://wiki.analog.com/resources/fpga/no-os_make/software_setup for building other projects from the no-OS repository.
 
### Prerequisites

Before generating the binaries, it is required to define some paths that are mandatory when using the provided Makefile. Those paths give access to certain utilities and compilers that come with the carrier's SDK and are used in the building process.

The following example presents the usage of the environment scripts.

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
When adding the SDK's utilities path to the _PATH_ envvar, the following scripts come in handy:

***Intel***
```shell
sergiu@analog:~$ cd no-OS/tools/scripts/platform/intel/
sergiu@analog:~/no-OS/tools/scripts/platform/intel$ source environment.sh /tools/intelFPGA/ 18.1
```

***Xilinx***
```shell
sergiu@analog:~$ cd no-OS/tools/scripts/platform/xilinx/
sergiu@analog:~/no-OS/tools/scripts/platform/xilinx$ source environment.sh /tools/Xilinx/ 2017.4
```
or
```shell
sergiu@analog:~/no-OS/tools/scripts/platform/xilinx$ source environment.sh /tools/Xilinx/ 2018.3
```

### Compiling the sources

Go in the project directory that should be built.
```shell
sergiu@analog:~$ cd no-OS/projects/adrv9009/
sergiu@analog:~/no-OS/projects/adrv9009$ ls
Makefile  profiles  src  src.mk
```
Copy the generated hardware files (hdf/sof & sopcinfo) in the project folder and run make.

***Intel***
```shell
sergiu@analog:~/no-OS/projects/adrv9009$ ls
Makefile  profiles  src  src.mk  system_bd.sopcinfo  adrv9009_a10gx.sof	
sergiu@analog:~/no-OS/projects/adrv9009$ make

...

```
***Xilinx***
```shell
sergiu@analog:~/no-OS/projects/adrv9009$ ls
Makefile  profiles  src  src.mk system_top.hdf
sergiu@analog:~/no-OS/projects/adrv9009$ make

...

```

Now, after the project has been succesfully compiled, the output folder will look like the following:

```shell
sergiu@analog:~/no-OS/projects/adrv9009$ tree build -L 1
build
├── app
├── bsp
├── obj
├── release.elf
└── tmp
```

Additionaly, after the .elf file has been generated, the software can be uploaded to the board:

```
sergiu@analog:~/no-OS/projects/adrv9009$ make run

...

```
