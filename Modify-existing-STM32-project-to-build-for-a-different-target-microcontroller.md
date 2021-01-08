Provided you start from an existing no-OS project that builds for STM32 using `make PLATFORM=stm32`, you may perhaps want to modify the project to run on a different target microcontroller. Let's assume you already have installed STM32CubeIDE and use `projects/iio_demo` as our example.

1. Use STM32CubeIDE to choose your target microcontroller, configure it using the Device Configuration Tool (a.k.a. CubeMX) and generate code. 

2. The generated code will have the following structure:
```
├── Core
│   ├── Inc
│   │   ├── main.h
│   │   ├── stm32f4xx_hal_conf.h
│   │   └── stm32f4xx_it.h
│   ├── Src
│   │   ├── main.c
│   │   ├── stm32f4xx_hal_msp.c
│   │   ├── stm32f4xx_it.c
│   │   ├── syscalls.c
│   │   ├── sysmem.c
│   │   └── system_stm32f4xx.c
│   └── Startup
│       └── startup_stm32f446retx.s
...
```
Copy these generated files and replace the relevant ones in the no-OS project, as shown below:

```
├── src
│   ├── app
│   │   ├── app_config.h
│   │   ├── main.c
│   │   └── parameters.h
│   ├── hal
│   │   ├── main.h # <---------------------- \
│   │   ├── stm32f4xx_hal_conf.h <---------- |
│   │   ├── stm32f4xx_hal_msp.c <----------- |
│   │   ├── stm32f4xx_it.c <---------------- |
│   │   ├── stm32f4xx_it.h <---------------- |
│   │   ├── stm32_hal.h <------------------- |
│   │   ├── sysmem.c <---------------------- | Files to be replaced. 
│   │   └── system_stm32f4xx.c <------------ | 
│   ├── linker                               |
│   │   ├── STM32F446RETX_FLASH.ld <-------- | 
│   │   └── STM32F446RETX_RAM.ld <---------- |
│   └── startup                              |
│       └── startup_stm32f446retx.s <------- /
├── src.mk
...
```

3. Adapt `src.mk` if there are name changes (typically the startup .s script and the linked .ld scripts).
4. Adapt `Makefile` and explicitly specify your new target microcontroller:

```
ifeq (stm32,$(PLATFORM))
CFLAGS = -DSTM32F446xx
CHIPNAME = STM32F446RETx
endif
```

5. The code generation using STM32CubeIDE creates a new `SystemClock_Config()` function in main.c. Replace the no-OS project `SystemClock_Config()` implementation with the generated one. This function is called at the initialization phase of `main()` and is vital for proper system clocks configuration.

At this point you should be able to `make PLATFORM=stm32` and build for your new target.

