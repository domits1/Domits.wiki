# Code Conventions for Domits
## Introduction
Code conventions are essential for maintaining a consistent and readable codebase in any software project. This wiki outlines the conventions to be followed in a Domits. The primary focus is on organizing folder structures, with an emphasis on lowercase folder names and uppercase JavaScript file names.

## Folder Structure
The project follows a standardized folder structure to enhance organization and maintainability. Key conventions include:

Lowercase Folders: All folder names within the project should be in lowercase. This applies to both top-level and nested folders.

### Example:
- app/
  - src/
    - features/

- web/
  - src/
    - features/
      - hostonboarding
        - pages/
        - components/
        - context/
        - hooks/
        - navigation/
        - services/
        - store/
        - styles/
        - tests/
        - utils/
          - contants/
        - views/


## File Naming
In addition to the folder structure, specific conventions are applied to file names, especially JavaScript files:

Uppercase JavaScript Files: JavaScript files, especially those containing React components, should have uppercase filenames. This convention improves visibility and distinguishes these files from other types of files.

### Example:

- app/
  - src/
    - features/

- web/
  - src/
    - features/
      - hostonboarding
        - pages/
          - HostOnboarding.js
        - components/
          - propertyType.js
          - propertySpaceType.js
          - propertyName.js
          - propertyLocation.js
          - propertyDescription.js
          - propertyAmountOfGuests.js
          - propertyAmenities.js
          - propertyHouseRules.js
          - propertyHostProfile.js
          - propertyChannelManager.js
          - propertyPhotos.js
          - propertyRate.js
          - propertyCalendarAvailability.js
          - propertyRegistrationNumber.js
          - propertyCheckAndCompletion.js
        - context/
        - hooks/
          - usepropertyType.js
          - usepropertySpaceType.js
          - usepropertyName.js
          - usepropertyLocation.js
          - usepropertyDescription.js
          - usepropertyAmountOfGuests.js
          - usepropertyAmenities.js
          - usepropertyHouseRules.js
          - usepropertyHostProfile.js
          - usepropertyChannelManager.js
          - usepropertyPhotos.js
          - usepropertyRate.js
          - usepropertyCalendarAvailability.js
          - usepropertyRegistrationNumber.js
          - usepropertyCheckAndCompletion.js
        - navigation/
        - services/
        - store/
          - formStore.js
        - styles/
        - tests/
        - utils/
          - contants/
            - propertytypeData.js
            - propertyamenitiesData.js
            - propertyamountofguestsData.js
        - views/
          - propertytypeView.js
          - propertyspacetypeView.js
          - propertyamenitiesView.js
          - propertynameView.js
          - propertylocationView.js
          - propertydescriptionView.js
          - propertyamountofguestsView.js
          - propertyamenitiesView.js
          - propertyhouserulesView.js
          - propertyhostprofileView.js
          - propertychannelmanagerView.js
          - propertyphotosView.js
          - propertyrateView.js
          - propertycalendaravailabilityView.js
          - propertyregistrationnumberView.js
          - propertycheckandcompletionView.js

Files with multiple words:

- src/
  - components/
    - contact/
      - This-is-an-example.js
      - this-is-an-example.css

##



## Naming Conventions
Descriptive and consistent naming is crucial for code readability. Follow these guidelines:

Descriptive Component Names: When naming React components, use clear and descriptive names that reflect their purpose or functionality.

### Example:


``` 
// Good
const Header = () => {
  // component logic
};

// Avoid
const Comp = () => {
  // unclear component logic
}; 
```

## Color usage
Domits has a color preset to keep things consistent. --primary-color is our green color (mostly used for guest side) and --secondary-color is used for the host side. 

``` 
// Good
background-color: var(--primary-color);
color: var(--secondary-color);
};

// Avoid
background-color: #4caf50;
color: #036;
}; 
```

If you want to set a hover on a button for example please use the example below:
``` 
.personalMenuDropdown .personalMenuDropdownContent button:hover {
    opacity: 90%;
}
```

## Conclusion
Adhering to these code conventions ensures a standardized and readable codebase, facilitating collaboration and maintenance in the long run. Developers are encouraged to follow these guidelines consistently throughout the project.

Remember, code conventions are meant to be guidelines, and it's essential to maintain flexibility based on project-specific needs.



------- needs to be added to the conventions

// Order imports alphabetically
import React from 'react';
import PropTypes from 'prop-types';

import utils from '../../utils';
import MyComponent from '../MyComponent';
