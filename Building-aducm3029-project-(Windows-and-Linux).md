**NOTE**: This build guide is valid for the projects found in the /projects folder.

## Prerequisites
* [No-OS repository](https://github.com/analogdevicesinc/no-OS)
  *  No-OS should be downloaded in a path without spaces.

* [CrossCore® Embedded Studio](https://wiki.analog.com/resources/eval/user-guides/eval-adicup3029/tools/cces_setup_guide):
  * It is preferred to be installed in a path without spaces. (In Windows by default spaces are used)
  * Otherwise, `>make install_dfp` should be called (this rule will copy the required files to No-Os/tools/scripts/platform/aducm3029/dfp_drivers/ and make will use the one from there).

* **ADuCM302x Device Family Pack (DFP)** and **ADICUP3029 Board Support Pack (BSP)**
  * A guide of how to install them can be found here: [how_to_install_or_upgrade_packs_for_cces](https://wiki.analog.com/resources/eval/user-guides/eval-adicup3029/tools/cces_user_guide#how_to_install_or_upgrade_packs_for_cces)

* [Git](https://git-scm.com/downloads) (optional)
  * Used to automatically download necessary sub-modules

## Preview of a clean project.
```
no-OS\projects\aducm_blinky_example
|
|   Makefile
|   pinmux_config.c
|   src.mk
|
\---app_src
        blinky_example.c
```
* app_src: Directory where sources of the main application are located
* src.mk: Used to select the dependencies needed by the project.
* pinmux_config.c: Pin configuration file for the aducm3029 board. This file will update the empty one generated in the CCES project

## Creating CCES project.
`>make project`
* Creates a CCES project with the name of the current directory (_aducm_blinky_example_) in _aducm_project_ folder.
* To open the project in CCES, select the workspace at `no-OS/projects` or import the project from `aducm_project` in your workspace
* _Note_: The command will not work if the workspace is opened by CCES. Close CCES to run the command.
* _Note_: To create the project again, it needs to be removed from the CCES workspace first.

## Building project.

Build it from CCES

or

`>make -j`
* Creates the CCES project if it doesn't exist
* Creates a _aducm_build_ directory for binary files
* Creates a _project_name_.hex file that can be uploaded to the board

## Run project.

Run it from CCES

or

`>make run`
* Builds the sources to create the _project_name_.hex file
* Uploads the _project_name_.hex file to the board

## Other Makefile rules:
* `clean` : Removes _project_name.hex_ and _aducm_build_ directory
* `re` : make clean then make
* `clean_all` : make clean and remove CCES project (needs to be removed from workspace manually too)
* `ra` : make clean_all then make
* `libs` : Build libraries selected in src.mk 
* `clean_libs` : Call clean rule for used libraries
* `project_run` : Same as run but using the binary form the CCES project folder.
* `build_project` : Same as pressing the build button inCCES.
* `update_project` : If updates happens in _srk.mk_, this rule needs to be used to update projects dependencies accordingly.

## Common issues
* Makefiles searches for the CCES_HOME in its default installation directory. It may happen that multiple version are installed and may not work. To select a CCES_HOME run the following command:
  * `set CCES_HOME=c:\Analog Devices\CrossCore Embedded Studio 2.8.0` (Windows)
  * `export CCES_HOME=/opt/analog/cces/2.9.2` (Linux)
* Adding libraries from command line to CCES project is not working properly. In order to overcome that:
  * Right click on project -> properties -> C/C++ Build -> Settings -> Tool Settings -> CrossCore GCC ARM Embedded C Linker
  * Move the text from "Additional Options" (for example: -lmqtt -L"path_to_mqqt_lib") to their corresponding fields in Libraries:
    * Add _path_to_mqtt_lib_ to _Library search directories(-L)_
    * Add _mqtt_ to to _Additional libraries(-l)_