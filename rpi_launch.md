# Launch files

Launch files are handy when you want to run many nodes and roscore with a single terminal.

## Create launch files

To create a launch file you have to create a launch folder in your pakcage folder and then create a file with `.launch` extension.

```bash
mkdir launch/
touch launch/my_file.launch
```

## Launch file structure

```
<launch>

<node pkg="<pkg-name>" name="<node-name" type="<script-file-name" output="screen">
</node>

<node pkg="<pkg-name>" name="<node-name" type="<script-file-name" output="screen">
</node>

...

</launch>
```

You can write as many nodes as you want. You can also add as many launch files as you want if you need. 

## Run launch file

To run this file you have to compile with catkin and run next line in a terminal.

```bash
roslaunch <pkg-name> <launch_file>
```
