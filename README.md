# British Airways Data Science Job Simulation

My work for the **British Airways Data Science virtual experience** on Forage. It has two tasks:

1. **Task 1:** estimate how many passengers can use each lounge at Heathrow Terminal 3.
2. **Task 2:** predict which customers complete a booking, and find out what drives that decision.

## Project files

```
├── BA_Task1_Lounge_Eligibility_Lookup_and_Justification.xlsx    # Task 1 submission
├── BA_Task1_British Airways Summer Schedule Dataset_with pivot table.xlsx   # Task 1 data + my pivot table
├── BA_Task2_Customer_Booking_Model_Simple.ipynb                 # Task 2 analysis and models
├── customer_booking.csv                                         # Task 2 data (50,000 booking attempts)
├── BA_Task2_Presentation.pptx                                   # Task 2 summary slides
├── images/                                                      # Charts from the Task 2 notebook (used in this README)
└── README.md
```

## Task 1: Lounge eligibility at Heathrow Terminal 3

**Goal:** build a simple lookup table BA can use to estimate lounge demand for any future flight schedule, without needing exact flight or aircraft details.

**What I did**
- Used the summer schedule (10,000 flights) and built a pivot table in Excel.
- Grouped flights by **short-haul vs long-haul** and **time of day**, giving 8 groups.
- For each group, worked out: eligible passengers / total seats, for Tier 1, 2 and 3.
- Wrote short answers explaining the grouping, the assumptions and how the table works for future schedules.

**Key finding:** haul type matters most. Short-haul flights have about 17% Tier 3 eligible passengers, against about 10% for long-haul.

## Task 2: Predicting customer buying behaviour

**Goal:** predict whether a customer completes a booking (only about 15% do), and find which factors matter most.

**Steps in the notebook**
1. Load and explore the data, and remove duplicate rows.
2. Visualise the booking rate (for example, by origin country).
3. Create new features: `route_from`, `route_to`, `n_extras`, `extras_per_pax`, `last_minute`, `is_weekend_flight`.
4. **Split the data first** (80% train, 20% test).
5. Prepare the data using the **training data only**:
   - **Target encoding** for `route`, `booking_origin`, `route_from` and `route_to` (each value is replaced by its booking rate), instead of about 900 one-hot columns.
   - One-hot encoding for the columns with few categories.
   - Min-max scaling, fitted on the training data only, so no information leaks from the test set.
6. Train **Logistic Regression** and **Random Forest**.
7. Check them with a confusion matrix, classification report, ROC-AUC and **5-fold cross-validation**.
8. Find the most important features with **permutation importance**.

**Results**

| Model | Test ROC-AUC | Cross-validation ROC-AUC |
|---|---|---|
| Logistic Regression | 0.771 | 0.781 |
| Random Forest | 0.789 | 0.796 |

- The top 20% of customers by Random Forest score contain about **50%** of all real bookers (random picking would give 20%).
- **Booking origin country** and **route** are the strongest drivers. For example, Malaysia converts at about 35%, but Australia and New Zealand at only about 5%.
- Accuracy is not the main metric. Always predicting "no booking" is already about 85% accurate, so I use ROC-AUC, precision and recall.

## Visualisations (Task 2)

All charts come from `BA_Task2_Customer_Booking_Model_Simple.ipynb`.

### 1. Only about 15% of customers complete a booking

The data is imbalanced, which is why accuracy alone would be misleading.

![Booking completion balance](images/01_booking_completion_balance.png)

### 2. Correlation between the number columns

No single number column is strongly linked to `booking_complete` (the strongest is `flight_duration` at -0.11). The text columns, such as booking origin and route, matter more.

![Correlation heatmap](images/02_correlation_heatmap.png)

### 3. Booking rate by customer group

Short trips, customers who ask for extras and web (not mobile) bookings convert best. The red dashed line is the overall 15% rate.

![Booking rate by group](images/03_booking_rate_by_group.png)

### 4. Booking rate by origin country

Customers from Malaysia, Singapore and Indonesia book far more often than customers from Australia and New Zealand (about 5%).

![Booking rate by origin country](images/04_booking_rate_by_origin.png)

### 5. Confusion matrices (test set)

Logistic Regression finds more of the real bookers but makes more wrong alarms. Random Forest is more selective.

| Logistic Regression | Random Forest |
|---|---|
| ![Logistic Regression confusion matrix](images/05_confusion_matrix_logistic_regression.png) | ![Random Forest confusion matrix](images/06_confusion_matrix_random_forest.png) |

### 6. Which features matter most?

Booking origin and route are by far the most important. The other columns add little.

![Feature importance](images/07_feature_importance.png)

## How to run the notebook

1. Put `customer_booking.csv` in the same folder as the notebook.
2. Install the libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter openpyxl
```

3. Open `BA_Task2_Customer_Booking_Model_Simple.ipynb` in Jupyter and run all cells (about 1 minute).

Requires scikit-learn 1.3 or newer (for `TargetEncoder`).

## Tools used

Python (pandas, NumPy, scikit-learn, Matplotlib, Seaborn), Jupyter Notebook, Excel (pivot tables), PowerPoint.

## Limitations

- The booking data has no customer ID, price or date, so price sensitivity and seasonality are not covered.
- Extras (baggage, seat, meals) are chosen during booking, so a model used earlier in the journey should leave them out.
- Feature importance shows what the model relies on, not what causes a booking.
