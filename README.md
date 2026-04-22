# Spatial-Interpolation-NASA-Ames-Research-Center
Air quality data analysis and spatial interpolation project using multi-source sensor datasets (PurpleAir, AirQino, BEACO2N, etc.), developed as part of a NASA Ames research initiative. Includes kriging-based interpolation, data processing pipelines, and visualization tools for environmental monitoring.

# 🌎 Air Quality Sensor Data Interpolation & Analysis

This project explores spatial interpolation and analysis of air quality sensor data using multiple real-world datasets. It is part of a research initiative conducted in collaboration with NASA Ames, focused on improving accessibility, usability, and insight generation from large-scale environmental sensor data.

---

## 📌 Project Overview

Air quality data is collected from a wide range of heterogeneous sensors (e.g., PurpleAir, AirQino, BEACO2N), each with different formats, resolutions, and metadata structures. This project aims to:

- Integrate and standardize multi-source air quality datasets
- Apply spatial interpolation techniques (e.g., kriging) to estimate pollutant levels
- Visualize spatial distributions of pollutants
- Enable easier public and research access to sensor data

---

## 📂 Repository Structure

### Notebooks

- `INSTEP_O3_Interp.ipynb`  
  Interpolation of ozone (O₃) data using INSTEP dataset; includes variogram modeling and kriging.

- `AirQino_Interp.ipynb`  
  Spatial interpolation and analysis for AirQino sensor data.

- `stairpm_interp.ipynb`  
  Interpolation workflows for StairPM dataset.

- `RAMP_Interp.ipynb`  
  Processing and interpolation of RAMP sensor data.

- `beaco2n_viz.ipynb`  
  Visualization and exploratory analysis of BEACO2N air quality data.

---

## ⚙️ Methods Used

### 1. Data Processing
- Cleaning and filtering sensor readings
- Handling missing or inconsistent data
- Aligning spatial coordinates and timestamps

### 2. Spatial Interpolation
- Ordinary Kriging
- Variogram modeling and parameter estimation
- Cross-validation (planned/ongoing)

### 3. Visualization
- Spatial heatmaps of pollutant concentrations
- Sensor distribution plots
- Comparative visualizations across datasets

---

## 📊 Key Goals

- Improve interpolation accuracy for environmental monitoring
- Explore differences across sensor networks
- Build tools for interactive data exploration (future work)
- Enable scalable workflows for large, multi-source datasets

---

## 🚧 Work in Progress

- Cross-validation of interpolation methods (LOOCV)
- Comparison of alternative interpolation techniques (e.g., IDW, GLIDW)
- Development of a unified data access layer
- Streamlit-based data browser for public use

---

## 🧠 Research Context

This project contributes to ongoing efforts in:
- Environmental data science
- Air quality monitoring and modeling
- Sensor data integration and validation
- Public-facing data accessibility tools

---

## 🛠️ Technologies

- Python (NumPy, Pandas, SciPy)
- Geospatial / interpolation libraries (e.g., PyKrige)
- Jupyter Notebooks
- Data visualization libraries (Matplotlib, etc.)

---

## 📈 Future Directions

- Machine learning-based interpolation methods
- Real-time data ingestion pipelines
- Clustering and regional analysis of sensor networks
- Integration with atmospheric models and satellite data

---

## 🤝 Acknowledgments

This work is part of a research collaboration associated with NASA Ames Atmospheric Science Branch, focusing on air quality sensor data and environmental analytics.

---

## 📬 Contact

For questions or collaboration, feel free to reach out or open an issue.
