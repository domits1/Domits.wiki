# Code Conventions for Domits
## Introduction
Code conventions are essential for maintaining a consistent and readable codebase in any software project. This wiki outlines the conventions to be followed in a Domits. The primary focus is on organizing folder structures, with an emphasis on lowercase folder names and uppercase JavaScript file names.

## Folder Structure
The project follows a standardized folder structure to enhance organization and maintainability. Key conventions include:

Lowercase Folders: All folder names within the project should be in lowercase. This applies to both top-level and nested folders.

### Example:
- src/
  - components/
    - contact/
 


## File Naming
In addition to the folder structure, specific conventions are applied to file names, especially JavaScript files:

Uppercase JavaScript Files: JavaScript files, especially those containing React components, should have uppercase filenames. This convention improves visibility and distinguishes these files from other types of files.

css files should be lower case

### Example:

(at this moment of writing we have not established how we split up things like homepage etc)

- src/
  - components/
    - contact/
      - Contact.js
      - contact.css

##

classes
this also applies for classes
example

function Header() {
    const navigate = useNavigate();

    const navigateToLogin = () => {
        navigate('/login');
    };
    const navigateToLanding = () => {
        navigate('/landing');
    };


    return (
        <div className="App">
            <header className="app-header">
                <nav className="header-nav">
                    <div className="logo">
                        <a href="/">
                            <img src={logo} width={50} alt="Logo"/>
                        </a>
                    </div>
                    <div className="search-bar">
                        <input type="text" placeholder="Location"/>
                    </div>
                    <button className="becomeAHost" onClick={navigateToLanding}>
                        Become a host
                    </button>
                    <button className="nineDots">
                        <img src={nineDots} alt={nineDots}/>
                    </button>
                    <button className="personalMenu" onClick={navigateToLogin}>
                        <img src={profile} alt={profile}/>
                        <img src={arrowDown} alt={arrowDown}/>
                    </button>
                </nav>
            </header>
        </div>
    );
}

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

## Conclusion
Adhering to these code conventions ensures a standardized and readable codebase, facilitating collaboration and maintenance in the long run. Developers are encouraged to follow these guidelines consistently throughout the project.

Remember, code conventions are meant to be guidelines, and it's essential to maintain flexibility based on project-specific needs.



------- needs to be added to the conventions

// Order imports alphabetically
import React from 'react';
import PropTypes from 'prop-types';

import utils from '../../utils';
import MyComponent from '../MyComponent';
