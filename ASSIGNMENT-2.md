## 1. What is Splunk
* Splunk is a unified data platform that allows teams to work together or individually to ensure machine critical digital system stay secure and reliable.

* Whether in ITOps, DevOps, SecOps, splunk can provide the key to enterprise resilience and help to build a safer digital world.

* Primary features of splunk makes machine data available, accessible, usable to everyone in organisation.

* Heart of splunk is index, which contains the machine data from sources such as servers, network devices and web applications.

* Splunk is a software platform designed for searching, monitoring, and analyzing machine-generated data. It is widely used for log analysis, security information and event management.

## 2. Intro to splunk
There several main functions of splunk enterprise such as:

1. Index Data-Splunk can collect and index data from diverse sources, including logs, events, metrics, and other machine-generated data. It supports the ingestion of data from applications, servers, network devices, security systems, and more.

2. Search and Investigate-Once data is ingested, Splunk indexes it, making it easy to search and analyze. Splunk's search functionality allows users to query and explore their data using a powerful search language, enabling them to find specific information or patterns quickly.

3. Add Knowledge- It gives data classification, add enrichment, normalize and save report for future use.

4. Monitor and Alert- Monitoring of data, allowing organizations to gain insights into ongoing events and activities. Users set up alerts based on predefined conditions. When certain events or patterns are detected in the data, Splunk can generate alerts, enabling timely responses to critical situations.

5. Report and analyze-Gives groups in organization the information they need organized by the data collected in the dashboard.

## 3. Using fields
* Splunk, fields are key pieces of information extracted from raw data during the indexing process. 

* Fields make it easier to search, analyze, and visualize data. 

* Fields can be automatically extracted using Splunk's built-in field extraction mechanisms, or users can define custom fields based on their specific needs.

**1. Automatic Field Extraction:**
* This process is often referred to as field extraction or field discovery. Splunk uses regular expressions and configuration files to identify and extract fields from the incoming data.

* Search-Time Extraction:

--> You can use the extracted fields directly in searches to filter, group, and analyze data. 

* Index-Time Extraction:

--> Here we can improve search performance, especially when dealing with large volumes of data.

**2. Custom Field Extraction:**

Users can define their own custom fields based on specific requirements. This is often done using field extraction configurations in Splunk's settings.

* Using Regular Expressions:

--> Define custom field extractions using regular expressions to match patterns in your data. 

**3. Field Aliasing:**

Splunk allows users to create aliases for fields, making it easier to refer to them in searches or reports.

**4. Field Transformation:**

Users can apply transformations to fields to modify their values or create new fields based on existing ones.

**5. Field Extraction in Searches:**

Fields play a crucial role in searches. You can use fields to filter and manipulate data, as well as create meaningful visualizations.

**6. Field Visualization:**

Splunk's visualization tools make it easy to create charts, tables, and other visual representations of data based on fields.

**7. Field-level Security:**

Splunk provides options for field-level security, allowing administrators to control access to specific fields based on user roles.

## 4. Intro to dashboard
Dashboards are powerful tools for visualizing and presenting data in a meaningful and interactive way. Dashboards help users analyze and monitor data by providing a consolidated view of key metrics, trends, and insights.

**1. Purpose of Dashboards:**

Data Visualization: Dashboards allow users to create visual representations of data, making it easier to interpret and understand complex information.

Real-Time Monitoring: Dashboards provide a real-time view of data, allowing users to monitor key performance indicators and respond quickly to changing 
conditions.

Customization: Users can customize dashboards to display the most relevant information for their specific use cases and roles

**2. Components of a Splunk Dashboard:**

Panels: Panels are the building blocks of a dashboard. Each panel represents a visual element such as a chart, table, or map.

Searches: Dashboards are driven by searches that retrieve and filter data. Each panel typically includes a search query to fetch the required data.

Visualization Options: Splunk offers various visualization options, including charts (line, bar, pie), tables, gauges, maps, and more.

Time Range Picker: Dashboards often include a time range picker, allowing users to specify the time period for which they want to view data.

**3. Creating Dashboards in Splunk:**

Search-Based Dashboards: Dashboards are often created based on saved searches. Users can start by creating searches in the Search & Reporting app and then convert them into dashboard panels.

Simple XML or Splunk Dashboard Studio: Dashboards in Splunk can be created using Simple XML or the newer Splunk Dashboard Studio, providing flexibility in design and customization.

**4. Design and Layout:**

Drag-and-Drop Interface: Splunk's dashboard editors provide a user-friendly interface for designing dashboards. Users can drag and drop panels, resize them, and arrange them to create a visually appealing layout.

Visualization Options: Users can choose from a variety of visualization options for each panel, tailoring the display to the specific needs of the data being presented.

**5. Interactivity:**

Drilldowns: Dashboards can be configured with drilldown capabilities, allowing users to click on specific data points or elements to get more detailed information.

Dynamic Input Controls: Users can add dynamic input controls to dashboards, enabling them to filter and refine data on the fly.

**6. Sharing and Accessibility:**

Sharing Dashboards: Splunk dashboards can be shared with others, either by exporting them or by providing direct access through Splunk's web interface.

Access Control: Administrators can set access controls to determine who can view, edit, or create dashboards.

## 5. Scheduling reports and alerts
Scheduling reports and setting up alerts in Splunk involves using the Splunk Web interface to configure the desired search queries, scheduling options, and actions to be taken


**Scheduling Reports:**

1. Create a Report:

Go to the "Search & Reporting" app in Splunk.
Construct a search query that generates the report you want.

2. Save the Report:

Once you have the desired report, save it by clicking on the "Save As" button.
Provide a name, description, and any other relevant information for the report.

3.Schedule the Report:

After saving the report, click on "Schedule PDF" or "Schedule CSV" (depending on the format you want).

4.Configure Scheduling Settings:

Set the frequency, time, and other options for running the report.
Configure delivery settings, such as email recipients and format preferences.

5. Save and Enable the Schedule:

Save the scheduling settings and ensure that you enable the schedule.


**Setting Up Alerts:**

1. Create a Search for the Alert:

--> Construct a search query that defines the conditions for triggering the alert. This could involve specific events, thresholds, or patterns in your data.

2. Save As Alert:

--> Once you have the search, save it as an alert by clicking on "Save As" and selecting "Alert" as the option.

3. Configure Alert Settings:

--> Set up alert settings, including a name, description, severity level, and the conditions that trigger the alert.

4. Trigger Actions:

--> Specify actions to be taken when the alert is triggered. This could include sending emails, running scripts, or executing other predefined actions.

5. Scheduling:

-->Decide how often the alert search should be run by configuring the schedule. For example, you can set it to run every 15 minutes.

6. Save and Enable the Alert:

--> Save the alert settings and ensure that the alert is enabled.


**Managing Scheduled Reports and Alerts:**

To view and manage your scheduled reports and alerts, go to the "Search & Reporting" app in Splunk.
Navigate to the "Reports" or "Alerts" tab, where you can see a list of your saved reports and alerts, along with their scheduling details and status.

## 6. Visualization
Splunk offers a range of visualization options to analyze and present data effectively:

Charts: Line, bar, pie, and area charts.
Tables: View and analyze raw data.
Single Value: Prominently display key metrics.
Maps: Geospatial visualizations for geographical data.
Dashboards: Combine multiple visualizations for a comprehensive overview.
Custom Visualizations: Create custom views using JavaScript.
Time Series: Visualize trends over time.
Event Sequences: Understand the sequence of events.
Bubble Charts: Represent data points in three dimensions.
Field Value Visualization: Display the distribution of values.
Treemaps and Sunbursts: Provide a hierarchical view of data.
Sparklines: Small, inline charts for quick trend summaries.
Visualization Options in SPL: Use SPL for direct visualization in search queries.
Interactive Features: Enable drilldowns and exploration.
Annotations: Highlight specific events or points of interest.

## 7. Getting data in
Splunk, getting data involves ingesting, indexing, and making the data searchable for analysis.

* Forwarders:

Universal Forwarder: Lightweight agent for log forwarding.
Heavy Forwarder: Feature-rich option for local preprocessing.

* Indexing Local Files:

Monitor Files or Directories.
Batch Upload through Splunk Web.

* Data Inputs:

TCP/UDP Inputs.
HTTP Event Collector (HEC).

* Database Inputs:

Use Database Connect for relational databases.

* API Integration:

REST API for programmatically sending data.
Scripted Inputs for running custom scripts.

* Forwarding from Other Splunk Instances:

Forwarder-to-Forwarder Forwarding.

* Modular Inputs:

Custom Scripts and modular inputs.

* Windows Event Log and WMI Inputs:

Splunk Add-on for Windows.

* Cloud Sources:

AWS, Azure, and GCP Add-ons.

* Syslog and Network Inputs:

Syslog and Network Inputs with forwarders.

* Technology-Specific Add-ons:

Vendor-Specific Add-ons.

* Monitoring Performance Data:

Collect performance data from systems.

* Monitoring APIs and Logs:

Monitor application logs and APIs.

* Scripted Inputs:

Use custom scripts for scripted inputs.

* Splunk Connect for Kafka:

Ingest data from Apache Kafka.

* HTTP Event Collector (HEC):

Custom applications can send data via HEC.

* Monitoring Network Traffic:

Capture and analyze Netflow and sFlow data.


## 8. Splunk enterprise licensing
Splunk Enterprise, a widely used data analytics platform, offers various licensing options to accommodate different usage scenarios.

* Types of Licenses:

Free, Enterprise Trial, and Enterprise licenses.

* Data Volume Licensing:

Based on daily indexed data volume.

* Indexer and Forwarder Licensing:

Distinction between licensing for indexers and forwarders.

* License Master:

Manages and distributes licenses in distributed environments.

* License Pools:

Allocates data volume to different groups or departments.

* License Violations and Enforcement:

Monitors usage and enforces compliance to prevent violations.

* License Types:

Standalone License and Enterprise License Agreement (ELA).

* License Metering:

Tools for monitoring and managing license usage.

* License Sharing Across Environments:

Organizations may share a single license across multiple environments.

* License Compliance Monitoring:

Tools and reports to monitor and ensure compliance.

* License Costs and Pricing Models:

Influenced by daily indexing volume, user count, and features.




