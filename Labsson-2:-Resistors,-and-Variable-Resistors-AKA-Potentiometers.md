## Introduction

In the [previous lesson](https://github.com/madibabaiasl/mechatronics-course/wiki/Labsson-1:-Electricity-Fundamentals-%E2%80%90-Understanding-Conductors,-Insulators,-Ohm's-Law,-Power,-and-Choosing-the-Right-Battery), we learned that the essence of electricity lies in the **movement of electrons**, which are responsible for the **flow of electric charge** in **conductive materials**. This flow, as we learned, is what constitutes **electricity**. In conductors, **electrons** move freely, enabling the efficient transfer of energy as **electrical current**. In contrast, insulators, with electrons tightly bound to their atoms, resist this flow, making them crucial in preventing **unwanted current** in electrical systems.

Now, let's think back to the class activity on the **conductivity of water and saltwater**. We observed that pure water, being a poor conductor, had **higher resistance** compared to saltwater, which showed **lower resistance** due to the ionization of salt. We also explored how electricity can be measured in terms of **current** (amperes) and **voltage** (volts). We delved into **Ohm's Law**, connecting these measurements with **resistance**. Just as we discussed **batteries** and their varying **capacities** and **voltages**, today, we will focus on a key component in controlling and managing these electrical properties in circuits - **resistors**.

Understanding **resistors** and their **variable** counterparts is crucial in designing and implementing efficient electrical circuits and thus mechatronics systems. As we proceed, we will explore:

- The various **types of resistors** and their functions in circuits.
- How to read **resistor values** and understand their importance in circuit design.
- The role of **variable resistors** and how they differ from their fixed counterparts.
- The crucial factors to consider when **selecting resistors** for different applications.

## Warm-Up Activity #1: The Effect of Resistance on the Flow of Electricity

Before we dive into the details, let's do a quick activity to study the effect of resistors on the flow of electricity (current) in a simple circuit. 

- First go to https://www.tinkercad.com/ and sign up and open up circuit simulation. 
- Design a very simple circuit using a **breadboard**, a **fixed resistor**, a red **LED**, and a **power supply**. The electrical current should go **through the resistor**, then **through the LED**, and finally go back to the power supply. For now, take the value of the resistor to be $`1K\Omega`$ and the power supply should **supply 5 V** to the circuit. Notice the light of the LED. **Calculate the current** by hand using **Ohm's law** (**suppose that the red LED drops 1.89 V**) and **verify** it with the current that the power supply shows. 

**Start of the note about breadboards:** 

For most breadboards, the layout and connection points are standardized to facilitate easy assembly and modification of circuits. The central area of the breadboard consists of **rows of holes**, divided into two sections by a central notch. Each row is typically a series of five connected holes, isolated from adjacent rows. These are called **terminal strips** and the connections are like this:

![terminal strip connections breadboard](https://github.com/madibabaiasl/mechatronics-course/assets/118206851/cf0bf544-cd7d-4e22-b1f3-c483b0d5f8ad)

To insert a component into the terminal strips of a breadboard, gently push its leads into the holes of the terminal strip, ensuring each lead goes into a **separate row** to avoid **short-circuiting**.

On either side of the terminal strips are usually one or two columns of holes, running the length of the breadboard. These are known as **bus strips**. They are typically used for **power connections** – one row for the **positive** supply and one for the **ground** (or negative) supply. Components and rows on the terminal strip are then connected to these power lines as needed. The connections are like this:

![bus strip connections breadboard](https://github.com/madibabaiasl/mechatronics-course/assets/118206851/2a1af158-ab42-4931-85df-9cf18ac3d8c6)

**End of the note about breadboards:** 

- Now **change the resistor** to $`10K\Omega`$ and notice the difference in LED's light. Calculate the current and compare it to the one shown on the power supply. What do you conclude? 

- Play around with different values of the resistor. What happens when the value of the resistor is too low say $`1\Omega`$? 

**Make sure to take screenshots and take notes as they will be helpful for writing the lab report. **

## Warm-Up Activity #2: Make your own variable resistor using pencil lead

Pencil lead, being made of **graphite**, a form of carbon, is an excellent material to create a makeshift resistor. Actually, **carbon** is the material that most resistors that we are familiar with are made of. A typical fixed resistor can be seen in the following figure:

<figure>
<p align="center">
<img width="246" alt="carbon resistors" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/957d0496-ea46-41b5-ae14-dae57659f91d">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

**Carbon** is also used in the structure of **variable resistors** known as **potentiometers**. 

- Get your pencil and create a **strip of carbon** with pencil lead drawn back and forth. This will create a resistive path using the graphite from the pencil, which acts as a form of variable resistor.
- Now get your **multimeter** and put it in the **Ohm setting**. **Measure the resistance** of this strip **at different points** along it. What is your observation?

As we saw in the warm-up activities above, a **resistor** is an essential component in an electrical circuit that **restricts the flow of electricity**, thereby **controlling** and managing the **current**. This ability to modulate current is crucial for **protecting** **sensitive components** like LEDs and ensuring the circuit functions as intended. With this understanding, we can now delve deeper into the specifics of resistors, their types, applications, and selection criteria in this lesson. 

## Understanding Fixed Resistor Color Codes: 3, 4, and 5 Band Resistors

**Fixed resistors** are marked with **colored bands** that indicate their **resistance value** and **tolerance**. The color codes can be extracted from the **Color Code Chart** below: 

https://neurophysics.ucsd.edu/courses/physics_120/resistorcharts.pdf

Here's a guide to understanding the **color coding system** for 3, 4, and 5 band resistors.

### 3-Band Resistors

These are the **simplest** type, typically found in **older or less precise** applications. To read their value follow these steps:

- The **first Two Bands** indicate the **first two digits of the resistance** value.
- The **third Band** (Multiplier) indicates the **power of 10** which is the number that the two digits should be multiplied.
- They have **±20% tolerance **

**Example:** Find the resistance value of the following resistor. Express this value as a range based on the resistor's tolerance. 

<figure>
<p align="center">
<img width="219" alt="3 band resistor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/c8543390-9f84-410d-a8fd-0da3f2f2daf0">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

### 4-Band Resistors

These are **more common** and include a **tolerance band**. To read their value, you can follow the following steps:

- The **first Two Bands** represent the **first two digits** of the resistance value.
- The **third Band** (Multiplier) functions the same as in 3-band resistors.
- The **fourth Band** (Tolerance) indicates the **tolerance** of the resistor, which is the range within which the actual resistance value may vary. **Gold (±5%)** and **Silver (±10%)** are common tolerance colors.

**Example:** Find the resistance value of the following resistor. Express this value as a range based on the resistor's tolerance. 

<figure>
<p align="center">
<img width="236" alt="4 band resistor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/582b5d94-62f5-4c3f-83c3-d5366c7029a5">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

### 5-Band Resistors (precision resistors)

These offer **higher precision** with an additional digit for resistance value. This is how you can read their values:

- The **first Three Bands** indicate the first **three digits** of the resistance value.
- The **fourth Band** (Multiplier) functions like the third band in 3 and 4-band resistors.
- The **fifth Band** (Tolerance) is the same as the fourth band in 4-band resistors, providing the **tolerance** value. The tolerance band here **can be any of the eligible colors** and **not just gold or silver**. For example, if the fifth band is brown, then the actual resistance is within ±1% of the value. You can extract the tolerance value for different colors from the color code chart below:

https://www.codrey.com/tools/resistor-color-code-calculator/ 

In 5-Band Resistors, you maybe confused about which end to read the value because the **5th band can be any color**. There is no straightforward way to solve this but you can look at the manufacturer's information or even better **measure it using your multimeter**. 

**Example:** Find the resistance value of the following resistor. Express this value as a range based on the resistor's tolerance. 

<figure>
<p align="center">
<img width="364" alt="precision resistor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/245ca08c-537c-46f6-ae9a-e7d2a7559a31">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

Note that a **schematic drawing** for a **fixed resistor** is as follows:

<figure>
<p align="center">
<img width="255" alt="schematic diagram resistance" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/e84eb0e0-3ec0-4bff-9029-f41542820be9">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

**Class activity:** Calculate the **resistance value** of some of the resistors in your kit using the **color code chart** and **verify** that using your **multimeter**. 

## Series and Parallel Resistors

Resistors can be connected in a circuit in two ways: in **series** or in **parallel**. Each configuration has its own characteristics and rules for calculating the total resistance.

### Series Resistors

In a series circuit, resistors are connected end-to-end, so the **same current** flows through each resistor. 

<figure>
<p align="center">
<img width="409" alt="resistors in series" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/f6812901-018e-4285-971a-61d19d7a392f">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

The **total resistance** in a series circuit is the **sum of all individual resistances**. If you have resistors $`R_1, R_2, R_3, ..., R_n`$ connected in series, the total resistance ($`R_{total}`$) is given by:

$`R_{total} = R_1 + R_2 + R_3 + ... + R_n`$

The **voltage drop** across each resistor in series is different and **depends on its resistance**. According to Ohm's Law, V = RI, where V is voltage, I is current, and R is resistance. The **same current** flows through each resistor in a series circuit.

**Class Activity:** Series resistors

- Simulate two resistors of the values of $`1k\Omega`$ and $`2k\Omega`$ in series in Tinkercad and read the resulting resistance using a multimeter. Implement the same with a bunch of resistors on your breadboard and verify the simulation result with your multimeter as well. 
 
- Connect the resistors to a **power supply of 5 V** and calculate and verify the **voltage drop** by each resistor. What do you observe? 

### Parallel Resistors

In a parallel circuit, resistors are connected across the same two points, and each resistor has the same voltage across it ($`V_{source} = V_1 = V_2 = .... = V_n`$).

<figure>
<p align="center">
<img width="371" alt="resistors in parallel" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/057651f6-540a-44b2-b8b7-63d209f062c1">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

The total resistance in a parallel circuit is found by taking the reciprocal of the sum of the reciprocals of each individual resistance. For resistors $`R_1, R_2, R_3, ..., R_n`$ in parallel, it is given by:

$`\frac{1}{R_{total}} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} + ... + \frac{1}{R_n}`$

The total current entering the parallel combination (total current drawn) is equal to the sum of the currents through each resistor (drawn by each resistor) ($`I_{total} = I_1 + I_2 + .... + I_n`$). Ohm's Law applies to each resistor individually.

**Class Activity:** Parallel resistors
- Simulate two resistors of the values of $`1k\Omega`$ and $`2k\Omega`$ in parallel in Tinkercad and read the resulting resistance using a multimeter. Implement the same with a bunch of resistors on your breadboard and verify the simulation result with your multimeter as well.

_For me: 1/R = 1/1000 + 1/2000 then R = 666.6 ohm _

_photo for me:_

<img width="572" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/125b1751-0d43-44d9-ab34-8adc2d9c0f8d">

- Connect the resistors to a power supply of 5 V and calculate and verify the current passing through the combination of two resistors. Now calculate and verify the current passing through each resistor. What do you observe? 

_For me (also photo): i = 5v/666.6ohm = 7.5 mA_

<img width="654" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/3e8594c1-9855-4ccd-aae5-236654aa1221">

_for me: i1 = 5v/1kohm = 5 mA, i2 = 5v/2kohm = 2.5 mA then i_total = i1+i2 = 7.5 mA_

_Photos are for me:_

7.5 for both:

![IMG_2730](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/f9f3234a-f041-4494-a1c6-3408b858bf17)

5 ma for 1kohm

![IMG_2731](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/dc390581-a5fe-4a68-9da8-44772a3e9384)

2.5 ma for 2kohm

![IMG_2732](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/72110a7b-2909-4529-8308-c3ff6c87305d)

_For me: micro A on the multimeter is up to 400mA_

**Note about measuring the current using the multimeter**

To measure the current, you need to connect the multimeter in series with the circuit component. This means you have to open the circuit and insert the multimeter such that the current flows through the multimeter.

photo for me:

<img width="718" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/29d42907-bf35-41a5-8304-23f2ea3a0fe5">


**Important Notes:** 

- Be aware of the current rating of the circuit and ensure your multimeter can handle it. Exceeding the current rating of the multimeter can lead to blowing a fuse or damaging the multimeter. If unsure about the current, start with the highest current setting and then move to lower settings as needed.
- Never try to measure current directly across a power source like a battery or a power supply; this will create a direct short and could damage the multimeter or cause injury.
-  Always turn off the multimeter after use to conserve battery life and prevent accidental damage to the multimeter or the circuit you're testing. 

**End of the note about measuring the current using the multimeter**

- suppose you need a $`1k\Omega`$ resistor but you have two $`2k\Omega`$ resistors. What would you do?
 
answer for me:
<img width="736" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/0ff83e66-deb3-46d9-983e-a696cd70e88a">

Class Activity:

Consider the following circuit:

<img width="276" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/3421d58c-538a-425b-b044-495d4ff75237">

The power source supplies 15 v but we want the max voltage going to the computer to be 3.3 v. This means we should drop 3.3 v across the second resistor

<img width="282" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/5a55d5b5-43be-4fa5-bf8d-c9ed39f5c6fa">

We get a 10k resistor (a nice high resistor) there and based on current we can find the value of the second resistor:

<img width="283" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/7d4cf105-d602-4437-93bc-ac1b5e3727b9">

This circuit is called a voltage divider where we divided the incoming voltage into usable pieces. We can also replace the two resistors with a pot:

<img width="327" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/0162e781-d9f6-41fe-a972-784a00eb54bc">

And control voltage by changing the wiper. If the wiper goes to right (negative side of the battery), the voltage in the middle pin is zero and the other side 15 v. So we can control the voltage by changing the position of the wiper. 

For this circuit:

<img width="292" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/38a10fac-e0db-46e1-a55f-6d013f6a9282">

If the wiper is on the above side --> the pot value is max = 10k so the voltage measured in the middle will be 5 v:

<img width="520" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/dfb9325b-4534-44ca-9103-ba0a5c8e4c76">

If we turn the pot half way, it is now a 5k resistor

<img width="336" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/851d698a-b317-4b8d-af3e-968b10ddab4c">

If we turn the wiper all the way to the left --> it will now be 0 ohms --> the voltage will be 10 v

<img width="286" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/4032f219-1908-4209-8637-818469c42612">

Here we made a variable reference voltage that we can adjust. 

---

Note: Ratings for Resistors

Resistors are rated in Watts. The resistors in our kit 1/4 Watt resistors. They directly convert the power they drop into heat so they need to be big enough to dissipate the heat without burning up. 

Example: if we have a 10 ohm resistor and we run 200 mA through it

<img width="310" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/aa7e4328-e51b-48d2-8896-0642312a18f8">

This will be 2 V drop across that resistor. Not alot of voltage or currrent. But calculate the power:

P = 0.4 Watts --> bigger than 0.25 Watts --> this will burn out a 1/4 Watt resistor 

The bigger the wattage, the bigger the resistor because it needs more surface area to dissipate the heat:

<img width="313" alt="image" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/0f6a9552-4a9f-418c-be40-9fcb5aafa579">

----

## Variable Resistors (Potentiometers or Pots)

Variable resistors are components whose resistance can be adjusted within a certain range. You built one yourself in the warm-up activity. The most common type is the potentiometer, often referred to simply as a "pot." Potentiometers find applications in controlling electrical devices where adjustments of current or voltage are needed.

A potentiometer consists of a resistive element, typically a carbon or metal film, and a movable wiper. The wiper slides over the resistive element, changing the effective resistance.

![image](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/3f8f9f24-2472-4e32-acb6-831182167f33)

The schematic diagram is:

<img width="234" alt="pot schematic diagram" src="https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/d7a3e40b-109b-4b94-aef5-effe9ec32585">

As the wiper moves along the resistive material, it varies the resistance between the wiper and each end of the resistor. This allows control over the current flow or voltage output.

For example if the wiper is in this position:

![IMG_2737](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/55c603b9-a352-4d1e-88b8-865b1698442b)

Then the resistance between the middle pin and the left pin is lower than the resistance between the middle pin and the right pin because you guessed it right there is less resistive material. The resistance between two outer pins is the max resistance and it is equal to the value of the pot. 

In linear Potentiometers, the resistance changes linearly with the movement of the wiper, and Logarithmic Potentiometers change resistance logarithmically, often used in audio for volume control as the human ear perceives sound logarithmically. For example, if you have a 10kΩ linear potentiometer and the wiper is at the midway point, the resistance from one terminal to the wiper and from the wiper to the other terminal is 5kΩ each. Ohm's Law (V = IR) is still valid here. 

**Class activity:** Exploring Potentiometer Behavior

- Get a known potentiometer and first measure the resistance between the outer terminals. How much is it and why?

_For me: it should be the max resistance of the pot since you now have the whole resistive element in between probes. _

- Put the wiper in the middle terminal and measure the resistance between the middle terminal and each terminal. How much is it and why?

_for me: it should be 0 as the wiper is connected to the conductive material directly. _

- Now turn the wiper half way and measure the resistance between the middle terminal and each of the outer terminals. How much is it and why? 

_for me: it should be half the max resistance as the wiper has now a connection with half of the resistive element. _

**Class activity:** Control the brightness of an LED using a pot

- Use an LED, a 1kΩ potentiometer, a power supply (set it to 4 V), and connecting wires to make an LED dimmer. Connect the potentiometer and the fixed resistor in series with an LED. Apply 4 V voltage to the circuit. Adjust the potentiometer and observe the change in LED brightness.

![IMG_2736](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/cf684555-0874-4815-88d0-85d60b259d0a)

![IMG_2735](https://github.com/madibabaiasl/mechatronics-course-private/assets/118206851/cebd1c3d-6431-42bb-909d-f4bd48c83cc5)


## Guidelines for lab report
- give the max number of pages

