Welcome to the Unity-Autonomous-Vehicle-Scenario wiki!

In this wiki page we keep our weekly progress up-to-date.

**Week 3**
* This week we mainly tried to get familiar with working with Unity. We read parts of the ReadMe and tried to change things within Unity.
* During the tutorial session we decided to get an overview of the separate elements that are needed in order to run the scenario and prioritized each of them. The description can be read beneath this text. We also brainstormed about different scenarios and what different things are possible to show within each scenario.

Elements of the scenario:
1. Vehicle 1 moves towards a stopped car.
2. Vehicle 2 (we are in vehicle 2) follows vehicle 1.
3. Vehicle 1 swerves last minute to avoid the standing still car.
4. Vehicle 2 has to make a decision.
5. Vehicle 3 is driving next to vehicle 2 at the same speed.
6. Vehicle 2 is not able to swerve and has to apply an emergency brake.

Prioritized elements to implement:
1. Vehicle 2 driving and making emergency brake. 
2. Vehicle 1 driving and making a lane change.
3. Spawn static vehicle.
4. Vehicle 3 constant trajectory.

**Week 4**

Figured out how to:
- Create a separate base experiment folder
- edit a vehicle's trajectory
- spawn vehicles and passengers
- custom spawn point
- vehicle stop with/without user input

To-Do
- Spawn separate vehicle with our defined path
- play around with vehicle speeds/accelerations/deceleration

-> created four different test folders for each to work on
Test 1: Bas
Test 2: Max
Test 3: Olivier
Test 4: Deveshwer

Test 2 -> run as pedestrian you can see the vehicle drive past

Test 1 (Bas): I have finished the test to the extent that the autonomous car is able to drive the full starting curve onto the highway smoothly. Also, it changes lane in order to enter the highway after this. It then drives straightforward on the highway. This means the next element of the scenario is able to be added.


**Week 5**

Unity Progress:
- Test 1: Successful merge onto highway with a leading car and existing car on the highway

To-Do:

- Test 3: change vehicle skins
- Test 2: implement successful emergency brake

**Week 6**

Our idea is to join multiple situations in one scenario. Have the vehicle do one successful merge, and then an emergency brake due to traffic. In order to implement this we need to:
- add a traffic jam
- add the trajectories for the vehicles involved
most importantly we are going to try to change the HMI to pop up green when the AV merges, and red when it brakes. 
For this we need to enter the scripts of the HMI manager, we have tried initially but it doesn't seem so clear what can trigger a state change for the HMI. 


**Week 7**

To-Do:

- Vehicle traffic jam
- Copy Vehicle on highway that's in the side view mirror (make it stop once we pass)
- Make leading car brake
- Change trajectory of our vehicle to swerve once, then brake once it hits the traffic jam

