# Bug Reports - QA Practice

# 1. Introduction
This document contains defects identified during manual testing of the Student Registration Form on QA Practice.

Only defects confirmed during actual test execution should be documented here.

# 2. Bug Report

# BUG-001 - Application Crashes When Clearing Date of Birth Field

Severity: High

Priority: High

Status: New

# Environment:

- Application: QA Practice
- Operating System: Windows
- Browser: Google Chrome
- Browser Version: 159.0.8154.113

Preconditions: Student Registration Form is open and a valid Date of Birth has been selected.

# Steps to reproduce:

1. Open the Student Registration Form.
2. Select a valid date in the Date of Birth field.
3. Click inside the Date of Birth field.
4. Press Backspace to clear the selected date.
5. Observe the application behavior.
6. Open Developer Tools and inspect the Console.

Expected Result: The date should be removed from the field without affecting the rest of the application. The registration form should remain visible and functional.

Actual Result:

After clearing the Date of Birth field, the entire webpage becomes blank.

The browser console displays an uncaught JavaScript TypeError:

"Cannot read properties of null

The error occurs in the triggerDateCrash function".

# Evidence:

- screenshots/date-of-birth/TC-023-date-field-cleared-page-crash.png

- screenshots/bug-reports/BUG-001-date-field-clear-console-error.png

# BUG-002 - PDF File Accepted in Picture Upload Field

Severity: Medium

Priority: Medium

Status: New

# Environment:

- Application: QA Practice

- Module: Student Registration Form

- Browser: Google Chrome

- Operating System: Windows

Preconditions: Student Registration Form is open.

# Steps to Reproduce:

1. Open the Picture upload field.
2. Select a PDF file instead of an image.
3. Complete the registration form.
4. Click Submit.
5. Observe the submission confirmation.

Expected Result: The application should reject PDF files if the Picture field is intended to accept image files only.

Actual Result:

The application accepts the PDF file and displays its filename in the registration confirmation.

Impact:

Users can upload a file format that may not be intended for the Picture field.

# Evidence:

- screenshots/picture/TC-018-unsupported-file-pdf.png

- screenshots/submission/TC-018-pdf-file-accepted.png

- screenshots/picture/TC-018-unsupported-file-pdf-all-files-selected

# 3. Defect Summary

| Bug ID | Title | Severity | Priority | Status |
| :--- | :--- | :--- | :--- | :--- |
| BUG-001 | Application Crashes When Clearing Date of Birth Field | High | High | New |
| BUG-002 | PDF File Accepted in Picture Upload Field | Medium | Medium | New |

# 4. Notes

BUG-001

The issue appears to be related to JavaScript error handling when the Date of Birth field is cleared.

The defect should be investigated and retested after a fix is implemented.

BUG-002

The expected file format restrictions should be confirmed against the application requirements before treating this behavior as a confirmed defect.
