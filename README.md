📌 Project Overview

This project demonstrates structured end-to-end manual testing on a web-based Task Management platform.

The objective was to validate system functionality across multiple user roles (Operator and Assigned User) by executing predefined test cases and documenting identified defects using a structured bug reporting format.

🧪 Scope of Testing
Module Tested: Task Management

Test Scenarios Covered:
1. User login and access to Task menu
2. Task creation and assignment
3. Field validation and dropdown behavior
4. Date picker validation and formatting
5. Task notification via Mailbox
6. Task completion workflow
7. Role-based behavior validation
8. Task deletion

📊 Test Execution Summary
Total Test Cases: 109
Passed: 92
Failed: 19
Warning: 2
Blocked: 0

Key Defects Identified
Dropdown fields allow invalid manual input without validation
Priority field pre-selected by default (requirement mismatch)
Date picker allows past date selection
Incorrect date format display (MMM DD YYYY instead of DD MM YYYY)
Due date cannot be cleared
Submit button behavior inconsistent with requirement
Email notification link not accessible
Completion notification (TASK_N5) not triggered to creator

🔍 Testing Approach
Functional Testing
Positive & Negative Testing
Validation Testing
UI Verification
Role-based Testing
End-to-End Flow Testing

🛠 Tools Used
Google Spreadsheet
Web Browser (Chrome)
Manual Validation Techniques
Screenshot Documentation

🎯 Skills Demonstrated
Requirement analysis
Structured test case execution
Defect identification and reporting
Attention to detail
Validation of business logic
Multi-role system behavior testing
