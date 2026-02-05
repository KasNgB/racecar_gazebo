# Gazebo

## 🎓 About

This repository was developed for FSAI-Helix. It simulates an Ackermann-steered vehicle equipped with an RGB-D camera.
The simulation environment is powered by Gazebo, which handles physics and world dynamics, while RViz2 is used to visualize the vehicle, its sensors, and the camera outputs in real time.

## 📚 Requirements

To use this package, you'll need the following:

- Linux Ubuntu 22.04.5
- ROS2 Humble Hawksbill
- Gazebo Fortress

**Install all the following ros2 humble packages:**

```bash
sudo apt install -y \
     ros-humble-ros2-controllers \
     ros-humble-ros2-control \
     ros-humble-gz-ros2-control \
     ros-humble-ros-gz \
     ros-humble-ros-gz-bridge \
     ros-humble-joint-state-publisher \
     ros-humble-robot-state-publisher \
     ros-humble-xacro \
```

## 🛠️ Linux Setup

### Clone the Repository

Clone this repository. 
```bash
cd <path_to_your_workspace>
git clone https://github.com/Helix-FS-AI/Gazebo.git
```

### Build the Package
Source the ROS 2 environment and build the package:

```bash
source /opt/ros/humble/setup.bash
cd <path_to_your_workspace>
colcon build
```


### Add environment variable

Add this line in your ~/.bashrc file to use premade models from fuel:

```bash
export IGN_GAZEBO_RESOURCE_PATH="/home/<path_to_repo>/Gazebo/ros2_ws/fsai_sim/worlds/imported_models"
```

## 🚀 Usage

### Launch the Vehicle

After building the package, launch the ```vehicle.launch.py``` file from the ```fsai_sim``` package:

```bash
source /opt/ros/humble/setup.bash
cd <path_to_your_workspace>
source install/setup.bash
ros2 launch fsai_sim vehicle.launch.py
```

#### Arguments

To launch the robot in a specified world with a custom initial pose, run the ```vehicle.launch.py``` file and specify the world path and robot pose arguments.

- **world**: Path to the world file
- **x**: Initial x-coordinate of the robot
- **y**: Initial y-coordinate of the robot
- **z**: Initial z-coordinate of the robot
- **R**: Initial roll orientation
- **P**: Initial pitch orientation
- **Y**: Initial yaw orientation

In the following example, the robot starts at position (x, y, z) = (1.0, 2.0, 0.5) with a yaw of 1.57 radians in the specified world:

```bash
ros2 launch fsai_sim vehicle.launch.py world:=/path_to_world/world.sdf x:=1.0 y:=2.0 z:=0.5 R:=0.0 P:=0.0 Y:=1.57
```

### Control the Vehicle

#### Topics

The vehicle can be controlled by publishing the steering angle in radians and velocity in meters per second to the respective topics:

```bash
/steering_angle
/velocity
```

#### Example of usage

```bash
ros2 topic pub /velocity std_msgs/msg/Float64 "data: 1.0"
ros2 topic pub /steering_angle std_msgs/msg/Float64 "data: 0.5"
```

### Configure world file 

#### About `default.sdf`
 
This world file provides a minimal environment that includes an asphalt plane, a physics block, and the required plugins. All listed plugins are essential for the program to function correctly.

For simplicity, cones are not included in this version. See the section below for details on how to add them.

#### Set up cones 

- **Add directly to the SDF file**: Define cone models and their positions manually within your ```.sdf``` world file to have them appear automatically when the simulation starts.
```html
<include>
    <name><object_name></name>
    <pose><x_y_z_roll_pitch_yaw></pose>
    <uri>
        model://<model_name_in_imported_models_folder>
    </uri>
</include>
```

- **Place cones manually in Gazebo**: Use the Resource Spawner tool (accessible via the three-dot menu in the upper-right corner of the Gazebo window) to insert and position cone models interactively during the simulation.

