Bank of England
Data Scientist Take Home Task
This exercise is designed to evaluate your data handling, coding practices, and your ability to structure a

small data science project from end to end. You will work with vacancy time series data which contains

historical vintages from the UK Office for National Statistics (ONS) , specifically the dataset available on

this page:

https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/employmentandemployeetypes/timeseries/ap2y/lms/p
revious

Tasks
1. Data Ingestion & Automation
o Automate the download (or scraping) of the CSV files on the page linked above.
o Ensure your code is well documented and is reproducible on another machine.
o You don’t need to download all files for this analysis, a subset of at least 20 is ok.
2. Data Cleaning & Structuring
o Consolidate the data into a single, structured format suitable for analysis by cleaning and
aligning the time series across vintages.
o We are interested in only the monthly series of each file.
o Ensure that each value can be attributed to both its observation date and the vintage date
(i.e. when the value was published).
o Hint: each file has metadata stored at the top of the file, which is useful to capture,
especially the vintage (release) date.
3. Visualisation
o Plot how the vacancy estimates for a given month have changed across different vintages.
o Highlight any patterns or revisions that occur over time.
4. Forecasting
o Build a simple model to forecast future vacancy levels using any method you prefer.
o Outline in words how you would evaluate the forecast performance while thinking about
how the data can change per vintage.
o What next steps would you take to take this analysis to the next level?
Submission Guidelines
Use Python as the programming language.
Please upload your code to a public GitHub repository and share the link back to us.
Do not spend more than 3 hours on this task – you can submit where you get to up to that time.
Make use of version control (commits should reflect meaningful progress).
What We're Evaluating
Code structure, clarity and organisation.
Use of best practices.
Code repository can be downloaded and ran on our machines.
Note we are not looking for the perfect answer, what matters more are the best practices
followed.