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

### 4. Avoiding ID Selectors

- Avoid Using ID Selectors in CSS:
IDs are unique and should be used sparingly in CSS. Prefer classes over IDs for styling to maintain flexibility and reusability.

Example:
```
/* Avoid this */
#header {
    /* styles */
}

/* Prefer this */
.header {
    /* styles */
}
```

### 5. Responsive Design and Media Queries

- Use Media Queries for Responsive Design:
Ensure the application is responsive and works on various devices by using media queries.

Example:
```
/* Base styles */
.component {
    /* styles */
}

/* Medium devices (tablets, 768px and up) */
@media (min-width: 768px) {
    .component {
        /* styles */
    }
}

/* Large devices (desktops, 992px and up) */
@media (min-width: 992px) {
    .component {
        /* styles */
    }
}
```

### 6. Use of !important

- Minimize the Use of !important:
The `!important` rule should be used sparingly. Overuse can make the CSS difficult to maintain and debug.

Example:
```
/* Avoid this */
.button {
    background-color: red !important;
}

/* Prefer this */
.button {
    background-color: red;
}
```



By following these guidelines, we ensure that our CSS and HTML are well-structured, maintainable, and scalable as the project continues to grow. This approach helps in keeping the codebase organized, makes it easier for all team members to work efficiently and prevents CSS overlap.



# Introduction to CSS BEM Methodology

The BEM (Block, Element, Modifier) methodology is a popular naming convention for writing CSS. Developed by Yandex, BEM aims to create reusable, maintainable, and scalable code. It breaks down user interface components into simple, understandable parts and encourages consistent naming conventions. This guide will help new developers understand the core principles of BEM and how to apply it in their projects.

## BEM Structure
BEM is based on three main concepts: Block, Element, and Modifier.

## Block
A Block is an independent entity that represents a standalone component. It could be something like a button, a menu, or a form.

## Element
An Element is a part of a Block that has no standalone meaning and is semantically tied to its Block. For example, a button’s icon or a menu item.
Modifier

A Modifier is a flag on a Block or Element that changes its appearance or behavior. For example, a button can have different styles for its primary and secondary versions.
Naming Conventions

The BEM methodology uses a specific syntax for naming classes:

    Block: .block
    Element: .block__element
    Modifier: .block--modifier or .block__element--modifier


## Example
Let’s consider an example of a button component with BEM methodology:
```
<!-- HTML Structure -->
<button class="button button--primary">
  <span class="button__icon"></span>
  <span class="button__text">Click me</span>
</button>

<!-- CSS Styles -->
<style>
.button {
  background-color: #f0f0f0;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
}

.button--primary {
  background-color: #007bff;
  color: white;
}

.button__icon {
  margin-right: 5px;
}

.button__text {
  font-size: 16px;
}
</style>
```


## Breakdown

   *  Block: .button represents the button component.
*     Element: .button__icon and .button__text are parts of the button component.
*     Modifier: .button--primary changes the button’s style to the primary version

# Benefits of BEM

## Reusability
BEM promotes the reuse of components. Blocks and Elements can be reused across different parts of the project without modification.

## Maintainability
Consistent naming conventions make it easier to understand and maintain the codebase. Developers can quickly identify the purpose and relationship of elements and modifiers within the project.

## Scalability
BEM helps in managing large codebases by providing a clear structure. As projects grow, the consistent naming convention ensures that adding new styles and components does not lead to conflicts or confusion.

## Conclusion

The BEM methodology is a powerful tool for writing clean, maintainable, and scalable CSS. By breaking down components into Blocks, Elements, and Modifiers, developers can create reusable styles and avoid conflicts in large projects. Adopting BEM can significantly improve the structure and readability of your CSS code, making it easier to manage and extend.

By following the examples and principles outlined in this guide, new developers can start using BEM in their projects and enjoy the benefits of a well-organized codebase.