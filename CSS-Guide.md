# Introduction

As the project grows, structure becomes more and more important. This does not only apply to folder structure (see Code Conventions) but also to CSS. Without clear instructions for everyone on how to structure your CSS files along with HTML classes, the front-end is bound to fail at some point. So, here is a guide on how to work with HTML/CSS on Domits:


## CSS and HTML Class Naming Conventions

### 1. Component-Based Class Naming

- Class Names Must Start with the Component Name:
Every class name should start with the name of the component it belongs to. This ensures that all classes are easily identifiable and associated with their respective components.

Example:
```
<!-- In faq.js -->
<div className="faq-x"></div>
```
Here, x is descriptive of what you are coding within the faq component. This helps in identifying that the class belongs to the FAQ component and what specific part of the component it styles.

### 2. Grouping Related Classes

- Related Classes Should Be Grouped Together:
In the CSS file, classes that are related should be placed one after another. This makes it easier to find and manage related styles without having to search through the entire file.

Example:
```
.faq-header {
    /* styles */
}

.faq-item {
    /* styles */
}

.faq-footer {
    /* styles */
}
```

### 3. Commenting Sections in Shared CSS Files

- Use Comments for Multiple Components in a Single CSS File:
If a CSS file is used by multiple components, include comments to indicate where the CSS for each component starts and ends. This provides clear sections within the CSS file, making it easier to navigate and update.

Example:
```
/* FAQ Component Styles */
.faq-header {
    /* styles */
}

.faq-item {
    /* styles */
}

.faq-footer {
    /* styles */
}
/* End FAQ Component Styles */

/* Another Component Styles */
.another-component-header {
    /* styles */
}

.another-component-body {
    /* styles */
}

.another-component-footer {
    /* styles */
}
/* End Another Component Styles */
```

By following these guidelines, we ensure that our CSS and HTML are well-structured, maintainable, and scalable as the project continues to grow. This approach helps in keeping the codebase organized, makes it easier for all team members to work efficiently and prevents CSS overlap.