# Welcome to the Energy Prediction using AWS wiki!

_Disclaimer: This code must not be used for production use as is. This sample is developed only to educate the users in using some of the features of the AWS in developing the solution. This is my personal github location and is maintained solely by me. This is not the official AWS Open source repository._

## Background

Electric and Gas Utility provider companies are deploying [Advanced Metering Infrastructure (AMI)](https://www.energy.gov/sites/prod/files/2016/12/f34/AMI%20Summary%20Report_09-26-16.pdf) that includes Smart meters at the customer premises for better Power and Utility Consumption tracking, Get Insights into the usage trends, predict future capacity needs to better manage supply and demands, increase the reliability of the services by reducing power and utility supply outages, predict energy consumptions for consumers and many more and thus providing greater user experience. 

The AWS value proposition and the agility that such companies would gain by moving to the AWS Cloud is huge in terms of breadth and the depth of services enabling such customers to achieve the success in providing their end consumers with above capabilities and become extremely customer obsessed.

## Challenges


Due to more and more adoption of AMI, the Energy and Utility companies will be presented with 1000x more smart meters data and would need agility in bringing value out of this data. This data can be leveraged in providing many insights including enabling the end users to plan for their energy consumption in future. With this goal in mind, this repository deep dives into the needs by outlining an architecture that would scale to accommodate the growth in the smart meter data, getting better insights into the Customer Energy Usage and Supply Prediction/Trends by leveraging Data Lake and providing their Data scientists, Business and End-users with cost effective, scalable, durable and highly available Data Analytics and Business Reporting capabilities including various Bill Prediction mechanisms using Machine Learning services of AWS.  

## Smart Meters Data Lake

Data is the central and the most important aspect in providing the above features. Forming the Data Lake with Smart Meters coming from IoT Edge devices and integrating other enterprise data warehousing solutions will serve critical in forming the bases for Machine Learning. Additional design considerations of data lake formation using proper Data Lake Partitioning, Optimal Partition Size, performing ETL using AWS Glue, and various approaches suited to various data volatility scenarios including additional performance considerations to take care while designing the Data Lake are explained [here](https://github.com/dhawalkp/datalake)

## Bill/Energy Prediction

This Repo will demonstrate the Energy and Bill Prediction Solutions by developing a Customer Energy Bill Prediction API by using the AWS SageMaker service. Data Lake was formed by integrating with on-premises data-warehousing solution into AWS using AWS Data Migration service and the Smart Meters data coming from IoT Edge devices into the S3 Data Lake. The solution is available [here](https://github.com/dhawalkp/datalake). 
The design is mostly serverless Lambda functions and Step Functions, leveraging ML services like AWS SageMaker and Data Lake services like AWS Glue, S3, Athena, and DynamoDB. 

## Architecture
![](https://github.com/dhawalkp/EnergyPredictionAWS/blob/master/Octank_energy_DataLake_ML_API_GW_Arch_final-2.png)

## Data Preparation

COMING SOON!

## Feature Engineering

COMING SOON!

## Training

COMING SOON!

## Testing

COMING SOON!

## Creating Inference Endpoints

COMING SOON!

## Exposing the Inference Endpoints using RESTful API

COMING SOON!