# Overview

The project aims to develop an IoT gateway that interfaces with simulated IoT devices using the CAN protocol. The gateway processes the CAN data and publishes it to an MQTT broker. A web server subscribes to the MQTT topics and displays the data in real-time using a web-based user interface. This project enhances skills in embedded Linux, CAN communication, MQTT protocol, and web development.

## Goals and Motivation

    Goals: To create a functional IoT gateway capable of receiving, processing, and transmitting sensor data in real-time.
    Motivation: To gain hands-on experience with embedded systems, communication protocols, and data visualization techniques, preparing for future projects and professional roles in IoT and embedded systems.

## Block Diagram
+----------------------+         +--------------------+         +--------------------+         +---------------------+
| Simulated IoT        |         | IoT Gateway        |         | MQTT Broker        |         | Web Server          |
| Devices              |         |                    |         | (Mosquitto)        |         | (Node.js)           |
| (Python, CAN)        |         | (C++, CAN, MQTT)   |         |                    |         |                     |
|                      |         |                    |         |                    |         |                     |
| Generate and send    |         | Receive and process|         | Distribute messages|         | Subscribe to MQTT   |
| CAN messages         +-------> | CAN messages       +-------> | from IoT gateway   +-------> | topics and broadcast|
|                      |         | Publish to MQTT    |         |                    |         | via WebSockets      |
+----------------------+         +--------------------+         +--------------------+         +---------------------+
                                                                                                             |
                                                                                                             |
                                                                                                             v
                                                                                                    +--------------------+
                                                                                                    | Web Interface      |
                                                                                                    | (React/Vue.js)     |
                                                                                                    |                    |
                                                                                                    | Display sensor data|
                                                                                                    +--------------------+

# Target Build System

**Build System:** The project will use Buildroot to create a customized Linux distribution for the IoT gateway. Buildroot is chosen for its simplicity and efficiency in generating embedded Linux systems.
# Hardware Platform

**Hardware Platform: **The project will be developed and tested using QEMU to simulate the embedded environment. No physical hardware will be used. This approach allows easy testing and development of embedded applications.

    Support Documentation: For QEMU setup and configuration, refer to the [QEMU Documentation](https://qemu.readthedocs.io/en/latest/).
# Open Source Projects Used

**Open Source Projects:**

    1. Yocto: For creating the custom embedded Linux image.
    2. Python-CAN: For simulating CAN bus communication in Python.
    3. SocketCAN: Linux kernel modules and utilities for CAN bus communication.
    4. Mosquitto: Open source MQTT broker.
    5. Node.js: For developing the web server.
    6. React/Vue.js: For developing the web-based user interface.
    7. Paho MQTT C++: For MQTT client integration in the IoT gateway.

# Previously Discussed Content

Content Reused:

    Yocto: Previously used in assignments to build custom Linux images.

# New Content

**New Content Covered:**
1. SocketCAN: Discussed in lectures on CAN bus communication.
2. MQTT: Covered in lectures and assignments related to IoT communication protocols.
3. Python-CAN: Implementation of CAN communication in Python for simulating IoT devices.
4. WebSocket: For real-time communication between the web server and web interface.
5. React/Vue.js: Development of dynamic and responsive web interfaces.

**Items Not Yet Discussed:**

    1. Advanced MQTT usage: Using MQTT for real-time data streaming and handling large numbers of devices.
    2. Integration of multiple communication protocols: Combining CAN and MQTT in a single project.

Shared Material

Shared Material:

    1. Portions of the project may leverage previous coursework on embedded systems and IoT protocols.
    2. Previous examples and templates from assignments on Buildroot and SocketCAN.

Source Code Organization

Repositories:

    1. Yocto Repository: Hosted at [GitHub link for Buildroot repo] ().
    2. ApplicationX Repository: Hosted at [GitHub link for ApplicationX repo] ().

Additional Repositories:

    Web Server and UI Repository: For Node.js and React/Vue.js code.

Team project members:
the only member is me Youssef Hasan (Youssef-74)

Schedule Page

Shared Schedule Page: The detailed project schedule can be found at [schedule wiki page](https://github.com/users/Youssef-74/projects/5/views/1?groupedBy%5BcolumnId%5D=112487283).
