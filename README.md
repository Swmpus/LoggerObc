# Flight Logger OBC Software Project

The software to run on the on board computer (rp2350 / pico 2w) for a model rocket with the primary mission of logging the attitude and flight over the whole flight.

## Build

From inside the build directory, in the x64 Native Tools Command Prompt

cmake -G "Visual Studio 18 2026" ../source

cmake --build . --config Release

"Release/main.exe"

## Design

The primary OBC is a rpi pico 2 w, the ground station will be a portable Linux machine. The ground station will be responsible for pre flight checks, mode management, and data retrieval. There will also be another software for visualising the flight data. The OBC is responsible for communicating with and logging the data from two sensor breakout boards: MPU-6050 and BMP280. These will be hardware driven on seperate PIO chips on the pico.

### PICO and General Behaviour

The pico will orchestrate the sensors, logging and mode transitions. The pico has 2 CPU cores. The first will handle the WiFi interface, mode management and other tasks that do not require real time management. The second will handle communicating with the sensors and storing their measurements in real time. This is because the sensor measurements must be stored in a timely manner, or the buffers will overflow. The sensors must also receive instructions in good order or the rocket will fail to complete its mission specifiation.

In pre-flight mode it will have the sensors powered off to preserve battery on the launch pad. It will be visible as a WiFi network and broadcasting status reports at 1hz. When the ground station sends a mode transition request, it will transition to the logging mode and assume it is in flight. This will happen immediately before launch.

While transitioning to the logging mode, the sensors will be activated and configured to read and store the sensor values at regular intervals. The status reports will continue, though it is not expected that they will be received after liftoff. It is only to guarantee the correct functioning of the rocket in the logging mode while still on the pad to potentially abort the launch. 

If the launch is aborted via a mode transition command at this stage then the pico will return to the pre-flight mode.

In the logging mode the two main sensors will be driven by PIO and DMA on the two PIO chips seperately. The data will be deposited into array buffers on the pico. Those buffers will then be regularly depsited into the QSPI flash. At a rough estimate (50hz BMP280, 500hz MPU6050, 1 byte header, 32 bit timestamp) the system will be able to log 6.5 minutes of flight data before filling the memory. When the memory is filled, or if a mode transition commands it, the pico will enter post flight mode.

In post flight mode, the regular status telemetry will be sent, and there will be an interface to retrieve the stored flight data.

### MPU 6050

The MPU-6050 provides a 3 axis MEMS accelerometer and 3 axis MEMS gyroscope, each with variable ranges. 112 bits of data in 14 bytes.

This will be set up to poll the sensors at 500hz (2ms interval). The data must be recorded frequently as the attitude of the rocket develops with time.

There will be a DMA buffer for sending to the sensor and also receiving from the sensor. There will be a PIO state machine for I2C communications with the sensor.

### BMP 280

The BMP280 provides a pressure, temperature and altitude measurement. 40 bits of data in 6 bytes (48 bits 0 padded on the bus)

This will be set up to poll the sensors at 50hz (20ms interval). The pressure and temperature do not change at a rate faster than 20ms.

There will be a DMA buffer for sending to the sensor and also receiving from the sensor. There will be a PIO state machine for I2C communications with the sensor.
