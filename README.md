# FieldEase – Service Booking Management

## 1. Project Overview
FieldEase is a simple service booking management prototype developed as part of the SWYNEX Technologies App Development Internship – Task 2.

The application allows users to view service bookings, check booking details, create new bookings, and receive booking confirmations.

## 2. Technologies Used
- HTML5
- CSS3
- JavaScript
- JSON
- CSV
- Browser Local Storage
- Visual Studio Code
- Live Server

## 3. Project Features
- Dashboard displaying booking statistics.
- Booking list containing 24 sample records.
- Search bookings by booking ID.
- Filter bookings by service and status.
- View individual booking details.
- Create new service bookings.
- Automatically generate booking IDs.
- Display booking confirmation.
- Store newly created bookings using Local Storage.
- Responsive interface.

## 4. Project Structure
- input/ – Original CSV files and data dictionary.
- output/ – Converted JSON data.
- evidence/ – Application screenshots.
- evidence/validation-tests/ – Validation screenshots.
- index.html – Application structure.
- style.css – Application styling.
- script.js – Application functionality.
- validation-template.csv – Validation test results.

## 5. Data Processing Workflow
1. Imported the supplied practice-data.csv file.
2. Examined the supplied data dictionary.
3. Converted the original CSV data into JSON using PowerShell.
4. Saved the converted file as output/booking-data.json.
5. Loaded the JSON data into the web application using JavaScript.
6. Displayed the booking records through the application interface.

The original CSV files were preserved without modification.

## 6. Validation Testing
Three test cases were performed:

| Test | Description | Result |
|---|---|---|
| Test 1 | Create a booking with valid inputs | PASS |
| Test 2 | Submit without selecting required fields | PASS |
| Test 3 | Search using an invalid booking ID | PASS |

Detailed results are available in validation-template.csv.

## 7. Setup Instructions
1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click index.html.
4. Select Open with Live Server.
5. The application opens in the browser.

## 8. Assumptions and Limitations
- The supplied dataset contains synthetic practice records.
- Newly created bookings are stored in browser Local Storage.
- The prototype does not use a backend server or database.
- Bookings are stored locally in the browser and are not synchronized across devices.
- Authentication and real payment processing are not implemented.
- The application is intended for demonstration and educational purposes.

## 9. Conclusion
FieldEase demonstrates a basic service booking workflow through a responsive web interface. The project covers data conversion, booking display, search, filtering, booking creation, confirmation, and validation testing.# FieldEase – Service Booking Management

## 1. Project Overview
FieldEase is a simple service booking management prototype developed as part of the SWYNEX Technologies App Development Internship – Task 2.

The application allows users to view service bookings, check booking details, create new bookings, and receive booking confirmations.

## 2. Technologies Used
- HTML5
- CSS3
- JavaScript
- JSON
- CSV
- Browser Local Storage
- Visual Studio Code
- Live Server

## 3. Project Features
- Dashboard displaying booking statistics.
- Booking list containing 24 sample records.
- Search bookings by booking ID.
- Filter bookings by service and status.
- View individual booking details.
- Create new service bookings.
- Automatically generate booking IDs.
- Display booking confirmation.
- Store newly created bookings using Local Storage.
- Responsive interface.

## 4. Project Structure
- input/ – Original CSV files and data dictionary.
- output/ – Converted JSON data.
- evidence/ – Application screenshots.
- evidence/validation-tests/ – Validation screenshots.
- index.html – Application structure.
- style.css – Application styling.
- script.js – Application functionality.
- validation-template.csv – Validation test results.

## 5. Data Processing Workflow
1. Imported the supplied practice-data.csv file.
2. Examined the supplied data dictionary.
3. Converted the original CSV data into JSON using PowerShell.
4. Saved the converted file as output/booking-data.json.
5. Loaded the JSON data into the web application using JavaScript.
6. Displayed the booking records through the application interface.

The original CSV files were preserved without modification.

## 6. Validation Testing
Three test cases were performed:

| Test | Description | Result |
|---|---|---|
| Test 1 | Create a booking with valid inputs | PASS |
| Test 2 | Submit without selecting required fields | PASS |
| Test 3 | Search using an invalid booking ID | PASS |

Detailed results are available in validation-template.csv.

## 7. Setup Instructions
1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click index.html.
4. Select Open with Live Server.
5. The application opens in the browser.

## 8. Assumptions and Limitations
- The supplied dataset contains synthetic practice records.
- Newly created bookings are stored in browser Local Storage.
- The prototype does not use a backend server or database.
- Bookings are stored locally in the browser and are not synchronized across devices.
- Authentication and real payment processing are not implemented.
- The application is intended for demonstration and educational purposes.

## 9. Conclusion
FieldEase demonstrates a basic service booking workflow through a responsive web interface. The project covers data conversion, booking display, search, filtering, booking creation, confirmation, and validation testing.
