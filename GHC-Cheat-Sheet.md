# Legend Set Up

## Step 1: Gain access to your Workshop Studio AWS account

1. Open AWS Workshop Studio at [https://catalog.us-east-1.prod.workshops.aws/join/](https://catalog.us-east-1.prod.workshops.aws/join/)
2. Choose your preferred sign-in method. For AWS guided events, choose Email OTP.

<img width="420" alt="image" src="https://github.com/finos/legend/assets/59034910/8333c509-ac23-4b0f-949e-8335aaaa74c6">

3. Enter the code provided by the event organizer into the text box. You will usually find this code on a slide that is being shown, or a paper printout at your table.

<img width="417" alt="image" src="https://github.com/finos/legend/assets/59034910/a6ceada3-8789-497a-9244-a930306d073e">

4. Read and agree to the Terms and Conditions by selecting _I agree with the terms and conditions_ and choose Join Event.

<img width="920" alt="image" src="https://github.com/finos/legend/assets/59034910/1bd7e7a8-211c-49f7-a841-2107a08bfd0f">


## Step 2: Access the console of your AWS account

1. Access the console of your AWS account for the event by clicking the link in the sidebar.

<img width="1145" alt="image" src="https://github.com/finos/legend/assets/59034910/0f04f304-2222-430d-8ea9-024119d28c10">


2. Click on the Legend GitHub [Link](https://github.com/finos/legend/tree/master/installers/ghc) and Launch CloudFormation stack

<img width="1568" alt="image" src="https://github.com/finos/legend/assets/59034910/b2166f9e-df27-4891-bd42-c2ef39cf2703">

You will be taken to the Quick create stack 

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

The first step to bring in the additional surface temperature dataset is to define the schema.  We will add to the relational model already defined.

## Build Joins (Follow along)
ow that the table schema for surface temperature is defined, we need to join it with the country dataset.  We will add a join for the two tables into the relationship schema.

## Create a New Class (Your turn)
The relational schema is now complete. We start building the logical model to define the entity.  You will add a class for Surface Temperature. <<Add instructions>>

## Map the New Class (Your turn)
The last step in modeling is mapping the physical schema definition to the logical model. <<Add instructions>>

## Visualize in a Diagram (Your turn)
Navigate to the "EmissionsModelDiagram" under the model package.  You can now drag and drop the SurfaceTemperature class onto the diagram.  You can see that the relationship to the Country class was added for you based on the association that we modeled earlier.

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



# References