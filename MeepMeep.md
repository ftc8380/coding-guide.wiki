While the hardware team builds the robot, you can start getting accustomed to Roadrunner with the help of a tool called [MeepMeep](https://github.com/noahbres/meepmeep). MeepMeep should be already installed on 8380's custom SDK's, but instructions on installing it if it isn't there will follow.

## Running MeepMeep
Provided it's already installed, just go to the top right of Android Studio where it says **TeamCode**. Change it to something like **TrajectoryPlanner** or **MeepMeepTesting**

![TrajectoryPlanner](https://user-images.githubusercontent.com/48189055/190920023-53a32b37-1e67-4f80-afdd-66437ac839f2.png)

Now hit the green play button. If all goes well, a window will soon pop up with a moving robot. Awesome!

## Testing trajectories
Now try to find the TrajectoryPlanner or MeepMeepTesting class in the project view on the left:

![Planner class](https://user-images.githubusercontent.com/48189055/190920120-89d71717-fb9c-43b8-ac4e-3b38470a2534.png)

You'll know that you've found the right file if you see code like
```java
RoadRunnerBotEntity myBot = new DefaultBotBuilder(meepMeep)
                // Set bot constraints: maxVel, maxAccel, maxAngVel, maxAngAccel, track width
                .setConstraints(60, 60, Math.toRadians(180), Math.toRadians(180), 15)
                .followTrajectorySequence(drive ->
                        drive.trajectorySequenceBuilder(new Pose2d(0, 0, 0))
                                .forward(30)
                                .turn(Math.toRadians(90))
                                .forward(30)
                                .turn(Math.toRadians(90))
                                .forward(30)
                                .turn(Math.toRadians(90))
                                .forward(30)
                                .turn(Math.toRadians(90))
                                .build()
                );
```
 
## Trajectories

Read these parts of the Roadrunner guide, in order:
- [Trajectories Overview](https://learnroadrunner.com/trajectories.html)
- [Trajectory Sequence](https://learnroadrunner.com/trajectory-sequence.html)

The [TrajectoryBuilder function list](https://learnroadrunner.com/trajectorybuilder-functions.html) will be your reference.

See what you can do with MeepMeep! Ask the lead programmer for help as needed.