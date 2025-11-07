# ESP32 Inverted Pendulum PID Control System

This project implements a digitally controlled inverted pendulum system using an ESP32 microcontroller, MPU6050 IMU sensor, and DC motors driven through an L298 motor driver. The goal is to balance the pendulum vertically by applying real-time PID feedback control on the system.

---

## 🎯 Project Objectives
- Understand and apply the fundamentals of digital control systems.
- Implement a real-time PID controller to stabilize a naturally unstable mechanical system.
- Perform dynamic modeling and simulation of the inverted pendulum before hardware implementation.
- Use sensor fusion (Complementary Filter) to estimate angle accurately.
- Tune controller parameters and analyze system stability.

---

## 🧩 System Components

| Component | Purpose |
|----------|---------|
| **ESP32** | Runs PID algorithm, PWM motor control, real-time loop, optional OTA updates |
| **MPU6050 (Gyro + Accelerometer)** | Measures angular position and motion |
| **L298 Motor Driver** | Controls motor direction and speed via PWM |
| **DC Motors / Actuator** | Applies torque to stabilize the pendulum |
| **Power Supply** | Feeds ESP32 and motors with appropriate current |

---

## 📡 Angle Estimation (Sensor Fusion)
The angle is obtained from combining gyroscope and accelerometer data:

