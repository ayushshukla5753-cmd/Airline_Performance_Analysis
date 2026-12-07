✈️ Airline Performance & Flight Delay Analysis (2015)
<p align="center"> <img src="https://img.shields.io/badge/Python-3-blue" alt="Python"> <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458" alt="Pandas"> <img src="https://img.shields.io/badge/NumPy-Numerical-013243" alt="NumPy"> <img src="https://img.shields.io/badge/Matplotlib-Visualisation-11557c" alt="Matplotlib"> <img src="https://img.shields.io/badge/Jupyter-Notebook-orange" alt="Jupyter"> </p>

An exploratory data analysis of 5.8 million US flights from 2015 to understand flight delays, cancellations, airline performance and monthly patterns.

📑 Table of Contents
Project Overview
Dataset
Tools Used
Key Definitions
Key Findings
Visualisations
Recommendations
Limitations and Future Scope
Project Structure
How to Run
What I Learned
Contact
🎯 Project Overview

Objective: To explore flight delays and cancellations, compare airline performance, identify monthly patterns and understand the recorded causes of delays.

I used Python and Pandas to load, explore and analyse the flight dataset. I also used data visualisation to present important patterns and findings.

📂 Dataset

Dataset: 2015 Flight Delays and Cancellations (US Department of Transportation, available on Kaggle)

The project uses three CSV files:

File	Description	Size
flights.csv	Flight records and delay information	5,819,079 rows, 31 columns
airlines.csv	Airline codes and names	14 airlines
airports.csv	Airport codes, names and locations	322 airports

Period: January–December 2015.

The original CSV files are not included in this repository because of their size.

🛠 Tools Used
Python
Pandas
NumPy
Matplotlib
Jupyter Notebook
VS Code
📖 Key Definitions
Delayed flight: A flight with a departure delay greater than 0 minutes.
Cancellation rate: Cancelled flights divided by total flights for an airline.
Average delay: The mean delay in minutes.
Delay causes: Recorded categories include Air System, Security, Airline, Late Aircraft and Weather. These are recorded for only a subset of flights.
🔍 Key Findings
1. Overall Flight Analysis
Measure	Result
Total flights	5,819,079
Flights that departed late	2,125,618
Departure delay percentage	36.53%
Average departure delay among late flights	32.67 minutes
Average arrival delay	4.41 minutes
Cancelled flights	89,884
Cancellation percentage	1.54%
2. Flight Cancellation Analysis
Cancellation reason	Flights	Share
Weather	48,851	54.35%
Airline	25,262	28.11%
National Air System	15,749	17.52%
Security	22	0.02%

Finding: Weather was the most common recorded reason for flight cancellations.

3. Airline Performance
Measure	Highest	Lowest
Cancellation rate	MQ (5.10%)	HA (0.22%)
Average departure delay	NK (15.94 min)	HA (0.49 min)

MQ had approximately 23 times the cancellation rate of HA.

4. Monthly Delay Patterns

Months with higher average departure delays:

June: 13.99 minutes
February: 11.89 minutes
December: 11.78 minutes
July: 11.39 minutes

Months with lower average departure delays:

September: 4.82 minutes
October: 4.98 minutes

June had almost three times the average departure delay of September.

5. Analysis of Delay Causes
Delay cause	Average delay
Late Aircraft	23.47 minutes
Airline	18.97 minutes
Air System	13.48 minutes
Weather	2.92 minutes
Security	0.08 minutes

Finding: Late Aircraft had the highest average recorded delay among the five delay categories.

📊 Visualisations

Flight cancellations by reason Average departure delay by airline Average departure delay by month Average flight delay by cause Total flights by month

✅ Recommendations

Based on the analysis:

Reduce delays from previous flights: Better turnaround planning may help prevent delays from spreading to subsequent flights.
Improve airline operations: Airlines can review scheduling, maintenance and boarding processes.
Review cancellation patterns: Airlines with higher cancellation rates may need to investigate their operational challenges.
Prepare for high-delay months: Additional operational planning may help during months with higher average delays.
⚠️ Limitations and Future Scope
The analysis uses flight records from 2015 only.
Delay causes are recorded for only a subset of flights.
The analysis can be extended to study delays by airport, weekday and departure hour.
Future analysis can compare airline performance using the standard 15-minute delay threshold.
🗂 Project Structure
text
Airline_Flight_Delay_Analysis/
│
├── data/
│   └── raw/                # airlines.csv, airports.csv, flights.csv (not uploaded)
│
├── notebooks/
│   └── Airline_Flight_Delay_Analysis.ipynb
│
├── visualizations/         # chart images shown above
│
├── .gitignore
├── README.md
└── requirements.txt
▶️ How to Run
Clone this repository:
bash
git clone https://github.com/ayushshukla5753-cmd/YOUR-REPOSITORY-NAME.git
Download the 2015 Flight Delays and Cancellations dataset from Kaggle and place the three CSV files inside data/raw/.
Install the required libraries:
bash
pip install -r requirements.txt
Open the notebook: notebooks/Airline_Flight_Delay_Analysis.ipynb
Run the notebook cells in order.

Note: The flights.csv file is large. Make sure your computer has sufficient available memory before loading it.

🎓 What I Learned
Loading and exploring a large real-world dataset using Pandas.
Checking missing values and understanding data quality.
Calculating averages, percentages and cancellation rates.
Grouping data by airline and month.
Analysing flight delays and cancellations.
Creating charts to communicate analytical findings.
📬 Contact

Ayush Shukla

B.Tech Computer Science and Engineering Student

LinkedIn: Ayush Shukla
GitHub: ayushshukla5753-cmd