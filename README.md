# 🚗 Car OBD-II Data – Data Cleaning & EDA

A beginner data analysis project where I clean raw car sensor data (read from the car's OBD-II port) and explore it with Python.

I have a background in **automotive ECU testing**, so I wanted my first data project to use real ECU data.

---

## 📌 About the dataset

- **Source:** [carOBD dataset](https://github.com/eron93br/carOBD) by Eronides Neto
- **Car:** Toyota Etios 2014 (1.5 L petrol)
- **How it was recorded:** a data logger connected to the OBD-II port, 1 reading per second
- **Size used:** 40,602 rows × 29 columns (19 trips)
- **Driving modes:** idle, drive (highway), live (work to home), ufpe (university campus), long (long trips)

Some of the signals: engine RPM, vehicle speed, throttle, engine load, coolant temperature, intake air temperature, catalyst temperature, control module voltage.

---

## 🛠️ Tools used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 🧹 Data cleaning steps

| Problem found | What I did |
|---|---|
| Extra comma at the end of rows shifted all columns | Loaded with `index_col=False` |
| Messy column names like `ENGINE_RUN_TINE ()` | Removed ` ()`, made lowercase, fixed the typo |
| 2 number columns stored as text | Converted with `pd.to_numeric()` |
| 3 broken rows with missing values | Dropped them |
| 3,426 duplicate rows | Removed duplicates |
| 3 columns with the same value in every row | Dropped them |
| A column that was mostly 255 (placeholder value) | Dropped it |
| 52 rows where the engine was off (RPM = 0) | Removed them |

**Result:** 40,602 rows → **37,121 clean rows**, 29 columns → **25 columns**

---

## 📊 Key findings

**1. Engine RPM by driving mode**
At idle the engine stays around 820 RPM. Long trips have the highest RPM (about 1,430 on average).

![RPM by mode](images/03_rpm_by_mode.png)

**2. Gears are visible in the data**
Speed vs RPM forms straight lines. Each line is one gear.

![Speed vs RPM](images/04_speed_vs_rpm.png)

**3. Engine warm-up**
After a cold start, the coolant temperature goes from 27 °C to about 87 °C in around 5 minutes and then stays stable. This shows the thermostat is working.

![Coolant warm-up](images/05_coolant_warmup.png)

**4. Charging system is healthy**
The ECU voltage stays around 13.7 V while the engine runs. It drops below 12.5 V only in the first few seconds after the engine starts (the starter motor uses a lot of current).

![Voltage](images/06_voltage.png)

**5. Correlation**
- Engine load and intake manifold pressure: **0.92**
- Vehicle speed and engine RPM: **0.82**

![Correlation](images/07_correlation.png)

**6.** The check engine light (MIL) was never on in any of these trips.

---

## 📁 Project structure

```
car-obd-eda/
├── data/
│   ├── raw/carOBD_toyota_etios_raw.csv
│   └── cleaned/carOBD_cleaned.csv
├── images/                  # charts used in this README
├── notebooks/
│   └── carOBD_cleaning_and_eda.ipynb
├── requirements.txt
└── README.md
```

---

## ▶️ How to run

```bash
git clone https://github.com/anirudhr-05/car-obd-eda.git
cd car-obd-eda
pip install -r requirements.txt
jupyter notebook notebooks/carOBD_cleaning_and_eda.ipynb
```

---

## 📚 What I learned

- Real sensor data can have hidden problems (like the extra comma at the end of each row)
- Cleaning should be done step by step, checking the data after each step
- Simple charts can show real engineering behaviour, like gears and engine warm-up

## 🔜 Next steps

- Use all 129 trips from the original dataset
- Try simple anomaly detection on sensor values

---

## 🙏 Credits

Dataset by Eronides Neto – [github.com/eron93br/carOBD](https://github.com/eron93br/carOBD)
Paper: E. Neto et al., *"Detecting Anomalies in the Engine Coolant Sensor Using One-Class Classifiers"*, IEEE, 2019.
