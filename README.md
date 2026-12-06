# Additional-software

다른 로봇에도 붙여 쓸 수 있게 USB 릴레이 제어를 ROS 2 패키지로 따로 모았습니다. 릴레이 1~3은 빨강·노랑·초록 신호에, 4번은 계속 켜기와 점멸을 바꾸는 데 썼습니다. 파일과 토픽 명령 예시는 [패키지 README](ros2/usb_relay_controller/README.md)에 있습니다.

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
