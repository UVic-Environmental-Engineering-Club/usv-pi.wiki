# Objective of Unmanned Surface Vehicle (USV)

The full project description can be found [here](https://docs.google.com/document/d/124rE3a2MLw22eQLZW2Z3YfgvdMJBBpMAnq2KrGkdH5E/edit?usp=sharing).

A quick summary is for the USV to autonomously collect microplastics around the shoreline by following a route provided to it by the ground station. The plastic is filtered using a novel design by our team (UVEEC). After this proof of concept, we want this project to be able to be scaled to have a fleet of ships that can be controlled on a single ground station. That's why cellular was chosen for the mode of communication between the software components.

# Software Data Flow

![Software Data Flow Diagram](https://github.com/UVic-Environmental-Engineering-Club/USV-Pi/blob/main/assets/software_data_flow.png?raw=true)

The project structure is made up of three components:

1. Raspberry Pi: on the (USV)
2. WebSocket Server: in the cloud
3. Ground Station: ran locally on a laptop

***Note:*** The reason for running the ground station locally is to lower costs by not serving it through the cloud.

An example of a scenario controlling the USV is:
1. A user sets a route on the ground station and it's transmitted through the WebSocket server to the Pi.
2. The user starts the route.
3. The USV starts sending commands to the motors and rudders.
4. The USV receives sensor data.
5. The data is logged then sent to the WebSocket server.
6. The WebSocket server receives it and sends it to all ground stations connected.

# [Raspberry Pi](https://github.com/UVic-Environmental-Engineering-Club/USV-Pi)

The USV holds many sensors that communicate with a microcontroller managed by the firmware team. The microcontroller is like a black box for the software team that sends sensor data and receives commands.
 
The purpose of the Pi is to communicate serially with the microcontroller, receive and send data from the WebSocket server, manage collision detection (via sonar), autonomously drive to routes provided by the ground station, and keep logs.

Software on the Pi is written in Python, is event-driven, and uses the [multi-processing](https://docs.python.org/3/library/multiprocessing.html) module from python.

# [WebSocket Server](https://github.com/UVic-Environmental-Engineering-Club/USV-Server)

The WebSocket ([Socket.io](https://socket.io)) Server using [express](http://expressjs.com) is written in Typescript and is intended to be very minimalistic. It simply authenticates the boat and ground station when they are connected and keeps logs of data. The server will relay information from the USV and ground station and vice versa.

# [Ground Station](https://github.com/UVic-Environmental-Engineering-Club/USV-Ground-Station)

The mocked-up Figma can be found [here](https://www.figma.com/file/KwBBNtbOjbW7ulZv6U8vtd/Untitled?node-id=0%3A1) and is still being drafted.

The ground station is a single-page react application written in TypeScript, and it needs to be able to set and delete route points, clear the route, view logs, and pause/start the USV.


