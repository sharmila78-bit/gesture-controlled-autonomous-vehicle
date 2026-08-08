# 🏎️ Gesture-Controlled Autonomous Robotic Vehicle

An advanced embedded system prototype that translates human hand gestures into real-time directional control vectors for a robotic car using an **MPU6050 MEMS 6-Axis Accelerometer/Gyroscope** and **Arduino Uno**.

---

## 📽️ Project Demo & Circuit Simulation

### 🎬 Live Demo Video
https://github.com/user-attachments/assets/gesture_working.mp4
*(Click above or view `gesture working.mp4` in repository files to watch the simulation)*

### ⚡ Interactive Circuit Layout
- Open `gesture controlled autonomous vechicle.html` directly in your browser to view the interactive circuit architecture.

---

## 🛠️ System Architecture & Block Diagram

```text
  +-----------------------------------+
  |   Gesture Glove (Transmitter)     |
  |  - MPU6050 Accelerometer/Gyro    |
  +-----------------------------------+
                    |
            I2C Communication Bus (SDA/SCL)
                    v
  +-----------------------------------+
  |   Main Processor (Arduino Uno)    |
  |  - Signal Processing Engine       |
  |  - Gesture Mapping Algorithm      |
  +-----------------------------------+
                    |
            PWM Actuation Signals
                    v
  +-----------------------------------+
  |   Robotic Vehicle Chassis         |
  |  - Dual Differential Actuators    |
  +-----------------------------------+
