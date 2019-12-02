Visit schedule works as follow:

|Form|Schedule|Overdue|On Cancel|On Unplanned|
|:---|--------|-------|---------|------------|
|Annual Visit|Ist Annual Visit- Immediately after Enrolment <br /> Subsequent Annual Visit - July month of every year|One Month|Schedule Next Annual Visit|Nothing|
|Quaterly Visit|Three visits on 01-Oct, 01-Jan, 01-May of every year|One Month|Schedule Next Querterly Visit|Nothing|
|Midline Visit|It is an unplanned visit|NA|NA|Nothing|
|Dropout Home Visit|Immediately as child Identified as Dropout in Annual or Quarterly Visit|15 days|Nothing|Nothing|
|Dropout followup visit|After 7 days of Dropout Home Visit. Schedule the visit 5 times or stop scheduling if the child has rejoined the school in between| 10 Days|Schedule Next followup visit as per schedule|Nothing|
|Addiction Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Severe Malnutrition Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Moderate Anemia Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Severe Anemia Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Menstrual Disorder Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Chronic Sickness Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards until the vulnerability is cured.|15 Days|Schedule Next followup visit as per schedule|Nothing|
|Sickle cell Followup|Ist Visit - Immediately after vulnerability identified <br/> Subsequent visit - On same date every month next month onwards |15 Days|Schedule Next followup visit as per schedule|Nothing|

##### Important Points - 
- For scheduling of any followup or a regular visit, logic takes the scheduled date of previous date not encounter date.
#### For example - A visit is scheduled on 11-July-2019. and the next visit needs to be scheduled after 1 month of this visit on the same date.
- If the user misses this visit, User should cancel the visit on 11-July-2019 and this cancellation will schedule a new visit on 11-Aug-2019. 
- If User did not cancel this visit and this visit was done on 12-September-2019. The next visit will be scheduled on 11-Aug-2019. User needs to cancel the August visit and the cancellation will schedule a visit on 11-Sep-2019. Again cancel that visit and a new visit will be scheduled on 11-Oct-2019. Now, user can do the encounter in October 2019.