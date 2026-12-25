# Real-Time-Data-Acquisition-System-
A hardware-and-software setup that measures real-world physical signals—like temperature, pressure, voltage, strain, or vibration—and converts them into digital data a computer or microcontroller can store, display, and analyze.

Project Overview :-

The Real-Time Data Acquisition System is an embedded systems project developed using the LPC2129 ARM7 microcontroller. The system continuously monitors and acquires real-time data from various sensors, such as temperature, light intensity, voltage, and other analog inputs. The LPC2129 microcontroller reads sensor values through its built-in ADC channels and processes the collected data using Embedded C programming. UART serial communication is implemented for transmitting and monitoring the processed sensor data using Keil µVision IDE simulation and debugging tools. External interrupts are used to handle event-based operations. The project demonstrates real-time data acquisition, sensor interfacing, ADC conversion, UART communication, interrupt handling, and embedded system programming.

Components Used :-

- LPC2129 ARM7 Microcontroller
- LPC2129 Development Board
- Temperature Sensor (LM35)
- Light Dependent Resistor (LDR)
- Potentiometer
- Voltage Sensor
- UART Serial Communication Interface
- LEDs
- Connecting Wires
- Power Supply

Software Used :-

- Embedded C
- Keil µVision IDE
- Flash Magic
- Proteus (for circuit simulation, if used)

Build and Run :-
Embedded System (LPC2129)

1. Open the project in Keil µVision.
2. Select the LPC2129 ARM7 microcontroller.
3. Add the required ADC, UART, GPIO, and interrupt driver source files.
4. Configure ADC channels for real-time sensor data acquisition.
5. Initialize GPIO pins for LED indications.
6. Configure external interrupts for event-based operations.
7. Initialize UART communication and configure the baud rate.
8. Read analog sensor values using the ADC.
9. Process the acquired sensor data using Embedded C.
10. Build the project and generate the HEX file.
11. Program the LPC2129 microcontroller using Flash Magic.
12. Connect the sensors to the development board and verify real-time data acquisition.

Keil µVision System :-

1. Open the embedded project in Keil µVision IDE.
2. Configure the LPC2129 microcontroller and required peripheral settings.
3. Compile and build the Embedded C program.
4. Use the Keil debugging environment to monitor program execution.
5. Monitor ADC values and processed sensor data using debugging tools.
6. Verify temperature, light intensity, voltage, and other sensor readings.
7. Test UART communication using the available simulation or debugging facilities.
8. Verify the real-time data acquisition functionality.

Features :-

- Real-time sensor data acquisition and monitoring.
- Temperature measurement using the LM35 sensor.
- Light intensity monitoring using an LDR sensor.
- Analog voltage measurement using a potentiometer.
- ADC-based analog-to-digital conversion.
- Continuous acquisition and processing of sensor values.
- UART-based serial data transmission.
- Sensor data monitoring using Keil µVision debugging tools.
- External interrupt handling for event-based operations.
- GPIO-based LED indication.
- Modular Embedded C driver development.
- Efficient sensor interfacing using the LPC2129 ARM7 microcontroller.

Project Objective :-

The main objective of this project is to develop a Real-Time Data Acquisition System using the LPC2129 ARM7 microcontroller. The system continuously collects data from multiple sensors, converts analog signals into digital values using ADC channels, and processes the acquired data using Embedded C programming. Keil µVision IDE is used for program development, compilation, simulation, and debugging. The project aims to provide accurate and reliable sensor data acquisition, reduce manual monitoring, and demonstrate embedded system concepts such as ADC interfacing, UART communication, GPIO control, and external interrupt handling.
