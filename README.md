# Additional Software

Robot and hardware support software that is useful across projects.

This repository is organized by software type so new tools can be added without
mixing them into robot-specific repositories.

## Layout

```text
ros2/
  usb_relay_controller/   ROS 2 package for DCTTech/JK USBRelay4 HID relay modules
docs/
  repository_layout.md    Folder policy for future software additions
```

## Current Packages

### ROS 2 USB Relay Controller

Path:

```text
ros2/usb_relay_controller
```

Purpose:

```text
Control one or two USBRelay4 modules from ROS 2 topics.
```

Relay map:

```text
Relay 1 -> red lamp
Relay 2 -> yellow lamp
Relay 3 -> green lamp
Relay 4 ON  -> NO, steady mode
Relay 4 OFF -> NC, blink mode
```

Quick build:

```bash
cd ~/ros2_ws/src
git clone git@github.com:gamsaon/Additional-software.git additional_software
cd ~/ros2_ws
colcon build --packages-select usb_relay_controller
source install/setup.bash
```

See [ros2/usb_relay_controller/README.md](ros2/usb_relay_controller/README.md)
for command examples and udev setup.
