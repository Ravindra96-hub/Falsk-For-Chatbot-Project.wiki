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


**Merits And Demerits:**
**MERITS:**

•	Bulk Data Processing:
However larger the data size, EMR can process huge amounts of data in ample time. It's capable of processing a few hundred terabytes of data or even petabytes.
•	AWS Integrated:
It is Integrated with all the services of AWS that makes easy availability under a roof, so the security, storage, networking everything is integrated in to one place.
•	Scalability:
Amazon EMR provides flexibility to scale our cluster up or down as your computing needs change. We can resize our cluster to add instances for peak workloads and remove instances to control costs when peak workloads subside. 
•	Saves System-Admin Time:
AWS EMR saves system admin time which would otherwise be spent configuring and provisioning onsite servers.
•	Cost-Effective:
Being cost-effective, it is cheaper than any other alternative available. Since the pricing is less, we can accommodate large amounts of data and process them within budget.

**DEMERITS:**
•	Scaling is Difficult: Adjusting the number of Amazon EC2 instances available to an Amazon EMR cluster is a difficult task when compared to other options.

•	Some knowledge is Required: As EMR is based on clustered computing, setting up the clusters requires some knowledge of cluster computing.


** Approach 2**


![image](https://user-images.githubusercontent.com/59417200/196358316-66085b5f-cc22-4f86-a6c6-aa00a798747b.png)



**Assumptions**
The Data we will receive in CSV, JSON format.
Will Use AWS Glue/EMR as ETL
Development Approach
**Approach 1:**
Step 1: Develop a script that pulls the raw data in any of the format say CSV and JSON using API call and out that in S3 bucket as a landing location.
Step 2: Pyspark script will be used that will leverage EMR cluster and process the raw data from S3 bucket and load the data into S3 output location.
Step 3: Need to create external tables on top of S3 bucket using hive.

**Approach 2:**
Step 1: Source data ie World Bank indicator and Project Lending data get extracted either by calling API or by uploading CSV/JSON to S3 bucket.
Step2: Once it gets uploaded to S3 bucket an event trigger will invoke Lambda function that in turn will trigger Glue job by sending the metadata of S3 buckets.
Step3: Need to configure Glue job with our PySpark transformation script which will get triggered by Lambda function to process the data.
Step4: The processed data will get stored in the desired output location that can be S3, RDS etc. 
Step5: Need to configure BI tool on top of output data to visualize the data.


**Merits And Demerits:**

**MERITS:**
•	ETL tool:
AWS Glue is one of the most popular AWS ETL. It is a completely managed ETL platform that simplifies the process of preparing our data for analysis. 
•	No servers to manage:
AWS Glue runs in a serverless environment. There is no infrastructure to manage, and AWS Glue provisions, configures, and scales the resources required to run your data integration jobs. 
•	Faster data integration:
Different groups can use AWS Glue to work together on data integration tasks, including extraction, cleaning, normalization, combining, loading, and running scalable ETL workflows. This way it reduces the time it takes to analyze our data.
•	Automate data integration at scale:
AWS Glue automates much of the effort required for data integration. AWS Glue crawls our data sources, identifies data formats, and suggests schemas to store your data. It automatically generates the code to run our data transformations and loading processes.
•	Cost-effective:
Glue is serverless, there is no infrastructure to provision or manage and turns out to be a cost-effective solution for ETL workflow.
 
**DEMERIT:**
•	Lack of Available Use Cases and Documentation: AWS Glue is still quite a new concept, and with serverless architecture, there is a lack of information readily available. Also, there are few use cases and ready documentation that can solve your problems.



<p class=MsoNormal style='text-align:justify;line-height:107%'><b><span
style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman"'>Comparison</span></b><span
style='font-family:"Times New Roman",serif;mso-fareast-font-family:"Times New Roman"'>:</span><o:p></o:p></p>



  | Glue | EMR
-- | -- | --
Overview | AWS Glue is a fully managed ETL (extract, transform, and   load) service. | Amazon EMR is a cloud big data platform for data   processing, interactive analysis, and machine learning.
Deployment Type | Serverless:       AWS Glue is a serverless platform. So, we don’t need to   worry about setting up the server or investing in the necessary   infrastructure. | Server Platform:       AWS EMR requires you to have the necessary infrastructure   for data operations.
Pricing | Low:       AWS Glue is an ETL tool, and it has everything integrated   to handle the ETL Workflow therefore it will cost less when compared to other   options. | High:       In the case of EMR we need to configure EC2 instances and   other required components to achieve a goal which may cost more.
Flexibility and scalability | Flexible:       As its serverless tool its easily scalable | Harder to scale:       When compared to Glue, EMR requires more work to scale up   or down
ETL Operations | Better:       It’s an Aws tool especially designed to handle ETL   operations and thus provides a better way of handling ETL tasks. | Not so good:       Can be used for ETL operations.
Performance | Slower and stable:       Its serverless nature makes it slower. It proves to be a   stable solution to handle ETL jobs. | Faster and stable:       It's faster when compared to Glue. It is also a stable   solution to handle ETL jobs.



<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoListParagraph style='text-indent:-.25in;mso-list:l7 level1 lfo6'><![if !supportLists]><b><span
style='font-size:14.0pt;line-height:107%;mso-bidi-font-family:Calibri;
mso-bidi-theme-font:minor-latin'><span style='mso-list:Ignore'>1.<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp; </span></span></span></b><![endif]><b><span
style='font-size:14.0pt;line-height:107%;color:#16191F'>AWS Glue- </span></b><b><span
style='font-size:14.0pt;line-height:107%'><o:p></o:p></span></b></p>

<p class=MsoNormal>Configuration: - <o:p></o:p></p>

<p class=MsoListParagraph style='text-indent:-.25in;mso-list:l5 level1 lfo4'><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol;mso-bidi-font-weight:bold'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b>Apache Spark ETL jobs<o:p></o:p></b></p>

<p class=MsoNormal>Number of<b> DPUs</b> for Apache Spark job<span
style='mso-spacerun:yes'>  </span>- <b>10</b><o:p></o:p></p>

<p class=MsoNormal>(A single Data Processing Unit (DPU) provides 4 vCPU and 16
GB of memory.)<o:p></o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoNormal>Duration for which Apache Spark ETL job runs - <b>10 minutes</b><o:p></o:p></p>

<p class=MsoNormal>(Minimum billing duration for each Spark job is 1-minute
(Glue version 2.0) or 10-<span style='mso-tab-count:2'>                              </span>minutes
(Glue version 0.9/1.0). The calculator assumes usage of Glue version 2.0 for <span
style='mso-tab-count:2'>                    </span>Glue Spark jobs.)<o:p></o:p></p>

<p class=MsoNormal><span style='mso-spacerun:yes'> </span><o:p></o:p></p>

<p class=MsoListParagraph style='text-indent:-.25in;mso-list:l3 level1 lfo3'><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol;mso-bidi-font-weight:bold'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b>Python Shell ETL jobs<o:p></o:p></b></p>

<p class=MsoNormal>Number of<b> DPUs</b> for Python Shell job - <b>0.0625</b><o:p></o:p></p>

<p class=MsoNormal>(Python shell job can be allocated either 1 DPU or 0.0625
DPU. A single DPU provides 4 <span style='mso-tab-count:2'>                  </span>vCPU
and 16 GB of memory.)<span style='mso-tab-count:1'>            </span><o:p></o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoNormal>Duration for which Python Shell job ETL runs -<b> 7 minutes</b><o:p></o:p></p>

<p class=MsoNormal>(Minimum billing duration for each Python Shell job is
1-minute.)<o:p></o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoListParagraph style='text-indent:-.25in;mso-list:l2 level1 lfo2'><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol;mso-bidi-font-weight:bold'><span style='mso-list:Ignore'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b>Development endpoints<o:p></o:p></b></p>

<p class=MsoNormal>Number of DPUs for each provisioned development endpoint <b>-
5<o:p></o:p></b></p>

<p class=MsoNormal>(A single Data Processing Unit (DPU) provides 4 vCPU and 16
GB of memory.)<o:p></o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

<p class=MsoNormal><span style='mso-spacerun:yes'> </span><o:p></o:p></p>

<p class=MsoNormal><b><span style='background:yellow;mso-highlight:yellow'>Total
cost - 0.75 USD</span></b><o:p></o:p></p>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'><o:p>&nbsp;</o:p></span></b></p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-.25in;mso-list:l7 level1 lfo6'><![if !supportLists]><span
style='mso-bidi-font-family:Calibri;mso-bidi-theme-font:minor-latin'><span
style='mso-list:Ignore'>2.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b><span style='font-size:14.0pt;line-height:
107%'>AWS Lambda: -</span></b> <o:p></o:p></p>

<p class=MsoListParagraphCxSpMiddle style='margin-left:1.0in;mso-add-space:
auto;text-indent:-.25in;mso-list:l0 level2 lfo5'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Number of requests - 100000 per month<o:p></o:p></p>

<p class=MsoListParagraphCxSpLast style='margin-left:1.0in;mso-add-space:auto;
text-indent:-.25in;mso-list:l0 level2 lfo5'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Duration of each request (in ms) - 10<o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:.5in'>(Duration is
calculated from the time your code begins executing until it returns or
otherwise terminates.)<o:p></o:p></p>

<p class=MsoListParagraph style='margin-left:1.0in;mso-add-space:auto;
text-indent:-.25in;mso-list:l0 level2 lfo5'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Amount of memory allocated - 5GB<o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:.5in'>(Enter the amount
between 128 MB and 10 GB) <o:p></o:p></p>

<p class=MsoListParagraph style='margin-left:1.0in;mso-add-space:auto;
text-indent:-.25in;mso-list:l0 level2 lfo5'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Amount of ephemeral storage allocated - 512<o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:.5in'>(Enter the amount
between 512 MB and 10,240 MB. The first 512 MB are at no additional charge, you
only pay for any additional storage that you configure for the function.)<o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:.5in'><o:p>&nbsp;</o:p></p>

<p class=MsoNormal style='margin-left:.5in'><b><span style='background:yellow;
mso-highlight:yellow'>Total cost - 0.00 USD</span></b><o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in'><b><span style='background:yellow;
mso-highlight:yellow'><o:p>&nbsp;</o:p></span></b></p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-.25in;mso-list:l7 level1 lfo6'><![if !supportLists]><b><span
style='mso-bidi-font-family:Calibri;mso-bidi-theme-font:minor-latin'><span
style='mso-list:Ignore'>3.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span></b><![endif]><b>AWS – S3: -<o:p></o:p></b></p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-.25in;mso-list:l4 level1 lfo1'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>S3 Standard storage - 30GB/mo<o:p></o:p></p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-.25in;mso-list:l4 level1 lfo1'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>PUT, COPY, POST, LIST requests to S3
Standard<span style='mso-spacerun:yes'>  </span>- 1000<o:p></o:p></p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-.25in;mso-list:l4 level1 lfo1'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>GET, SELECT, and all other requests from S3
Standard - 100000<o:p></o:p></p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-.25in;mso-list:l4 level1 lfo1'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Data returned by S3 Select - 0 GB/mo<o:p></o:p></p>

<p class=MsoListParagraphCxSpLast style='text-indent:-.25in;mso-list:l4 level1 lfo1'><![if !supportLists]><span
style='font-family:"Courier New";mso-fareast-font-family:"Courier New"'><span
style='mso-list:Ignore'>o<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;
</span></span></span><![endif]>Data scanned by S3 Select - 0 GB/mo<o:p></o:p></p>

<p class=MsoNormal style='margin-left:.5in'><b><span style='background:yellow;
mso-highlight:yellow'>Total cost - 0.73 USD</span></b><o:p></o:p></p>

<p class=MsoNormal><o:p>&nbsp;</o:p></p>

