# Wind Turbine Power Forecasting with SCADA Data

Final Project, Statistical Machine Learning 2026, Group 6
Department of Statistics, Institut Teknologi Sepuluh Nopember (ITS)

## Group members

| Name | Student ID |
|---|---|
| Gitaria Amanda Putri | 5003241007 |
| Endah Sotyaningtyas Kusumastuti | 5003241064 |
| Najwa Risma Sufyan | 5003241119 |
| Anisah Salsabilah Aryani | 5003241132 |
| Fadhil Rahman Saputra | 5003231174 |
| Muhammad Irfan Kurniawan | 5003231194 |

## About this project

We forecast the power of one Vestas V52 wind turbine (850 kW) from 10 minutes to 24 hours ahead. Our main question is: **do more complex models really give better forecasts?**

To answer it, we compare eleven models, from very simple to complex:

| Stage | Models |
|---|---|
| 1. Baseline | Persistence, Seasonal naive, Climatology, Nielsen |
| 2. Statistical | ARIMA, Ridge |
| 3. Machine learning | Random Forest, LightGBM |
| 4. Hybrid | ARIMA + LightGBM |
| 5. Deep learning | LSTM, N-HiTS |

## Files

**In this repository**

| File or folder | Content |
|---|---|
| `README.md` | This guide |
| `code/wind_power_forecasting.ipynb` | All the code, from loading the data to the final results |

**In [Releases](../../releases)** (too large to upload to a folder)

| File | Size | Content |
|---|---|---|
| `VestasV52_10_min_raw_SCADA.xlsx` | 78.5 MB | The dataset |
| `results_v6.zip` | about 165 MB | All outputs: result tables, figures, forecasts, run settings, and saved models |

To download them, open **Releases**, choose **Dataset**, and click the file name under **Assets**.

## Dataset

The data come from a wind turbine at Dundalk Institute of Technology, Ireland. The turbine was recorded every 10 minutes from 30 January 2006 to 12 March 2020. The file has 653,103 rows and 22 columns, such as power, wind speed, wind direction, rotor speed, pitch angle, and temperatures. We forecast the `Power` column, in kW.

- Source: https://data.mendeley.com/datasets/tm988rs48k/2
- License: CC BY 4.0

## How to run the code

We recommend Google Colab, because the deep learning models need a GPU.

1. Download `wind_power_forecasting.ipynb` from the `code` folder and open it in [Google Colab](https://colab.research.google.com) with **File > Upload notebook**.
2. Turn on the GPU: **Runtime > Change runtime type > T4 GPU**.
3. Prepare the dataset. Choose one:
   - **Automatic:** do nothing. The notebook downloads the dataset from our Google Drive.
   - **Manual:** download the dataset from [Releases](../../releases) and upload it to the `/content/` folder in Colab. Do not change the file name.
4. Choose the run mode in Step 1 of the notebook:
   - `QUICK_MODE = True` for a short test.
   - `QUICK_MODE = False` for the full results.
5. Click **Runtime > Run all**. The required packages are installed automatically.
6. When the run is finished, the results are saved and downloaded as `results_v6.zip`.

Run the cells in order from top to bottom, because each step needs the results of the steps before it.

**If Colab disconnects:** run the notebook again in the same session. Finished models are saved, so they are loaded and not trained again.

## Order of the steps

| Part | Steps | What it does |
|---|---|---|
| A. Data | 1–5 | Load, clean, split, and explore the data |
| B. Method | 6–10 | Prepare the features, baselines, metrics, and training functions |
| C. Modelling | 11–14 | Train the models and choose the best one of each stage |
| D. Results | 15–20 | Compare the models on the test data |
| E. Robustness | 21–23 | Check the models under other conditions and compare with a previous study |
| F. Wrap-up | 24–25 | Save all outputs and print a summary |

## How we split the data

We split the data by time, not randomly, so the models never learn from the future.

| Data | Period |
|---|---|
| Training | 30 January 2006 to 31 December 2015 |
| Validation | 2016 |
| Test | 1 January 2017 to 3 October 2018 |
| Not used | 4 October 2018 to 27 July 2019 (gearbox replacement) |
| Extra test | 28 July 2019 to 12 March 2020 (after the gearbox replacement) |

## Main results

The table shows how much each model reduces the RMSE of the Nielsen baseline on the test data (%). A higher value is better, and bold marks the best model.

| Model | 10 min | 30 min | 1 h | 3 h | 6 h | 12 h | 24 h |
|---|---|---|---|---|---|---|---|
| Ridge | 3.42 | 3.93 | 3.88 | 3.00 | 3.18 | 3.09 | **1.99** |
| LightGBM | 5.44 | 5.30 | 5.32 | 5.22 | **5.10** | 3.67 | 1.90 |
| ARIMA + LightGBM | **5.59** | **5.55** | **5.68** | **5.23** | 5.07 | **3.70** | 0.58 |
| LSTM | 4.09 | 4.50 | 4.43 | 3.19 | 2.26 | 1.19 | 0.03 |

What we learned:

- A more complex model is not always better. LightGBM is already enough for most horizons.
- Adding ARIMA to LightGBM improves the forecast by at most 0.4%.
- LSTM and N-HiTS do not beat LightGBM.
- All models are much weaker at 24 hours ahead.

LSTM and N-HiTS results may change slightly in a new run, because GPU training is not always exactly the same.

## Reference

R. Byrne and P. MacArtain, "Vestas V52 wind turbine, 10-minute SCADA data, 2006–2020 – Dundalk Institute of Technology, Ireland," Mendeley Data, V2, 2022, doi: 10.17632/tm988rs48k.2.
