# GHG Emissions Calculator Dashboard

## Overview and Context

**Design Background and Goals**  
The user interface for the GHG Emissions Calculator Dashboard is designed with simplicity and accessibility in mind, ensuring that non-experts can effectively input and analyze data related to greenhouse gas emissions. Our goal was to create an intuitive and user-friendly platform that makes emissions tracking straightforward for facility managers, sustainability teams, and decision-makers within Singapore’s office buildings.

**Objective**

**Target Audience**  
This application is built for a range of users, from building administrators to sustainability coordinators, who may not have a technical background in emissions calculations. By providing clear guidance, validation checks, and visual cues, the interface supports users in navigating complex environmental data with confidence.

---

## Application Development Process

### The User-Friendly Interface

**Description:**  
The Data Input page is the starting point for users to provide their data for emissions calculations. It offers two methods for data entry—file upload and manual input—catering to users with different data access levels. This page addresses the key design goals of clarity, flexibility, and error prevention.

**Understanding the Audience**
* The primary users of this GHG Emission Calculator are likely non-experts in carbon auditing and environmental science, such as office managers, building administrators, or general staff responsible for sustainability initiatives.
* Non-experts may not be familiar with complex environmental terms, data categories, or methodologies related to GHG emissions. Therefore, it was essential to simplify the interface and avoid technical jargon, focusing instead on intuitive and self-explanatory design.

**Challenges and Considerations**
 - **Ease of Data Entry**: Non-professionals need an interface that minimizes confusion during data entry. We had to consider:
    - Clearly labeled input fields with instructions.
    - Ensuring data types (like numbers, dates) are correctly formatted and easily understandable.
    - Validation checks to prevent incorrect or incomplete submissions.
 - **Guidance and Error Prevention**: Users may not know what data is required or how to input it correctly. Therefore:
    - We needed tooltips, interactive guides, and explanations to assist users.
    - Error prevention and clear feedback messages were crucial for helping users fix input mistakes.
 - **Simplifying Emission Metrics and Visualizations**: Since emissions data can be complex and multi-dimensional, we needed to present it in a way that was accessible and meaningful to users without an environmental science background.
    - Visualizations should quickly convey key insights, such as total emissions, emission sources, and reduction potential.
    - Comparison benchmarks needed to be intuitive, showing users how their emissions stack up against industry standards or similar buildings.

**Solution Design and Implementation in Dash**
- **Intuitive Data Input Interface:**
   - **Clear Input Fields**: Each data entry field in the Dash interface is accompanied by descriptive labels, helping users understand what information is required.
   - **Tooltips and Interactive Guides**: We added tooltips next to each input field that display concise explanations of the data needed. For example, a tooltip next to the “Electricity Usage” field explains the units (e.g., kWh) and how this data impacts emissions.
   - **Real-time Validation and Error Feedback**:
     - Using Dash callbacks, we implemented real-time data validation for each field. If a user inputs data incorrectly (e.g., entering text in a numeric field), an error message appears instantly, guiding the user to correct their input.
     - For mandatory fields, we provide warnings if left blank, ensuring users complete all essential inputs before submission.

- **Guided Workflow with Clear Steps:**
   - **Step-by-Step Data Entry**: For ease of use, we structured the data input into logical steps, guiding users through each emission category (e.g., electricity, transportation, water usage) in a progressive, step-by-step manner.
   - **Progress Indicators**: A progress bar or navigation indicator shows users where they are in the data entry process, which helps to break down the task and make it feel manageable.

- **Data Validation and Error Checking:**
   - We implemented custom validation logic within Dash callbacks to ensure data quality. For example:
     - Numeric fields, like energy consumption or transportation data, are validated to prevent negative or extremely high values, which could indicate errors.
     - If an error occurs, we provide contextual feedback, such as “Please enter a valid number for electricity usage,” to help users quickly identify and correct the issue.
   - **Error Messages and Warnings**: Any errors or warnings appear immediately next to the relevant input field, keeping the feedback direct and clear. This minimizes user frustration and enhances data accuracy.

- **Simplified and Accessible Visualizations:**
   - **Easy-to-Interpret Graphs**: For emissions data, we focused on simple visualizations that convey key information at a glance:
     - Bar charts for emissions by category (e.g., energy, transportation).
     - Line charts to show trends over time, allowing users to easily see whether their emissions are increasing or decreasing.
   - **Customizable Views**: Users can filter or adjust the data displayed to focus on specific categories or time periods, giving them control over how they interpret their emissions.
   - **Benchmarking and Comparison Visuals**: To provide context, we included benchmarking charts that compare the user’s emissions against similar office buildings or industry standards. These visuals are designed to highlight areas where emissions could be reduced.

- **User-Centric Design Elements:**
   - **Readable and Accessible Interface**: We prioritized readability by using large, legible fonts and a high-contrast color scheme to ensure the interface is accessible to all users, including those with visual impairments.
   - **Consistent Layout and Navigation**: Keeping the layout consistent and predictable helps users find what they need quickly, making the application feel familiar and easy to navigate.
