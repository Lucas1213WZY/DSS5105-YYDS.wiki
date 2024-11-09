# Question 1
## Interface Overview
The user interface of our GHG Emissions Calculator is designed to make complex emissions data accessible and straightforward to handle for all users, regardless of their technical background. With a streamlined layout and intuitive navigation, the interface guides users step-by-step through key sections: Data Input, Data Quality Check, Model Results and Benchmarking, Report and Chatbox, and Feedback. Each of these sections is crafted to simplify the user experience while ensuring data accuracy and relevance.
Our design embodies sustainability, featuring a green theme that aligns with our commitment to environmental consciousness, along with our team logo to build identity and trust. A sidebar is available for easy navigation, allowing users to move seamlessly between sections. Additionally, a Feedback section at the end of the dashboard invites users to share their thoughts and rate the calculator. All feedback is recorded in the backend for periodic review, helping us continuously improve and update the tool based on user insights.
### Design Philosophy
The core design philosophy focuses on usability, accessibility, and engagement. By emphasizing simplicity and ease of navigation, we ensure that users can quickly interact with the calculator to input data, conduct quality checks, view results, and access support. Key principles guiding our design include:
* Ease of Data Entry: Providing straightforward options for both file uploads and manual data entry to accommodate diverse user needs.
* Guidance and Error Prevention: Incorporating tooltips, real-time validation, and feedback mechanisms to minimize mistakes and support user accuracy.
* Accessible and Consistent Layout: Ensuring the interface is readable, predictable, and easy to navigate, with consistent design elements across pages.

## Interactive Guides and Tooltips
To enhance accessibility for non-experts, each input field is supported by tooltips and interactive guides:
* Field-Level Tooltips: Concise explanations accompany each field to clarify what data is needed (e.g., kWh for electricity usage).
* Real-Time Feedback: Dash callbacks provide instant validation. If a user inputs incorrect data (e.g., text in a numeric field), a contextual error message prompts them to correct it immediately.

## Data Validation and Error Checking
We implemented comprehensive validation logic to ensure data accuracy and reliability:
* Automatic Validation for Manual Entries: Numeric fields validate against acceptable ranges, preventing negative values or extremely high entries. Error messages appear in real time, allowing users to correct inputs before submission.
* File Validation: For uploaded files, the system checks completeness and formatting, alerting users to inconsistencies. This validation process ensures that calculations are based on accurate, complete data, helping users achieve reliable results.
