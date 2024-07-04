# Search Bar Component Documentation

### Overview
The Search Bar component enables users to perform searches by selecting locations and accommodations, specifying dates, and configuring the number of guests. This interactive element enhances the user experience by offering dynamic search capabilities within the application. The filles that are resonsible for searching are: SearchBar.jsx in base folder and Accommodations.js in Home folder.
###
## Utilized Packages:
* react-datepicker: Used for selecting dates.
* react-icons/fa: Provides various icons (e.g., FaTimes, FaSearchLocation) used across the search bar for interactive elements.
* react-country-flag: Displays country flags based on user location selections.
* react-places-autocomplete: Allows for autocomplete functionality in the location input field, enhancing user interaction by suggesting possible locations based on typed text.
* react-select: Renders the accommodation type dropdown, allowing users to choose from predefined options.
* country-data: Supplies data related to countries, utilized mainly for retrieving country flags and additional country-specific information.
###
## Component Structure
Date Selection: Utilizes DatePicker from react-datepicker to allow users to select check-in and check-out dates.
Location Search: Incorporates PlacesAutocomplete to search and select geographical locations dynamically.
Accommodation Type: Uses Select from react-select to enable selection from different types of accommodations like apartments, houses, villas, etc.
Guest Counters: Custom sub-components manage the number of adults, children, infants, and pets. Each counter allows incrementing or decrementing values.
Search Interaction: The component includes a search button that triggers the search process, fetching data based on user inputs using predefined APIs.
###
## Key Functions
* handleSelect: Handles the selection of an address from the autocomplete dropdown and fetches latitude and longitude for the selected location.
* handleSearch: Connects to a predefined API to fetch accommodation data based on user inputs.
* toggleGuestDropdown, resetGuests, and resetDates: Functions to toggle visibility of dropdowns and reset selected values.
###
## Error Handling
Displays error messages to users in case of unsuccessful search operations or API failures.
CSS Styles
The styles are defined in SearchBar.css, focusing on responsiveness and interactive elements like buttons and input fields.
###

# Interaction Between Accommodations Component and SearchBar
### Overview
The Accommodations component directly interacts with the SearchBar by receiving and dynamically updating its content based on search results. This interaction allows for real-time filtering and display of accommodation listings according to user inputs from the search bar.

## Key Functionality
* Receiving Search Results: The component accepts searchResults as a prop from the SearchBar. These results contain user-defined filters and criteria such as location, accommodation type, and date range.
* Dynamic Updating: Utilizes the useEffect hook to listen for changes in the searchResults prop. Whenever searchResults is updated, the component immediately formats and displays these results without needing to fetch default data from the API.
* Data Formatting: Before setting the search results to the accolist state, the component formats each item to ensure consistency in how data is displayed. This includes extracting and structuring fields like images, titles, city, country, and pricing details.
###
## Conditional Data Fetching
Default Data Fetching: If no searchResults are provided (i.e., the search bar has not been used or no results are available from the search), the component defaults to fetching all accommodation data from a predefined API endpoint.
Immediate Update on New Search: When new search results are provided, the component bypasses the default fetch and directly updates the accommodation list to reflect the search criteria, enhancing responsiveness and user interaction.
###
## Component Interaction
Format Data Function: A dedicated function within the component transforms raw accommodation data into a user-friendly format that is then set to the accolist state. This ensures that all listings, whether fetched from the API or received from the search bar, maintain a uniform appearance and structure on the homepage.
###
## Usage Scenario
When a user submits a search query via the SearchBar, relevant results are passed to the Accommodations component, which then immediately updates the displayed listings. This dynamic response to user input ensures that only relevant accommodations are shown, based on the user's search parameters.
###
# Backend Interaction for Search Functionality
## Overview
The backend component of the search functionality is primarily handled by an AWS Lambda function. This function is triggered via an API Gateway endpoint, which is called from the frontend when the user initiates a search through the handleSearch method in the React application.

## AWS Lambda Function
* The Name of the Lambda Function: getAcommodationTypes

Functionality: The Lambda function retrieves accommodation data from a DynamoDB table based on search parameters such as accommodation type and location (city or country).
Data Handling: It processes query string parameters to construct a filter expression used in querying DynamoDB. The function supports filtering by both accommodation type and location, with the location filter handling either city, country, or both.
AWS Services Used
API Gateway: Manages the HTTP endpoint that triggers the Lambda function. It handles incoming requests from the frontend and passes them to Lambda.
Lambda: Executes the backend logic in response to API Gateway requests. It uses provided search parameters to query DynamoDB.
DynamoDB: Stores the accommodation data that Lambda queries. The database is designed to scale with the application and provides quick data retrieval.
###
## Function Execution Flow
 * Receive Input: Lambda receives an event object from API Gateway that contains query parameters.
 * Parameter Parsing and Transformation:
 Converts the query parameters (accommodation type and search term) to title case to ensure consistency in filtering.
 Splits the search term into city and country components if applicable.
 * DynamoDB Query Preparation:
 Constructs a filter expression based on the parsed parameters.
 Uses attribute names and values to dynamically build the query based on user input.
 * Data Retrieval:
 Executes a scan operation on DynamoDB using the constructed parameters.
 Filters the scanned data according to the specified conditions.
 * Response Handling:
 On successful data retrieval, formats the result as JSON and returns it with a 200 OK status code.
 On failure, logs the error and returns a 500 Internal Server Error status code with error details.
###
## Error Handling
The Lambda function includes error handling to catch and respond to any issues during the execution, such as problems with the DynamoDB connection or query execution.
Integration with Frontend
The frontend invokes this backend functionality through a network request to the API Gateway endpoint, passing search parameters as query strings. The backend processes these parameters, queries DynamoDB, and returns the relevant accommodation data to the frontend for display.
###
## Fuzzy Search
### Introduction
The fuzzy search implemented in this AWS Lambda function allows for approximate matching of search terms against accommodation data stored in DynamoDB. This documentation provides a detailed explanation of the fuzzy search algorithm and its integration within the Lambda function.

### Components

#### Levenshtein Distance Calculation
The `levenshteinDistance` function calculates the Levenshtein distance between two strings, `a` and `b`. This distance metric measures the minimum number of single-character edits (insertions, deletions, or substitutions) required to transform `a` into `b`. The function constructs a matrix to store intermediate distances and iteratively computes the distance based on character comparisons.

```javascript
// Levenshtein Distance calculation for fuzzy matching
function levenshteinDistance(a, b) {
  const matrix = Array(b.length + 1).fill(null).map(() => Array(a.length + 1).fill(null));
  
  // Initialize matrix with base values
  for (let i = 0; i <= b.length; i++) matrix[i][0] = i;
  for (let j = 0; j <= a.length; j++) matrix[0][j] = j;

  // Fill the matrix based on character comparisons
  for (let i = 1; i <= b.length; i++) {
    for (let j = 1; j <= a.length; j++) {
      matrix[i][j] = b.charAt(i - 1) === a.charAt(j - 1)
        ? matrix[i - 1][j - 1]  // no operation needed
        : Math.min(
            matrix[i - 1][j - 1] + 1,  // substitution
            matrix[i][j - 1] + 1,      // deletion
            matrix[i - 1][j] + 1       // insertion
          );
    }
  }

  return matrix[b.length][a.length];  // return the Levenshtein distance
}
```

#### Fuzzy Search Function
The `fuzzySearch` function utilizes the Levenshtein distance and performs a fuzzy search on a list of `items` using a `searchTerm` and specific `keys` (e.g., `City` and `Country`). It normalizes both the `searchTerm` and each item's value to lowercase and removes spaces (`/\s/g`). The function checks if all characters of the normalized `searchTerm` are present in the normalized item value, allowing for flexible matching.

```javascript
// Fuzzy search function
function fuzzySearch(searchTerm, items, keys) {
  const normalizedSearchTerm = searchTerm.toLowerCase().replace(/\s/g, '');

  return items.filter(item =>
    keys.some(key => {
      const normalizedItemValue = item[key].toLowerCase().replace(/\s/g, '');

      // Check if all characters of normalized search term are present in item value
      const containsAllCharacters = Array.from(normalizedSearchTerm).every(char =>
        normalizedItemValue.includes(char)
      );

      return containsAllCharacters;
    })
  );
}
```
### Integration in Lambda Function

The fuzzy search function is integrated within the Lambda function's handler to enhance search capabilities based on user query parameters (type, searchTerm, guests). It filters DynamoDB scan results (data.Items) based on City and Country keys using the fuzzySearch function. If no matching accommodations are found, it returns an appropriate HTTP response.

### Google Places API

The API key for PlacesAutoComplete function is in the .env file. The API key can be used for several functionalities that Google offers.

Google Places API Autocomplete Pricing
Monthly Volume Range (Price per Call)

SKU: Autocomplete Requests (New)

* 0–100,000: $0.00283 per request (or $2.83 per 1000 requests)
* 100,001–500,000: $0.00227 per request (or $2.27 per 1000 requests)
* 500,000+: Contact Sales for volume pricing
SKU: Autocomplete Session Usage

Charges apply when an autocomplete session includes more than 12 requests.
Cost for additional requests in the session:
* 0–100,000: $0.00283 per request
* 100,001–500,000: $0.00227 per request
* 500,000+: Contact Sales for volume pricing
SKU: Place Details (Location Only)

* 0–500,000: Free
 500,000+: Contact Sales for volume pricing
Monthly Credit

You receive a $200 monthly credit applicable to all Google Maps Platform API usage.
Example: 60,000 autocomplete requests = $169.80 (covered by the $200 credit, no additional cost)
Notes

* Charges only apply after the monthly $200 credit is exhausted.
* For more details, refer to the official Google Maps Platform pricing guide.

https://developers.google.com/maps/documentation/places/web-service/usage-and-billing

_** WARNING**_

The api Key wordt momenterly not working on acc/prod becuase of a bug in secret key in github secrets. The api key is added in the Env inside the github but for a reason i wont work now on acc and prod, thats a thing to keep in mind. On Locahost it wil work and that is because the api key is in the .env file this file cant be on acc/prod because its in gitignore for security reasons.
