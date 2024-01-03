TEST CASES - Problem 3: Flight-Ready Quality Engineering:

Test Case for "Search" functionality:
1. Test Case: Valid Search
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, date, and number of passengers.
   3. Click on the "Search" button.
   Expected Result: 
   - The search results page should display flights from Chicago to the selected destination on the specified date.
   - The search results should match the entered origin, destination, date, and number of passengers.
   - Each flight option should display accurate information such as flight number, departure time, arrival time, and duration.

2. Test Case: Invalid Search - Invalid Date
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, but provide an invalid date (such as a past date or a date format not supported).
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that the provided date is invalid.
   - The search results page should not be displayed.

3. Test Case: Invalid Search - Invalid Number of Passengers
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, but provide an invalid number of passengers (such as a negative number or a non-numeric value).
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that the provided number of passengers is invalid.
   - The search results page should not be displayed.

4. Test Case: Empty Search
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Leave all the input fields empty.
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that at least one input field is required.
   - The search results page should not be displayed.

