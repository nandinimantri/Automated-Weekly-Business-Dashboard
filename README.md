# Automated Weekly Business Dashboard

PROJECT OVERVIEW:
This project focuses on developing an automated business data pipeline and an interactive Excel dashboard using hotel booking data.
The workflow integrates Google Sheets, Make.com and Microsoft Excel to synchronise newly added records on a weekly basis, process the data and generate business insights through KPIs, pivot tables and visualisations.

![Hotel_Data_Dashboard](Hotel_Automated_Dashboard.png)

Project Type: Data Analytics | Workflow Automation | Dashboard Creation

Project Context: Advanced Task 1 – NEXLEVER Internship

OBJECTIVE:
The objective was to reduce manual data entry and create an automated process that keeps the Excel dashboard updated with new data records.
The project demonstrates how workflow automation and spreadsheet-based analytics can be combined to support recurring business reporting.



TOOLS:

(1) Google Sheets (Initial data storage and tracking synchronisation status)

(2) Make.com (automated data transfer)

(3) Microsoft Excel (KPI calculations, pivot tables and dashboard creation)



PROJECT WORKINGS:

Step 1 (Data Preparation)-

Imported the hotel booking dataset into Google Sheets.
Created a structured data table.
Added a sync_status column to track whether records are transferred to excel

Step 2 (Data Processing)-

Imported the dataset into Excel under the Raw Data worksheet.
Added calculated columns to support subsequent analysis.

Step 3 (Automating data transfer)-

Developed an automated scenario using Make.com such that it:
(i) identifies newly added, unsynchronized records in Google Sheets.
(ii) Transfers the new records into the Excel Raw Data worksheet.
(iii) Updates the corresponding sync_status values in Google Sheets after records transferred to Excel.
![Make.com Scenario](Make.com_Scenario.png)

Step 4 (Data Analysis)-

Calculated 6 Key Performance Indicators (KPIs): Total Bookings, Cancellation Rate, Average Daily Rate, Average Lead time, Repeat Customer Rate, Estimated Total Revenue.
Created 5 pivot tables in the Analysis worksheet.
Organized the processed information to facilitate reporting.

Step 5 (Dashboard Creation)-

Created an Excel dashboard using charts and tables.
Applied formatting to improve readability and presentation.
Presented key metrics and analytical summaries in a consolidated view.

Step 6 (Scheduling)-

Scheduled the Make.com scenario to run on a weekly schedule and activated the scenario.



LEAERNING OUTCOMES:

Through this project, I gained practical experience in connecting multiple tools, automating repetitive data-handling tasks and translating processed datasets into meaningful business reports.
The project also strengthened my understanding of how automation can improve the efficiency of the reporting process.


FUTURE SCOPE:

While the current workflow supports scheduled data synchronisation and recurring dashboard reporting, the following enhancements could further improve the solution-

(i) Implement stronger duplicate detection using a unique booking identifier in the Make.com scenario.

(ii) Introduce error handling and monitoring for failed data transfers.

(iii) Enhance dashboard interactivity and visual presentation.

(iv) Explore integration with Power BI for advanced business intelligence reporting.

Developed as part of an internship assignment at NEXLEVER.
