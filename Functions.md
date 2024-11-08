# GHG Emissions Calculator Dashboard

## Overview
Our GHG Emissions Calculator Dashboard is designed to help Singaporean office buildings estimate, analyze, and benchmark their greenhouse gas emissions. This dashboard provides an intuitive user experience with options for data input, quality checks, benchmarking, report generation, and assistance through a chatbot.

---

## Pages

### 1. Data Input
**Description:**  
The Data Input page allows users to upload data files or manually input data necessary for calculating emissions.

**Features:**
- **File Upload:** Users can drag and drop or browse files to upload relevant emissions data.
- **Manual Input:** An option to enter building information manually, including region, zip code, building size, and employee count.
  
**Usage Instructions:**
1. Select either "Upload File" or "Manual Input" at the top.
2. For manual input, complete the required fields like building size, region, and other specifics.
3. Click "Proceed to Data Quality Check" to move to the next step.

---

### 2. Data Quality Check and Exploratory Data Analysis
**Description:**  
This page helps users ensure the quality of the input data by visualizing completeness and performing basic data checks.

**Features:**
- **Data Completeness Visualization:** A chart that shows the completeness of the data provided, helping users identify missing or incomplete information.
- **Data Validation Checks:** Ensures the consistency and accuracy of input data before proceeding to further analysis.

**Usage Instructions:**
1. Review the completeness visualization to ensure all data fields are populated.
2. Address any data quality issues as indicated before moving forward to Model Results and Benchmarking.

---

### 3. Model Results and Benchmarking
**Description:**  
The Model Results and Benchmarking page provides insights into the calculated emissions data and compares the performance of the building against benchmarks.

**Features:**
- **Select Building Name:** Dropdown to select a building for which results will be displayed.
- **Awards Distribution and Emissions Intensity:** Displays visualizations, such as awards for emissions performance and emissions intensity over time.

**Usage Instructions:**
1. Select the building from the dropdown to view specific results.
2. Explore visualizations to understand the building's emissions intensity and performance relative to industry benchmarks.

---

### 4. Report and Chatbox
**Description:**  
The Report and Chatbox page enables users to generate detailed reports on their emissions data and access an interactive chatbot for assistance.

**Features:**
- **Report Generation:** Users can select the report format (e.g., PDF or HTML) and download it.
- **Chatbot Assistance:** Allows users to ask questions about the report or emissions data for additional support.

**Usage Instructions:**
1. Select the preferred report format and click "Download Report" to save it locally.
2. Use the chatbox to ask questions and receive instant feedback or guidance on the data and results.

---

## Development Summary
1. **Data Input Implementation:** Built an interface for both file upload and manual data entry to accommodate varied user data sources.
2. **Data Quality Checks:** Integrated data validation tools to ensure data reliability and provide users with actionable feedback on data quality.
3. **Model and Benchmarking Visualizations:** Created interactive visualizations to represent emissions intensity, benchmarking, and awards, offering users a clear view of their performance.
4. **Report Generation and Chat Assistance:** Developed options to download reports in multiple formats and included a chatbot feature to guide users through the data interpretation process.

---

## Technical Details
Refer to the `app.py` file for the core code, which includes callback functions for each of the pages described above. The structure and functionality are modular to allow for easy updates and additional feature integration.

## Conclusion
The GHG Emissions Calculator Dashboard is a comprehensive tool that simplifies emissions tracking, analysis, and reporting for office buildings in Singapore. Its intuitive interface and robust features provide value for sustainability teams and building managers alike.

---