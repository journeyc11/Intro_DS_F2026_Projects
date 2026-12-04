# journey-clark-math014-final-project
For my final project within Introduction to Data Science at Howard University, I investigated data collected by The District of Columbia Department of Energy and Environment to discover relationships between pollutant concentrations and other factors such as time of day, AQI, etc.<br>
## 1.Project Title
Pinning Down Pollutants: What Patterns Exist in the Pollution in the D.C. Air? <br>
## 2. Purpose
The purpose of my project is to examinine spatial and temporal patterns in air pollution in Washington, D.C., from 2022 to 2024 and exploring the relationship between pollutant concentrations and AQI. The analysis is built around three specific questions: 
How do NO₂ and PM2.5 concentrations vary by month, and when do daily NO₂ concentrations most frequently peak? How do NO₂ and PM2.5 concentrations and reported pollutant-specific AQI vary across monitoring locations? Is reported NO₂ AQI more strongly associated with daily average or maximum NO₂ concentration? <br>
## 3. Dataset Information
Dataset Name: Air_Quality_History<br>
Data Source:  The District of Columbia Department of Energy and Environment <br>
Link:https://opendata.dc.gov/datasets/515f2c8ff3534302a34bf47f6902ac0d_77/explore <br>
Date downloaded: November 17th 2026<br>
Description of Dataset: The dataset covers each measured parameter, including pollutants and weather measurements (parameter code and name), the time the data was collected (datetime_local), where the data point was found (state name, county name, latitude, longitude, site number, local site name, state code, address, city name, and cbsa name), the average concentration of the parameter (arithmetic mean), the highest value of that parameter (first max value),  at what time the peak occurred (first max hour), and  the reported pollutant-specific Air Quality Index (AQI), when available. There are many more informational columns such as how many readings went into that day's summary (observation count), which monitor measured the parameter at a site (POC),  whether an exceptional-event designation was recorded for that row (event type) etc.<br>
## 4. Tools and Technologies: 
Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, and Jupyter Notebook <br>
## 5. Main findings
NO2 concentrations peak around 6-7AM, decline, and then rise again from 5PM to midnight. AQI has a very strong positive correlation with a parameter's maximum concentration. NO2 levels decline in the summer months but rise in the winter months while PM2.5 levels stay low year round unless there is an event that causes the concentration to rise such a smoke from fireworks or wildfires.<br>

## 6. Repository Notes
In my repository I have included a folder with everything related to my final project: my written report, my oral presentation slides, my jupter notebook files (ipynb and html format), and my cleaned dataset. I also included a folder with my materials from part 2 which includes the jupyter notebook files from part 1 and 2 (ipynb and html files), the slide presentation, and the cleaned dataset. 
## 7. Acknowledgements
I would like to acknowledge my professor Dr. Nerolu for all her help as well as my brother Jaeden Clark for his feedback on my preliminary data analysis. All of the work in this project is my own as it was an individual project. For project two, I would like to acknowledge my group members Taylor Rowland, Madan Timilsina, and Etienne Isidore for their work on the project. I did everything on slide 3 where I looked into the rating of a movie and how it corresponds with a movie's chance of being a blockbuster.

