This project demonstrates how to retrieve data from Noitom motion capture devices using the MocapApi library and control Axis Studio for recording start and stop functions.

## Project Overview

This project provides a graphical interface application for controlling Noitom motion capture devices to perform recording and stop operations. It communicates with motion capture devices based on the MocapApi library and offers an intuitive user interface for executing basic control commands.

## Directory Structure

```
.
├── 3rdparty
│   └── MocapApi
│       ├── include
│       │   └── MocapApi
│       │       └── MocapApi.h
│       ├── mocap_api.py
│       └── setup.py
├── python_command
│   ├── config.py
│   ├── gui_mocap_controller.py
│   └── mocap_control.py
└── README.md
```

## Features

- Graphical user interface for controlling motion capture devices
- Start/Stop motion recording functionality
- Communication with motion capture server via UDP protocol
- Real-time status information display
- Error handling and logging

## Environment Requirements

- Python 3.x
- Tkinter (usually installed with Python)
- Noitom motion capture devices and related software (Axis Studio)

## Installation Steps

1. Ensure Python 3.x is installed
2. Install the MocapApi library:
   ```bash
   cd 3rdparty/MocapApi
   pip install -e .
   ```
3. Ensure motion capture devices and related software are properly installed and configured

## Configuration Instructions

Configure the following parameters in [python_command/config.py](python_command/config.py):

- `SERVER_IP`: Motion capture server IP address
- `SERVER_PORT`: Motion capture server port
- `CLIENT_IP`: Client IP address
- `CLIENT_PORT`: Client port

## Axis Studio
### Launch *Axis Studio* and open a motion data file
You can see the 3D model in Axis Studio moving, as shown below:

   ![launch_axis_studio](img/launch_axis_studio.gif)

### Configure *BVH Broadcasting*

Open the settings dialog, select BVH Broadcasting and enable it:

Fill in the Local Address with the IP of the Windows computer running Axis Studio, and the Destination Address with the IP of the Linux computer running the ROS node.

For the other parts marked in red, please fill them out strictly according to the illustration.

![bvh_edit](img/bvh_edit.png)

> In the settings page, select "BVH Data Broadcast", which has two options: BVH-Capture and BVH-Edit. BVH-Capture is used to obtain real-time motion data, while BVH-Edit is used to obtain motion data from recorded playback. During testing, please select BVH-Capture.

## Usage

Run the graphical interface controller:
```bash
cd python_command
python gui_mocap_controller.py
```

The interface will display the following buttons:
- Start Recording: Begin recording motion
- Stop Recording: Stop recording motion
- Clear Log: Clear log information
- Exit: Exit the program

## Core Modules

### [mocap_control.py](python_command/mocap_control.py)
Core module for motion capture device control, responsible for communicating with MocapApi, handling device connections, command sending, and data reception.

### [gui_mocap_controller.py](python_command/gui_mocap_controller.py)
Graphical user interface module, providing an intuitive operation interface and status display.

### [config.py](python_command/config.py)
Configuration file containing network parameters and message type definitions.

## Working Principle

1. The program initializes MCPApplication and establishes a connection with the motion capture server upon startup
2. Receives motion capture data via UDP protocol
3. Users send start/stop recording commands through the GUI interface
4. The program processes status information and error messages returned by the device
5. All status information is displayed in real-time in the log area

## Notes

1. Ensure the motion capture device is properly connected and running before use
2. Configure the correct server and client IP addresses and ports
3. Ensure the firewall allows UDP communication
4. Do not close the motion capture device software while the program is running