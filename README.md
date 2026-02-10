#  Smart Elevator Control System 

## 📌 Overview
This project is a realistic elevator automation system developed using **Siemens TIA Portal**.  
It demonstrates industrial PLC programming principles such as structured logic design, state machines, safety interlocks, and HMI integration.

The system simulates a multi-floor elevator with autonomous movement, request prioritization, and a fully timed door control sequence, similar to how real automated machines are programmed in industrial environments.

This repository represents the **core working version** of the project. Additional features will be added in future updates.

---

## ⚙️ Key Features (Current Version)

### 🧠 Elevator Control Logic
- Multi-floor elevator system with array-based request handling  
- Direction prioritization algorithm 
- Automatic movement between floors  
- Continuous position simulation with floor detection  

---

### 🏗️ State Machine Architecture
The system is designed using structured machine-state logic, what it means for this project is creating a data block, adding state variables and controlling them according to their values:

- Direction control 
- Floor arrival detection  
- Stop event handling  
- Request servicing and clearing  
- Door state machine  

This approach is way more optimized and easy to track rather than simple ladder-only logic.

---

### 🚪 Door Control System
Fully timed and sequenced door operation:

**CLOSED → OPENING → OPEN → CLOSING → CLOSED**

- Adjustable opening, waiting, and closing times  
- Elevator movement allowed only when doors are fully closed  
- Automatic continuation after door cycle  

---

### 🛡️ Safety & Realism
- Elevator cannot move while doors are open  
- Automatic stop at requested floors  
- Requests cleared only after servicing  
- Continuous floor tracking and decision logic  
- Structured PLC program design  

---

## 🖥️ HMI Features
- Floor request buttons

---

## 🧰 Technologies Used
- Siemens TIA Portal  
- PLC Programming (LAD + SCL)  
- WinCC HMI  

---

## 🎯 Project Purpose
I developed this project to learn/practice real-world industrial automation concepts:

- Structured PLC architecture  
- State-based machine control  
- Event-driven logic  
- Industrial HMI design  
- Safety-oriented programming  

---

## 🔮 Planned Future Improvements
The following features are planned to be added in future updates:

- Alarm and fault handling system  
- Emergency stop logic  
- Overweight detection  
- User login and authorization levels  
- Functions in HMI
- Additional safety features  
