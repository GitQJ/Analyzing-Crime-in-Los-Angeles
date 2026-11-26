# Analyzing-Crime-in-Los-Angeles
Found out when and where crime is most likely to occur, along with the types of crimes commonly committed in LA.

## Los Angeles Crime Patterns: Peak Hours, Night-Time Hotspots & Victim Age Groups | Python, pandas, seaborn

Explored LAPD crime records to find when crime peaks, which patrol area sees the most night-time crime and which victim age groups are affected most, to help guide how police resources are allocated.

# CONTEXT
A data analyst scenario: the LAPD wanted patterns in crime data to decide where and when to deploy officers. The dataset is a modified extract of public Los Angeles Open Data records.

# MY ROLE
I handled the cleaning, feature creation and the three analyses.

# WHAT I DID
• Extracted the hour of day from 24-hour military time stored as text, and counted crimes per hour to find the peak
• Defined night crime as 10pm to 3:59am (hours 22 to 3), filtered on it and ranked the 21 patrol areas by frequency
• Binned victim ages into seven groups (0-17 through 65+) with pd.cut and counted crimes per group
• Visualised hourly and age-group distributions with seaborn count plots

# RESULTS
• Peak crime hour: 12:00 (3663 crimes)
• Area with the most night crime: Central (3312 crimes)
• Most-affected victim age group: 26-34 (47470, 26% of records); least: 0-17
• The biggest share of resource should be allocated to Central (8%) and Hollywood (6%)

# TECH STACK
Python, pandas, NumPy, seaborn, Matplotlib
