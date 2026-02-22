# 🏥 Hospital Patient Flow Modeling using Simulation and Machine Learning

### **Assignment 06 – Data Generation using Modeling and Simulation**

## 📌 Problem Statement
The goal of this project is to **simulate a Hospital Emergency Room (ER) environment** to analyze patient flow and apply **Machine Learning regression models** to predict the **Average Wait Time** for patients. 

This assignment demonstrates how **simulation-based synthetic data**—generated using the **SimPy library**—can be used for training and evaluating ML models when real-world healthcare data is unavailable or restricted.

---

## 🛠 Simulator Used
**SimPy (Python-based Discrete Event Simulation)**
SimPy was chosen for its ability to model **stochastic queue-based systems** realistically. It allows for the simulation of hospital ER units where patients arrive, queue up for available medical staff, and undergo consultation, providing structured numerical outputs ideal for ML applications.



---

## 🧪 Simulation Description
The simulation models a real-world ER cluster. Each simulation run follows these logic steps:
* **Arrivals:** Patients arrive randomly at a given rate following an exponential distribution.
* **Resources:** Doctors are modeled as resources; each can process one patient at a time.
* **Queueing:** If all doctors are busy, incoming patients wait in a queue.
* **Service:** Once a consultation is complete, the doctor becomes available for the next patient in the queue.

### **Key outputs recorded:**
* **Average Wait Time (Target Variable):** The primary metric predicted by the ML models.
* **Throughput:** Total patients treated during the simulation time.
* **Resource Utilization:** Efficiency of the assigned doctors.

### **Input Parameters and Ranges**
| Parameter | Description | Range |
| :--- | :--- | :--- |
| **Doctor_Count** | Number of doctors on duty in the ER | 2 – 8 |
| **Arrival_Interval** | Average time between patient arrivals (minutes) | 2.0 – 10.0 |
| **Consult_Time** | Average duration of a medical checkup (minutes) | 5.0 – 15.0 |
| **Simulation_Time** | Duration of each simulation run | 1200 minutes |

---

## 📊 Dataset Generation
* **1000 independent simulations** were executed.
* Each run generated one data record with randomly sampled parameters and corresponding output values.
* The final dataset was saved as `hospital_sim_data_yashika.csv`.

---

## 🤖 Machine Learning Models Used
Five regression models were trained and evaluated:
* **GBR** (Gradient Boosting Regressor)
* **RFR** (Random Forest Regressor)
* **Ridge** (Ridge Regression)
* **LR** (Linear Regression)
* **DTR** (Decision Tree Regressor)

---

## 📈 Model Comparison Results
Based on the simulation data, the models performed as follows:

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
| :--- | :--- | :--- | :--- |
| **GBR** | 3.7544 | 6.9497 | **0.5478** ✅ **Best** |
| **RFR** | 3.5660 | 7.4029 | 0.4869 |
| **Ridge** | 6.6807 | 8.4400 | 0.3330 |
| **LR** | 6.6820 | 8.4412 | 0.3328 |
| **DTR** | 4.2464 | 8.6754 | 0.2953 |



---

## 🏆 Conclusion
* **Top Performer:** The **Gradient Boosting Regressor (GBR)** achieved the highest **R² score (0.5478)**, making it the most accurate model for predicting patient wait times.
* **Ensemble Efficiency:** Tree-based ensemble methods (GBR and RFR) outperformed linear models, proving they are better at capturing non-linear dynamics.
* **Practical Application:** This study confirms that simulation-generated data can successfully train ML models to assist hospital administrators in predicting delays.

---

## 🧰 Tools and Libraries Used
* **Python**
* **SimPy** (Simulation Engine)
* **Pandas & NumPy** (Data Processing)
* **Scikit-learn** (Machine Learning)
* **Matplotlib & Seaborn** (Visualization)
* **Google Colab** (Development Environment)

---

## 📁 Repository Contents
| File | Description |
| :--- | :--- |
| `modeling.ipynb` | Main Colab notebook containing code |
| `sim_results.csv` | Simulation-generated dataset (1000 samples) |
| `ml_performance_results.csv` | Model comparison results and metrics |
| `model_comparison_plot.png` | R² Score comparison graph |
| `correlation_heatmap.png` | Feature correlation visualization |
| `README.md` | Project documentation |

---

## 👤 Author
**Yashika Sharma** 🎓 B.Tech Computer Science (6th Sem), Roll No: **102317089** 💻 GitHub: [yashikasharma2004](https://github.com/yashikasharma2004)
