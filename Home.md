### Before building:

Clone this repository:
```
git clone https://github.com/analogdevicesinc/no-OS
```
This repo is using different submodules, so depending of your needs you should initialize some of them:

- **Tinyiiod**: To use projects which support iio
```
  git submodule update --init libraries/stm32/STM32CubeF4
```
- **Mqtt client**: To use projects that are using the mqtt client to connect to an mqtt borker
```
  git submodule update --init libraries/mqtt/paho.mqtt.embedded-c
```
- **MbedTLS**: To use the network layer with TLS integrated
```
  git submodule update --init libraries/mbedtls
```

### Contents
1. Building projects for xilinx and altera platforms:
   - In windows: https://github.com/analogdevicesinc/no-OS/wiki/Building-no-OS-on-Windows
   - In linux: https://github.com/analogdevicesinc/no-OS/wiki/Building-no-OS-on-Linux
2. Building projects for aducm3029:
   - https://github.com/analogdevicesinc/no-OS/wiki/Building-aducm3029-project-(Windows-and-Linux)
3. Post build steps for ZCU102
   - https://github.com/analogdevicesinc/no-OS/wiki/Post-build-steps
4. Coding style guidelines for no-os development:
   - https://github.com/analogdevicesinc/no-OS/wiki/Code-Style-guidelines
 
