# 🐢 TurtleSim ROS 2
This project demonstrates how to control a turtle using the TurtleSim simulator in ROS 2 (Humble) on Ubuntu 22.04 running in VirtualBox. It involves launching the simulator, running the keyboard teleoperation node, and observing the turtle’s movement on screen.
## 🧰 Requirements 

	•	Ubuntu 22.04 (Virtual Machine or Native)
 
	•	ROS 2 Humble installed
 
	•	TurtleSim package installed:

 sudo apt install ros-humble-turtlesim

 	•	Terminal access
  
	•	Keyboard for manual control

 ## 🚀 How to Run
 
 1. Source ROS 2 setup file:

source /opt/ros/humble/setup.bash

2. Launch the TurtleSim node:

ros2 run turtlesim turtlesim_node

This command launches the main simulation window and spawns the turtle at the center (x=5.544, y=5.544, theta=0.0).
![image](https://github.com/user-attachments/assets/80cb0b2b-ac08-4444-9b40-5e3746eea133)

3. Run the keyboard teleoperation node:

ros2 run turtlesim turtle_teleop_key

This opens a new terminal where you can control the turtle using your keyboard.

![image](https://github.com/user-attachments/assets/a9020045-5839-48e2-abce-db6752d5f310)
## ✅ Expected Output


•	A blue simulation window with a turtle in the center.

• Turtle moves and draws lines based on your key inputs.

•	Terminal logs show turtle position and movement events.
