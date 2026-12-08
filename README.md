# NHS-capacity-analysis

## Overview:
As part of a data analytics team, I was contracted by the NHS to answer high-level questions on missed appointments, capacity, and the use of external social media data. 
The main question is whether current general practice appointment capacity is sufficient, or could pressure be relieved by redistributing existing resources, or reducing missed appointments, rather than increasing the budget. 1.2 million appointments on national level was provided as the daily appointment count maximum capacity benchmark.

**To perform the analysis I used Python within a Jupyter Notebook environment, including packages like pandas, numpy, seaborn or matplotlib.**


## **Key recommendations:**
1. Pilot appointment reminders. Run a reminder pilot in E54000008 and E54000048, one as the test region and one as the control (assigned randomly). Those regions were chosen based on their similarity in appointment_count and attendance_rate trends.
 The reminders should target bookings made 15+ days in advance with an option to cancel or rebook. Success means attendance rising more in the test region than in the control, each measured against its own baseline, over several months. The results should be treated as indicative.
2. Plan extra capacity for autumn, to be confirmed with more data. Monthly volume exceeded the benchmark-derived estimate in 9 of the 11 most recent months assessed, by the widest margin in October and November.
Having only one year of data, this should be confirmed with a second year before it is committed, however appointment count is trending upwards and if it continues to do that, extra capacity will be even more needed. It should also be verified if the spikes are correlated with flu-vaccination period, which would make this recommendation firmer.
Better attendance from the pilot would also free some slots. Before committing extra capacity, service-level capacity data could be helpful to confirm where the shortfall sits. 
3. Data merging and recording. Category, mode, wait time and attendance cannot currently be linked at appointment level. Better, less coarse data recording (like hcp_type) and a linked dataset would let questions regarding service_type, appointmend_mode or duration to be answered directly. 

### **Business Question Answer: Capacity is not sufficient on current working-day volumes, but a share of the gap is recoverable through reducing missed appointments before any budget increase.**


## Datasets used for the analysis:
1. 'actual_duration'
2. 'appointments_regional'
3. 'national_categories'
4. 'tweets'
5. 'metadata_nhs'

source: https://drive.google.com/drive/folders/14I6ntCMs_W-Ak7HFttY_pqZeTSYoSA0U?usp=sharing
