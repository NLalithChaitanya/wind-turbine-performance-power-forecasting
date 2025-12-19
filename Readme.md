# **Wind Turbine Performance Analysis & Power Generation Forecasting**

## **Project Overview**
Wind energy companies rely on turbine-level operational data to maximize power output and ensure efficient grid integration.  
This project analyzes **wind turbine SCADA data** to evaluate turbine performance and forecast short-term power generation.

The study identifies deviations from expected turbine behavior and builds forecasting models to predict power output based on environmental and operational conditions.

---

## **Business Objective**
The primary objectives of this project are to:

- Analyze wind turbine operational data to understand key drivers of power generation
- Identify underperforming turbines using power curve analysis
- Forecast short-term power output to support energy planning and operational decision-making

---

## **Dataset Description**
The dataset consists of timestamped wind turbine SCADA data recorded at **10-minute intervals**, including:

- Wind speed (m/s)
- Wind direction (degrees)
- Power output (kW)
- Ambient temperature (°C)
- Turbine operational status

**Source:** Public wind turbine SCADA dataset (Kaggle / NREL)

---

## **Tools & Technologies**
- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Data Visualization:** Power BI / Tableau
- **Environment:** Jupyter Notebook

---

## **Methodology**

### **Data Cleaning & Preprocessing**
- Handled missing values and outliers
- Converted timestamps and aligned time intervals
- Filtered non-operational turbine states

---

### **Exploratory Data Analysis (EDA)**
- Analyzed the relationship between wind speed and power output
- Studied seasonal and daily power generation patterns
- Identified deviations from expected turbine power curves

---

### **Performance Analysis**
- Compared actual power output against theoretical power curves
- Flagged periods of consistent underperformance

---

### **Power Forecasting**
- Built regression and time-series models to predict power output
- Evaluated models using MAE and RMSE
- Selected the best-performing model for short-term forecasting

---

### **Visualization & Reporting**
- Created dashboards to monitor turbine performance
- Visualized forecasted power output trends
- Highlighted key operational insights for stakeholders

---

## **Key Insights**
- Power output shows a strong non-linear relationship with wind speed
- Certain turbines consistently underperform under similar wind conditions
- Short-term power generation can be forecasted with reasonable accuracy using historical SCADA data

---

## **Business Impact**
- Enables early detection of turbine performance degradation
- Supports improved energy yield optimization
- Assists grid planners with accurate short-term power forecasts

---

## **Future Enhancements**
- Incorporate additional sensor data such as vibration and gearbox temperature
- Extend forecasting models to long-term energy yield prediction
- Integrate anomaly detection for automated performance alerts

---

## **Conclusion**
This project demonstrates how data-driven analysis and forecasting can improve **wind turbine efficiency, reliability, and operational decision-making**.  
The approach is scalable and applicable to real-world renewable energy monitoring systems.
