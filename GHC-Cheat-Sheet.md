# Legend Set Up

## Step 1: Gain access to your Workshop Studio AWS account

1. Open AWS Workshop Studio at [https://catalog.us-east-1.prod.workshops.aws/join?access-code=7a77-0eb03a-4e](https://urldefense.com/v3/__https:/catalog.us-east-1.prod.workshops.aws/join?access-code=7a77-0eb03a-4e__;!!O2kDR7mm-zSJ!q9wvl0V7zZWJVqDdHd1FKrzNhwPoyP2OWeZvPxWhGN-utbIxG1u4sXSCwcjbeU5SW24mqxYOZpi_BCkPqgnG$)
2. Choose your preferred sign-in method. For AWS guided events, choose Email OTP.

<img width="420" alt="image" src="https://github.com/finos/legend/assets/59034910/8333c509-ac23-4b0f-949e-8335aaaa74c6">

3. Enter the code provided by the event organizer into the text box. You will usually find this code on a slide that is being shown, or a paper printout at your table. **You can skip this step if the link under #1 already contains the access code.**

<img width="417" alt="image" src="https://github.com/finos/legend/assets/59034910/a6ceada3-8789-497a-9244-a930306d073e">

4. Read and agree to the Terms and Conditions by selecting _I agree with the terms and conditions_ and choose Join Event.

<img width="920" alt="image" src="https://github.com/finos/legend/assets/59034910/1bd7e7a8-211c-49f7-a841-2107a08bfd0f">


## Step 2: Access the console of your AWS account

1. Access the console of your AWS account for the event by clicking the link in the sidebar.

<img width="1145" alt="image" src="https://github.com/finos/legend/assets/59034910/0f04f304-2222-430d-8ea9-024119d28c10">


2. Go to the [Legend GitHub Website](https://github.com/finos/legend/tree/master/installers/ghc) in a new browser tab and click on the "Launch Stack" at the bottom of the page.

<img width="1568" alt="image" src="https://github.com/finos/legend/assets/59034910/b2166f9e-df27-4891-bd42-c2ef39cf2703">

You will be taken to the Quick create stack page.

## Step 3: Setup Legend Workbench
1. Acknowledge and click Create stack. 

<img width="1260" alt="image" src="https://github.com/finos/legend/assets/59034910/daa17dda-ec7a-4bf3-8d81-006e08d30eef">
<img width="619" alt="image" src="https://github.com/finos/legend/assets/59034910/d923a9c6-dc24-492c-b254-17db392dc253">

This takes a few minutes to complete.

## Step 4: Launch Legend Workbench and begin exploration

After the CloudFormation stack completes, you are now ready to launch the Legend Workbench URL. 

1. Select outputs tab and click on Studio Url

<img width="835" alt="image" src="https://github.com/finos/legend/assets/59034910/6f2c5d4f-77ed-4cd6-8f1a-81ac83fba071">

## Step 5: Choose Legend project and create workspace

1. Choose the _LegendStarterModel_ Legend project by clicking on the drop down.

<img width="1459" alt="image" src="https://github.com/finos/legend/assets/59034910/60517280-e15d-44af-9f85-4b2f7a49d21b">

2. Hit the "+" symbol to create a workspace to start working in Legend. You can give the workspace any name you want.

<img width="908" alt="image" src="https://github.com/finos/legend/assets/59034910/21c6704b-4bcb-492c-9cae-9505093a433a">
<img width="767" alt="image" src="https://github.com/finos/legend/assets/59034910/8fc5be86-dd7a-4e72-95c5-764d931cfeed">

You are all set! 

# Data Modeling Guide

## Edit the Relational Schema (Follow along)

First, let's create a new table in our relational schema so that we can bring in the new surface temperature dataset.

## Build Joins (Follow along)
Now that the table schema for surface temperature is defined, we need to join it with the country dataset. We will add a join for the two tables into the relationship schema.

## Create a New Class (Let's do this together)
Let's create a new _SurfaceTemperature_ class. 

1. Make sure that the model package is highlighted/selected.
<img width="443" alt="image" src="https://github.com/finos/legend/assets/59034910/583beef9-710f-4469-a640-3f6674cbecfa">

2. Click on the "+" icon and select _Class_.
<img width="577" alt="image" src="https://github.com/finos/legend/assets/59034910/8d476694-175c-43c5-929c-cf8ae58cf3a8">

3. Name the new Class SurfaceTemperature. All in one word, camelcase. Click "create" when done.
<img width="636" alt="image" src="https://github.com/finos/legend/assets/59034910/65864a4a-2056-490f-953c-13f5bedb3202">

4. Add 3 attributes to your class by hitting the "+" sign: _country, year, temperatureChange_. Please see screenshot for datatype and cardinality.
<img width="1253" alt="image" src="https://github.com/finos/legend/assets/59034910/bb5b34ae-5423-47a0-b1a3-138d664a994c">

5. Hit F9 or click on the Hammer icon at the bottom right to compile your new code.
<img width="146" alt="image" src="https://github.com/finos/legend/assets/59034910/8638715c-1703-46ff-98dd-8a7969985740">

## Map the New Class (Let's do this together)
Now, we will map our new _SurfaceTemperature _ Class to our data. 

1. Navigate to the _SustainabilityStatisticsMapping_ in the mapping package.
<img width="776" alt="image" src="https://github.com/finos/legend/assets/59034910/e6fd5553-b9de-4761-9ead-6eba1aa11fa4">

2. Drag and drop the _SurfaceTemperature_ Class in the Mapping Editor (where also the other Classes are listed). Hit "Create" in the dialog that pops up.
<img width="1076" alt="image" src="https://github.com/finos/legend/assets/59034910/affca50b-333f-49fb-b47e-f4f28a95c3ee">

3. Navigate to the store package, and select the _SustainabilityStatisticsDatabase_. Drag the store into the source Editor on the right-hand side. Select the surface_temperature_change table from the drop down that appears.
<img width="1408" alt="image" src="https://github.com/finos/legend/assets/59034910/59736411-774e-4e9e-8c82-276f5b5746cb">

4. Drag and drop the columns of the surface temperature datasets (on the right) to the respective attributes (on the left). See screenshot for details.
<img width="1105" alt="image" src="https://github.com/finos/legend/assets/59034910/36bd5b9b-c05a-4cf7-a087-1a731bcd8638">

5. Hit F9 or click on the Hammer icon at the bottom right to compile your new code.
<img width="146" alt="image" src="https://github.com/finos/legend/assets/59034910/8638715c-1703-46ff-98dd-8a7969985740">

## Build the relationship between our 2 datasets 

1. Use the Country Class to build the relationship between _ProductionBasedCarbonDioxideEmissions_ Class and the _SurfaceTemperature_ Class. Navigate to the Country Class and add the surfaceTemperature attribute. See screenshot for details.

<img width="1413" alt="image" src="https://github.com/finos/legend/assets/59034910/c0d60e53-325c-4eda-811e-1ec73cc1d7a4">

2. Now update your Country Class Mapping. Navigate to the _SustainabilityStatisticsMapping_, select the _Country_ Class and map the _country_surface_temperature_join_ to the _surfaceTemperature_ attribute.
<img width="1452" alt="image" src="https://github.com/finos/legend/assets/59034910/2420c1c3-43d6-48b8-8e69-e3fd38e16c69">


## Visualize in a Diagram (Let's do this together)
1. Navigate to the "EmissionsModelDiagram" under the model package.  
2. You can now drag and drop the _SurfaceTemperature_ class onto the diagram.  You can see that the relationship to the Country class was added for you based on the association that we modeled earlier. Tip: You can move the class box and the relationship lines around to make the diagram pretty.

<img width="1448" alt="image" src="https://github.com/finos/legend/assets/59034910/d0540289-d7d0-4795-9ded-b7b6d1b6d5ef">

# Data Queries
* Query 1 - Part 1: Get the number of distinct countries that have production based carbon dioxide emission statistics.
* Query 1 - Part 2: Get the list of distinct countries that have production-based carbon dioxide emission statistics.
* Query 2: Get the top 10 countries with highest carbon dioxide emissions in 2021.
* Query 3: Get top 10 countries by average emissions across all years available in the data set.
* Query 4: List all countries and their surface temperature change in 2020.
* Query 5: Get top 10 countries with largest surface temperature change between 2016 and 2021.
* Query 6: Query and sort countries by average (1)surface temperature & then by average (2)carbon dioxide across all years since 2001

# Mini User Guide for Data Queries

## Launch queries
To create a query, right-click on any class.

<img width="652" alt="image" src="https://github.com/finos/legend/assets/59034910/98f1d120-8c8e-4a15-bde9-0bf1d611d8ba">

## Add attributes
Add attributes you want to query by dragging & dropping them into the "fetch structure panel".

<img width="1430" alt="image" src="https://github.com/finos/legend/assets/59034910/59665e29-e1ed-4844-b78a-2872a4b5a685">

## Apply operations
Apply operations on your data, by clicking on the "sigma" symbol. Options include:
- Sum: Adds up all values
- Average: Returns the average
- Count: Counts values
- Distinct count: Returns distinct count value

<img width="549" alt="image" src="https://github.com/finos/legend/assets/59034910/dd0ec656-ab27-4260-a2a9-89cea9556b0e">

## Add filter
Add a filter to your query by dragging & dropping an attribute to the "filter" panel. Click on the drop down to see available filter options. Alternatively, you can add a filter by right-clicking on the table values. Note: the filter specs will not be persisted in the query.

<img width="1431" alt="image" src="https://github.com/finos/legend/assets/59034910/e54ad316-a1b4-4223-892f-d9c083953b88">
<img width="933" alt="image" src="https://github.com/finos/legend/assets/59034910/1ed347d5-8388-462c-bb8b-2eded54985de">

## Sort query results
To sort query results, navigate to the "result set modifier" and add filter conditions. Alternatively, you can sort the results directly in the table by clicking on the column headers. Note: the filter specs will not be persisted in the query.

<img width="509" alt="image" src="https://github.com/finos/legend/assets/59034910/93d5a44e-7027-40f1-8432-2ce74b1c43ff">

<img width="505" alt="image" src="https://github.com/finos/legend/assets/59034910/73fb9183-423e-4ed2-a9fa-aead411ee987">

<img width="453" alt="image" src="https://github.com/finos/legend/assets/59034910/ae009a57-f1e6-4356-821a-5db3a91c78fd">

## Remove duplicates
To remove duplicate values to create a unique set of values, click on "result set modifier" and check the "Eliminate duplicate rows" box.

<img width="566" alt="image" src="https://github.com/finos/legend/assets/59034910/3f998419-e430-43e8-937a-7db9aaf68da7">

## Restrict number of rows
To specify in your query how many rows you'd like to have returned go to the "result set modifier" and enter the desired value under "Limit results".

<img width="584" alt="image" src="https://github.com/finos/legend/assets/59034910/a2c11402-35ba-4101-949e-8d71f2474123">

# Resources
## Deck
[GraceHopper_Final.pdf](https://github.com/finos/legend/files/12709443/GraceHopper_Final.pdf)

## Data Model 
**Last Resort** in case you get stuck during the exercises or your Legend instances crashes. Please refer to this document to see the entire data model code (including data queries). You can copy/paste this in your Studio project when hitting F8 to enter text mode and then F9 to compile. Make sure that the any other code is deleted before doing this.

* Word file [GHCModelCode.docx](https://github.com/finos/legend/files/12665271/GHCModelCode.docx)
* Text file [grace_hopper_code.txt](https://github.com/finos/legend/files/12686670/grace_hopper_code.txt)

## Query Results
Query 1 - Part 1: Get the number of distinct countries that have production based carbon dioxide emission statistics.
<img width="1420" alt="image" src="https://github.com/finos/legend/assets/59034910/dfffa8c6-b19a-43cd-9d93-3cb30ad49cb2">

Query 1 - Part 2: Get the list of distinct countries that have production-based carbon dioxide emission statistics.
<img width="1425" alt="image" src="https://github.com/finos/legend/assets/59034910/911bee80-8728-4724-86cb-7cd6625a6309">
<img width="1163" alt="image" src="https://github.com/finos/legend/assets/59034910/d86253d7-3748-421f-907d-2c085ae592cf">

Query 2: Get the top 10 countries with highest carbon dioxide emissions in 2021.
<img width="1418" alt="image" src="https://github.com/finos/legend/assets/59034910/d5eb9bf4-48bc-40f8-9f3f-7d39d40d0df9">
<img width="1168" alt="image" src="https://github.com/finos/legend/assets/59034910/71f00629-53bd-404d-ba1e-823d47f9f4fb">

Query 3: Get top 10 countries by average emissions across all years available in the data set.
<img width="1429" alt="image" src="https://github.com/finos/legend/assets/59034910/487654f2-1b92-48e9-a034-e8a1b0f00d0c">
<img width="1160" alt="image" src="https://github.com/finos/legend/assets/59034910/f738ff45-0304-4235-a31d-028dfebd800e">

Query 4: List all countries and their surface temperature change in 2020.
<img width="1428" alt="image" src="https://github.com/finos/legend/assets/59034910/51809dba-a580-4442-a5df-dfa0c91f8024">

Query 5: Get top 10 countries with largest surface temperature change between 2016 and 2021.
<img width="1432" alt="image" src="https://github.com/finos/legend/assets/59034910/952e696d-e7ba-4c14-a1f9-0e86d94dab5d">
<img width="1168" alt="image" src="https://github.com/finos/legend/assets/59034910/365ce7f3-7183-4438-b7a8-4f7d802d6e9e">

Query 6: Query and sort countries by average (1)surface temperature & then by average (2)carbon dioxide across all years since 2001
<img width="1438" alt="image" src="https://github.com/finos/legend/assets/59034910/314c2434-6c8e-4947-8f61-3a85bb5af633">

## Legend Website

[https://legend.finos.org/](https://legend.finos.org/)
