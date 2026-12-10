---
layout: project
title: Torque Wrench
description: designing a torque wrench
technologies: 
image: /assets/images/final_stress.png
---

## Baseline Design 

# Hand Calculations
Given the initial design with the following properties: 
<small>
name = 'M42 Steel'; % material name

M = 600; % max torque (in-lbf)

L = 16; % length from drive to where load applied (inches)

h = 0.45; % width

b = 0.5; % thickness

E = 32.E6; % Young's modulus (psi)

nu = 0.29; % Poisson's ratio

su = 370.E3; % tensile strength use yield or ultimate depending on material (psi)

KIC = 15.E3; % fracture toughness (psi sqrt(in))

sfatigue = 150.e3; % fatigue strength from Granta for 10^5 cycles

rho = 0.29 % pound per cubic inch

cost = 6 % dollars per pound

recyclable = 'yes' % look for check mark

fresh_water_resistance = 'acceptable' % from database

machinability = 'average' % machinability rating

The relevant properties can be calculated with the following code

F=M/L;%force applied at end of torque wrench

% Calculate bending stress and required section properties

I = h^3*b/12;

c = h/2;

bendingStress = F*L*c/I;

fprintf('max bendign stress: %.2f\n', bendingStress);

factorOfSafety = su/bendingStress;

fprintf('factor of safety: %.2f\n', factorOfSafety);

%calculate deflection of the torque wrench tip

deflection = M*L^2/(3*E*I);

fprintf('deflection: %.2f\n', deflection);

% Check fracture safety using the maximum bending stress

crackSize = 0.04; % assumed crack depth (in)

stressIntensity =1.12* 6*M/(b*h^2) *sqrt(pi*crackSize);

fractureFactorOfSafety = KIC/stressIntensity;

fprintf('Fracture factor of safety: %.2f\n', fractureFactorOfSafety
);
%Calculate fatigue stress

%sigma_ar= sigma_f_prime *(2*10^5)^fatigue_b;

fatigue_FOS = sfatigue/bendingStress;

fprintf('Fatigue factor of safety: %.2f\n', fatigue_FOS);

% Calculate wrench mass and material cost

volume = L*h*b;

mass = volume*rho;

fprintf('mass: %.2f\n', mass);

materialCost = mass*cost;

fprintf('material cost: %.2f\n', materialCost);
</small>

This results in a bending stress of 35.6ksi, a strength factor of safety of 10.41, a deflection of 0.42 in at the tip, a fracture factor of safety of 1.06, fatigue factor of safety of 4.22, a mass of 1.04kg, and a material cost of 6.26 dollars. This design is not sufficient as the deflection is less than one inch, and the factor of safety against fracture is less than 2.

<img src="{{ "/assets/images/initial-stress.png" | relative_url }}" width="80%" alt="Baseline design stress">

## Ansys FEM Calculations

With stress concentration: max=64ksi. Away from stress concentration max=36ksi
<img src="{{ "/assets/images/initial_deflrection.png" | relative_url }}" width="80%" alt="baseline deflection">

Maximum deflection: 0.45in  

# Questions
The maximum normal stress occurred right at the edge of the fixed boundary condition with a value of 64 ksi, however this is due to a stress concentration which we didn’t account for in the hand calculations. If we instead take the normal stress slightly farther from the stress concentration we can find a value of 36 ksi. This is very close to our hand calculation. The percent error is 

(36217 psi - 35555psi)/35555psi * 100%=1.9%. 


The maximum deflection predicted by ansys is 0.45 inches. This is also reasonably close to the predicted deflection from the hand calculations. The percent error is (0.45in - 0.42in)/0.42in *100% =7.13%. This value is larger than the hand calculations by a reasonable amount, however, the hand calculations ignored the rotation of the last 0.1in of the driver which would increase the deflection of the handle tip so this result makes sense. 


## My Design
1.)

<img src="{{ "/assets/images/cad_and_dimentions.png" | relative_url }}" width="80%" alt="cad and dimentions">
L=23 in, h=0.45in, b =0.45in 

2.)

I choose to make my wrench out of low alloy steel, AISI 6150 normalized. It has a Young’s modulus of 30*106 psi, Poisson's ratio of 0.29, yield strength of 88 ksi, a fracture toughness of 80 ksi-in, and a fatigue strength of 80 ksi for 105 cycles. It also has a density of 0.284 lbs/in3, a cost of 0.60$/lb, has acceptable fresh water resistance, moderate machinability, and is recyclable. 

3.)

 A fixed boundary condition was applied to the four sides of the driver (on the flat surface not the fillet). On the end of the handle a shear force distributing 600 lb-in / 23in = 26.1 lbs was applied to the whole surface in the negative z-direction.
<img src="{{ "/assets/images/fixed_bc.png" | relative_url }}" width="80%" alt="Baseline design stress">
<img src="{{ "/assets/images/load_bc.png" | relative_url }}" width="80%" alt="Baseline design stress">

4.)

With stress concentration max=54 ksi, Away from stress concentration max=36 ksi.
<img src="{{ "/assets/images/final_stress.png" | relative_url }}" width="80%" alt="Baseline design stress">

5.)

<img src="{{ "/assets/images/final_deflection.png" | relative_url }}" width="80%" alt="Baseline design stress">
This design achieved a maximum deflection of 1.08 in, this is greater than the required deflection.

The maximum normal stress is 36ksi, so given the previously described material properties this gives a strength factor of safety of 2.44, a fracture factor of safety of 5.10, and a fatigue factor of safety of 2.22. These are all greater than the required factors of safety. 

6.)

The expected mass is 1.35lbs, with a cost of 0.79$. The material is recyclable, has moderate machinability, and acceptable fresh water resistance. 

## Reflection

1.)

If you are going to manufacture and sell this torque wrench you would also need to consider the cost associated with manufacturing as well as distribution costs. You would want to consider the emitted CO2 associated with making your product. You would want to consider the ratio of yield factor of safety to fracture factor of safety. If someone is using your product and it breaks you would rather have the metal simply bend rather than violently snap and potentially cause injury. 

2.)

To fully design this torque wrench I would need to know the feasibility and cost associated with making the torque wrench shape from a variety of different methods. I would also need to know how much initial investment may be required to get machines that can manufacture my torque wrench or find a different manufacturer and pay a slightly increased price of prediction. This torque wrench seems rather long (23in) so it would also be useful to have data on what lengths customers prefer in a torque wrench. 

3.) 

To find a lot of this information I would need to talk to many professionals in the field. I have never done large scale manufacturing, but there may be some methods that are much more feasible than others which people who have experience will likely already know. I could also look at the designs of other companies to compare different techniques used in the industry. 

4.) 

Lifelong learning is really important for engineers because while they may be a closed form solution to the stress in an object there are limitless possibilities for design. The best way to get better at designing things is to design things and talk with others about their designs. I think that early on in my career I will have a lot of learning to do and that learning will slowly decrease over time as I have more knowledge but it will never fully stop.  
