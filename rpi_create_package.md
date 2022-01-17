# Create a node

For creating a node in our raspberry pi you have to go to the ros workspace `~/catkin_ws/` and got to our source folder. Inside the source folder we will wirte all our code.

```bash
cd ~/catkin_ws/src/
```

Then you have to write next command

```bash
catkin_create_pkg <package_name> rospy roscpp
```

`rospy roscpp` command let the package creator knows that we will use python (`rospy`) and C++ (`roscpp`)
