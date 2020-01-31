#### Purpose of these Reports:

These reports are built to see the overall progress of Adolescents during the program. Each report is a report with the various indicators and line list attached to it.

#### How the reports are calculated:

1. This report takes the data from 1st `Annual visit as Baseline Visit`. 
2. `Midline 2019 as Endline 2019` in case Baseline year 2018 is selected.
3. 2020 onwards Endline visit will be there.
4. In case of other indicators, the latest monthly followup visits are considered.  

#### Following is the list of available reports 

**1.** [Prevalence of Anemia with Line List](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#1-prevalence-of-anemia-with-line-listing)

**2.** [Menstrual Hygiene Practices with Line List](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#1-menstrual-hygiene-practices-with-line-listing)

**3.** [School Dropout Ratio with Line Listing](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#3-school-dropout-ratio-with-line-listing)

**4.** [Prevalence of Substance Misuse With line listing](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#4-prevalence-of-substance-misuse-with-line-listing)

**5.** [Adolescent with Menstrual Disorder With Line List](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#5-adolescents-with-menstrual-disorder-with-line-list)

**6.** [Line List of Sickle Cell Anemia Disease](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#6-line-list-of-sickle-cell-anemia-disease)

**7.** [Line list of Sickle Cell Trait](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#7-line-list-of-sickle-cell-trait)

**8.** [Chronic Sickness Save With line listing](https://github.com/avniproject/sewa-rural/wiki/Objective-Driven-Reports#8-chronic-sickness-with-line-listing)

## 1. Prevalence of Anemia with line listing

#### Definition:

This report shows the HB trend in Adolescents throughout the program. The milestones are Baseline and End line of each year. In baseline status, it shows the number of Adolescents with severe, moderate, mild anaemia and normal HB. End-line will be done in the March month of every year for an Adolescent until s/he exits from the program.
In End-line status, it shows the HB status captured in each end-line encounter.
In this report, we also show the number of where HB is not captured or End-line is not done.

#### Metabase Report: [Prevalence of Anemia with Line List](https://reporting.openchs.org/question/625)

#### Indicators and logic for Indicators: 

|Indicator|Number Calculation|Percentage Calculation|
|-------|------|------|
|Baseline Year|Year of Baseline (selected from Filter)|NA|
|Baseline Status|Status in Baseline `Severe`/`Moderate`/`Mild`/`Normal`/`HB not done`|NA|
|Baseline Male/Female/Total|Number of Adolescent in the particular HB status in baseline enconter|(Number of Adolescents with given HB status/Total Baseline done)*100|
|Baseline Line List|Line list of Adolescent for the particular Indicator|NA|
|Transitioned to|In the particular Endline year what is the status of Adolescent `Severe`/`Moderate`/`Mild`/`HB not done`/`End-line not done` etc.|NA|
|Endline Year|This will show the year of End-line encounter|NA|
|Endline Male/Female/Total|Number of Adolescent in the particular HB status in various end-line enconters|(Number of Adolescents with given HB status/Total Adolescent in that indicator in the baseline)*100|
|Endline Line List|Line list of Adolescent for the particular Indicator|NA|

#### Filter:

Baseline Year: 

By this filter the baseline year can be selected and based on baseline year all the endline year will be shown in the report. for eg: 2019 is selected as the baseline year, then End-line year 1 will be 2020, End-line Year 2 will be 2021 and so on.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 2. Menstrual Hygiene Practices With line listing

#### Definition:

This report shows the Menstrual hygiene practice among the adolescents during baseline and how that practice is changing over a period of time i.e. in the end line of the following years.

#### Metabase Report: [Mentrual Hygiene Practices with Line List](https://reporting.openchs.org/question/627)

#### Indicators and logic for Indicators: 

|Indicator|Number Calculation|Percentage Calculation|
|-------|------|------|
|Baseline Year|Year of Baseline (selected from Filter)|NA|
|Baseline Status|The list of Absorbent used by Adolescents during Baseline (`Falalin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`)|NA|
|Baseline|Number of Adolescents using (`Falanin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`) as absorbent during Baseline|(Number of using particular Absorbent)/(Sum of Adolescent using (`Falalin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`) as Absorbent)*100|
|Baseline Line List|Line list of Adolescent for the particular Indicator|NA|
|Transitioned to|What Absorbents are used by Adolescents during various end lines. `Falalin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`/`data not captured`|NA|
|Endline Year|This will show the year of End-line encounter|NA|
|Endline|Number of Adolescents using (`Falanin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`/`data not captured`) as absorbent during End line|(Number of using particular Absorbent)/(Sum of Adolescent using (`Falalin`/`Kit Pad`/`Sanitary Pad`/`Old Cloth`/`Data not captured`) as Absorbent)*100||
|Endline Line List|Line list of Adolescent for the particular Indicator|NA|

#### Filter:

Baseline Year: 

By this filter the baseline year can be selected and based on baseline year all the endline year will be shown in the report. for eg: 2019 is selected as the baseline year, then End-line year 1 will be 2020, End-line Year 2 will be 2021 and so on.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 3. School Dropout Ratio with Line Listing

#### Definition:

This report has the number of the school-going status of Adolescents in the system during Baseline. and how many dropouts rejoin the school or how many school-going had dropped off eventually during the end line encounters.

#### Metabase Report: [School Dropout Ratio with Line Listing](https://reporting.openchs.org/question/630)

#### Indicators and logic for Indicators: 

|Indicator|Number Calculation|Percentage Calculation|
|-------|------|------|
|Baseline Year|Year of Baseline (selected from Filter)|NA|
|Baseline Status|Status of Adolescents in baseline `School going`/`Dropped Out`/`Data not captured`|NA|
|Baseline Male/Female/Total|Number of `Male`/`Female`/`Total` adolescents that are going to school or have dropped out during baseline|(Total number of adolescents in `school going`/`dropped out` category in baseline)/ Total adolescent who have answered this question in Baseline * 100|
|Baseline Line List|Line list of Adolescent for the particular Indicator|NA|
|Transitioned to|The status of Adolescent in Endline of different years (`School Going`/`Dropped Out`/`Data not captured`)|NA|
|Endline Year|This will show the year of End-line encounter|NA|
|Endline Male/Female/Total|Total number of adolescents in `school going`/`dropped out`/`data not captured` category in end line|(Total number of adolescents in `school going`/`dropped out`/`data not captured` category in end line)/(Total adolescents who have answered this question in baseline) * 100|
|Endline Line List|Line list of Adolescent for the particular Indicator|NA|

#### Filter:

Baseline Year: 

By this filter the baseline year can be selected and based on baseline year all the endline year will be shown in the report. for eg: 2019 is selected as the baseline year, then End-line year 1 will be 2020, End-line Year 2 will be 2021 and so on.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 4. Prevalence of Substance Misuse With line listing

#### Definition:

This report has the number of adolescents with various addiction status in the system during the Baseline. and how the status is changing for adolescents eventually during the end line encounters.

#### Metabase Report: [Prevalence of Substance Misuse with Line List](https://reporting.openchs.org/question/641)

#### Indicators and logic for Indicators: 

|Indicator|Number Calculation|Percentage Calculation|
|-------|------|------|
|Baseline Year|Year of Baseline (selected from Filter)|NA|
|Baseline Status|Status of Adolescents in baseline `Tobacco`/`Alcohol`/`Both`/`No Addiction`|NA|
|Baseline Male/Female/Total|Number of Male/Female/Total adolescents with any type of addiction|(Total number of adolescents with any addiction in the baseline)/ Total adolescent who have answered this question in Baseline * 100|
|Baseline Line List|Line list of Adolescent for the particular Indicator|NA|
|Transitioned to|The status of Adolescent in Endline of different years (`Tobacco`/`Alcohol`/`Both`/`No addiction`/'Data not captured')|NA|
|Endline Year|This will show the year of End-line encounter|NA|
|Endline Male/Female/Total|Total number of adolescents in `Tobacco`/`Alcohol`/`Both`/`No addiction`/'Data not captured` category in end line|(Total number of adolescents in `Tobacco`/`Alcohol`/`Both`/`No addiction`/'Data not captured` category in end line)/(Total adolescents who have answered this question in baseline) * 100|
|Endline Line List|Line list of Adolescent for the particular Indicator|NA|

#### Filter:

Baseline Year:

By this filter the baseline year can be selected and based on baseline year all the endline year will be shown in the report. for eg: 2019 is selected as the baseline year, then End-line year 1 will be 2020, End-line Year 2 will be 2021 and so on.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 5. Adolescents with Menstrual Disorder With Line List

#### Definition:

This report shows the number of Adolescents suffering from various menstrual disorders such as Lower abdominal, Backache, leg pain, Nausea and vomiting, Headache, Abdominal Vaginal discharge, Heavy bleeding, Irregular menses and Other. This report shows the numbers and with the number, there is a line list of those adolescents. And the number is calculated from baseline based on the baseline year selected. for eg: if Baseline year is 2019 selected then the number in this report will show the number of Adolescents with any of the above menstrual disorder identified in the baseline of the year 2019.

#### Metabase Report: [Adolescent with Menstrual Disorder With Line List](https://reporting.openchs.org/question/647)

#### Indicators and logic for Indicators: 

|Column|Logic|
|-------|------|
|Year|Baseline year (selected in the filter)|
|Disorder|Name of disorder (Lower abdominal, Backache, leg pain, Nausea and vomiting, Headache, Abdominal Vaginal discharge, Heavy bleeding, Irregular menses and Other)|
|Total|Total female adolescents suffering from any given menstrual disorder|
|Line List|Link of line list of adolescents suffering from given disorder|

#### Filter:

Baseline Year:

By this filter the baseline year can be selected and based on baseline encounters filled in that year will be shown in the report. for eg: 2019 is selected as the baseline year then the numbers will be calculated form the cases where baseline is done in 2019.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 6. Line List of Sickle Cell Anemia Disease

#### Definition:

This report shows all adolescents with Sickle cell disease at any given point of time. If the date filter is applied then the list shows the Adolescents that were enrolled in that(selected) time period.

#### Metabase Report: [Line List of Sickle Cell Anemia Disease](https://reporting.openchs.org/question/634)

#### Indicators and logic for Indicators: 

|Column|Logic|
|-------|------|
|Name|Name of Adolescent|
|Age|Age of Adolescent|
|Gender|Gender of Adolescent|
|Address|Addres of Adolescent|
|Counselling Done|Whether counselling is done or not when sickle cell test was done|
|Visited Hospital|Adolescent visited the hospital or not in recent followup visit|
|On Regular Treatment|If Adolescent is on regular treatment (from recent followup visit)|
|Undergone Crisis|If Adolescent has undergone any crisis (from recent followup visit)|

#### Filter:

**Start Date and End Date:**

This filter is on the enrollment date. The line list will show the cases that are enrolled between given dates.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 7. Line List of Sickle cell Trait

#### Definition:

This list shows information about Adolescents who are identified with sickle cell trait. This shows only the cases that are enrolled in the selected time period (start date and end date).

#### Metabase Report: [Line List of Sickle cell Trait](https://reporting.openchs.org/question/636)

#### Indicators and logic for Indicators: 

|Column|Logic|
|-------|------|
|Name|Name of Adolescent|
|Age|Age of Adolescent|
|Gender|Gender of Adolescent|
|Address|Address of Adolescent|
|Sickle Cell Test|Trait (Sickle cell result)|

#### Filter:

**Start Date and End Date:**

This filter is on the enrollment date. The line list will show the cases that are enrolled between given dates.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.

## 8. Chronic Sickness With line listing

#### Definition:

This report shows the number of Adolescents suffering from various chronic sicknesses such as Heart Problem, Kidney Disease, Sickle Cell Anemia, Epilepsy or any other chronic sickness. This report shows the numbers and with the number, there is a line list of those adolescents. And the number is calculated from baseline based on the baseline year selected. for eg: if Baseline year is 2018 selected then the number in this report will show the number of Adolescents with any of the above chronic sicknesses identified in the baseline of the year 2019.

#### Metabase Report: [Chronic Sickness With line listing](https://reporting.openchs.org/question/644)

#### Indicators and logic for Indicators: 

|Column|Logic|
|-------|------|
|Year|Baseline year selected from the filter.|
|Disease|Name of Chronic sickness (Heart Problem, Kidney Disease, Sickle Cell Anemia, Epilepsy and other)|
|Male|Number of Male Adolescents with respective chronic sickness|
|Female|Number of Female Adolescents with respective chronic sickness|
|Other|Number of Other gender Adolescents with respective chronic sickness|
|Total|Number of Total (all genders) Adolescents with respective chronic sickness|
|Line List|Link of line list of Adolescents|

#### Filter:

Baseline Year:

By this filter the baseline year can be selected and based on baseline encounters filled in that year will be shown in the report. for eg: 2019 is selected as the baseline year then the numbers will be calculated form the cases where the baseline is done in 2019.

**Note**:
- Exit Cases/Void Cases - 
The report shows only the Adolescents that are currently in the program. Based on the above example if the Baseline is done in 2019 and in 2020 the Adolescent is exited then s/he will not be counted in the report.