In [part 1 of the project](https://github.com/madibabaiasl/mechatronics-course/wiki/Part-1:-Basic-Motion-Control-of-the-Wheeled-Mobile-Robot-%E2%80%90-Forward,-Backward,-Turning,-and-Stopping), you understood the basic motion control of your wheeled mobile robot and you have calibrated it for precise distance, turn angle, and variable linear and rotational speeds. In [labsson 9](https://github.com/madibabaiasl/mechatronics-course/wiki/Labsson-9:-Ultrasonic-Sensors-%E2%80%90-Principle-of-Operation,-Calibration,-and-Noise-Removal), you learned about ultrasonic sensors and you calibrated and denoised your own ultrasonic sensor. 

In this part, you will use your knowledge of ultrasonics sensors and the basic motion control of the robot to give the **obstacle detection** and **avoidance** ability to your mobile robot. We will use a **servo motor** to sweep the ultrasonics sensor, so let's start by learning about servo motors. 

## Introduction to servo motors

So far, we have used brushed DC motors, but there's a class of commercial DC motors called servo motors that have their own control circuit built-in. We are going to introduce that part now.

### Servo Motor Theory

A servo motor is a rotary or linear actuator that allows for **precise control** of angular or linear position, velocity, and acceleration. Servo motors are widely used in robotics, automation, and model-making due to their ability to provide accurate and repeatable motion.

**Servo motors** typically consist of a **DC motor**, a **gear train**, and a **feedback control system**. The feedback system includes a **potentiometer** or an **encoder** that provides **position feedback** to the **motor controller**, allowing it to adjust the motor's rotation to achieve the desired position.

### How Servo Motors Interpret the Signal

Servo motors interpret control signals in the form of **PWM (Pulse Width Modulation) signals**. The PWM signal consists of a repeating pulse where the width of the pulse determines the position of the servo motor's shaft:

- A pulse width of 1.5 milliseconds typically corresponds to the center position of the servo motor.
- A pulse width less than 1.5 milliseconds rotates the shaft in one direction (e.g., counterclockwise).
- A pulse width greater than 1.5 milliseconds rotates the shaft in the opposite direction (e.g., clockwise).

### Using Servo Motors with Arduino

Using servo motors with Arduino is pretty straightforward, all you need to do is **include the IDE's built-in servo library**, attach a specific **PWM pin to the servo's signal wire** and **write the desired angle to the motor**. This can be done as follows:

- First wire your servo motor to Arduino. Make sure to connect the signal wire to a PWM pin, and two others to GND and 5v. 
- Then upload the following code to your Arduino board and explain what happens:

```cpp
#include <Servo.h>

// Create a servo object
Servo servoMotor;

// Define the servo pin
const int servoPin = 9;

void setup() {
  // Attach the servo to the pin
  servoMotor.attach(servoPin);
}

void loop() {
  // Move the servo to the 0-degree position
  servoMotor.write(0);
  delay(1000); // Wait for 1 second
  
  // Move the servo to the 90-degree position
  servoMotor.write(90);
  delay(1000); // Wait for 1 second
  
  // Move the servo to the 180-degree position
  servoMotor.write(180);
  delay(1000); // Wait for 1 second
}
```



