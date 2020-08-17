**NOTE:** This build guide is valid for the projects found in the `/projects` folder.

### Prerequisites

Before generating the binaries, it is required to define some paths that are mandatory when using the provided Makefile. Those paths give access to certain utilities and compilers that come with the carrier's SDK and are used in the building process.

The following example displays the usage of the environment scripts.

Supposing the SDK is installed on C:\ drive, the folders would be organized in a similar structure:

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
When adding the SDK's utilities path to the _PATH_ envvar, the following scripts come in handy:

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Run powershell as administrator`

***Intel***
```shell
PS C:\> cd .\no-OS\tools\scripts\platform\intel\
PS C:\no-OS\tools\scripts\platform\altera> .\environment.bat C:\intelFpga 18.1
```

***Xilinx***
```shell
PS C:\> cd .\no-OS\tools\scripts\platform\xilinx\
PS C:\no-OS\tools\scripts\platform\xilinx> .\environment.ps1  C:\Xilinx 2017.4
```
or
```shell
PS C:\no-OS\tools\scripts\platform\xilinx> .\environment.ps1  C:\Xilinx 2018.3
```

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `After setting the environment variables, open another shell instance`

### Compiling the sources

Go in the project directory that should be built.
```shell
PS C:\> cd .\no-OS\projects\adrv9009\
PS C:\no-OS\projects\adrv9009> Get-ChildItem -name
Makefile
profiles
src
src.mk
```
Copy the generated hardware files (hdf/sof & sopcinfo) in the project folder and run make.

***Intel***
```shell
PS C:\no-OS\projects\adrv9009> Get-ChildItem -name
profiles
src
adrv9009_a10gx.sof
Makefile
settings
src.mk
system_bd.sopcinfo
PS C:\no-OS\projects\adrv9009> make

...

```
***Xilinx***
```shell
PS C:\no-OS\projects\adrv9009> Get-ChildItem -name
Makefile
profiles
src
src.mk
system_top.hdf
PS C:\no-OS\projects\adrv9009> make

...

```

Now, after the project has been succesfully compiled, the output folder will look like the following:

```shell
PS C:\no-OS\projects\adrv9009> Get-ChildItem .\build\ -name
app
bsp
obj
tmp
release.elf
```

Additionaly, after the .elf file has been generated, the software can be uploaded to the board:

```
PS C:\no-OS\projects\adrv9009> make run

...

```