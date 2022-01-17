![pid](https://classes.cs.uchicago.edu/archive/2021/winter/20600-1/img/class_meetings/03/line_follower_demo.gif)

See CMSC [CMSC 20600 page for background](https://classes.cs.uchicago.edu/archive/2021/winter/20600-1/class_meeting_03.html) on a PID controller.



## Launching

To run the simulation, open two terminal tabs. Remember to source the `pe-tutorials` setup file with `source ./setup.bash`.

In one type: 

```
ros2 launch line_follower robot-and-line_world.launch.py
``` 

In the other do:

```
ros2 run line_follower line_follower
```
Two windows should appear, one Gazebo, the other the robot's front-facing camera.