## Introduction 

In this labsson, we will become familiar with a very common type of sensors named **ultrasonic sensors**, their **principle of operation**, a general **calibration** method and **a general noise removal method** that are applicable to many sensors. A separate labsson is dedicated to these sensors because of their importance but we will become familiar with more sensors in the **mobile robots module** and we can incorporate different sensors in our projects based on the **requirements and needs** of the project. 

## Ultrasonic Sensors - Principle of Operation

The **HC-SR04 ultrasonic sensor** is a widely used sensor for **distance measurement**, and obstacle detection in various electronic projects. It works based on the principle of **ultrasonic sound waves** and their **reflection**. The components of an HC-SR04 Ultrasonic Sensor are: 

<figure>
<p align="center">
<img width="261" alt="HC_SR04_ultrasonic_sensor" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/e65c51b6-f5ed-45b4-845e-6237b18da9b1">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

- **Transmitter/Receiver (T/R) Pair:** The sensor has a pair of transducers, one for **transmitting ultrasonic pulses (transmitter)** and the other for **receiving the reflected waves (receiver)**. If you look at your sensor, they are identified with the letters T and R. 

The video below shows how the transmitter and the receiver work:

https://github.com/madibabaiasl/mechatronics-course/assets/118206851/5623ba82-b4ef-469d-9f71-2b7222b081dc

- **Control Circuit:** The sensor includes a control circuit responsible for **triggering the transmitter** and **measuring the time delay for the received echoes**.
- **Trigger (Trig) Pin:** The Trigger pin (Trig) is used to **initiate the ultrasonic pulse**. When a **pulse** is sent to this pin, the sensor **transmits an ultrasonic wave**.
- **Echo Pin:** The Echo pin (Echo) is used to **measure the time** it takes for the **ultrasonic pulse to travel to the target and back**. It **receives the echo signal**.
- **VCC and GND Pins:**  Standard power pins for connecting the sensor to a power source.

To **measure distance**, the HC-SR04 sends a short ultrasonic pulse (see video above). **The pulse is generated when a `HIGH` level is applied to the Trig pin for at least 10 microseconds**. When the **trigger pin** is set `HIGH` for at least **10 microseconds**, the sensor emits an 8 cycle sonic burst (8 cycle burst of ultrasound) at 40 kHz:

<figure>
<p align="center">
<img width="738" alt="how_an_ultrasonic_sensor_works" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/0e48fb8a-92bd-4a82-ba62-f4a45b4370f2">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

The ultrasonic pulse travel through the air at the speed of sound until it encounters an object in its path. When the **pulse hits an object**, **it reflects back to the sensor**. The **Echo pin then receives the reflected wave**. The sensor measures the time it takes for the ultrasonic pulse to travel to the target and back. This time is known as the "**time of flight**." The **output** of the HC-SR04 ultrasonic sensor is **the duration of time that the Echo pin remains high after a trigger pulse is sent**. This duration as mentioned is referred to as the "time of flight."

<figure>
<p align="center">
<img width="738" alt="ultrasonic_sensor_operation_diagram" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/7f4c3c67-16d7-4fa4-878a-6bc349cfadb6">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

The sensor calculates the distance using the following equation (we know from physics that the distance is equal to speed multiplied by the time):

$`\text{Distance} = \text{Speed of Sound} \times \frac{\text{Time of Flight}}{2}`$

Note that the division by 2 accounts for the **round trip of the ultrasonic pulse**.

## Class Activity: Wiring Instructions and Arduino Code Instructions for Running the Ultrasonic Sensor

In this class activity, you will be guided through the process of wiring your ultrasonic sensor to an Arduino and are given instructions for creating the Arduino code necessary to operate the sensor.

***

### Wiring Instructions

**Connecting the HC-SR04** ultrasonic sensor to Arduino is pretty straightforward:
- Connect the VCC and GND pins to the 5V power source, and the ground (GND) of Arduino, respectively.
- Trig and Echo pins can be connected to any **digital pins** on Arduino. Just pay attention to which pin should be an input and which should be an output (if you are writing to a pin, it is an output and if you are reading from it, it is an input). 

***

### Arduino Code Instructions

- Open the Arduino IDE on your computer and create a new sketch.
- As always, at the beginning of the code define digital pins for Trig and Echo pins of the sensor. 
- Inside the `setup()` function, **begin serial communication** and **set the pin modes** for the trigger and echo pins. 
- In the `loop()` function:
  - start by **triggering the ultrasonic pulse** (as we said before the Trig pin should be high at least for 10 microseconds to trigger the ultrasonic pulse). You can do this by setting the Trig pin to `LOW` briefly (use `delayMicroseconds()` function for delays in the order of microseconds), then `HIGH` for 10 microseconds, and back to `LOW`. What you did here, you exactly created the pulse depicted above and you wrote that pulse to the Trig pin. 
  - Now that you created the ultrasonic pulse, you should read from the Echo pin (note that that the Echo pin will stay `HIGH` as long as the Trig pin is high and goes back to `LOW` when the Trig pin goes to `LOW`). What you need to do is, you should **measure the the duration of the incoming echo signal**. For this, you can use `pulseIn(pin, state)` function. This function is used to measure the duration of a pulse on a pin. For example, in this case, you should measure how long the Echo pin stays in the `HIGH` state. Store this in a variable for duration (do not forget to declare and note that the measured time is in **microseconds**). Print out this number on Serial Monitor, place an object in front of the sensor and try to move it closer and farther and explain how this number changes. 
  - Now, **create a table** to record the time (as measured in microseconds by the `pulseIn` function) and the corresponding distance (use the **metric system** so that we all get the same answer) to an object (measured **manually** with a **ruler**). Move the object farther from the sensor and repeat the process until you have some data points (make sure to divide the time by 2 as it is the time that the ultrasonic pulse travels to the object and then goes back). Use Excel or any similar software to **visualize data** (distance-time) and then fit a line to the data points. Calculate the **slope** of the line. What does it represent? Compare it to a known value in the literature, are they the same?     
  - Next, calculate the distance and put the equation in your code. 
  - Finally, print the distance to the Serial Monitor, and do not forget to add a brief delay before the next measurement. 
- Verify and upload your sketch to Arduino. 
- Open the Serial Monitor, place objects at different distances in front of the ultrasonic sensor to see the distance measurements in the Serial Monitor. Get a ruler and measure to see if the real measurement matches the one that you see in Serial Monitor. In case they don't explain why? Do you see a lot of fluctuations in data? Explain what this fluctuation is. 

## Sensor Data Calibration and Applying it to the Ultrasonic Sensor Data

**Device calibration** is the process of adjusting and fine-tuning the performance of a measuring or sensing device to ensure its **accuracy** and **reliability**. The primary **goal of calibration** is to **bring the measurements made by a device in line with known standards or reference values**. This ensures that the device provides **accurate and consistent results**, making it trustworthy for various applications.

Key aspects of device calibration include:
- **Accuracy Improvement:** Calibration helps **correct any systematic errors** or inaccuracies in the measurements made by a device. By **comparing the device's readings** with **a standard or reference**, adjustments can be made to improve its accuracy.
- **Consistency:** Calibration ensures that a device consistently produces reliable results over time. It helps maintain the reliability of measurements and prevents variations that may occur due to wear and tear, environmental changes, or other factors.
- **Traceability:** Calibrations are often traceable to national or international standards, providing a clear and documented chain of measurement accuracy. This traceability is crucial for quality assurance and compliance with standards in various industries.
- **Compliance:** In regulated industries, certain devices must meet specific standards and guidelines. Calibration helps ensure that devices comply with regulatory requirements and quality standards.
- **Instrument Adjustment:** During the calibration process, adjustments are made to the device to align its measurements with the reference values. These adjustments may involve tweaking settings, applying correction factors, or other means.

***

We will **calibrate our ultrasonic sensor** using a **best linear fit method**. Now in order to follow this, first use the code that you have written above and record the sensor readings for the distance at 10 different distances accompanying with the exact ground truth distance using ruler measurement. By the end of this step, you should have **10 sensor readings** ($`x_i,`$$` i=1,...,10`$) and **10 ground truth readings** ($`y_i,`$$` i=1,...,10`$).

<figure>
<p align="center">
<img width="369" alt="faulty_meaurements_actual_measurements" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/7b16ee1c-7c02-4b21-b5e6-abd3c39b165b">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

***

### Optimizing Sensor Accuracy: Linear Fitting

Linear fitting, also known as **linear regression**, is a statistical method that its goal is to find the best-fitting straight line through the data points that minimizes the sum of the **squared differences** between the ground truth values ($`y_i`$) and the values predicted by the line ($`\hat{y}_i`$). The sum of squared differences is also called Sum of Squared **Errors** (SSE):

$`SSE = \sum\limits_{i=1}^{n} (y_i - \hat{y}_i)^2`$  

<figure>
<p align="center">
<img width="369" alt="linear regression" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/0615e6d4-e6c7-4a44-8273-af0b7de76de4">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

By inserting the predicted value $`\hat{y}_i = mx_i + b`$ in the above equation, we can write the Sum of Squared Errors (SSE) as:

$`SSE = \sum\limits_{i=1}^{n} (y_i - (mx_i + b))^2`$

So, the **goal** is to find the values of m and b such that the SSE is minimized (and thus the error is minimized). This means we want to adjust the slope m and the intercept b of our **linear model** so that the sum of the squared differences between the actual observed values ($`y_i`$) and the predicted values ($`\hat{y}_i = mx_i + b`$) is as small as possible. Note that $`x_i, i=1,...,n`$ are the **faulty measured values by the sensor**. This **optimization problem** leads us to the best-fitting line through our data points, according to the least squares criterion. 

To achieve this goal, we solve for m and b that make the partial derivatives of SSE with respect to m and b equal to zero. These conditions are necessary for a minimum in the SSE surface. 

**Partial derivative of SSE with respect to m:**

$`\frac{\partial SSE}{\partial m} = \frac{\partial}{\partial m} \sum\limits_{i=1}^{n} (y_i - (mx_i + b))^2 = -2 \sum\limits_{i=1}^{n} x_i(y_i - mx_i - b)`$

Setting the above equation to zero, we can solve for m:

$`m = \frac{n\sum{x_iy_i} - \sum{x_i}\sum{y_i}}{n\sum{x_i^2} - (\sum{x_i})^2}`$

**Partial derivative of SSE with respect to b:**

$`\frac{\partial SSE}{\partial b} = \frac{\partial}{\partial b} \sum\limits_{i=1}^{n} (y_i - (mx_i + b))^2 = -2 \sum\limits_{i=1}^{n} (y_i - mx_i - b)`$

Again, setting this equation to zero, we can solve for b:

$`b = \frac{\sum{y_i} - m\sum{x_i}}{n}`$

Therefore the equation of the line that can predict the data can be written as: $`\hat{y} = mx+b`$. Note that $`n`$ is the number of data points, $`\Sigma`$ denotes summation, $`x`$ and $`y`$ are values measured by sensor, and the ground truth values, respectively, and $`xy`$ is their product.
 
So the procedure to find a line that can predict the data points can be summarized as follows:
- Step 1: Gather Data. By now you have gathered your data in the previous part.
- Step 2: Calculate Linear Regression Parameters. Use a **linear regression algorithm** or method to calculate the slope $`m`$ and intercept $`b`$. Common methods include the **least squares method** that we talked above. 
- Step 3: Use the calculated slope and intercept to find the equation to predict values: $`\hat{y} = mx+b`$. 
- Step 4: Evaluate the Fit. Compare the **predicted values** with the **actual values** to assess how well the linear model fits the data. Common evaluation metrics include the **coefficient of determination** ($`R^2`$): 

$`R^2 = 1 - \frac{\sum\limits_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum\limits_{i=1}^{n} (y_i - \bar{y})^2}`$

Where, $`y_i`$ represents the **actual values**, $`\hat{y}_i`$ denotes the **predicted values** based on the regression line, $`\bar{y}`$ is the mean of the actual values, and $`n`$ is the number of observations. $`R^2`$ ranges from 0 to 1, where **1 indicates a perfect fit**.

- Step 5: **Update your code**. Apply the linear fit equation to the code to **change the uncalibrated reading to a calibrated reading**.

## Noise Removal for Sensors and Applying it to the Ultrasonic Sensor Data

When working with ultrasonic sensor, for distance measurement, you may notice that the readings **fluctuate** unexpectedly, even if the object's distance from the sensor hasn't changed. This **fluctuation** is what we refer to as **noise**. Noise can come from various sources, such as **electrical interference**, **air currents**, or even **slight changes in the angle of the reflected ultrasonic wave**.

These **variations**, or "**noise**," can make your **sensor's data** seem **erratic**, making it challenging to make accurate measurements or decisions based on this data. To get more reliable readings from the sensor, we use **noise filtering techniques**.

### Moving Average Filter

One effective way to reduce noise in your sensor readings is to use a **Moving Average Filter**. This technique smoothens the data by averaging a set number of readings. The **Simple Moving Average (SMA)** is a method used to smooth out data points to help reveal the underlying trend or pattern. By **averaging a series of data points over a specific window**, the SMA reduces the impact of **random fluctuations** or **noise**, making it easier to analyze trends. Here's how it works:

- **Window Size:** You select a number of consecutive data points, known as the **window size**. This determines how many of the most recent readings will be averaged to calculate the SMA.
- **Calculation:** For each new data point, you calculate the average of the values within the current window. This involves adding up all the data points in the window and dividing by the window size.
- **Updating:** As new data points are collected, the window moves forward, dropping the oldest data point and including the newest one in the calculation.

The result is a series of averages that smooths out short-term fluctuations and highlights longer-term trends or cycles in the data. This technique is particularly useful in situations where data is noisy or prone to sudden spikes, as it helps to provide a clearer view of the data's movement over time.

**Mathematically** SMA can be expressed as:

$`{SMA}_i = \frac{1}{M} \sum\limits_{j=0}^{M-1}d_{i+j}`$

Where, $`{SMA}_i`$ is the **simple moving average** at the $`i^{th}`$ position in the smoothed series, M is the total number of data points in the window used to calculate the average, including the current point $`d_i`$ and the next M-1 points, and $`d_{i+j}`$ represents each data point in the window, starting from the current data point $`d_i`$ and including the next M-1 points in the series. 

***

Example: Suppose that we are measuring the distance to a stationary object using our ultrasonic sensor, but due to factors like sensor noise and environmental conditions, the readings vary around the true distance. The true distance is 100 cm but the ten successive measurements that sensor shows is as follows that show random fluctuations to the true distance:

$`[100,105,101,99,98,106,110,99,102,100]`$

Let's now demonstrate how a moving average filter can smooth these measurements to provide a more consistent estimate of the true distance, reducing the impact of noise. Consider that the window size is 3, so applying the SMA will give us the following values:

$`[102.0,101.67,99.33,101.0,104.67,105.0,103.67,100.33]`$

Here is how we can calculate these values (here the window size is 3):

<figure>
<p align="center">
<img width="443" alt="SMA_example" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/42ec87ec-ac12-4a1a-8441-0a97b1508d31">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

Now let's plot the data (both the original measurements and the smoothed measurements) to see the smoothing effect of the Simple Moving Filter:

<figure>
<p align="center">
<img width="473" alt="SMA_smoothing_effect" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/1f8e1948-a041-46fe-b884-e95663282d1a">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

As you see from the figure above, random fluctuation are smoothed out. Note that **applying a larger window size will further smooth out the data**. 

Figure below shows applying this filter to real sensor data and the smoothing effect it has to mitigate the effect of the noise:

<figure>
<p align="center">
<img width="749" alt="SMA_sensor_noisy_smoothed_data" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/e0b923cf-3b90-46ee-a3a6-a6457bc2c7b8">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>








  

By applying SMA to ultrasonic sensor readings, it helps to stabilize the distance measurements by averaging out anomalies and noise, providing more reliable data for further analysis or decision-making processes. **Here's how you cab apply it to your ultrasonic sensor**:

- **Step 1. Choose Your Window Size:** Decide on the number of readings you'll average together. This is your "window size." For example, a window size of 5 means you'll average the current reading with the previous four readings.
- **Step 2. Collect Readings:** Each time your ultrasonic sensor takes a reading, add it to a list of the most recent readings, ensuring the list doesn't exceed your chosen window size.
- **Step 3. Calculate the Average:** Find the average of the readings in your window. This averaged value is less prone to sudden spikes or drops, giving you a smoother and more stable reading.
- **Step 4. Update Your Data:** Use this average as your current distance measurement, and proceed with your project's logic based on this filtered reading.

**Example with the Ultrasonic Sensor:**

Let's see an example showing how the Simple Moving Average (SMA) filter can be applied to ultrasonic sensor readings to smooth out noise and provide more stable distance measurements. For this example, we will simulate receiving a series of distance readings from an ultrasonic sensor and show how the SMA filter processes these readings.

Imagine we're using an HC-SR04 ultrasonic sensor to measure the distance to the nearest object in a robotic application. The sensor provides distance readings in centimeters (cm). However, due to environmental factors like air turbulence or minor obstructions, the readings can sometimes be erratic. We decide to implement an SMA filter with a window size of 5 to smooth these readings.

Suppose that the sensor provides us with the following series of readings in quick succession: 100, 105, 102, 200, 101, 99, 95, 103, 100, 98. The objective is to apply an SMA filter with a window size of 5 to these readings and calculate the moving averages as new data comes in.

- Initial Readings (First Window): 100, 105, 102, 200, 101
  - Average: (100 + 105 + 102 + 200 + 101) / 5 = 121.6 cm

- Next Window (after adding 99): 105, 102, 200, 101, 99
  - Average: (105 + 102 + 200 + 101 + 99) / 5 = 121.4 cm

- Next Window (after adding 95): 102, 200, 101, 99, 95
  - Average: (102 + 200 + 101 + 99 + 95) / 5 = 119.4 cm

- Next Window (after adding 103): 200, 101, 99, 95, 103
  - Average: (200 + 101 + 99 + 95 + 103) / 5 = 119.6 cm

- Next Window (after adding 100): 101, 99, 95, 103, 100
  - Average: (101 + 99 + 95 + 103 + 100) / 5 = 99.6 cm

- Final Window (after adding 98): 99, 95, 103, 100, 98
  - Average: (99 + 95 + 103 + 100 + 98) / 5 = 99.0 cm

As you see, the initial spike to 200 cm significantly affects the early averages, but as we continue to apply the SMA filter, this outlier's impact diminishes. By the last window, the averages reflect more stable and realistic distance measurements (99.6 cm and 99.0 cm), closer to the majority of the readings, indicating that the noise (the spike) has been effectively smoothed out.

This example demonstrates how the SMA filter can stabilize ultrasonic sensor readings by averaging out anomalies and spikes, making the data more reliable for practical applications like navigation or obstacle avoidance in robotics.

***
Now, apply this filter to the ultrasonic sensor's calibrated data (that you have done in the previous step) to smooth out the readings. Here’s a simplified algorithm to guide you through the process:

- **Initialize Variables:** Declare an **array to store recent distance readings** and **variables for the array index**, **the number of readings (Window Size)**, and for **calculating the sum and average of these readings**. Here is a guide on how to do this:

```C++
const int windowSize = 5; // The number of readings to smooth. This is your "window size."
int distanceReadings[windowSize]; // Array to store recent distance readings.
int readIndex = 0; // Index of the current reading in the array.
long total = 0; // For calculating the sum of the window's readings.
float average = 0; // For storing the calculated average distance.
```

Note that `distanceReadings[]` is an array that holds the last windowSize distance readings. The idea behind this is to keep track of a fixed number of recent readings (determined by windowSize) to calculate a moving average. Let's say you've chosen a windowSize of 5. This means your distanceReadings array will hold the last 5 distance measurements. In C++, when you see a declaration like `int distanceReadings[windowSize];`, it's declaring the entire array itself, with a size specified by windowSize. Therefore, `int distanceReadings[windowSize];` declares an array named `distanceReadings` that can hold windowSize number of int (integer) values.

- **Array Initialization:** Initialize the array with zeros to prepare it for storing distance readings. The code below helps you do this (put this in the `setup()` function as you want it to be executed only once):

```C++
// Initialize all elements of the distanceReadings array to 0
for (int i = 0; i < windowSize; i++) {
    distanceReadings[i] = 0;
}
```
- In the Main Loop, and after obtaining a new calibrated distance reading, apply the moving average filter as follows:
  - **Store New Reading:** Insert the calibrated distance into the array at the current index.
  - **Calculate Average:** Sum all readings in the array and divide by window size to get the average distance.
  - **Update Index:** Increment the array index for the next reading. Ensure it wraps around when it reaches the end of the array (use modulus operation).
  - Print the moving average distance to the Serial Monitor for observation.

Code below can help you start with this:

```C++
void loop() {
    int newDistance = /* The calibrated distance from the sensor */;

    // Subtract the oldest reading from total before adding the new one
    total = total - distanceReadings[readIndex];
    // Store the new reading
    distanceReadings[readIndex] = newDistance;
    // Add the new reading to the total
    total = total + distanceReadings[readIndex];
    // Move to the next position in the array
    readIndex = (readIndex + 1) % windowSize;

    // Calculate the average
    average = (float)total / windowSize;
    
    // Print the moving average distance
    Serial.println(average);

    // The rest of your loop code...
}
```

Open up your serial monitor and **enjoy your calibrated, noise-free sensor data**. 

## Guidelines for the lab report

- The guidelines and report format is pretty much like the previous lab reports but you should also **submit videos** showing that the implementation of the projects work. Creative twists have extra credits as always. 
- **Submit your code** as well. You can send a link to a GitHub repository or directly submit your Arduino code. 

Good luck!