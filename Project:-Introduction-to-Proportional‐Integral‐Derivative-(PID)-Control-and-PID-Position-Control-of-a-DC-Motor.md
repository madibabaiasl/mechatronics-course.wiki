## Introduction to PID Control

For a short motivation behind the PID control, watch the video below:

https://github.com/madibabaiasl/mechatronics-course/assets/118206851/bc9ec416-72f6-4d5e-952f-591af46cd40f

The script for the above video can be found [HERE](https://github.com/madibabaiasl/mechatronics-course/files/15223327/script_intro_to_PID.pdf). 

In previous labssons, we used **open-loop** methods to **control a DC motor**. An **open-loop system** is a system in which **we send a command and rely on the system to execute that command without checking how accurate the actual output is**. Some systems do not behave very well if they are left to behave on their own based on a control signal. This is why we sometimes resort to more complex schemes that check the **system’s actual output** and **compare it against the desired signal**, following which, they send some corrective control signals to regulate the output. **PID control**, which stands for **Proportional-Integral-Derivative control**, is a widely used feedback control algorithm in engineering and **automation**. It is designed to **regulate a system's output to a desired setpoint** by continuously adjusting a control input based on the difference between the setpoint and the measured output. PID is most widely used for a class of systems known as **linear systems** (systems whose mathematical models resemble a **linear differential equation**), one of which is the **DC motor** that we have dealt with before. Even though DC motors might have some really **small non-linearities** related to **gear-box backlash and friction**, they are considered as **“almost” linear systems**. 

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



