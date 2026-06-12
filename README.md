# Edge AI / TinyML

## Overview

Edge AI and TinyML are technologies used to improve efficiency in low-power and massive IoT networks.
In traditional IoT systems, sensor data is usually transmitted to cloud servers for processing. However, this approach can cause high energy consumption, network congestion, and latency.

Edge AI solves this problem by processing data directly on the device or near the edge of the network. TinyML is a lightweight machine learning technology that allows AI models to run on low-power microcontrollers with limited hardware resources.

In low-power IoT environments, Edge AI and TinyML help reduce unnecessary data transmission and improve real-time data processing.

---

## Why Edge AI / TinyML is Needed

As IoT devices increase, a large amount of sensor data is generated continuously. If all data is sent to the cloud, several problems can occur:

* High energy consumption
* Network congestion
* Increased latency
* Higher communication cost
* Shorter battery lifetime

Edge AI and TinyML reduce these problems by analyzing data locally and transmitting only necessary information.

For example, instead of sending temperature data every second, a sensor can process the data locally and send an alert only when the temperature exceeds a certain threshold.

---

## Main Concept

### Edge AI

Edge AI means processing data directly on the device or at the edge of the network instead of relying completely on cloud servers.

This allows faster response and reduces the amount of data that needs to be transmitted.

### TinyML

TinyML stands for Tiny Machine Learning.
It allows machine learning models to run on small and low-power devices such as microcontrollers.

TinyML is suitable for IoT devices because these devices usually have limited CPU performance, memory, and battery capacity.

---

## How It Works

### Traditional IoT System

```text
Sensor → Cloud Server → Data Processing → Result
```

In this structure, all data must be transmitted to the cloud.

### Edge AI / TinyML System

```text
Sensor → Local AI Processing → Only Important Data is Transmitted
```

In this structure, the device processes data first and sends only important results.

This reduces communication overhead and energy consumption.

---

## Advantages

### 1. Improved Energy Efficiency

Edge AI and TinyML reduce unnecessary data transmission.
Since wireless communication consumes energy, sending less data helps extend battery life.

### 2. Reduced Latency

Data is processed locally, so the system does not need to wait for cloud server responses.
This is useful for real-time applications.

### 3. Reduced Network Load

Only important data is transmitted.
This helps reduce network congestion in massive IoT environments.

### 4. Privacy Protection

Sensitive data can be processed inside the device instead of being sent to external servers.
This is useful in healthcare and wearable devices.

---

## Technical Limitations

### 1. Limited Hardware Resources

Low-power IoT devices have limited CPU performance, memory, and storage.
Because of this, complex AI models are difficult to run directly on these devices.

### 2. Need for Model Lightweighting

TinyML requires small and efficient models.
Techniques such as quantization and pruning are often used to reduce model size.

### 3. Accuracy-Efficiency Trade-off

When a model is compressed, energy consumption and computation time can be reduced.
However, model accuracy may also decrease.

### 4. System Optimization

Different IoT devices have different hardware specifications.
Therefore, models often need to be optimized for each device.

---

## Applications

### Smart Agriculture

TinyML-based sensors can analyze soil moisture, temperature, humidity, and light conditions locally.
The system can send data only when abnormal conditions occur.

### Smart Factory

Edge AI can analyze vibration, temperature, and sound data from machines.
This can be used for predictive maintenance and early failure detection.

### Healthcare and Wearable Devices

Wearable devices can analyze heart rate, movement, and sleep patterns directly on the device.
This enables faster health monitoring and better privacy protection.

### Smart Home

Edge AI can be used for voice recognition, smart security systems, and energy management.
For example, smart cameras can detect human movement locally and transmit data only when important events occur.

### Smart Transportation

Autonomous vehicles and traffic systems can process sensor and camera data locally.
This helps reduce delay and improve safety.

---

## Real-World Examples

### Tesla

Tesla uses Edge AI in autonomous driving systems.
The vehicle processes camera and sensor data locally to detect lanes, pedestrians, obstacles, and traffic conditions.

### Google

Google provides TensorFlow Lite for Microcontrollers, which supports TinyML on low-power microcontrollers.
This helps developers run lightweight AI models on embedded IoT devices.

### Samsung Electronics

Samsung Electronics uses Edge AI in smart home platforms such as SmartThings.
Smart home devices can process sensor data or user commands locally to improve response speed and reduce cloud dependency.

---

## Relationship with LPWAN and Backscatter

LPWAN and Backscatter mainly focus on reducing power consumption during communication.

* LPWAN focuses on long-range low-power communication.
* Backscatter focuses on ultra-low-power communication by reflecting existing RF signals.
* Edge AI / TinyML focuses on reducing the amount of data that needs to be transmitted.

Therefore, Edge AI and TinyML are not competing technologies with LPWAN or Backscatter.
They can be used together to build more efficient low-power IoT systems.

```text
Edge AI / TinyML → Reduces data to be sent
LPWAN / Backscatter → Sends data with low power
```

---

## Conclusion

Edge AI and TinyML are important technologies for low-power and massive IoT networks.
They reduce unnecessary data transmission, improve energy efficiency, reduce latency, and support real-time processing.

In conclusion, Edge AI and TinyML help IoT devices become smarter and more efficient by processing data locally before communication.

---

## References

1. Pete Warden and Daniel Situnayake, *TinyML: Machine Learning with TensorFlow Lite on Microcontrollers*, O'Reilly Media, 2019.
   https://www.oreilly.com/library/view/tinyml/9781492052036/

2. Colin Banbury et al., “Benchmarking TinyML Systems: Challenges and Directions,” IEEE, 2021.
   https://arxiv.org/abs/2003.04821

3. Google, “LiteRT for Microcontrollers.”
   https://ai.google.dev/edge/litert/microcontrollers/overview

---

## Note

This research was first organized in Korean.
AI assistance was used only to translate the content into English and make the wording clearer.
