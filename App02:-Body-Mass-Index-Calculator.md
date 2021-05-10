# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | 5'0 Feet 7 stone, 2 lb | 5'0 Feet 7 stone, 2 lb | 19.6 | 19.6 | Done |
| 02 | 5'5 Feet 7 stone, 12 lb | 5'5 Feet 7 stone, 12 lb | 18.3 | 18.3 | Done | 
| 03 | 5'5 Feet 10 stone, 10 lb | 5'5 Feet 10 stone, 10 lb | 24.9 | 24.9 | Done | 
| 04 | 5'5 Feet 12 stone, 12 lb | 5'5 Feet 12 stone, 12 lb | 29.9 | 29.9 | Done |
| 05 | 5'5 Feet 15 stone, 6 lb | 5'5 Feet 15 stone, 6 lb | 35.9 | 35.9 | Done |
| 06 | 6'0 Feet 7 stone, 3 lb | 6'0 Feet 7 stone, 3 lb | 13.6 | 13.6 | Done | 
| 07 | 6'0 Feet 10 stone, 3 lb | 6'0 Feet 10 stone, 3 lb | 19.3 | 19.3 | Done |
| 08 | 6'0 Feet 15 stone, 10 lb | 6'0 Feet 15 stone, 10 lb | 29.8 | 29.8 | Done |
| 09 | 6'4 Feet 7 stone, 12 lb | 6'4 Feet 7 stone, 12 lb | 13.3 | 13.3 | Done |
| 10 | 6'4 Feet 11 stone, 4 lb | 6'4 Feet 11 stone, 4 lb | 19.2 | 19.2 | Done |
| 11 | 1.5 Metres 45.5kg | 1.5 Metres 45.5kg | 20.22 | 20.22 | Done |
| 12 | 1.6 Metres 50kg | 1.6 Metres 50kg | 19.53 | 19.53 | Done |
| 13 | 1.6 Metres 68.2kg | 1.6 Metres 68.2kg | 26.64 | 26.64 | Done |
| 14 | 1.6 Metres 82kg | 1.6 Metres 82kg | 32.03 | 32.03 | Done |
| 15 | 1.6 Metres 98kg | 1.6 Metres 98kg | 38.28 | 38.28 | Done | 
| 16 | 1.8 Metres 46kg | 1.8 Metres 46kg | 14.20 | 14.20 | Done | 
| 17 | 1.8 Metres 65kg | 1.8 Metres 65kg | 20.06 | 20.06 | Done |
| 18 | 1.8 Metres 100kg | 1.8 Metres 100kg | 30.86 | 30.86 | Done |
| 19 | 1.9 Metres 50kg | 1.9 Metres 50kg | 13.85 | 13.85 | Done | 
| 20 | 1.9 Metres 72kg | 1.9 Metres 72kg | 19.94 | 19.94 | Done |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, One of the improvements for the BMI could be to use different measurements that are suited to other people
2. Improvement, Being able to put your age in the BMI Calculator so that you can get a more suited result
3. Improvement, Add an ethnic group option so that the Bame message pops up only for the users that are within the category 
4. Improvement, at the end of the result, if you are overweight, overweight or underweight you can show the calorie intake you need to gain or loose weight
5. Improvement, add an option for activity and calorie intake so that the result can tell you if you need to do more activity or have higher or lower calorie intake