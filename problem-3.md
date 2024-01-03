TEST CASES - Problem 3: Flight-Ready Quality Engineering:

1. Functional Testing:

- Verify that the search functionality allows users to input departure and arrival dates and locations, and retrieves accurate flight results based on the provided information.
- Check that the search results display relevant flight details, including departure and arrival times, airlines, and prices.
- Validate that users can select and book a flight successfully from the search results page.
- Test the sorting and filtering options on the search results page to ensure they are functioning correctly.
- Validate that the user is redirected to the appropriate page (e.g. payment page) when booking a flight.

2. Compatibility Testing:
- Test the web page on different browsers (Chrome, Firefox, Safari, etc.) to ensure consistency in functionality and appearance.
- Verify that the page is responsive and displays properly on different devices (desktop, mobile, tablets) and screen sizes.

3. Performance Testing:
- Conduct load testing to assess how the web page handles a large number of concurrent users searching for flights.
- Measure the response time of the search functionality and verify it meets the expected performance criteria.
[Test cases - problem 3.xlsx](https://github.com/ChristianFloresP/Ask/files/13815986/Test.cases.-.problem.3.xlsx)
[Test cases - problem 3.xlsx](https://github.com/ChristianFloresP/Ask/files/13815991/Test.cases.-.problem.3.xlsx)

4. Security Testing:
[Test cases - problem 3.xlsx](https://github.com/ChristianFloresP/Ask/files/13815983/Test.cases.-.problem.3.xlsx)

- Validate that personal and payment information entered during the booking process is handled securely and is not vulnerable to data breaches.
- Test for SQL injection vulnerabilities and cross-site scripting (XSS) attacks.
- Check that the website enforces appropriate access controls and permissions.

Working Test Cases for the "Search" Functionality:

1. Verify that the search box accepts valid departure and arrival locations:
- Input "Chicago" as the departure location and "San Francisco" as the arrival location.
- Click on the search button or press enter.
- Validate that the search results display flights departing from Chicago and arriving in San Francisco.

2. Validate that the search results are accurate:
- Enter valid departure and arrival dates.
- Click on the search button or press enter.
- Check that the displayed flights match the selected departure and arrival dates.
- Verify that the flights displayed are from reputable airlines and include relevant details such as flight numbers, departure times, and prices.

3. Test the sorting functionality:
- Perform a search with valid departure and arrival locations.
- Click on the sort dropdown menu and select "Price: Low to High" option.
- Verify that the search results are sorted in ascending order based on the flight prices.

4. Validate the filtering functionality:
- Perform a search with valid departure and arrival locations.
- Apply a filter, for example, select "Non-stop flights" option.
- Check that the search results only display non-stop flights between Chicago and San Francisco.

5. Test error handling for invalid inputs:
- Leave the departure or arrival location field empty.
- Click on the search button or press enter.
- Validate

 
Testing Strategy 2:
1. Functional Testing: 
   a. Verify that the search functionality is working as expected by entering different inputs such as origin, destination, date, and number of passengers. Confirm that the search results match the inputs provided and display accurate flight options.
   b. Verify that the search results show the correct information for each flight, including flight number, departure time, arrival time, and duration.
   c. Test the search functionality with invalid inputs to ensure that appropriate error messages are displayed, such as invalid dates or invalid number of passengers.

2. Performance Testing:
   a. Conduct load testing to assess the website's performance and response time under different user loads. This can be done by simulating multiple users performing searches simultaneously.
   b. Measure the page load time and ensure it meets the defined performance criteria.
   c. Test the website's responsiveness by performing searches on different devices and screen sizes, ensuring the page layout and functionality is consistent.

3. Security Testing:
   a. Validate that the website uses secure protocols (e.g., HTTPS) for data transmission.
   b. Perform penetration testing to identify any vulnerabilities or potential security risks.
   c. Verify that user inputs are properly sanitized to prevent any potential injection attacks or unauthorized access to sensitive information.

4. Compatibility Testing:
   a. Test the website on different web browsers (e.g., Chrome, Firefox, Safari) to ensure compatibility and consistent functionality across all platforms.
   b. Test the website on different operating systems (e.g., Windows, Mac, Linux) to ensure compatibility and consistent functionality.
   c. Validate that the website is mobile-friendly and functions properly on various mobile devices and operating systems.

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

