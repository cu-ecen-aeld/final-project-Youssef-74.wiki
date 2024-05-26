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

    Yocto: For creating the custom embedded Linux image.
    Python-CAN: For simulating CAN bus communication in Python.
    SocketCAN: Linux kernel modules and utilities for CAN bus communication.
    Mosquitto: Open source MQTT broker.
    Node.js: For developing the web server.
    React/Vue.js: For developing the web-based user interface.
    Paho MQTT C++: For MQTT client integration in the IoT gateway.

# Previously Discussed Content

Content Reused:

    Yocto: Previously used in assignments to build custom Linux images.

# New Content

**New Content Covered:**
    SocketCAN: Discussed in lectures on CAN bus communication.
    MQTT: Covered in lectures and assignments related to IoT communication protocols.
    Python-CAN: Implementation of CAN communication in Python for simulating IoT devices.
    WebSocket: For real-time communication between the web server and web interface.
    React/Vue.js: Development of dynamic and responsive web interfaces.

**Items Not Yet Discussed:**

    Advanced MQTT usage: Using MQTT for real-time data streaming and handling large numbers of devices.
    Integration of multiple communication protocols: Combining CAN and MQTT in a single project.

Shared Material

Shared Material:

    Portions of the project may leverage previous coursework on embedded systems and IoT protocols.
    Previous examples and templates from assignments on Buildroot and SocketCAN.

Source Code Organization

Repositories:

    Buildroot Repository: Hosted at [GitHub link for Buildroot repo] (replace with actual link).
    ApplicationX Repository: Hosted at [GitHub link for ApplicationX repo] (replace with actual link).

Additional Repositories:

    Web Server and UI Repository: For Node.js and React/Vue.js code.

Team project members:
the only member is me Youssef Hasan (Youssef-74)

Schedule Page

Shared Schedule Page: The detailed project schedule can be found at [Link to shared schedule wiki page] (https://github.com/users/Youssef-74/projects/5/views/1?groupedBy%5BcolumnId%5D=112487283).
