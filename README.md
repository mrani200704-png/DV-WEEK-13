# Hotel Booking Demand – Understanding, Cleaning & Reservation Analytics

## 1. Project Overview

The Hotel Booking Demand Dataset contains historical hotel reservation records, including booking details, guest information, stay duration, lead time, and cancellation status.

This project focuses on understanding hotel reservation patterns, cleaning missing data, creating new features, analyzing cancellation rates, and detecting outliers using Python.

## 2. Problem Statement

High cancellation rates affect hotel revenue, room allocation, and operational planning.

Historical booking records need to be cleaned and analyzed to understand reservation behavior, lead times, and cancellation patterns.

The objective is to perform data cleaning, feature engineering, reservation analytics, and outlier detection.

## 3. Objectives

- Understand reservation status attributes and cancellation flags.
- Analyze lead time distributions.
- Identify and handle missing values.
- Create new features related to stay duration and guest headcounts.
- Calculate cancellation percentages across different hotel types.
- Compare City Hotel and Resort Hotel booking patterns.
- Detect outliers in lead time and Average Daily Rate (ADR).

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## 5. Tasks Performed

### Task 1: Dataset Exploration

- Loaded the Hotel Booking Demand Dataset using Pandas.
- Displayed the first five and last five records.
- Identified the number of rows and columns.
- Displayed column names and data types.
- Generated descriptive statistics.
- Examined reservation status attributes such as `is_canceled` and `is_repeated_guest`.
- Analyzed the distribution of `lead_time`.

### Task 2: Data Cleaning

- Identified missing values in all columns.
- Handled missing values in the following columns:
  - `country`
  - `agent`
  - `company`
- Replaced missing categorical values with suitable labels such as `Unknown` or appropriate values.
- Checked and removed duplicate records where appropriate.
- Identified invalid or inconsistent values.
- Verified the cleaned dataset.

### Task 3: Feature Engineering

Created two new columns.

**1. Total Stay Duration**

Column name: `total_stay_duration`

Formula:

Total Stay Duration = stays_in_weekend_nights + stays_in_week_nights

This feature represents the total number of nights booked by each guest.

**2. Total Guests**

Column name: `total_guests`

Formula:

Total Guests = adults + children + babies

This feature represents the total number of guests in each reservation.

### Task 4: Reservation Analytics

- Calculated the total number of reservations.
- Identified canceled and non-canceled reservations.
- Calculated the overall cancellation percentage.
- Calculated cancellation percentages separately for City Hotel and Resort Hotel.
- Compared booking patterns between hotel types.
- Analyzed the relationship between lead time and reservation cancellations.

**Cancellation Percentage Formula:**

Cancellation Percentage = (Canceled Reservations / Total Reservations) × 100

### Task 5: Outlier Detection

Used the Interquartile Range (IQR) method to detect outliers in:

- `lead_time`
- `adr` (Average Daily Rate)

Activities performed:

- Calculated the first quartile (Q1).
- Calculated the third quartile (Q3).
- Calculated the interquartile range (IQR).
- Identified lower and upper bounds.
- Counted the number of outliers.
- Decided whether outliers should be retained, capped, or removed based on their importance.

**IQR Formula:**

IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR

## 6. New Features Created

| Feature | Description |
|---|---|
| total_stay_duration | Total weekend and weekday nights |
| total_guests | Total adults, children, and babies |

## 7. Reservation Analytics

The following analysis was performed:

- Total hotel reservations.
- Canceled reservations.
- Non-canceled reservations.
- Overall cancellation percentage.
- City Hotel cancellation percentage.
- Resort Hotel cancellation percentage.
- Lead time and cancellation relationship.

## 8. Outlier Detection

Outliers were analyzed using the IQR method for:

- Lead Time
- Average Daily Rate (ADR)

The lower bounds, upper bounds, and number of outliers were identified.

## 9. Project Deliverables

- Cleaned Hotel Booking Demand Dataset.
- Python notebook containing cleaning and analytical steps.
- Newly created features: `total_stay_duration` and `total_guests`.
- Cancellation percentage analysis for City Hotel and Resort Hotel.
- Outlier detection results for lead time and ADR.
- Brief summary of the findings.

## 10. How to Run the Project

1. Download the Hotel Booking Demand Dataset.
2. Open Google Colab or Jupyter Notebook.
3. Import the required Python libraries.
4. Load the dataset using Pandas.
5. Execute the notebook cells in order.
6. Perform data cleaning and feature engineering.
7. Calculate reservation cancellation percentages.
8. Perform outlier detection using the IQR method.
9. Export the cleaned dataset.

## 11. Conclusion

This project analyzes hotel reservation records using Python. Missing values were handled, duplicate records were checked, and new features were created to understand guest numbers and stay duration.

Reservation analytics helped examine cancellation patterns across City Hotels and Resort Hotels. Outlier detection using the IQR method helped identify unusual values in lead time and Average Daily Rate.

The cleaned dataset and analytical findings can support better hotel reservation management and operational planning.
