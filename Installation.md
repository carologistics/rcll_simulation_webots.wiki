### Installation Premise
This repository has been tested on ROS2 Jazzy and with Webots 2023b. It is recommended to use the same versions to avoid any issues.

These instructions assume that you have already installed ROS2 Jazzy on your machine. If not, please follow the recommended ubuntu installation tutorial.

Create a ROS2 workspace. Once you have created the workspace, clone this repository in the source folder of your workspace.
### Nav2 Installation:
```
sudo apt install ros-<ros2-distro>-navigation2
sudo apt install ros-<ros2-distro>-nav2-bringup
```


### Workspace Setup:
ATTENTION: These commands assume that you have created a workspace called "ros2/robotino_sim_ws" in your home directory. If you used a different directory or name, please adjust the commands accordingly.

After installing ROS2 and creating the workspace, clone this repository in your workspace:

```bash
mkdir -p ~/ros2/robotino_sim_ws/src
cd ~/ros2/robotino_sim_ws/src
git clone https://github.com/carologistics/rcll_simulation_webots.git
vcs import --recursive . < rcll_simulation_webots/dependencies.repos
touch ros2-robotino/rto_node/AMENT_IGNORE
cd  ~/ros2/robotino_sim_ws/src/rcll_simulation_webots
git fetch
git checkout sborse/odom_fix
```
Install the binary dependencies by running the following command in the root of your workspace:

```bash
cd ~/ros2/robotino_sim_ws
rosdep init
rosdep update

sudo apt update

rosdep install --from-paths src/rcll_simulation_webots --ignore-src -r -y --rosdistro jazzy
```


If all dependencies are already installed, you should see the message "All required rosdeps installed successfully."

### Building:
To build the workspace, run the following commands:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/ros2/robotino_sim_ws/
colcon build --symlink-install
source install/setup.bash
```


