
# Code conventions checks

<!-- TOC -->
* [Code conventions checks](#code-conventions-checks)
  * [Intro](#intro)
  * [Webstorm](#webstorm)
    * [**Prettier**](#prettier)
    * [**ESlint**](#eslint)
<!-- TOC -->

## Intro
This guide will enable you to set up your IDE to use the project based code-convention settings.

--------

## Webstorm

### **Prettier**

1. Go to Preferences (Cmd + , on macOS, Ctrl + Alt + S on Windows/Linux).
2. Navigate to Languages & Frameworks > JavaScript > Prettier.
3. Make sure <Automatic ESLint Config.> is correctly set (usually from node_modules).
4. Enable "Run eslint --fix On Save".

![image](https://github.com/user-attachments/assets/c4c0f57f-85d8-412f-aab5-abe3a97c445e)

### **ESlint**

1. Still in preferences (Cmd + , on macOS, Ctrl + Alt + S on Windows/Linux).
2. Navigate to Languages & Frameworks > JavaScript > Code Quality Tools > ESLint.
3. Make sure <Automatic ESLint Config.> is correctly set (usually from node_modules).
4. Enable "Run eslint --fix On Save".


![img](https://github.com/user-attachments/assets/87d993ba-8ca9-43b5-9e47-7fb47e132fe5)

-----------


## Conclusion
Of course you may also run either in the command line, but setting up to check automatically is probably best.