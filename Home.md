**Welcome to the Unity-Autonomous-Vehicle-Scenario wiki!**
Weekly updates can be found in the folder 'weekly updates'

**Introduction**

This is an autonomous vehicle scenario developed in Unity by 4 TU/Eindhoven students for the class Automotive Societal Factors.

**Disclaimer:** This is not a programming course, it's a course meant to show the potential impact autonomous vehicles can have on our society. According to this, the Unity scenario could look much prettier and be much more refined, but the purpose is to show the concept, and not how good we are at using the program.

The scenario goes as follows:
1. You are sitting in an autonomous vehicle which is merging on to the highway
2. There is a vehicle in front, which all of a sudden comes to a stop due to an obstacle on the highway (traffic jam)
3. your vehicle merges because the left lane is free. 
4. However, the vehicle then encounters the traffic jam again in the new lane. This time it is a vehicle that is broken down and has a warning triangle set down 30m behind it. Your vehicle must brake because the left lane is not free.

During the scenario you may encounter certain distractions. These are designed to show that, while your gaze may wander, the computer is always focused on the scenario in front of it.

There is a Human-Machine-Interface in the vehicle. It can be off, show a danger or an "all-clear".

**Danger:**
<img width="990" alt="Screenshot 2024-10-18 at 14 30 01" src="https://github.com/user-attachments/assets/2cb74f40-0847-4bb3-bde4-1453827009b8">

**"All-Clear":**
<img width="997" alt="Screenshot 2024-10-18 at 14 29 49" src="https://github.com/user-attachments/assets/8c781e64-62d9-4e7d-b8b7-82f0233f580e">

Following theories are explored:
- effect of HMI color on situational perception of passenger 
- in what ways could the vehicle handle the emergency situation better than a human driver?
- Effect of visual distractions on the user

The user is asked to explain their feeling in the car.

Following questions can be used to get an accurate overview of the user's experience: 
- Do you think the vehicle handled the situation well?
- What would you have done differently?
- Did you feel safe?
- Were you aware of the danger of the situation?
- Do you want to be aware of the danger? 
- Should it be green during emergency braking to show that the car is handling the situation? 

**Visual Distraction**

We incorporated a visual distraction for the passenger on the bridge. There is a farmer's protest that is designed to capture the passenger's attention in order to show that you (as a passenger) would get distracted, whereas the vehicle would not be bothered by it. By adding this we aim to create a surprise effect that many people who cause crashes have, due to being distracted by something.

![WhatsApp Image 2024-10-23 at 11 55 11](https://github.com/user-attachments/assets/8742bbd5-e60f-43d5-bc38-c9ff9c9c9058)


**HMI Design**

Our Human-Machine Interface communicates the vehicle's status and potential dangers to passengers. We've implemented two primary states: a "Danger" alert displayed in red, and an "All-Clear" signal in green. This color scheme was chosen based on color associations in traffic systems like stop lights and stop signs, where red typically indicates danger or the need to stop and green signifies safety or permission to proceed. The simplicity of the design aims to convey information to the passenger quickly and clearly, which is important for the passenger/user to feel safe and want to use the HAD system. We considered maybe using green as a way to show that even in an emergency situation  the car communicates that it is in control, but we feel that it is more appropriate to show that the passenger might be in danger and can prepare (potentially by bracing for impact). Our design aligns with current trends in autonomous vehicle interfaces, which prioritize clear, unambiguous communication to build trust between the passenger and the vehicle's AI systems.

**Theory behind scenario**

This project explores multiple theoretical concepts in autonomous vehicle design and human-computer interaction. First, we investigate the effect of HMI color on the situational perception of passengers. This builds on established color psychology research, which suggests that color can significantly influence human emotions and risk perception. In our scenario, we're particularly interested in how the red "Danger" signal might heighten passenger awareness and whether the green "All-Clear" signal effectively reduces anxiety during normal operation. The second theory we're exploring relates to the comparative performance of autonomous vehicles versus human drivers in emergency situations. This draws from research in human factors and cognitive psychology, which indicates that AI systems can potentially react faster and more consistently than human drivers, especially in complex traffic scenarios. By adding a warning triangle, it can be highlighted that the vehicle can recognize the warning object and understand the context of it. Another theory we are investigating is the effect of visual distractions on the user. By adding in a visual distraction, it can be shown once again that the car might be more more capable of keeping the situation under control than the user. 

We chose to present users with a sudden braking scenario in order to gather insights into passenger trust and perception of AI driving capabilities compared to their own.


![WhatsApp Image 2024-10-23 at 11 56 03](https://github.com/user-attachments/assets/3b9c9979-b4e4-4c2d-9d96-9503d7a9e63c)



**User Experience Assessment**

To gain a comprehensive understanding of the user's experience in our autonomous vehicle scenario, we've developed a set of targeted questions. These questions are designed to probe various aspects of the passenger experience, including perceived safety, situational awareness, and preferences for information display. For instance, "Do you think the vehicle handled the situation well?" aims to assess overall trust in the AI's decision-making. "What would you have done differently?" encourages users to compare the AI's actions with their own instincts, potentially highlighting areas where human and machine approaches diverge. Questions like "Did you feel safe?" and "Were you aware of the danger of the situation?" directly address the critical issues of passenger comfort and situational awareness in autonomous vehicles. We also include forward-looking questions such as "Do you want to be aware of the danger?" and "Should it be green during emergency braking to show that the car is handling the situation?" These questions explore user preferences for information transparency and help us understand how to balance reassurance with accurate situation reporting. By covering these various aspects, our assessment aims to provide valuable insights into user trust, comfort, and information needs in autonomous vehicles, which are crucial factors in the broader adoption and acceptance of this technology.

**Scenario Significance**

The highway merging and sudden braking scenario we've chosen to simulate represents a near unavoidable situation in real-world driving. Merging onto highways is a common and often challenging maneuver, even for human drivers. When combined with the potential for sudden traffic stops or obstacles, it creates a complex decision-making environment that autonomous vehicles must navigate safely and efficiently. This scenario is particularly important to explore because it tests the vehicle's ability to perform multiple high-stakes actions in quick succession: merging safely, detecting sudden changes in traffic flow, and executing emergency maneuvers. Moreover, it highlights the interplay between the vehicle's decision-making systems and the human passenger's need for information and reassurance. By focusing on this scenario, we can gain valuable insights into how autonomous vehicles handle situations that require rapid assessment and action, as well as how passengers perceive and respond to these high-stress moments. In order to develop autonomous systems that can safely transport people, it is important to explore scenarios like these to get the feeling of how to keep the passenger feeling safe while also navigating the safest decision for the situation.


**Technical Limitations**

We created a scenario that we think can showcase some aspects of autonomous driving and its impact on traffic systems and society, but it's important to exxplain the limitations of our simulation.
Firstly, the physics model in Unity, while advanced, doesn't perfectly replicate real-world vehicle dynamics, especially in complex scenarios like emergency braking or rapid lane changes. This may result in slightly unrealistic movement patterns. Secondly, our simulation simplifies certain aspects of sensor technology and environmental factors. Real autonomous vehicles rely on a complex array of sensors (LIDAR, radar, cameras) that must function accurately in various weather and lighting conditions – elements that are challenging to fully replicate in our current setup. Additionally, the AI decision-making algorithms in our simulation are necessarily simplified compared to the deep learning models used in actual autonomous vehicles. 
Another limitation is that it might be difficult to model exactly how the passenger will feel. It's different when the passenger is in real danger or sitting in a classroom safely with a simulated danger situation. 

These limitations mean that while our scenario provides valuable insights, it should be viewed as a conceptual exploration rather than a high-fidelity representation of autonomous vehicle capabilities.  Despite these constraints, the simulation serves its primary purpose: to illustrate key concepts and stimulate discussion about the societal implications of autonomous vehicles.

**Recommendations for further improvement**
If we had more time to work on the situation:
- Add more vehicles to increase realism
- Continue on after the warning triangle
- Change the lead vehicle to a truck in order to block more view of surroundings
- Increase speeds to highway speeds (this would require slight differences in the scenario)

