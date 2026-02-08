#AI Smart Home Management System

This project is an AI-based Smart Home Management System developed in Python
using Tkinter. The system makes intelligent decisions based on different
inputs such as temperature, time of day, light condition, human presence,
energy saving mode, and smoke detection.

---

## ✨ Features

- Graphical User Interface (GUI) using Tkinter
- Rule-based AI decision making
- Automatic AC, Fan, and Heater control
- Intelligent lighting system
- Night-time security alert system
- Smoke and fire emergency handling
- Energy saving mode

---

##  AI Logic Explanation

This project uses rule-based artificial intelligence.
The system checks multiple conditions at the same time and then decides
the best action for comfort, safety, and energy efficiency.

### Example Rules:
- If temperature is above 30°C, AC turns ON
- If temperature is between 20–30°C, Fan turns ON
- If temperature is below 20°C, Heater turns ON
- If it is night time and no person is present, security alert is activated
- If smoke is detected or temperature exceeds safe limits, fire emergency mode is triggered

---

## Technologies Used

- Python
- Tkinter (GUI)
- Rule-based AI logic

---

## How to Run the Project

1. Install Python on your system
2. Download or clone the repository
3. Open the project folder
4. Go to the `src` directory
5. Run the following command:

```bash
python main.py
