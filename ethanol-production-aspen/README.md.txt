# Ethanol Production via Hydration of Ethylene (Aspen Plus Simulation)

## 📌 Overview
This project simulates the production of ethanol by the hydration of ethylene using **Aspen Plus**.  
The process includes:
- Mixer
- Heater
- RStoic Reactor (70% conversion)
- Cooler
- Flash separator with ethylene recycle
- RadFrac distillation column

The optimized simulation achieves **80 mol% ethanol purity** at the column distillate.

---

## 🛠 Process Details
- **Software:** Aspen Plus V14
- **Property Method:** NRTL
- **Reaction:**  
  C2H4 + H2O → C2H5OH  
- **Operating Conditions:**  
  - Pressure: 1 bar
  - Reactor Temp: 150 °C
  - Column: 10 stages, Reflux Ratio = 3

---

## ✅ Results
| Stream      | Temp (°C) | Pressure (bar) | Ethanol (mol%) | Water (mol%) | Ethylene (mol%) |
|------------ |-----------|----------------|--------------- |------------- |-----------------|
| ReactorOut  | 150       | 1              | 42.3           | 45.83        | 11.87           |
| ColumnTop   | 54        | 1              | 79.37          | 19.94        | 0.68            |

---

## 📂 Project Files
- **flowsheets/** → Aspen Plus `.bkp` file and PFD screenshot

---

## 🚀 Future Improvements
- Add **extractive distillation** to break the azeotrope (for >99% ethanol)
- Energy optimization and cost estimation

---

## 🔗 License
MIT License
