# NHS Capacity Analysis

## Overview:
As part of a data analytics team, I was contracted by the NHS to answer high-level questions on missed appointments, capacity, and the use of external social media data. 
The main question is whether current general practice appointment capacity is sufficient, or could pressure be relieved by redistributing existing resources, or reducing missed appointments, rather than increasing the budget. 1.2 million appointments on national level was provided as the daily appointment count maximum capacity benchmark.

**To perform the analysis I used Python within a Jupyter Notebook environment, including packages like pandas, numpy, seaborn or matplotlib.**
<br>
<br>
## **Key findings:**
1.	There's a clear association between attendance rate and waiting time (between booking and appointment). It goes down from 96% for 'Same Day' to 76% for 'More than 28 days'.

    <p align="center">
  	<img src="charts/regional_attendance_rate_spread.png" alt="Attendance rate varies more for longer waiting time which also is correlated with lower attendance" width="500">
    </p>
<br>

2.	Regions with a higher share of Planned Clinics and ‘Other’ appointments had higher attendance (r ≈ 0.5), and those with more Inconsistent Mapping had lower attendance (r ≈ -0.67). This is a data quality signal that could mean inconsistency in category mapping is tied to data recording in other columns.

  	<p align="center">
  	<img src="charts/national_categories_vs_rate.png" alt="Appointment types regional share vs the attendance rate in those regions" width="500">
    </p>
<br>    

3.	Daily capacity benchmarks are very often exceeded on earlier days of the work week, with the heaviest-workload day reaching 1,480,000 appointments (that exceeds the maximum capacity benchmark by almost 25%). The low counts on the graphic before show Saturdays and Sundays

    <p align="center">
  	<img src="charts/daily_capacity.png" alt="daily capacity is more exceed during earlier days of the work-week" width="400">
    </p>
<br>    

4.	October and November were months where monthly capacity benchmark threshold was surpassed by the widest margin. They also saw substantially higher weekend activity and are the months were clinical types ('Planned Clinical Procedure' (+65%) and 'Planned Clinics' (+28%)) of appointment spiked up the most.

    <p align="center">
  	<img src="charts/monthly_capacity_vs_count.png" alt="Monthly appointments against capacity" width="500">
    </p>
<br>    

5.	'General Practice Acute' and 'General Practice Routine' are by far the most utilized types of appointments (national_category).

    <p align="center">
  	<img src="charts/planned_clinics_spike.png" alt="Appointment types over time" width="500">
    </p>
<br> 

6. Twitter data set is of limited use. It introduces an ethical dilemma regarding digital and selection biases - demographics of twitter are not including all groups, especially the older ones which are arguably often more likely to need NHS services. Even despite that the dataset was not relevant – plenty of tweets were promotional or relating to US politics, which after sense-checking a small sample, I confirmed with AI API use. AI API could still be a useful tool, that could be utilised to categorise other patient responses, like surveys. It could be also used to check social sentiment of social media data, however for that more relevant data would have to be collected, perhaps using UK related hashtags like #NHS or #gp. Still, analysing that data would have its limitations, with the knowledge that older people would be less represented.
<br>
<br>

## **Key recommendations:**
1. Pilot appointment reminders. Run a reminder pilot in E54000008 and E54000048, one as the test region and one as the control (assigned randomly). Those regions were chosen based on their similarity in appointment_count and attendance_rate trends.
 The reminders should target bookings made 15+ days in advance with an option to cancel or rebook. Success means attendance rising more in the test region than in the control, each measured against its own baseline, over several months. The results should be treated as indicative.
2. Plan extra capacity for autumn, to be confirmed with more data. Monthly volume exceeded the benchmark-derived estimate in 9 of the 11 most recent months assessed, by the widest margin in October and November.
Having only one year of data, this should be confirmed with a second year before it is committed, however appointment count is trending upwards and if it continues to do that, extra capacity will be even more needed. It should also be verified if the spikes are correlated with flu-vaccination period, which would make this recommendation firmer.
Better attendance from the pilot would also free some slots. Before committing extra capacity, service-level capacity data could be helpful to confirm where the shortfall sits. 
3. Data merging and recording. Category, mode, wait time and attendance cannot currently be linked at appointment level. Better, less coarse data recording (like hcp_type) and a linked dataset would let questions regarding service_type, appointmend_mode or duration to be answered directly. 

### **Business Question Answer: Capacity is not sufficient on current working-day volumes, but a share of the gap is recoverable through reducing missed appointments before any budget increase.**
<br>
<br>

#### Datasets used for the analysis:
1. 'actual_duration'
2. 'appointments_regional'
3. 'national_categories'
4. 'tweets'
5. 'metadata_nhs'

source: https://drive.google.com/drive/folders/14I6ntCMs_W-Ak7HFttY_pqZeTSYoSA0U?usp=sharing
