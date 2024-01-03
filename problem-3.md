TEST CASES - Problem 3: Flight-Ready Quality Engineering:

Test Case for "Search" functionality:
1. Test Case: enter United.com home page
   Steps:
   1. In our browser enter the URL: https://www.united.com/en-us/flights-from-chicago-to-san-francisco 
   2. press enter.
   Expected Result: 
   - System validates that the url is correct and directs us to the page https://www.united.com/en-us/flights-from-chicago-to-san-francisco.

2. Test Case: Select one way or round trip flight
   Steps:
   1. Select the one way option
   2. Select the roundtrip option
   3. Validate the flight type combo is enabled.
   4. Validate that the Promotion Code option is empty, enabled and allows you to enter letters, numbers, special characters.
   5. Validate that the combo to select the booking form allows cash and miles.
   Expected Result: 
   - System disables the option to select the RETURN date.
   - System enables the option to select the RETURN date.
   - The system allows us to select the type of flight such as Economy, Premium, etc.
   - Additionally, you can select the type and number of passengers (adults - seniors).
   - The system allows the entry of numbers, letters and special characters.
   - System allows you to book your flight with either cash or miles

3. Test Case: Select departure in the FROM combo
   Steps:
   1. Validate that the FROM combo is enabled.
   2. Validate that in the FROM combo you can select Chicago by scrolling or typing the name.
   3. Validate that the system allows to clear the selection by clicking on the X icon next to the State name or by using the backspace bar.
   Expected Result: 
   - the FROM combo box is enabled
   - Select the FROM combo box and scroll up or down with the arrow keys until the desired state is found.
   - Click on the FROM combo and start typing the name of the desired state and the system will display the available options and matches."
   - Validate that the system allows to clear the selection by clicking on the X icon next to the State name or by using the backspace bar.

4. Test Case: Select destination in the TO combo
   Steps:
   1. Validate that the TO combo is enabled.
   2. Validate that in the TO combo you can select Chicago by scrolling or typing the name.
   3. Validate that the system allows to clear the selection by clicking on the X icon next to the State name or by using the backspace bar.
   Expected Result: 
   - the FROM combo box is enabled
   - Select the TO combo box and scroll up or down with the arrow keys until the desired state is found.
   - Click on the TO combo and start typing the name of the desired state and the system will display the available options and matches."
   - Validate that the system allows to clear the selection by clicking on the X icon next to the State name or by using the backspace bar.

5. Test Case: Select departure date
   Steps:
   1. Validate that the DEPARTURE combo allows selecting the date using: the calendar icon, manually typing the date or clicking on the default date.
   2. Validate that the system does not allow selecting a date before/past to the current date.
   Expected Result: 
   - System allows to enter or select the date either using calendar or by typing it manually.
   - The system does not allow you to enter a date before/past to the current date.

6. Test Case: Select return date
   Steps:
   1. Validate that the DEPARTURE combo allows selecting the date using: the calendar icon, manually typing the date or clicking on the default date.
   2. Validate that the system does not allow selecting a date prior to the current date.
   3. Validate that the system does not allow to enter a date prior to the one selected in the DEPARTURE combo box.
   Expected Result: 
   - System allows to enter or select the date either using calendar or by typing it manually.
   - System does not allow you to enter a date prior to the current date.
   - System does not allow you to enter a date prior to the DEPARTURE date

7. Test Case: Searching flights
   Steps:
   1. click on the Flight Search button.
   Expected Result: 
   - System presents information of all available flights as well as their costs and suggestions according to the information previously entered.

8. Test Case: Valid Search
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, date, and number of passengers.
   3. Click on the "Search" button.
   Expected Result: 
     The search results page should display flights from Chicago to the selected destination on the specified date.
   - The search results should match the entered origin, destination, date, and number of passengers.
   - Each flight option should display accurate information such as flight number, departure time, arrival time, and duration.

9. Test Case: Invalid Search - Invalid Date
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, but provide an invalid date (such as a past date or a date format not supported).
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that the provided date is invalid.
   - The search results page should not be displayed.

10. Test Case: Invalid Search - Invalid Number of Passengers
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Enter a valid origin, destination, but provide an invalid number of passengers (such as a negative number or a non-numeric value).
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that the provided number of passengers is invalid.
   - The search results page should not be displayed.

11. Test Case: Empty Search
   Steps:
   1. Open the "Flights from Chicago" page.
   2. Leave all the input fields empty.
   3. Click on the "Search" button.
   Expected Result:
   - An error message should be displayed indicating that at least one input field is required.
   - The search results page should not be displayed.