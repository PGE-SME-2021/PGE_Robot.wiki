# Custom Messages

Custom messages are usefull if you want to controll the way you send and receive your data.

## Create msg files

Every single message is included inside a package so you have to get inside the folder of a package and create a `msg` folder. Then, you can create a file with `.msg` extension. It is a good practice to name this file with camel case convention (it means WordsLikThisOne)

```bash
mkdir msg/
touch msg/MyMessage.msg
```

## Message structure

Inside the `.msg` file you can just type the data and how they are going to be called (like attributes in onjects). Here's an exemple

```
string string_data
int32 battery_level
float32 speed
```

## Install dependencies

You have to modify the `CMakeList.txt` file of your package. Be sure next lines are not commented

```
find_package(
	roscpp
	rospy
	)
...
add_message_file(
	FILE
	MyMessage.msg
	)
...
generate_messages(
	DEPENDENCIES
	std_msgs
	)
...
catkin_pakage(
	CATKIN_DEPENDS roscpp rospy message_runtime
	)
```

Then add next lines to your `package.xml` file

```
<build_depend> message_generation </build_depend>
<exec_depend> message_runtime </exec_depend>
<build_export_depend> message_runtime </build_export_depend>
```

Finally you have to execute `catkin_make` and that's it.
