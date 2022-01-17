# Compile a package

In order to compile and execute a package you have to have to place yourself at the root of your catkin ws and run the compile routine.

```bash
cd ~/catkin_ws/
catkin_compiler
source devel/setup.bash
```

This way you are ready to run your package with `rosrun` program

```bash
rosrun <package_name> <script>
```
