# Task 4: Web Forms and Native Validation

## Description

This task is about creating a registration form using HTML. The form uses HTML validation attributes to prevent users from submitting invalid information without using JavaScript.

## Features

- Registration form with personal information.
- Account information fields.
- Radio buttons and checkboxes.
- Course selection using a dropdown.
- Textarea for additional information.
- Search form using GET method.
- Submit and reset buttons.
- Browser built-in form validation.

## Testing

| Field | Input Used | Expected Result | Actual Result |
|---|---|---|---|
| Full Name | Empty | Required field message | Passed |
| Email | userexample.com | Invalid email message | Passed |
| Full Name | Ali | Minimum length error | Passed |
| Username | ali@123 | Invalid username message | Passed |
| Age | 150 | Maximum value error | Passed |
| Date | 1980-01-01 | Date range error | Passed |
| Password | abc | Minimum length error | Passed |
| Agreement | Unchecked | Required checkbox message | Passed |

## GET and POST Methods

**GET:** Sends form information through the URL as a query string.

Example:

`?search=software`

**POST:** Sends form information in the request body instead of displaying it in the URL.

## Button Types

- **Submit:** Sends the form information.
- **Reset:** Clears the entered information and restores default values.
- **Button:** Does not submit or reset the form automatically.

## Why Server-Side Validation Is Important

Browser validation alone is not enough because users can bypass it. A real application must also validate information on the server to protect its data.

## Screenshots

- `screenshot.png` - Full registration form.
- `screenshot2.png` - Browser validation messages.
- `screenshot3.png` - Search form showing the GET query in the address bar.
