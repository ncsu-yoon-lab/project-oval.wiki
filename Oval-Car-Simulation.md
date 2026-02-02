# Oval Car Webots Simulation
Reading this page is a good perquisite for install and usage: [ros2 webots docs](https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Simulation-Webots.html)


This page documents how to install Webots, configure ROS 2 Humble Webots support, build the Oval car simulation, and run it.

This guide assumes:
- You are running **Ubuntu 22.04**
- **ROS 2 Humble** is already installed and sourced
- You have a ROS 2 workspace with the `project-oval` package checked out from the **car-sim GitHub branch**

---

## 1. Install Webots (Ubuntu)
NOTE: I came up with this install guide after installing it myself, so it needs to be tested again for accuracy. For the most up to date guide on how to install webots, look here first: [webots install guide](cyberbotics.com/doc/guide/installation-procedure)

Webots is **not** installed via apt by default. Use the official Cyberbotics repository.

### 1.1 Add Webots APT repository

```bash
sudo apt update
sudo apt install -y software-properties-common wget
wget -qO- https://cyberbotics.com/Cyberbotics.asc | sudo apt-key add -
sudo add-apt-repository "deb https://cyberbotics.com/debian/ binary-amd64/"
```

### 1.2 Install Webots

```bash
sudo apt update
sudo apt install -y webots
```

Verify installation:

```bash
webots --version
```

---

## 2. Install Webots ROS 2 Driver (Humble)

Webots communicates with ROS through the **webots_ros2** driver packages.

```bash
sudo apt update
sudo apt install -y ros-humble-webots-ros2
```

Verify:

```bash
ros2 pkg list | grep webots
```

---

## 3. Workspace Setup

Your ROS 2 workspace should contain `project-oval` from the **car-sim** branch:

```text
ros_ws/
├── src/
│   └── project-oval/
└── install/
```

Install missing dependencies if needed:

```bash
cd ~/ros_ws
rosdep install --from-paths src --ignore-src -r -y
```

---

## 4. Build Instructions

From the workspace root:

```bash
colcon build --packages-select project-oval --symlink-install
```

Then source:

```bash
source install/setup.bash
```

---

## 5. Launching the Simulation

Launch files live here:

```text
install/project-oval/share/project-oval/launch/
```

Start the simulation:

```bash
ros2 launch project-oval car_sim_launch.py
```

This launches:
- Webots
- The Oval car model
- The simulated driver node

The car currently only has a lidar sensor (gps will be added soon).

You can run:
`bash
ros2 topic list
`

and see the ros2 topics the simulation is current supporting:
```
/brake
/parameter_events
/remove_urdf_robot
/rosout
/scan
/scan/point_cloud
/xbox_controller/mode
/xbox_controller/steer
/xbox_controller/throttle
```

Moreover, you can see the lidar data being collected within the sim via:
```bash
ros2 topic echo /scan
```
---

## 6. Driver Node Overview

The simulated driver node mirrors the real vehicle driver as closely as possible.

### Inputs

The driver node consumes:
- **Throttle**
- **Steer**

These are converted into left/right wheel commands using a differential (arcade) drive model.

### Extending Controls

Any node that publishes compatible throttle and steer topics can control the car:
- Xbox controller
- Autonomous planners
- Scripted publishers
- Telemetry tools

---

## 7. Worlds

Currently available worlds:

- **`test_world`**
  - Simplified Oval car model
  - Includes a lidar scanner

---

## 8. Testing That It Works (Xbox Controller)

This section verifies that the simulation responds correctly to real control input.

### 8.1 Connect Xbox Controller

Plug in or pair an Xbox controller.

Confirm Linux sees it:

```bash
ls /dev/input/js*
```

You should see at least one device (e.g. `/dev/input/js0`).

---

### 8.2 Run ROS 2 Joy Node

In a new terminal (with ROS sourced):

```bash
ros2 run joy joy_node
```

Verify joystick messages:

```bash
ros2 topic echo /joy
```

Moving sticks and pressing buttons should update the output.

---

### 8.3 Run Xbox Controller Node

From the directory containing the controller script:

```bash
python3 xbox_controller_node.py
```

This node:
- Subscribes to `/joy`
- Publishes throttle and steer commands
- Toggles manual/auto mode

---

### 8.4 Verify Vehicle Motion

With all nodes running:
- Move the **left stick** → throttle forward/reverse
- Move the **right stick** → steering
- The simulated car should move and turn in Webots

You can also inspect topics:

```bash
ros2 topic echo /xbox_controller/throttle
ros2 topic echo /xbox_controller/steer
```

---

## 9. Next Steps

Planned integrations:

- **Pure Pursuit**
  - Path-following controller
  - Curvature-based steering

- **Gemini Steering**
  - High-level autonomous commands
  - Direct driver-node integration

---

## Notes

- This simulation is under active development
- Interfaces may change
- Keep your branch up to date