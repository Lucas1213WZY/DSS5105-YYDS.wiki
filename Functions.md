# GHG Emissions Calculator Dashboard

## Overview and Context

### Design Background and Goals: 
The user interface for the GHG Emissions Calculator Dashboard was carefully crafted with simplicity, accessibility, and inclusivity in mind. Recognizing that non-experts might struggle with traditional emissions tracking tools, our goal was to create an intuitive and user-friendly platform. This dashboard enables users to input and analyze greenhouse gas emissions data without requiring specialized knowledge. By focusing on a straightforward and approachable design, we aim to make emissions tracking an accessible process for facility managers, sustainability teams, and decision-makers within Singapore’s office buildings.

### Objective:
Our objective is to empower organizations to monitor and reduce their GHG emissions by providing a tool that transforms complex data into actionable insights. This dashboard not only supports users in understanding their current emissions but also helps them make informed decisions about future reduction strategies.

### Target Audience:
This application is built for a range of users, from building administrators to sustainability coordinators, who may not have a technical background in emissions calculations. By providing clear guidance, validation checks, and visual cues, the interface supports users in navigating complex environmental data with confidence.

### Contents
1. [User Interface Design](#user-interface-design)
2. [Data Visualization and Reporting](#data-visualization-and-reporting)
3. [Benchmarking and Recommendations](#benchmarking-and-recommendations)

---

## The User-Friendly Interface

### Interface Overview
The user interface of our GHG Emissions Calculator is designed to make complex emissions data accessible and straightforward to handle for all users, regardless of their technical background. With a streamlined layout and intuitive navigation, the interface guides users step-by-step through key sections: Data Input, Data Quality Check, Model Results and Benchmarking, Report and Chatbox, and Feedback. Each of these sections is crafted to simplify the user experience while ensuring data accuracy and relevance.

Our design embodies sustainability, featuring a green theme that aligns with our commitment to environmental consciousness, along with our team logo to build identity and trust. A sidebar is available for easy navigation, allowing users to move seamlessly between sections. Additionally, a Feedback section at the end of the dashboard invites users to share their thoughts and rate the calculator. All feedback is recorded in the backend for periodic review, helping us continuously improve and update the tool based on user insights.

**Design Philosophy**\
The core design philosophy focuses on usability, accessibility, and engagement. By emphasizing simplicity and ease of navigation, we ensure that users can quickly interact with the calculator to input data, conduct quality checks, view results, and access support. Key principles guiding our design include:
* Ease of Data Entry: Providing straightforward options for both file uploads and manual data entry to accommodate diverse user needs.
* Guidance and Error Prevention: Incorporating tooltips, real-time validation, and feedback mechanisms to minimize mistakes and support user accuracy.
* Accessible and Consistent Layout: Ensuring the interface is readable, predictable, and easy to navigate, with consistent design elements across pages.

### Data Input Methods
Recognizing that emissions data may come in various formats, we provided multiple input options to accommodate all users. The data input interface is designed to be as simple and clear as possible, allowing users to easily understand and upload their data.
* File Upload: Users can upload emissions data files in the most common formats, including CSV and Excel. Upon uploading, the system performs file integrity checks to validate the format and structure, confirming whether the file is accepted and if the upload is successful. For successfully uploaded files, the system displays a preview of the first few rows to help users verify the data content.
* Manual Input: For users who don’t have a complete data file, we offer a manual data entry option. All required data fields are organized into clearly labeled categories, making it easy for users to enter information in an orderly manner. Each input box provides contextual hints, ensuring that users understand what information is required and preventing confusion.

### Interactive Guides and Tooltips
To enhance accessibility for non-experts, each input field is supported by tooltips and interactive guides:
* Field-Level Tooltips: Concise explanations accompany each field to clarify what data is needed (e.g., kWh for electricity usage).
* Real-Time Feedback: Dash callbacks provide instant validation. If a user inputs incorrect data (e.g., text in a numeric field), a contextual error message prompts them to correct it immediately.

### Data Validation and Error Checking
We implemented comprehensive validation logic to ensure data accuracy and reliability:
* Automatic Validation for Manual Entries: Numeric fields validate against acceptable ranges, preventing negative values or extremely high entries. Error messages appear in real time, allowing users to correct inputs before submission.
* File Validation: For uploaded files, the system checks completeness and formatting, alerting users to inconsistencies. This validation process ensures that calculations are based on accurate, complete data, helping users achieve reliable results.

### AI-Powered Chatbox
Our GHG Emissions Calculator includes an AI-powered chatbox that provides users with instant support for any questions user may have about their generated reports. Once the report is produced, users can engage with the chatbox to clarify details, ask questions, and gain further insights into the data and model results.

The chatbox, integrated with OpenAI’s ChatGPT, is designed with a comprehensive understanding of our data sources and emissions calculation models. This allows it to deliver accurate, contextually relevant answers in real time. With its high efficiency and responsiveness, the chatbox aims to resolve user inquiries promptly, enhancing their experience and supporting informed decision-making.

## Data Visualization and Reporting
### Interactive Dashboards

### Reporting


## Benchmarking and Recommendations
### Benchmarking System
### Customized Recommendations
### Scenario Modeling and Forecasting