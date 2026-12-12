---
layout: project
title: Active Car Suspension System
description: designing an active suspension system for a toyota prius
technologies: 
image: /assets/images/Quarter_car_model.png
---

## Abstract
In this project, we will analyse the suspension system of a Prius and develop an active controller for the system. Most cars use passive suspension systems, but driving through Ithaca (especially down college ave) makes you wish you had better suspension. We will first try to characterize the system using publicly available mass numbers for the car’s body and wheels. Exact values for the strength of the springs and damping built into the suspension are not publicly available, so we will make informed estimates of these values. We will specify performance requirements like maximum displacement of the passenger, time to reach a neutral state, and maximum acceleration of the passenger. We will build a state space model, look at the passive system’s step and frequency response, and then design a feedback controller and compare it to the passive system. We will focus mostly on large, slow bumps since those feel the worst to drive over. 

## Description of the System

We are modeling a quarter car suspension system that includes two masses (the quarter weight of the car and the weight of one wheel system). Between these masses there is a suspension system that contributes a damping and a spring force. Additionally, the active control system acts between these two masses. We also model the wheel as providing a spring force but not a damping force. The full system is shown below.


<img src="{{ "/assets/images/systems_final/figure_1.png" | relative_url }}" width="80%" alt=" ">

Figure 1. Model of quarter car suspension system

The driver’s or car’s position is shown as x2, the wheels position is shown as x1, and the ground disturbance is shown as g. 

## Selection of Car Parameters
Constants: The mass and constant values in our model are based on real values from documentation for current Prius models when applicable, and more generalized values for consumer cars. Because our system models a quarter of a car, we divide our total masses by 4 and use average values for spring and damper constants, which differ between the front and the back of a real car. The values we chose are the following:
Sprung mass: m1 = 350 kg [1]
Unsprung mass: m2 = 40 kg [2]
Tire constant: k1 = 250 N/mm = 250 kN/m [3]
Spring shock constant: k2 = 30,000 N/m = 30 kN/m [4]
Damping constant: b = 3500 N*s/m [5]
The car suspension setup will be so that there is 10 cm of compression and 4 cm of tension [6]. As  such, the resting position of the sprung mass will be 10 cm above the unsprung mass. The resting position of the sprung mass will be approximated as half the total vehicle height, or around 70 cm [1].
x2(0) = 70 cm
x1(0) = x2(0) - 10 = 60 cm
Performance: Our performance parameters were selected by considering the displacement limits of suspension systems, and what acceleration values are considered adequate in consumer vehicles. Our performance requirements are the following:
x2 - x1 > 0 (spring compresses to a minimum of effectively 0 cm)
x2 - x1 < 14 (spring stretches to a maximum of 10+4=14 cm)
a < 1.2 m/s^2 [7]
These values were chosen because of how cars behave differently when the suspension bottoms out or the vehicle leaves contact with the ground. These two cases are generally undesirable in everyday driving. The maximum passenger acceleration value was chosen based on a study that defines this value as being acceptable. 


## Passive System Analysis
For my part, I looked at how the car responds to bumps with only the stock (passive) suspension, before adding a controller. I started from the parameter values Daniel found for a Prius (Figure 1).


<img src="{{ "/assets/images/systems_final/figure_2.png" | relative_url }}" width="80%" alt=" ">

Figure 2. Parameter values for the passive model (from Daniel's research).


We model one corner of the car, so I split the total weight (about 1425 kg) and the unsprung weight (about 150 kg) evenly over the four wheels. This gives a sprung mass of (1425 - 150)/4 = 319 kg and an unsprung mass of 150/4 = 37.5 kg.
For the spring I used 30,000 N/m, the middle of the 20,000 to 40,000 N/m range Daniel found. The tire was estimated as 10 times the spring (300,000 N/m), and the damper as 3500 N*s/m, which gives a damping ratio of about 0.57.
For the road input I used a large speed hump, 3.66 m long and 0.089 m (3.5 in) tall [8], with limits of 100 mm compression and 40 mm extension [6].

Next, I did a force balance on the two masses and turned it into a transfer function from road height to body height. Then I found the zero and poles, rewrote it in Bode form, and found the peak and the worst driving speed (Figure 2).


<img src="{{ "/assets/images/systems_final/figure_3.png" | relative_url }}" width="80%" alt=" ">

Figure 3. Equations of motion, transfer function, zero and poles (left); Bode form, peak and worst speed (right).


The damper creates a zero at s = -ks/bs = -8.57 rad/s. The poles are body bounce at 9.79 rad/s (damping ratio 0.51) and wheel hop at 88.6 rad/s (damping ratio 0.53). The body poles alone barely peak, since 1/(2 x 0.51) = 0.98, but the zero just below them adds about 3 dB, so the peak is 1.41 x 1.08 = 1.53 (+3.7 dB) at 8.54 rad/s. Treating the hump as half a sine wave, f = v/(2L), so this peak (1.36 Hz) happens at v = 2(3.66)(1.36) = 9.94 m/s, about 22 mph. 
To sketch the Bode plot, I drew each part on its own and added them up (Figure 3). The zero (green) rises 20 dB/dec from 8.57 rad/s and each pole pair (purple and orange) falls 40 dB/dec from its corner. For phase, each part ramps over two decades (corner/10 to corner x 10): +90 deg for the zero and -180 deg for each pole pair.


<img src="{{ "/assets/images/systems_final/figure_4.png" | relative_url }}" width="80%" alt=" ">

Figure 4. Hand-drawn Bode plot: zero, body pole pair, wheel pole pair, their sum (blue) and the exact MATLAB curve (red dashed).
The blue sum follows the exact curve closely. 

The gain is 1 for slow bumps, so the body moves with the road. It peaks near 8.5 rad/s, falls at -20 dB/dec to 0.126 (-18 dB) at 88.6 rad/s, then at -60 dB/dec, so fast bumps barely reach the body. The phase ends at +90 - 180 - 180 = -270 deg.
Overall, the passive suspension amplifies bumps around 1.4 Hz. A simulation of one 3.5 in hump at 22 mph gave about 6 cm of extension (limit 4 cm) and a peak body acceleration near 9 m/s2 (limit 1.2 m/s2 [7]), so it does not meet our requirements. The controller should focus on the body bounce range around 8 to 10 rad/s.

Note: these numbers use Daniel's first set of values. The final values in the Selection of Car Parameters section (350 kg, 40 kg and a 250 kN/m tire) move the body corner to 9.28 rad/s and the peak to 1.60 at 8.2 rad/s (about 21 mph), so the plot shape and the conclusions stay the same.


## Active System Analysis
To analyse this system we can first conduct a force balance on each mass which results in the following equations.

<img src="{{ "/assets/images/systems_final/equations_1.png" | relative_url }}" width="80%" alt=" ">

We can then take the laplace transform of these time dependent equations to get the following equations.

<img src="{{ "/assets/images/systems_final/equations_2.png" | relative_url }}" width="80%" alt=" ">

Combining these two equations we can get several transfer functions under different conditions.
With no road input:

<img src="{{ "/assets/images/systems_final/equations_3.png" | relative_url }}" width="80%" alt=" ">

With no force: 

<img src="{{ "/assets/images/systems_final/equations_4.png" | relative_url }}" width="80%" alt=" ">

Using a pid controller on the change in height of the driver we can take 

<img src="{{ "/assets/images/systems_final/equations_5.png" | relative_url }}" width="80%" alt=" ">

And we can get the most relevant transfer function

<img src="{{ "/assets/images/systems_final/equations_6.png" | relative_url }}" width="80%" alt=" ">

To plot the transfer function, we need the values of kp, ki, and kd, which we get from tuning. For tuning, we can optimize for the worst case scenario from the passive system, where the excitation frequency is 9 rad/s. A matlab simulation shows that without any control is shown where the grey line is the road and the blue line is x2.
                     
<img src="{{ "/assets/images/systems_final/figure_5.png" | relative_url }}" width="80%" alt=" ">

Figure 5. Position, acceleration, and relative displacement of passive system going 22mph over a large speed bump

We can start tuning the system by incrementally increasing kp so that the maximum displacement requirement is met (4 cm upwards or 10 cm downwards). We found a kp value of 170,000 worked well but led to lots of oscillations and a very high x2 acceleration. Then we incrementally increased kd to decrease the oscillations and x2 acceleration. Going through many values of kd significantly reduced the maximum displacement difference. However, with a kp of 170,000, there were many acceleration spikes at a very high oscillation, so the kp was decreased while kd was held constant. The same process was repeated many times where either kp or kd was held constant while the other response changed. Eventually a value of 33,000 was selected for kp and a value of 8,000 was selected for kd. The system reached stability without the need for integral control. However, a small influence from integral control can be helpful at other speeds, so ki of 1000 was chosen. These values result in the following acceleration and position plots for the worst case scenario of the passive system.

<img src="{{ "/assets/images/systems_final/figure_6.png" | relative_url }}" width="80%" alt=" ">

Figure 6.  Position, acceleration, and relative displacement of passive system going 22mph over a large speed bump.


We can see that the relative displacement has been decreased to a maximum of slightly more than 2cm in either direction. This is a significant improvement for just the passive system design and we no longer reach the maximum displacement where the suspension system bottoms out. The acceleration is also about 1.5 times as small as just passive system control, however, this is still much higher than the limit for comfortable acceleration for a person. This means that with the worst excitation frequency (associated with driving 22mph) going over a large speed bump the acceleration will still feel uncomfortable. This outcome makes sense because speed bumps are designed to get drivers of all cars to slow down. In any car someone will ideally slow down for a speed bump, but if they were distracted and didn’t slow down enough you would want to prevent the suspension from bottoming out while still feeling uncomfortable so they actually would slow down. 
If we choose a much more reasonable speed to go over a large speed bump with sharp corners, let's say 5mph, then we can look at the predicted acceleration which maxes out at 0.73 m/s2. This is less than the acceleration limit of comfortability.

<img src="{{ "/assets/images/systems_final/figure_7.png" | relative_url }}" width="80%" alt=" ">

Figure 7. Acceleration of passenger in the active controlled system going 5mph over a large speed bump.


If we look at the same 5mph speed going over the same sharp large speed bump we find the acceleration has a maximum amplitude of 1.81 m/s2. This is over the acceleration comfortability limit, so our PID controller improved the comfortability significantly.

<img src="{{ "/assets/images/systems_final/figure_8.png" | relative_url }}" width="80%" alt=" ">

Figure 8. Acceleration of passenger in the passive controlled system going 5mph over a large speed bump
Our selected values for the PID controller result in the following bode plots. Where we can see that the system always maintains at least -6dB of response to road amplitude ratio. 

<img src="{{ "/assets/images/systems_final/figure_9.png" | relative_url }}" width="80%" alt=" ">

Figure 9. Bode Diagram for active control system

The system has the following poles in the s-plane

<img src="{{ "/assets/images/systems_final/figure_10.png" | relative_url }}" width="80%" alt=" ">

Figure 10. S-plane for active control system 


## References
[1]	“2027 Prius Full Specs,” toyota.com. Available: https://www.toyota.com/prius/features/mpg_other_price/1223/1216/1227. [Accessed November 30, 2026].

[2]  "OTR Tire & Rim Weight Charts," tireindustry.org. Available: https://www.tireindustry.org/resources/reference-materials/otr-tire-rim-weight-charts/. [Accessed November 30, 2026].

[3]	Y. Nakajima, “Spring Properties of Tires,” Advanced Tire Mechanics, pp. 307–374, 2019, doi: 10.1007/978-981-13-5799-2_6. [Accessed November 30, 2026].

[4]	Avicenna An-Nizhami, Nanang Budi Sriyanto, Bambang Sumiyarso, Showi Nailul Ulum, and Ignatius Gunawan Widodo, “Experimental and Numerical Study of Shock Absorber Characterization and the Implication on the Dynamics of Half Vehicle Suspension System Model,” Jurnal Rekayasa Mesin, vol. 18, no. 3, p. 409, Dec. 2023, doi: 10.32497/jrm.v18i3.5023. [Accessed November 30, 2026].

[5]	M. Hamed, M. Elrawemi, F. Gu, and A. D Ball, “Effects of Spring Stiffness on Suspension Performances Using Full Vehicle Models,” Proceedings of First Conference for Engineering Sciences and Technology: Vol. 2, pp. 430–439, Nov. 2018, doi: 10.21467/proceedings.4.10. [Accessed November 30, 2026].

[6]	D. Molenaar, “What Is Suspension Travel on Cars?,” Intrax Suspension Technology EN, May 13, 2026. https://www.intraxracing.nl/en/knowledgebase/what-is-suspension-travel-on-cars/ [Accessed November 30, 2026].

[7]	K. N. de Winkel, T. Irmak, R. Happee, and S. Barys, “Standards for Passenger Comfort in Automated Vehicles: Acceleration and Jerk,” Applied Ergonomics, vol. 106, p. 103881, Jan. 2023, doi: 10.1016/j.apergo.2022.103881. [Accessed November 30, 2026].



Code:
 Link to code: https://drive.google.com/file/d/1buXhlHXevnorb-RYY7t7SV5ahPTCfUiJ/view?usp=sharing
