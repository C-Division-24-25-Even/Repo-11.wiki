**Cargo Transport Robot: Design Proposal**

---

**1. Overview**
The Cargo Transport Robot is intended to automate the transport of goods and small cargo across controlled environments such as warehouses, campuses, or workshops. This project focuses on developing a semi-autonomous robot capable of carrying light-to-medium loads, with emphasis on adaptability, modularity, and efficient navigation.

The system will incorporate key functionalities such as load handling, route tracking, obstacle detection, remote control, and autonomous travel between pre-configured stations. The main objective is to create a practical, reliable transport solution that reduces human labor and enhances productivity in repetitive cargo transport tasks.

---

**2. Market Research and Use Cases**

**Existing Solutions:** Companies like Kiwibot, Starship Technologies, and Amazon Scout provide delivery and transport robots for last-mile logistics. These bots are generally compact, sensor-equipped, and able to traverse indoor/outdoor terrain with autonomy.

**Use Cases:**

* Intra-campus delivery of packages
* Factory-to-warehouse item transport
* Autonomous mailroom delivery in large facilities
* Library book redistribution

These applications reveal the benefits of compact design, multi-modal control, and robust navigation in real-world conditions.

---

**3. Technical Components**

**Hardware Requirements:**

* **Chassis:** Light-weight but rigid frame with shock-absorbing mounts
* **Motors:** High torque brushed DC motors with encoders for precise motion
* **Power System:** 12V or 24V rechargeable battery with 5V regulator for logic units
* **Cargo Bay:** Enclosed or open-top box with soft padding and tie-downs

**Sensors:**

* **Ultrasonic sensors** for obstacle detection
* **IR sensors** for line/path following (if required)
* **Weight sensor/load cell** to avoid overload
* **IMU** for tilt detection and terrain stabilization

**Software Requirements:**

* **Microcontroller:** ESP32 for control + Wi-Fi connectivity
* **Path Planning:** Based on pre-set waypoints or RFID tag markers
* **Obstacle Avoidance:** Sensor fusion logic for obstacle detection and rerouting
* **Remote Interface:** Web dashboard or mobile app for dispatching

---

**4. Design Principles**

**Form Factor:** Compact, durable, and low-profile to navigate narrow aisles.

**Material Choice:**

* Chassis: Aluminum or ABS
* Enclosure: Acrylic or lightweight polymer

**Energy Efficiency:**

* Efficient motor control via PWM
* Power-saving sleep modes in idle conditions

---

**5. Communication and Control**

**Protocols:**

* Wi-Fi (for dashboard communication and updates)
* Bluetooth (for manual setup or override)

**Control Systems:**

* ESP32 or STM32 handles sensor input, navigation, and system logic
* Interface to cloud dashboard for data monitoring and dispatch control

---

**6. Case Studies and Industry Trends**

* **Kiwibot:** Autonomous delivery robots used on university campuses
* **TUG Robot (Aethon):** Used in hospitals for autonomous delivery of medicines
* **Postmates Serve:** AI-driven bot for sidewalk deliveries

These case studies reinforce the need for precise localization, modular designs, and real-time decision-making.

---

**7. Challenges and Mitigations**

**Navigation in dynamic environments:**

* Implement obstacle detection and decision logic using ultrasonic sensors and path re-calculation.

**Battery Management:**

* Ensure efficient energy use and include alert for low battery or auto-docking mechanism for recharging.

**Weather or terrain limitations:**

* Use robust, weather-resistant casing and terrain-friendly wheels or tracks if outdoor use is required.

---

**8. Future Scope**

* **Full autonomy:** Enhanced AI for environmental learning and dynamic rerouting
* **Fleet management system:** For coordination between multiple cargo robots
* **Voice command or gesture-based control:** For easier human-robot interaction

---

**9. References and Resources**

* IEEE Spectrum – Robotics Section
* [https://kiwibot.com/](https://kiwibot.com/)
* [https://www.starship.xyz/](https://www.starship.xyz/)
* MIT Tech Review – Urban Delivery Robotics
* [https://www.postmates.com/serve](https://www.postmates.com/serve)
* ROS Navigation Stack Documentation

---

**Project Objectives and Team Strategy**

**Objectives:**

* Transport cargo safely across designated zones
* Enable flexible manual or semi-autonomous control
* Optimize movement using sensor feedback and path algorithms

**Approach:**

* Divide the work into hardware design, embedded software development, and integration
* Weekly progress evaluations and field testing

**Implementation Highlights:**

* Motor selection based on calculated torque for max cargo weight (\~2 kg)
* Acrylic/metallic cargo tray with cushioning and sensors
* Web-based start/stop interface with onboard feedback

This project delivers a simplified, scalable robotic system that enhances cargo transport efficiency in constrained and semi-structured environments.
