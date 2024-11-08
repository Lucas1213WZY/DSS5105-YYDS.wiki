# GHG Emissions Calculator Dashboard

## User Interface Design

**Design Goals and Philosophy**  
The user interface for the GHG Emissions Calculator Dashboard is designed with simplicity and accessibility in mind, ensuring that non-experts can effectively input and analyze data related to greenhouse gas emissions. Our goal was to create an intuitive and user-friendly platform that makes emissions tracking straightforward for facility managers, sustainability teams, and decision-makers within Singapore’s office buildings.

**Target Audience**  
This application is built for a range of users, from building administrators to sustainability coordinators, who may not have a technical background in emissions calculations. By providing clear guidance, validation checks, and visual cues, the interface supports users in navigating complex environmental data with confidence.

**Key Design Principles**  
- **Clarity:** Clear labels, tooltips, and prompts guide users through data entry and report generation.
- **Error Prevention:** Built-in data validation and quality checks reduce the risk of incorrect data entries, supporting more reliable outcomes.
- **Flexibility:** The platform supports both file upload and manual data entry to accommodate various data availability scenarios.
- **Engagement:** Interactive components, such as dynamic data visualizations, make emissions data more comprehensible and engaging.

---

## Pages

### 1. Data Input

**Description:**  
The Data Input page is the starting point for users to provide their data for emissions calculations. It offers two methods for data entry—file upload and manual input—catering to users with different data access levels. This page addresses the key design goals of clarity, flexibility, and error prevention.

**Features:**
1. **File Upload Option:**
   - **Purpose:** Designed for users who already have emissions-related data in a structured file format, like CSV or Excel.
   - **Usage:** Users can drag and drop their file into the designated area or browse to locate it on their device.
   - **Data Validation:** The system checks file integrity and format compatibility before accepting it. This minimizes user errors and supports consistent data quality.

2. **Manual Input Option:**
   - **Purpose:** Offers an alternative for users who may not have pre-compiled data files, allowing them to input details directly through a form.
   - **Fields:** Users can input information such as:
     - **Region** (select from a dropdown for standardization)
     - **Zip Code** (validates format to prevent errors)
     - **Building Name** (identifies the source of data)
     - **Size (sqft)** (prompts with units to avoid confusion)
     - **Year** (validates range to avoid unrealistic entries)
     - **Number of Employees** (used in calculations for scope of emissions)

**How It Addresses Key Issues:**
- **User-Friendliness**: By providing two distinct input options, this page makes it accessible for both novice users (manual input) and more experienced users (file upload).
- **Interactive Guides**: Tooltips and prompts guide users through each field, ensuring they understand the purpose of each input and reducing errors.
- **Error Checking and Data Quality Validation**: The system automatically validates each input to ensure data quality. For example, zip codes are checked for format, year inputs are limited to plausible ranges, and numeric fields prevent text entries. This prevents data entry mistakes, helping users maintain data integrity from the start.
- **Flexibility**: Users are free to choose the input method that best fits their data access, whether that’s uploading a file or manually entering details.
  
**Usage Instructions:**
1. **Select Input Method**: Users choose either "Upload File" or "Manual Input" at the top of the page.
2. **Provide Data**: Based on the selected method:
   - **File Upload**: Drag and drop or browse for the file, then proceed once validated.
   - **Manual Input**: Complete each field with required data.
3. **Proceed to Data Quality Check**: Click the "Proceed to Data Quality Check" button to move to the next page, where the data undergoes additional quality checks.

By addressing the issues of data quality, user guidance, and flexibility, this page ensures a solid foundation for accurate emissions calculations, making it accessible for users with varying levels of expertise and data readiness.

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