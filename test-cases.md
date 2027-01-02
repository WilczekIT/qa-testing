# Test Cases - QA Practice

Application: QA Practice

Module: Student Registration Form

Testing Type: Manual Testing

# 1. First Name

# TC-001 - Enter Valid First Name

Priority: High

Type: Positive Testing

Preconditions: Registration form is open.

# Test Steps:

1. Enter a valid first name.
2. Verify the entered value.

Expected Result: The field accepts the entered name.

Actual Result: Field accepts the entered name.

Status: PASS

Evidence: screenshots/first-name/TC-001-valid-first-name.png

# TC-002 - Submit Form with Empty First Name

Priority: High

Type: Negative Testing

# Test Steps:

1. Leave First Name empty.
2. Complete other required fields with valid data.
3. Click Submit.

Expected Result: The form should prevent submission if First Name is mandatory and display an appropriate validation message.

Actual Result: Form prevented when First Name is empty and validation message appears.

Status: PASS

Evidence: screenshots/first-name/TC-002-empty-first-name.png

# 2. Last Name

# TC-003 - Enter Valid Last Name

Priority: High

Type: Positive Testing

# Test Steps:

1. Enter a valid last name.
2. Verify the entered value.

Expected Result: The field accepts the entered name.

Actual Result: Field accepts the entered last name.

Status: PASS

Evidence: screenshots/last-name/TC-003-valid-last-name.png

# TC-004 - Submit Form with Empty Last Name

Priority: High

Type: Negative Testing

# Test Steps:

1. Leave Last Name empty.
2. Complete other required fields.
3. Click Submit.

Expected Result: The form should prevent submission if Last Name is mandatory.

Actual Result: The form prevent submission when Last Name is empty with message.

Status: PASS

Evidence: screenshots/last-name/TC-004-empty-last-name.png

# 3. Email

# TC-005 – Enter Valid Email Address

Priority: High

Type: Positive Testing

# Steps:

1. Enter qa.test@example.com.
2. Complete the form.
3. Submit the form.

Expected Result: The email address is accepted if it meets the application's validation rules.

Actual Result: The email address is accepted the validation rule.

Status: PASS

Evidence: screenshots/email/TC-005-valid-email.png

# TC-006 - Enter Invalid Email Address

Priority: High

Type: Negative Testing

# Steps:

1. Enter qa.test.example.com.
2. Attempt to submit the form.

Expected Result: The application should reject the invalid email format if email validation is implemented.

Actual Result: The application rejected invalid email format with message.

Status: PASS

Evidence: screenshots/email/TC-006-invalid-email.png

# TC-007 - Enter Email with Empty Value

Priority: Medium

Type: Negative Testing

# Steps:

1. Leave Email empty.
2. Complete the remaining fields.
3. Submit the form.

Expected Result: Record whether the form accepts an empty email or displays a validation message.

Actual Result: The form accepts an empty email and displays submitting of the form without email - "Not Provided".

Status: PASS

Evidence: screenshots/email/TC-007-empty-email.png

# 4. Gender

# TC-008 – Select Gender Option

Priority: High

Type: Functional Testing

# Steps:

1. Select Male.
2. Verify that the option is selected.
3. Select Female.
4. Verify that the selection changes.
5. Repeat for Other.

Expected Result: One gender option can be selected at a time.

Actual Result: One option of the gender can be selected at a time.

Status: PASS

Evidences: 
- screenshots/gender/TC-008-gender-selection1.png
- screenshots/gender/TC-008-gender-selection2.png
- screenshots/gender/TC-008-gender-selection3.png

# TC-009 - Submit Form Without Gender Selection

Priority: High

Type: Negative Testing

# Steps:

1. Leave all Gender options unselected.
2. Complete other required fields.
3. Click Submit.

Expected Result: The form should prevent submission if Gender is mandatory.

Actual Result: The form prevented submission and show message.

Status: PASS

Evidence: screenshots/gender/TC-009-empty-gender.png

# 5. Mobile Number

# TC-010 - Enter Valid 10-Digit Mobile Number

Priority: High

Type: Positive Testing

# Steps:

1. Enter 1234567890.
2. Complete the remaining required fields.
3. Submit the form.

Expected Result: A 10-digit number is accepted if it satisfies the application's validation rules.

Actual Result: A 10-digit number is accepted in validation application rules.

Status: PASS

Evidence: screenshots/mobile/TC-010-valid-mobile.png

# TC-011 - Enter Mobile Number with Less Than 10 Digits

Priority: High

Type: Negative Testing

# Steps:

1. Enter 123456789.
2. Attempt to submit the form.

Expected Result: The application should reject a number that does not contain 10 digits.

Actual Result: The application rejects a short number that does not contain 10 digits.

Status: PASS

Evidence: screenshots/mobile/TC-011-short-mobile.png

# TC-012 - Enter Mobile Number with More Than 10 Digits

Priority: High

Type: Negative Testing

# Steps:

1. Enter 12345678901.
2. Attempt to submit the form.

Expected Result: The application should reject a number that contains more than 10 digits.

Actual Result: The application prevents entering more than 10 digits. Only a maximum of 10 digits can be entered.

Status: PASS

Evidence: screenshots/mobile/TC-012-mobile-max-10-digits.png

# TC-013 - Enter Alphabetic Characters in Mobile Field

Priority: Medium

Type: Negative Testing

# Steps:

1. Attempt to enter abcdefghij.
2. Observe the field behavior.
3. Attempt to submit the form.

Expected Result: Alphabetic characters should not be accepted as a valid mobile number.

Actual Result: The alphabetic characters it is not accepted as a valid mobile number and message appears "Mobile number must be exactly 10 digits".

Status: PASS

Evidence: screenshots/mobile/TC-013-invalid-mobile-characters.png

# 6. Date of Birth

# TC-014 – Select Date of Birth

Priority: Medium

Type: Functional Testing

# Steps:

1. Open the Date of Birth calendar.
2. Select a valid date.
3. Verify the displayed date.

Expected Result: The selected date is displayed in the field.

Actual Result: Selected date is displayed in the field.

Status: PASS

Evidence: 
- screenshots/date-of-birth/TC-014-date-selection.png
- screenshots/date-of-birth/TC-014-date-selection2.png

# 7. Subjects

# TC-015 – Search and Select Subject

Priority: Medium

Type: Functional Testing

# Steps:

1. Click the Subjects field.
2. Enter a subject name.
3. Select an available suggestion.
4. Verify the selected subject.

Expected Result: The selected subject is displayed in the field.

Actual Result: The selected subject name is displayed in the field and also you can add more subjects in the field.

Status: PASS

Evidence:
- screenshots/subjects/TC-015-subject-selection.png
- screenshots/subjects/TC-015-subject-selection-submitting-form.png

# 8. Hobbies

# TC-016 – Select Multiple Hobbies

Priority: Medium

Type: Functional Testing

# Steps:

1. Select Sports.
2. Select Reading.
3. Select Music.
4. Verify all selected options.

Expected Result: Multiple hobby options can be selected independently.

Actual Result: You can select all hobbies independently.

Status: PASS

Evidence:
- screenshots/hobbies/TC-016-multiple-hobbies.png
- screenshots/hobbies/TC-016-multiple-hobbies-with-submitting.form

# 9. Picture Upload

# TC-017 – Upload Valid Image File

Priority: Medium

Type: Functional Testing

# Steps:

1. Click Choose File.
2. Select a valid image file.
3. Verify the displayed filename.

Expected Result: The selected filename is displayed in the upload field.

Actual Result: The selected filename is displayed properly in the upload field.

Status: PASS

Evidence: 
- screenshots/picture/TC-017-valid-picture-upload.png
- screenshots/picture/TC-017-valid-picture-upload-with-submission.png

# TC-018 – Upload Unsupported File Type

Priority: Medium

Type: Negative Testing

# Steps:

1. Select a non-image file, for example a .txt file.
2. Observe the application's behavior.

Expected Result: Record whether the application accepts or rejects the file and whether an appropriate validation message is displayed.

Actual Result: The application accepts the PDF file and displays its filename in the upload field. After submitting the form, the PDF filename is also displayed in the submission confirmation.

Status: FAIL

Evidence:
- screenshots/picture/TC-018-unsupported-file-pdf.png
- screenshots/submission/TC-018-pdf-file-accepted.png
- screenshots/picture/TC-18-unsupported-file-pdf-all-files-selected.png

# 10. Current Address

# TC-019 – Enter Current Address

Priority: Low

Type: Functional Testing

# Steps:

1. Enter a sample address.
2. Verify the entered value.

Expected Result: The address is accepted and displayed in the field.

Actual Result: Not executed.

Status: Not Run

Evidence: 

# 11. State and City

# TC-020 – Select State and City

Priority: High

Type: Functional Testing

# Steps:

1. Open the State dropdown.
2. Select an available state.
3. Open the City dropdown.
4. Select an available city.
5. Verify both selections.

Expected Result: The selected state and city are displayed correctly. The city options should correspond to the selected state if the application implements dependent dropdowns.

Actual Result: Not executed.

Status: Not Run

Evidence: 

# 12. Form Submission

# TC-021 – Submit Form with Valid Data

Priority: High

Type: End-to-End Testing

# Steps:

1. Enter valid First Name.
2. Enter valid Last Name.
3. Enter a valid Email address.
4. Select Gender.
5. Enter a 10-digit Mobile Number.
6. Select Date of Birth.
7. Select a Subject.
8. Select a Hobby.
9. Upload an image.
10. Enter Current Address.
11. Select State and City.
12. Click Submit.

Expected Result: The application should process the form and display a submission confirmation if all required validation rules are satisfied.

Actual Result: Not executed.

Status: Not Run

Evidence: 

# TC-022 – Submit Form with Missing Required Fields

Priority: High

Type: Negative Testing

# Steps:

1. Open the registration form.
2. Leave required fields empty.
3. Click Submit.

Expected Result: The application should prevent submission and display appropriate validation feedback.

Actual Result: Not executed.

Status: Not Run

Evidence: 

# TC-023 – Clear Date of Birth Field Using Backspace

Priority: High

Type: Negative Testing / Exploratory Testing

Preconditions:

- Student Registration Form is open.

- Date of Birth field is available.

- A valid date has been selected.

# Test Steps:

1. Open the Student Registration Form.
2. Select a valid date in the Date of Birth field.
3. Click inside the Date of Birth field.
4. Press Backspace to remove the selected date.
5. Observe the application behavior.
6. Check whether the registration form remains visible.
7. Verify whether other form fields are still accessible.

Expected Result: The Date of Birth field should be cleared without causing the application to crash. The registration form should remain visible and functional. If the date is mandatory, an appropriate validation message should be displayed.

Actual Result: After pressing Backspace and clearing the Date of Birth field, the entire webpage becomes blank. The browser console displays an uncaught JavaScript TypeError: Cannot read properties of null.

Status: FAIL

Evidence: screenshots/date-of-birth/TC-023-date-field-cleared-page-crash.png, screenshots/bug-reports/BUG-001-date-field-clear-console-error.png
