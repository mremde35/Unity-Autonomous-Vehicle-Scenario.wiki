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

We are figuring out how to create a scenario that can capture autonomous vehicle impact theories. It is important that our scenario makes the user think about why the vehicle is making the decision it is making and how the vehicle could improve the situation and comfort of the driver, while most importantly improving safety on the road systems.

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

Developments:
The test is now able to be run with a pedestrian and using the pedestrian's view, the situation can be looked at from the outside.
Another development is that the autonomous car is able to drive the full starting curve onto the highway smoothly. Also, it changes lane in order to enter the highway after this. It then drives straightforward on the highway. This means the next element of the scenario is able to be added.

**week 5**

After some initial feedback and considerations we have decided to change our approach to the scenario slightly. We are going for a sort of 2-in-1 scenario that can accurately model our autonomous scenario and incorporate a couple more aspects so that we can elaborate on the impact a bit more. The scenario now works like this:
1. User vehicle merges onto the highway with a car infront of it (lead car)
2. Successful merge
3. Lead vehicle brakes because of an upcoming traffic jam
4. User vehicle swerves to next lane because it's free
5. User vehicle has to brake because traffic is also backed up in the middle lane and can't swerve because the left lane is blocked
6. end scenario

**Week 6**

The cars' trajectories have been implemented and need some slight tweaking. Some vehicles need to be added that are already on the highway. Some need to be added that block our car from merging.

Feedback:
The guest lecturer suggested changing the HMI colors in accordance to the situation the vehicle is in. They said they would like to have a green HMI to know the vehicle is in control of the situation. This is a good base for exploration. Using different colors to see how people feel while they are being driven by an autonomous vehicle. So we will implement this.

To-Do:

Test 3: change vehicle skins

Test 2: implement successful emergency brake -> very important for our scenario in order to accurately create an emergency situation

Implement HMI and change location

**Week 7**

Developments

- changed the HMI to the inside of the vehicle. This way the HMI does not block the view of the road. The HMI location was initially to display messages to pedestrians so this way the focus is on the passenger inside the vehicle. 
- added a danger HMI sign and a green HMI. Now the passenger can get an idea for what the car is doing, which situation the car is in. 

- adding more vehicles with trajectories. Currently working on implementing a traffic jam to make the scenario a bit more realistic. If the user sees more cars, it is more accurate to catch the feeling of stress with many different vehicles around.

- Middle lane now has a warning triangle 50m ahead of stopped car that the car has to be able to recognize that it doesn't stop because of a car, but it can detect the object and knows the connotation of this warning triangle

- Changed some car colors around in order to add in some variation and maybe even a small level of distraction.

- Adding in a distraction on the bridge. This is designed to pull the viewers attention to the bridge and away from the traffic situation. This would add in the feeling of looking back down and suddenly feeling surprised by the stationary vehicles.