# Test Data - Student Registration Form

# 1. Purpose

This document describes sample test data used during manual testing of the
Student Registration Form.

All personal information used in this project is fictional.

# 2. Valid Test Data

| Field | Example Value |
| :--- | :--- |
| First Name | Mark |
| Last Name | Petrovsky |
| Email | qa.test@example.com |
| Gender | Other |
| Mobile | 1234567890 |
| Date of Birth | 01 Jan 1998 |
| Subjects | IT |
| Hobbies | Reading |
| Picture | sample-image.png |
| Current Address | 391 Trolleybus Street |
| State | Uttar Pradesh |
| City | Agra |

# 3. Invalid Test Data

| Field | Example Value | Test Purpose |
| :--- | :--- | :--- |
| First Name | Empty | Required field validation |
| Last Name | Empty | Required field validation |
| Email | qa@ | Invalid email format |
| Mobile | 123456789 | 9 digits |
| Mobile | 1234567891011 | 13 digits |
| Mobile | abcdefghij | Alphabetic characters |
| Picture | sample-image.txt | Unsupported file type |

# 4. Boundary and Edge Cases

- Empty required fields.

- Mobile number with 9 digits.

- Mobile number with 10 digits.

- Mobile number with 11 digits.

- Email with missing domain.

- Multiple selected hobbies.

- No selected hobbies.

- Long text in Current Address.

- Empty State and City selections.

# 5. Data Protection

- Only fictional personal information is used.

- No real student information is stored.

- No real private documents are uploaded.

- Test images contain no personal information.

- No confidential data is included in this repository.
