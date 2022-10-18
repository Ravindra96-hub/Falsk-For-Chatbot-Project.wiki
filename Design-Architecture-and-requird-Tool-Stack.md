**Introduction**


This Case study is all about building a data pipeline where we as a team need to setup an implement ETL approach. We will receive a data from two sources i.e World Bank’s Indicator Data and Project Data in various formats, that can be CSV, Json or need to set up API to receive the same.  To accomplish this may need to work on PySpark / Pandas and related set of frameworks, tools and cloud services.
This Approach document describes design goals and considerations, provides a high-level overview of the system architecture, and describes the data design associated with the system this preliminary data design documented transform into more technical system design specifications from which the system is built. This design document is incremental and iteratively produced during the system development life cycle, based on the circumstances of the project and the system development methodology used for developing the system




**Architecture Design**

**Approach 1 **                 

![image](https://user-images.githubusercontent.com/59417200/196336276-cdddced3-9b35-4230-bac3-7108fbbe0e06.png)


The Architecture diagram mentioned above shows all the major process and technologies. The process are as follows –
•	Need to Pull data from World Bank Data catalog either through API Call or by downloading file in CSV and Json format
•	The pulled raw data should Directly be stored in AWS S3 bucket (lnput path) using python/Pyspark Script.
•	Data Stored in S3 should be used for processing and extracting the required data set. 
•	Once the data processed it should be loaded in S3 output location on top of which we can leverage Hive to create external tables.

