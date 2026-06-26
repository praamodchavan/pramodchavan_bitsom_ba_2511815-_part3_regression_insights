Task 3: Create Dummy Variables

Dummy variable created for 
Month
region
store_type

While running regression only 3 are considered because regression model automatically includes an Intercept (the baseline constant)

Month

month_JAN_dummy	
month_Feb_dummy	
month_Mar_dummy	
month_Apr_dummy


Region
 
region_dummy_north	
region_dummy_east	
region_dummy_west	
region_dummy_south


store_type 

store_residential_dummy	
store_high street_dummy	
store_airtport_dummy 
store_mall_dummy


Task 8: Write Model Equations

Simple regression equations
Depedent variable = intecept + coefficent * indepedent variable + error term

Multiple regression equation
Depedent variable = intecept + coefficent * indepedent variable1 + coefficent * indepedent variable2+ coefficent * indepedent variable3+ .........+error term

Explanation of each coefficient
Each unit in marketing spend shows increas in sales by 1.196
Each Footfall shows increase  sales by 28.62
Each unit of inventory_availability_pct	increase sales by 2747.630212
Each unit of avg_discount_pct shows decrease in sales by-49562.1494
Each unit of competitor_distance_km	shows drop in sales by-3234.243602
Each unit of staff_count increase sales by 2920.884216
Each unit of region_dummy_east shows drop in sales by -14168.36569
Each unit of region_dummy_west shows increase in sales by 8501.371932
Each unit of region_dummy_south shows increase in sales by7976.809153


Explanation of dummy variables
Dummy varibale is created to region , store type and months 
This is to check marketing sales trend if any particular region or store in particular months base on competitior location 

Reference category used
Region

Final model selected
Multivaribale regression

Reason for selecting the final model
Becuase R square is 83% where in single varibale it is lower than 80% .It is easy to catch which variable plays important role in drop in sales so that company can focus to improve the sales