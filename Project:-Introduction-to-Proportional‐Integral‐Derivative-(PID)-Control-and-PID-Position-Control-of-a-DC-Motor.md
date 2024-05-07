## Introduction to PID Control

For a short motivation behind the PID control, watch the video below first (part of the lesson and only two minutes):

https://youtu.be/iVkGo-4RGdI

The script for the above video can be found [HERE](https://github.com/madibabaiasl/mechatronics-course/files/15223327/script_intro_to_PID.pdf). 

In previous labssons, we used **open-loop** methods to **control a DC motor**. An **open-loop system** is a system in which **we send a command and rely on the system to execute that command without checking how accurate the actual output is**. Some systems do not behave very well if they are left to behave on their own based on a control signal. This is why we sometimes resort to more complex schemes that check the **system’s actual output** and **compare it against the desired signal**, following which, they send some corrective control signals to regulate the output. **PID control**, which stands for **Proportional-Integral-Derivative control**, is a widely used feedback control algorithm in engineering and **automation**. It is designed to **regulate a system's output to a desired setpoint** by continuously adjusting a control input based on the difference between the setpoint and the measured output. PID is most widely used for a class of systems known as **linear systems** (systems whose mathematical models resemble a **linear differential equation**), one of which is the **DC motor** that we have dealt with before. Even though DC motors might have some really **small non-linearities** related to **gear-box backlash and friction**, they are considered as **“almost” linear systems**. 

***

### Intuition behind the PID controller

When you send **a control command** (like a **PWM signal**) to a plant/system (like **a DC motor**), we can represent the process using block diagrams, as shown in the figure below.

<figure>
<p align="center">
<img width="479" alt="open_loop_control" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/caa704c7-593d-4b10-a189-921a7ac667ee">
</p>
</figure>

You can map the required **PWM signal** to the **desired rotational speed through trial and error**, but this method would assume **perfect control over environmental disturbances**. For example, if the motor is **suddenly loaded** (e.g., **carrying a weight** or is **being stalled by some external loading condition**), the **system's mathematical model changes** and therefore would require a **new tuning trial** (you would most likely need to **increase the PWM value** to **cope with the increasing load**). Of course, this is **not a reliable procedure** for industrial motors. **Motors need to cope with external disturbances on their own by monitoring the feedback from a speed sensor to regulate the output**.

The **easiest way** to create such a controller is to make use of the **error signal** (the difference between the **desired setpoint** and the **actual output** **measured by the speed sensor**) to tweak the control action and hence obtain an automatically updated performance.

<figure>
<p align="center">
<img width="600" alt="closed_loop_control" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/e3f3eeb3-1e52-4c37-8cfc-52fcb9e4fb6d">
</p>
</figure>

The controller in this case is called a **feedback controller**. It takes the **error signal** instead of a direct input from the user and computes the regulatory control action. PID is a member of the closed-loop feedback controllers’ family. PID executes the following operations on the error signal to produce a control signal to the process/plant:

- **Multiplying the error by a constant (proportional):** multiplying the error by a constant (called **gain**) considers the current error when computing the control signal.
- **Integrating the error and multiplying by a constant (Integral):** Integrating the error results in a knowledge of the system’s past, since the integration of all past errors informs the controller of how the system behaved in the past to adjust the control action accordingly.
- **Calculating the derivative of the error and multiplying by a constant (derivative):** computing the derivative is equivalent to computing the slope of the curve, which kind of tells the future of the system. The derivative describes the rate of change, which could be used to **predict the future behavior of the error**.
- **Combining the knowledge of the present, future and past:** by adding the outcome from all three operations, the control action is produced. The time-domain PID control law can be written down as follows:

$`u(t) = k_p e(t) + k_i \int e(t) dt + k_d \frac{de(t)}{dt}`$

Where, $`e`$ is the **error signal** as a function of time, $`k_p`$, $`k_i`$ and $`k_d`$ are the **proportional**, **integral** and **derivative** gains, respectively.

By **tuning** these **individual gains** (i.e., changing their values for the considered system), the **desired performance** can be obtained even in the presence of external disturbances, provided that the system is **linear** (PID works for some non-linear systems, as well).

***

### Numerical form of the PID controller

Even though the PID control law resembles a continuous integral-differential equation, it is **possible** to implement the **control law on a computing device using numerical techniques** by **discretizing** the associated function. I will show the numerical version of the control law without delving into the associated math:

$`u[k] = k_p e[k] + k_i T_s \sum\limits_{i=0}^{k}e[i] + \frac{k_d}{T_s} (e[k] - e[k-1])`$

Where k is the **index of the current discrete time instant** (in discrete form, we use integer indices instead of seconds) and $`T_s`$ is the **controller’s sampling time**. The sampling time is the amount of time between two successive control actions computation. **You are going to use the numerical form in the code (note how integral and derivative can be implemented numerically).**

***

### Writing Down a C++ PID function

Let's now **implement a PID function** based on the above numerical form. **Complete** the **missing information** from the code below: 

```cpp
// Function to compute PID control signal
float calculatePID(float setpoint, float currentPos, float prevError, float integral, float deltaT) {
    // PID constants 
    // do not worry about the values for now
    float kp = 2.0;
    float ki = 0.025;
    float kd = 0.0;

    // Calculate error
    float error = 

    // Calculate derivative of error
    // note how derivative term is implemented in numerical form
    float derivative = (error - prevError) / deltaT;

    // Update integral of error
    // note how the integral term is implemented in numerical form
    integral = integral + error * deltaT;

    // Calculate control signal
    float controlSignal = 

    // Update previous error
    prevError = error;

    return controlSignal;
}
``` 
Here, you simply wrote a couple of lines of code to implement a PID controller. Before, digital control, you had to create an analog signal like below to implement this:

<figure>
<p align="center">
<img width="600" alt="digital_pid_vs_analog_pid" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/7faefb61-3a50-4850-8965-2091bd318326">
</p>
</figure>

So, up to now you could implement the PID controller in a digital format. Now, let's continue to complete the project by implementing a PID **position** controller to control the position of a DC motor. 

## PID Position Control of a DC Motor

Based on what we have learned thus far about PID control, the closed loop control to control the position of a DC motor will be like the following:

<figure>
<p align="center">
<img width="600" alt="PID_position_control_dc_motor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/36b5dc2d-f26a-44d9-9d0d-9be3def21a42">
</p>
</figure>

You **have already implemented the PID part** (easy-peasy right?), and now need to get feedback from the DC motor's output to be able to compare it to the set point and feed the difference (error) to the PID controller. We saw that in order to get feedback, we need an element like a **sensor** to **measure the output** and since **we want to control the position**, we need a sensor that can measure the position of the motor's shaft for us and that's why we need **encoders**.  

***

### Encoders

**Incremental encoders** are sensors used to **measure** the **rotational position**, **speed**, and **direction** of rotating machinery. Unlike **absolute encoders** that provide the **exact position of a shaft within a full rotation**, incremental encoders generate **pulses** or **counts** that indicate **changes in position relative to a reference point**. They are commonly used in applications such as motor control, robotics, and industrial automation.

![incremental_encoder_absolute_encoder](https://github.com/madibabaiasl/mechatronics-course/assets/118206851/443b413c-f35d-43be-9d97-dfecc933924d)

One type of widely used incremental encoders is **optical encoders**. The components of **optical incremental encoders** could be listed as follows:
- **Encoder Disk:** The encoder disk is a **rotating disk** with evenly spaced **slots** or **marks** around its circumference. As the shaft rotates, the slots pass through a light source and a photodetector, generating electrical pulses.
- **Light Source and Photodetector:** Incremental encoders typically use an optical mechanism consisting of a light-emitting diode (LED) as the **light source** and a **photodetector** (such as a phototransistor or photodiode) to detect changes in light intensity caused by the passing slots on the encoder disk.
- **Signal Conditioning Electronics:** The electrical pulses generated by the photodetector are processed by signal conditioning electronics to produce digital output signals corresponding to changes in position, speed, and direction.

<figure>
<p align="center">
<img width="450" alt="encoder_motor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/5cb6535b-d933-4a67-af99-1c1d6abc311d">
</p>
</figure>

As the shaft rotates, the slots on the encoder disk pass between the light source and the photodetector. When a slot blocks the light, the photodetector detects a decrease in light intensity, generating a **low signal** (e.g., logic level 0). When a slot allows light to pass through, the photodetector detects an increase in light intensity, generating a **high signal** (e.g., logic level 1). Each transition from **low to high** (**rising edge**) or **high to low** (**falling edge**) of the signal corresponds to a **discrete movement** or **increment** of the encoder shaft. These transitions generate **electrical pulses**, commonly referred to as **quadrature signals**, which **are used to determine both position and direction of rotation**. **Incremental encoders** typically produce **two quadrature signals**, labeled A and B. The **A signal leads the B signal by 90 degrees** for **clockwise rotation** and **lags it by 90 degrees** for **counterclockwise** **rotation**. By **analyzing the phase relationship between the A and B signals**, the **direction of rotation** can be determined. Each encoder has a significant property called **counts per revolution**, which means the **number of encoder counts** associated with **one complete revolution** or a **complete 360-degree rotation** (provided in the encoder/motor datasheet). A **nice visual explanation** (only one minute) is provided in this video: https://www.youtube.com/watch?v=zzHcsJDV3_o.

The motor that you have for this part has a **Hall Effect encoder** (which is a bit different than the optical encoder discussed above) on it and that's why there are more than two wires coming out of it:

<figure>
<p align="center">
<img width="374" alt="dc_motor_with_encoder" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/b5012dc2-156c-41b7-94d6-a3f1c09d6426">
</p>
</figure>

Here are the components and functionalities of a **Hall Effect encoder**:
- **Magnetic Disk:** Instead of **a disk with slots** as found in **optical encoders**, a Hall Effect encoder typically uses a disk with **magnetic poles** (north and south) arranged around its circumference. This disk is attached to the motor's rotating shaft. I opened our motor and you can see the magnetic disk in the video below:

![magnetic_disk_hall_effect_sensor](https://github.com/madibabaiasl/mechatronics-course/assets/118206851/01a7d9cc-e027-4484-ae09-f30774832fa5)

- **Hall Effect Sensors:** These sensors **detect the magnetic field changes** as the magnetic poles on the disk pass by them. Hall sensors are semiconductor devices that generate a voltage when exposed to a magnetic field, thus sensing the presence and polarity of a magnetic field (you can see this sensor in front of the magnetic disk in the video above).

- **Signal Conditioning Electronics:** The output from Hall sensors is usually a **small voltage** that varies with **magnetic field** strength and direction. Signal conditioning electronics amplify, filter, and convert this analog signal into digital pulses that can be easily interpreted by a microcontroller or other digital system.

- **Output Signals:** Hall Effect encoders provide **two output signals**, typically known as **channels A and B** (like optical encoders). These signals are **phase-shifted**, usually by 90 degrees, to allow determination of both **the speed and direction of rotation**. The direction can be discerned by observing the order in which the signals change (similar to optical encoders again).

***

## Implementing a PID position Controller for a DC Motor Using Arduino

By now, you are familiar with [DC motors](https://github.com/madibabaiasl/mechatronics-course/wiki/Labsson-8:-DC-Motors,-Driving-and-Controlling-DC-Motors-Using-PWM-and-H%E2%80%90Bridge-Techniques,-Controlling-a-DC-Motor-Using-Potentiometer), and how to to use different drivers to start them. 

There are different methods to control these motors. The common are the speed and position control and you want to do the position control here. In order to accurately control the position of the dc motor, you saw that you need a **closed loop control system** and **PID** can be the sufficient control method here as the system is pretty much linear. 

The overall process is to **measure the current position** using the motor **encoder** and then **comparing it to the desired position** and if there is an **error**, the **PID control will issue a control signal that manipulates the output accordingly** to make it close to the set point. The Arduino uno will act as the controller (and you already wrote the PID control function) and will issue the control commands. 

***

### Hardware-software setup

**Required Hardware:**
- Arduino Uno
- Incremental encoder with A and B channels attached to a DC motor
- Breadboard
- Jumper wires 
- Motor driver (e.g., L298N)
- Power supply according to the motor's nominal voltage

***

**Wiring Instructions:**
- Connect the A and B channels of the encoder to digital pins on the Arduino board.
- Connect the encoder’s power wire to the 5V pin on Arduino.
- Connect the common ground of the encoder to the ground (GND) pin of the Arduino.

<figure>
<p align="center">
<img width="315" alt="encoder_wires" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/41b907ed-e874-4db0-a96a-0227a47c64cb">
</p>
</figure>

- Connect the dc motor wires to the out1 or out2 of the motor driver
- Set up the motor driver (L298N) like we did in class before

You should have a setup similar to this:

<figure>
<p align="center">
<img width="630" alt="setup_dc_motor_pos_control" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/26d97a33-9b7c-497b-87b3-531d96b0232e">
</p>
</figure>

***

**Coding instructions:**

- **Define Encoder Pins:** Declare and initialize variables for these pins that you used for the encoder (you can name them e.g., `encoderPinA` and `encoderPinB`).
- **Define Motor Control Pins:** Declare and initialize the pins that you used for motor PWM and direction control (you can name them e.g., PWM, dir1, dir2).
- Set up a variable for **tracking the encoder position** (`tickCount`):

```cpp
volatile int tickCount = 0; // Encoder tick count
// volatile is a variable that can change at any time. 
// this is required when using interrupts and make sure that it updates the values
// instead of considering it constant 
```

- Set up constants for the **encoder's properties** like **pulses per revolution** (`encoderPPR`) and gear ratio (`gearRatio`). These values can be found from the datasheet of the motor at this link: https://www.amazon.com/gp/product/B07GNGQ24C/

The multiplication of pulses per revolution and the gear ratio gives the resolution of the encoder. Thus, degrees per encoder tick can be calculated as (declare and in):

```cpp
const float degPerTick = 360.0 / (encoderPPR * gearRatio); // Degrees per encoder tick
```
- You will also need variables for the target position or set point (`targetDeg`) which is the desired position that you want your motor to reach and some variables that will be used to calculate the PID control later: 

```cpp
long prevT = 0; // Previous time in microseconds
float eprev = 0; // Previous error
float eintegral = 0; // Integral of error
``` 
- In the `void setup()`:
  - Start serial communication to debug and monitor outputs.
  - Set the pin modes for encoder pins (`encoderPinA`, `encoderPinB`) and motor pins (`PWM`, `dir1`, `dir2`). Note that encoder is a sensor and we will be **reading from those pins**. 
  - Initialize prevT to the current time in microseconds: `prevT = micros();`
  - Attach an **interrupt** to `encoderPinA` that triggers on the `RISING` signal to call the `readEncoder()` function that will read `encoderPinB` to determine the direction: `attachInterrupt(digitalPinToInterrupt(encoderPinA), readEncoder, RISING);` 

**Note:** We use an **interrupt** to **immediately** respond to changes detected by `encoderPinA`, **ensuring that every pulse from the encoder is captured in real-time**. This helps accurately measure the motor's position without missing any changes, even while other parts of the program are running.

- Write some functions after the `void loop()` function for better organization:
  - Write a function `void readEncoder()` to update the encoder position whenever the encoder sends a pulse. For this first read `encoderPinB` to determine the direction of the encoder ticks. If it is positive, increment the `tickCount`, and otherwise decrement it.
  - Write a function `void setMotor(int dir, int pwmVal, int pwm, int dir1, int dir2)` to set motor speed and direction:

```cpp
void setMotor(int dir, int pwmVal, int pwm, int dir1, int dir2){
  analogWrite(pwm, pwmVal);
  // CW rotation
  if (dir == 1) {
    digitalWrite(dir1, HIGH);
    digitalWrite(dir2, LOW);
  // CCW rotation
  } else if (dir == -1) {
    digitalWrite(dir1, LOW);
    digitalWrite(dir2, HIGH);
  } else {
    digitalWrite(dir1, LOW);
    digitalWrite(dir2, LOW);
  }  
}
``` 
**This function will control the motor's speed and direction based on the PID output.** Note that the **control command that PID generates** can be used as the **PWM signal to control the speed of the motor**. If the **control command (PID output) is positive**, **the motor will rotate in one direction**, and **if it is negative, it will rotate in the opposite direction**. **The absolute value of the PID output is used to determine the speed of the motor, while the sign of the output determines the direction.** This method ensures that the motor adjusts its position towards the target efficiently, using real-time feedback from the encoder.






 













### junk after this
### Incremental Encoder with Arduino

Hardware Required:
- Arduino Uno
- Incremental encoder with A and B channels attached to a DC motor
- Breadboard
- Jumper wires 
- Power supply (check your motor’s nominal voltage for this)

Wiring Instructions:
- Connect the A and B channels of the encoder to **digital pins** on the Arduino board.
- Connect the encoder’s power wire to the 5V pin on Arduino.
- Connect the common ground of the encoder to the ground (GND) pin of the Arduino.
- Connect the power wires of the motor to the **power supply**, but wait until you have uploaded the code to the Arduino board.



Now, **complete the following** code making sure that you pay attention to the **comments in the code**:

```cpp
#include <stdint.h>
//------------------------------------------------------------------------------------------
// Define the digital pins for encoder channels
const int encoderPinA = 
const int encoderPinB = 
// Note: The const keyword makes sure that the value will not be changed 
// within the current program, otherwise an error would be produced
//------------------------------------------------------------------------------------------
// Define variables to store encoder counts and angular position
volatile int encoderCount = 0; // The keyword volatile is used because we are going to change the value of this variable 
// in an interrupt service routine whose code is somehow stored faraway in the program memory, this way we won’t 
// experience issues when we change the value of the variable from within a far interrupt service routine 
// (hence the word volatile, which means subject to sudden unexpected change in a faraway region in the program memory)
volatile float angularPosition = 0.0; // in degrees
int CPR =  // Counts/pulses per revolution (see instructions after the code to calculate this)
//------------------------------------------------------------------------------------------
// Function prototypes
void handleEncoder(); // The ISR function is a function whose code is stored somewhere far from the main loop and setup functions 
// in the program memory. We deal with this function in a special way, and it is triggered by an interrupt. 
// An interrupt is an event that interrupts the main code and goes to the faraway code known as ISR (Interrupt Service Routine), 
// executes it then returns back to the main void loop function. 
// The interrupt in this case is the positive edge of the encoder A channel pulse.
//------------------------------------------------------------------------------------------
void setup() {
  // Initialize serial communication
  

  // Configure encoder pins as inputs (because you will be reading from them)


  // Enable internal pull-up resistors for encoder pins (for reasons we learned in the labsson about push-buttons)


  // Attach interrupt to encoder pin A (interrupt on RISING, which means a change in the status of the pin from low to high)
  attachInterrupt(digitalPinToInterrupt(encoderPinA), handleEncoder, RISING);
}
//------------------------------------------------------------------------------------------
void loop() {
  // Main program loop (executed until interrupted by an interrupt)
  // Print current angular position
  Serial.print("Angular Position: ");
  Serial.println(angularPosition);
  
  // Delay for stability (adjust as needed)
  delay(10);
}
//------------------------------------------------------------------------------------------
// Interrupt Service Routine (ISR) for handling encoder signals
void handleEncoder() {
  // Read the current state of encoder pins
  int stateA = 
  int stateB = 

// Determine direction of rotation based on the state change (if both pins have the same status, then the direction is clockwise. 
// Else, if the pins have different states, then we are rotating anti-clockwise)
  int direction = (stateA == stateB) ? 1 : -1; // this is a one-line if statement, used to replace lengthy if statements 
// if we have only one condition with two possible outcomes. In this case the output is ‘1’ if true and ‘-1’ if false.

// Update encoder count and angular position
  encoderCount += direction; // if the direction is +1 “CW”, increase the number of counts, 
// else if the direction variable is equal to -1 “CCW”, reduce the number of counts. 
// This is equivalent to “encoderCount = encoderCount + direction;”
  angularPosition = //express angularPosition in terms of encoderCount and CPR

// Ensure the angular position stays within 0-360 degrees range, as the counts could go to infinity as the motor rotates. 
// We need to limit the angle to 360, so we reset the reading to zero after each complete cycle.
  angularPosition = fmod(angularPosition, 360.0);
}
```

Now, upload the code to Arduino, and since you have not connected the motor power yet, you will notice that the angular count is zero as the motor did not start to rotate. **Connect the motor's power wires**, then **notice how the angular reading changes on the serial monitor**. **Start from zero** and at **specific angles like 90, 180, and 360** **disconnect the power** from the motor and see if your expectation is the same as the number you see on Serial Monitor. You can adjust the speed of the motor by adjusting the input voltage if it runs too fast at nominal voltage. 

**A guide for Counts/pulses per revolution (CPR) of the sensor and how to find the `angulaPosition` variable in the above code:**



<figure>
<p align="center">
<img width="374" alt="encodercount_angularposition" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/1b3f8c62-9092-48bf-851b-95eb1d5ac82b">
</p>
</figure>

**Note: Make sure to show that your serial monitor is showing exactly the motor's position in your submission.**

