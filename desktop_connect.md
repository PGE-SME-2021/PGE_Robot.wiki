# Connect Multiple ROS Machines

## Update ros variables

First of all, you have to start a terminal in your remote machine and run `roscore`.


Then you have to open a new terminal and change the MASTER URI to the main ros machine and export the IP of this machine. Next few lines will work if you are connected to the raspberry via their hotspot.

```bash
export ROS_MASTER_URI=http://10.42.0.1:11311
export ROS_IP=`hostname -I`
```

## Modify hosts file

Go to the file `/etc/hosts` and add next line below localhost's line

```
10.42.0.1	ubiquityrobot.local
```

If you are not connected to the raspberry you just have to replace `10.42.0.1` by the actuall IP of your main ros machine. 

## Load all local variables

Everytime you open a new terminal you will end up typing a lot of commands to load all enviromental variables, if you want a shortcut you can copy and paste next line.
```bash
echo 'alias ros-venv="source /opt/ros/noetic/setup.bash && export ROS_MASTER_URI=http://10.42.0.1:11311 && export ROS_IP=`hostname -I`"' >> ~/.bashrc
```
Next time you open a new terminal you can just type `ros-venv` and it will load all variables for you.

You can change the ros version if you a different one and the ros master as well in `~/.bashrc` file.
