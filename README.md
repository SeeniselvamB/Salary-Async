# Salary Calculator

A React Native and Expo mobile application designed to calculate income
based on daily working hours, weekly working hours, and monthly working
schedules.

The application provides separate calculation screens for different
salary periods and supports multiple projects, hourly rates, working
hours, AM/PM time input, leave handling, validation, reset
functionality, and weekly data storage through a backend API.

## Features

-   Daily income calculation
-   Multiple project support for daily calculations
-   Hourly rate and hours worked input
-   Weekly salary calculation
-   Weekly working-time table
-   AM/PM time selection
-   Automatic calculation of hours worked
-   Overnight shift support
-   Leave and invalid-entry handling
-   Monthly salary calculation
-   Working-day based monthly calculation
-   Reset calculation data
-   Save weekly entries
-   Load weekly entries from backend
-   Delete all weekly entries
-   Help section for time-format instructions
-   Input validation
-   Salary summary display

## Technology Stack

-   React Native
-   Expo
-   JavaScript
-   React Hooks
-   React Navigation
-   React Native AsyncStorage
-   REST API
-   Backend API for weekly salary records

## Project Structure

``` text
SalaryCalculator/
└── screens/
    ├── api.js
    ├── HomeScreen.js
    ├── DailyScreen.js
    ├── WeeklyScreen.js
    └── MonthlyScreen.js
```

## Screen Responsibilities

### HomeScreen.js

The home screen acts as the main navigation screen.

It provides access to:

-   Daily Hours
-   Weekly
-   Monthly

Users can select the required salary calculation method from this
screen.

### DailyScreen.js

The daily calculator calculates income based on hourly wage and hours
worked.

Users can:

-   Enter an hourly rate
-   Enter hours worked
-   Add multiple projects
-   Remove projects
-   Calculate total daily income
-   Reset all project inputs

The calculation is:

``` text
Project Income = Hourly Rate × Hours Worked

Total Daily Income =
Project 1 Income + Project 2 Income + ... + Project N Income
```

For example:

``` text
Hourly Rate = ₹500
Hours Worked = 8

Daily Income = ₹500 × 8
             = ₹4,000
```

When multiple projects are added, the income from every valid project is
added together.

### WeeklyScreen.js

The weekly calculator allows users to enter working times for each day.

The screen supports:

-   Hourly rate
-   In time
-   Out time
-   AM/PM selection
-   Automatic working-hour calculation
-   Daily salary calculation
-   Weekly total hours
-   Weekly total salary
-   Number of days worked
-   Reset
-   Save
-   Help information

The weekly salary is calculated using:

``` text
Daily Salary = Hours Worked × Hourly Rate

Weekly Salary =
Sum of all valid Daily Salaries
```

The screen also supports overnight shifts.

Example:

``` text
In Time: 10 PM
Out Time: 6 AM

Working Hours: 8 hours
```

Invalid or incomplete entries are not included in the final weekly
salary.

### MonthlyScreen.js

The monthly calculator calculates estimated monthly salary using:

-   Hourly rate
-   Number of working days
-   Daily working hours

The general calculation is:

``` text
Daily Salary = Hourly Rate × Daily Working Hours

Monthly Salary =
Daily Salary × Working Days
```

The screen validates the required inputs before calculating the result.

## Backend API

The weekly calculator communicates with a backend REST API.

The current API endpoint configured in `api.js` is:

``` text
http://172.19.21.52:8080/api/weekly
```

### Get Weekly Entries

``` http
GET /api/weekly
```

This retrieves saved weekly salary entries.

### Save Weekly Entries

``` http
POST /api/weekly
Content-Type: application/json
```

The weekly data is sent to the backend as JSON.

### Delete Weekly Entries

``` http
DELETE /api/weekly
```

This removes all weekly entries from the backend.

## API Configuration

The backend address is currently defined directly in:

``` text
screens/api.js
```

Example:

``` javascript
const API_URL = 'http://YOUR_BACKEND_IP:8080/api/weekly';
```

When running the application on a physical device, replace the backend
IP address with the IP address of the computer running the backend
server.

Make sure:

-   The mobile device and backend computer are connected to the same
    network.
-   The backend server is running.
-   Port `8080` is accessible.
-   The API endpoint is reachable from the mobile device.

## Time Format

The weekly calculator supports 12-hour time input with AM/PM.

Valid examples:

``` text
9 AM
10:30 PM
5 PM
```

Invalid examples:

``` text
13 PM
1330
9:75 AM
```

The calculator also supports overnight shifts:

``` text
10 PM → 6 AM
```

## Input Validation

The application validates user input before performing calculations.

### Daily Calculator

The hourly rate and hours worked must:

-   Be valid numbers
-   Be greater than zero

### Weekly Calculator

The hourly rate and time entries must contain valid values.

Invalid entries are marked accordingly and are excluded from the final
weekly calculation.

### Monthly Calculator

Required values must be provided before calculation.

The application also validates numeric values before calculating the
salary.

## Salary Calculation

### Daily

``` text
Daily Income = Hourly Rate × Hours Worked
```

### Weekly

``` text
Weekly Salary = Σ(Daily Hours × Hourly Rate)
```

### Monthly

``` text
Monthly Salary =
Hourly Rate × Daily Hours × Working Days
```

## Reset Functionality

Each calculator provides reset functionality.

Resetting a screen clears the entered calculation data and removes the
displayed result.

For the weekly calculator, reset also clears stored weekly entries
according to the application's storage/API configuration.

## Weekly Data Storage

Weekly records can be saved and retrieved through the REST API.

The application provides API functions for:

``` javascript
fetchWeeklyEntries()
saveWeeklyEntries(payload)
deleteAllWeeklyEntries()
```

These functions are implemented in:

``` text
screens/api.js
```

## Installation

### 1. Clone the project

``` bash
git clone https://github.com/SeeniselvamB/Salary_Calculator_App.git
cd SalaryCalculator
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Start the Expo application

``` bash
npx expo start
```

You can run the application using:

-   Expo Go
-   Android emulator
-   iOS simulator
-   Development build

## Running on Android

Start the Expo server:

``` bash
npx expo start
```

Then press:

``` text
a
```

to launch the application on an Android emulator.

For a physical Android device, use Expo Go and connect to the
development server.

## Backend Setup

If the weekly API is hosted locally, start the backend server before
using the weekly Save, Load, or Delete functionality.

Update the API address in:

``` text
screens/api.js
```

Example:

``` javascript
const API_URL = 'http://192.168.1.100:8080/api/weekly';
```

Replace the IP address with the address of your backend machine.

## Error Handling

The API layer handles request failures and logs errors when:

-   Weekly data cannot be loaded
-   Weekly data cannot be saved
-   Weekly entries cannot be deleted
-   The backend server is unavailable
-   The API returns an unsuccessful response

The application also validates user input before performing salary
calculations.

## User Flow

``` text
Home
 |
 +-- Daily Hours
 |     |
 |     +-- Enter hourly rate
 |     +-- Enter hours
 |     +-- Add projects
 |     +-- Calculate income
 |     +-- Reset
 |
 +-- Weekly
 |     |
 |     +-- Enter hourly rate
 |     +-- Enter daily In/Out times
 |     +-- Select AM/PM
 |     +-- Calculate weekly salary
 |     +-- Save weekly data
 |     +-- Reset
 |     +-- Help
 |
 +-- Monthly
       |
       +-- Enter hourly rate
       +-- Enter working days
       +-- Enter daily hours
       +-- Calculate monthly salary
```

## Advantages

-   Simple interface
-   Supports different salary calculation periods
-   Useful for freelancers and hourly workers
-   Supports multiple daily projects
-   Handles overnight shifts
-   Provides input validation
-   Weekly data can be stored through a backend
-   Can run as a mobile application using Expo

## Limitations

-   Backend URL is currently configured directly in the source code.
-   Weekly data depends on the backend server being available.
-   Authentication is not implemented.
-   The application does not currently provide user accounts.
-   Salary calculations are based on the entered hourly rate and working
    time.
-   Advanced payroll deductions and taxes are not included.
-   No cloud synchronization is implemented beyond the configured weekly
    API.

## Future Enhancements

Possible improvements include:

-   User authentication
-   Employee profiles
-   Multiple salary rates
-   Overtime calculation
-   Holiday and weekend salary rules
-   Automatic break-time deduction
-   Tax and deduction calculation
-   Monthly and yearly reports
-   PDF salary reports
-   Export to CSV
-   Attendance history
-   Cloud synchronization
-   Dashboard and salary charts
-   Notifications
-   Backend authentication and authorization
-   Configurable working schedules

## Author

Developed as a React Native and Expo mobile application for calculating
daily, weekly, and monthly income.

## License

This project is intended for educational and personal use. Add an
appropriate open-source license if the project is published publicly.
