# FreiCAR: a self-driving model car

Lab course project at the University of Freiburg, October 2024 to February 2025, built in a team of three with C++ and ROS.

We taught a real model car to drive by itself on a taped track, from raw measurements to planning a route and following the lanes.

![Our car driving on the track](media/driving.gif)

## How it works

1. **Control.** Pure Pursuit steers towards a point ahead on the path, and a PID controller keeps the speed.
2. **Map.** From recorded positions along the lane borders, we built a map with the road, its lanes and the intersections.
3. **Lane graph.** Every lane is a node. Edges connect the lanes that a car may really drive one after the other.
4. **Route.** Uniform Cost Search finds the shortest way from start to goal on this graph.
5. **Driving.** On the real track, the car also uses its camera to follow the lane, stop at stop signs and react to obstacles.

![The map, the middle line of each lane and the connections, shown in RViz](media/map.gif)

The first version of the map used OpenCV images. For the second one we wrote most steps ourselves on a grid map, with multithreading and fewer points. That made the main stages 30 to 35% faster.

![The car stops for an obstacle and drives on when the way is free](media/obstacle.gif)

## Credits

This was teamwork by Emad Alkhashab, Sarieh Serdar and Reddyi Sai Tapasvy Kasaba Sai.

[FreiCAR: Practical Autonomous Driving](https://rl.informatik.uni-freiburg.de/teaching/ws24/freicar) is a lab course by the Robot Learning Lab at the University of Freiburg. The car, the track and the base software were provided by the course.

This repository describes our project and shows the results. The code is in the repositories of the course and is not included here.

More about the project: https://tapasvyksrs.github.io/projects/robotics.html
