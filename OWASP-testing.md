# OWASP testing Domits

Writer: Robin van Dijk 

Date: [12-9-2024] 

Version:[0.5] 



## Table of contents	
- [1. Introduction](#Introduction)
- [2. OWASP](#OWASP)
- [2.1 Broken Access Control](#broken-access-control)
   - [2.2 Vulnerability 2](#vulnerability)
   - [2.3 Vulnerability 3](#vulnerability)
- [3. Testing](#Testing)	
   - [3.1 Broken-Access-Control](#broken-access-control)	
   - [3.2 Parameter-based (BAC)](Parameter-based (BAC))	
   - [3.3 Authorization (BAC)](Authorization (BAC))	
- [4. Results](Results)	
- [5. Conclusion](Conclusion)	
- [6. Sources](Sources)	


# 1. Introduction
The digital world keeps evolving, ensuring the security of your web applications is very important. The Open Web Application Security Project (OWASP) provides a list of the top 10 most important cybersecurity risks that organizations should be aware of. This document focuses on the most severe vulnerabilities identified by OWASP. Understanding and testing for this vulnerability can help better protect web applications from unauthorized access and potential threats. This report covers the details of Broken Access Control,[] Describing the testing methodology used to identify this vulnerability, and presents the results of those tests. With these results an conclusion will be made.

https://www.domits.com/ 

# 2. OWASP 
The Open Web Application Security Project (OWASP) is a non-profit foundation dedicated to improving software security. What OWASP is most know for is the OWASP Top 10, a regularly updated list of the most important web application security risks.  
The OWASP Top 10 serves as an important educational document for developers and web application security professionals. OWASP helps organizations focus their security efforts on the most serious vulnerabilities.  

In this section, we will examine three major vulnerabilities from the OWASP Top 10, starting with broken access control, which has been ranked as the most significant web application security risk in recent years.
![image](https://github.com/user-attachments/assets/4d4da812-ee78-483d-82ea-858f548bec3b)

For more information about the OWASP Top Ten and other security guidelines, see the [OWASP Foundation](https://owasp.org/).

## 2.1 Broken Access Control
The first vulnerability that will be tested is Broken Access Control.

![image](https://github.com/user-attachments/assets/2c4c5ada-4f07-4e6f-8baf-c494c526b7f9)


## 2.2 Vulnerability 2
[text]
## 2.3	Vulnerability 3
[text]

# 3 Testing

## 3.1 Broken Access Control
To test for vulnerabilities regarding Broken Access Control a few different kinds of testing will need to be performed to ensure the website is secure.


### 3.1.1 Parameter-based  (BAC) 
“Ensure that the application enforces its access control model by ensuring that any parameters available to an attacker would not afford additional service.” 
Intercepting packages:

![image](https://github.com/user-attachments/assets/4d5cf7ee-4c7b-4985-82cf-f5dfc296a780)


Looking for weak parameters that can be exploited like read and false:
 
![image](https://github.com/user-attachments/assets/24844a6a-7b18-4b15-96ba-bfd3fc8ed541)

After testing parameter-based (BAC) there where no dangerous parameters found assuring the security of this vulnerability.




### 3.1.2 Authorization (BAC)
Authorization checks if the user is allowed to have access to certain resources where it is allowed to have access for.
If this is not the case the authorization might be a vulnerability for your web page.


When testing for broken Authorization access no major weaknesses where found. 
When trying to access a page only an Host should not have access I was indeed was not able to get in using the role Traveler.
There are some code tips regarding this subject.
![image](https://github.com/user-attachments/assets/782fdba1-8a86-400b-9014-fa242d26b073)


Creating the user group:
```JavaScript
        try {
            const groupName = flowState.isHost ? "Host" : "Traveler";
            await Auth.signUp({
                username: email,
                password,
                attributes: {
                    'custom:group': groupName,
                    'custom:username': username
                },
            });
```
Here the group to be host is made. I don't see any issues other than there is no requirements for being Host. 


When looking at the hostDashboard where the host should be able to access but not the Traveler. 
There is good authorization regarding Stripe and CognitoID.
The client-side is well protected against authorization because of the HostProtectedRoute:
```JavaScript
import React from 'react';
import {Navigate} from 'react-router-dom';
import { useUser } from './UserContext';
const HostProtectedRoute = ({ children }) => {
  const { role, isLoading } = useUser();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  if (role !== 'Host') {
    return <Navigate to="/" replace />;
  }

  return children;
};

export default HostProtectedRoute;
```
An addition that can be added is a periodic rechecking of user rules so it adds another layer of security.
Another addition could be error handling for unauthorized users like an pop-up.



## 3.2 Cryptographic failure

A cryptographic failure happens when cryptographic protections (like encryption, hashing, or signing) fail due to improper implementation or use of weak algorithms. These failures can result in attackers:

1 Decrypting sensitive data, like passwords or personal information.

2 Bypassing security mechanisms, like authentication.

3 Impersonating other users or systems, by forging signatures or tokens.


![image](https://github.com/user-attachments/assets/7341e928-d7ed-4f39-8052-c81e76fc99c3)

### 3.2.1 Algorithms

## 3.3 Injection

### 3.3.1 XSS injection
   
To test for XSS injection we will have to look at the website and identify where input what input fields there are.
Look text boxes like the login form or review text box. 
When you have identified these points you can try to run a simple script on here like:

```
<script>alert('XSS');</script>
```
Most of the time this type of injection is patched but it's always worth a try.
When trying this on Domits it indeed was patched as the input cannot contain certain symbols.

![image](https://github.com/user-attachments/assets/e7b5ecfe-9172-4c0a-919c-3b081fbb6306)

Now another way by encoding in utf-8
```
&#x61;&#x6c;&#x65;&#x72;&#x74;&#x28;&#x27;XSS&#x27;&#x29;
```
This is also still blocked very well:
![image](https://github.com/user-attachments/assets/e7b5cac2-a8f8-4dbf-b574-c423307f93d4)

When trying this on every field of the website no XSS vulnerabilities where found.




# 4. Results

# 5. Conclusion

# 6. Sources

OWASP Top Ten | OWASP Foundation. (2021, September). https://owasp.org/www-project-top-ten/ 

What is Broken Access Control. (2024, January 2). Sucuri. https://sucuri.net/guides/what-is-broken-access-control/

OWASP Foundation, the Open Source Foundation for Application Security | OWASP Foundation. (n.d.). https://owasp.org/