# Search on App Documentation

## Overview
The search functionality on the app differs from the web, primarily focusing on the front-end adjustments. This documentation outlines the necessary components and libraries utilized for seamless integration.

### Basics
Our current implementation on the web relies heavily on:
- Placesautocomplete
- React-select
- React-datepicker
- and more...

However, due to differences in React Native, alternative libraries may be required for similar functionality. Fortunately, the back-end using Lambda and API Gateway remains consistent across platforms.

### Key Considerations
React Native's platform variations (iOS vs. Android) require careful styling and component integration within the application layout.

## Getting Started: Searchbar.jsx Customization for React Native

### Imports
Adjusting imports from web-specific to React Native libraries:

#### Libraries and Components
- **@hassanmojab/react-modern-calendar-datepicker**
  - Modern datepicker component.
  - React Native alternatives: react-native-datepicker, react-native-calendar-picker.

- **react-icons/fa**
  - Icon library.
  - React Native alternative: react-native-vector-icons.

- **react-country-flag**
  - Displays country flags.
  - React Native alternative: react-native-country-flags.

- **react-places-autocomplete**
  - Autocomplete for places.
  - React Native alternative: react-native-google-places-autocomplete.

- **react-select**
  - Customizable select dropdown.
  - React Native alternatives: react-native-picker-select, react-native-modal-selector.

- **country-data**
  - Provides country data.
  - React Native alternatives: Custom API integration or dataset.

- **react-router-dom**
  - Client-side routing.
  - React Native alternative: react-navigation.

### Summary
These adjustments ensure consistent functionality across different platforms, facilitating a smoother transition to React Native development.

## Front-end Integration


### CSS
Styling considerations to match web aesthetics, with enhancements for search/filter bar appearance.


## APIs

### Current API Usage
Our search makes use of two APIs:
- **Placesautocomplete**: Referenced in web .env and Github Secret (security restrictions prevent inclusion).
- **API Gateway**: Utilized by SearchBar.jsx to connect to Lambda via: https://dviy5mxbjj.execute-api.eu-north-1.amazonaws.com/dev/GetAccommodationTypes?

## AWS Lambda Integration

### Backend Functionality
Lambda and API Gateway handle back-end search functionality:
- **Lambda Function**: Retrieves data from DynamoDB, compatible with both web and native environments.

### Execution Flow
- **Input Handling**: Processes query parameters for dynamic search queries.
- **Data Retrieval**: Fetches accommodation data based on search criteria.
- **Error Handling**: Manages potential failures, ensuring robust operation.


***

## Future Features

### Additional Functionalities

#### Filter Button
Integrate a filter button to allow users to specify criteria such as room type, price range, and amenities. This enhances user experience by enabling refined search results tailored to individual preferences.

#### Map Integration
Incorporate a map view displaying current accommodations with respective pictures and prices. This visual representation provides users with spatial context and facilitates easier decision-making.

### Implementation Approach
- **Filter Button**: Implement using React Native components to toggle filter options and update search parameters dynamically.
- **Map Integration**: Utilize libraries like react-native-maps for displaying locations and react-native-image-overlay for overlaying pictures on the map markers.

These features enhance usability and engagement, aligning with modern user expectations for comprehensive search functionalities.

## Conclusion
With careful adaptation of front-end components and consistent back-end functionality through Lambda and API Gateway, our transition to React Native ensures a seamless user experience across platforms.

Good luck 👍

