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

You can use the extracted fields directly in searches to filter, group, and analyze data. 

* Index-Time Extraction:

Here we can improve search performance, especially when dealing with large volumes of data.

**2. Custom Field Extraction:**

Users can define their own custom fields based on specific requirements. This is often done using field extraction configurations in Splunk's settings.

* Using Regular Expressions:

Define custom field extractions using regular expressions to match patterns in your data. 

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
dashboards are powerful tools for visualizing and presenting data in a meaningful and interactive way. Dashboards help users analyze and monitor data by providing a consolidated view of key metrics, trends, and insights.

1. Purpose of Dashboards:

Data Visualization: Dashboards allow users to create visual representations of data, making it easier to interpret and understand complex information.

Real-Time Monitoring: Dashboards provide a real-time view of data, allowing users to monitor key performance indicators and respond quickly to changing 
conditions.

Customization: Users can customize dashboards to display the most relevant information for their specific use cases and roles

2. Components of a Splunk Dashboard:

Panels: Panels are the building blocks of a dashboard. Each panel represents a visual element such as a chart, table, or map.

Searches: Dashboards are driven by searches that retrieve and filter data. Each panel typically includes a search query to fetch the required data.

Visualization Options: Splunk offers various visualization options, including charts (line, bar, pie), tables, gauges, maps, and more.

Time Range Picker: Dashboards often include a time range picker, allowing users to specify the time period for which they want to view data.

3. Creating Dashboards in Splunk:

Search-Based Dashboards: Dashboards are often created based on saved searches. Users can start by creating searches in the Search & Reporting app and then convert them into dashboard panels.

Simple XML or Splunk Dashboard Studio: Dashboards in Splunk can be created using Simple XML or the newer Splunk Dashboard Studio, providing flexibility in design and customization.

4. Design and Layout:

Drag-and-Drop Interface: Splunk's dashboard editors provide a user-friendly interface for designing dashboards. Users can drag and drop panels, resize them, and arrange them to create a visually appealing layout.

Visualization Options: Users can choose from a variety of visualization options for each panel, tailoring the display to the specific needs of the data being presented.

5. Interactivity:

Drilldowns: Dashboards can be configured with drilldown capabilities, allowing users to click on specific data points or elements to get more detailed information.

Dynamic Input Controls: Users can add dynamic input controls to dashboards, enabling them to filter and refine data on the fly.

6. Sharing and Accessibility:

Sharing Dashboards: Splunk dashboards can be shared with others, either by exporting them or by providing direct access through Splunk's web interface.

Access Control: Administrators can set access controls to determine who can view, edit, or create dashboards.





