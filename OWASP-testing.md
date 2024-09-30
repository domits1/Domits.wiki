# OWASP testing Domits

Writer: Robin van Dijk 

Date: [12-9-2024] 

Version:[0.5] 



## Table of contents	
- [1. Introduction](#Introduction)
- [2. OWASP](#OWASP)
   - [2.1 Broken Access Control](#broken-access-control)
   - [2.2 Injection ](#vulnerability)
   - [2.3 Vulnerability 3](#vulnerability)
- [3. Testing](#Testing)	
   - [3.1 Broken-Access-Control](#broken-access-control)
      - [3.1.1 Parameter-based (BAC)](Parameter-based (BAC))	
      - [3.1.2 Authorization (BAC)](Authorization (BAC))
      - [3.1.3 Insecure Direct Object Reference(IDOR)](Insecure-Direct-Object-Reference(IDOR))
   - [3.2 Injection](#injection)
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


## 2.2 Injection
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


### 3.1.3 Insecure Direct Object Reference(IDOR)

1 Open target website (www.domits.com)\
![image](https://github.com/user-attachments/assets/402a8bcb-3481-4dd9-8d80-49fe07c4a7a6)

2 Look at what parts of the website you would need special access for\
In this case we are looking at enlisting your house on the website\
With 1 click and no extra information we can become host\
![image](https://github.com/user-attachments/assets/e44253ad-2491-4865-bd0f-06a92c63161f)

3 What can we find?\
In this case we found that the page where you can add your accommodation called /enlist\
![image](https://github.com/user-attachments/assets/2ace01d8-c7c2-4263-b98d-8fa5bc7417c4)

4 When uploading your accommodation you recieve all of the information from your accommodation and also the ID:\
![image](https://github.com/user-attachments/assets/9d70707f-937b-4921-9c86-87ba1dafd305)

5 Now that we have some information about how the website handles these request we can look for broken access control\
We can see that editing the listing is possible\
![image](https://github.com/user-attachments/assets/c4b1a0d4-a293-4ac7-825b-54e4c2dcaa58)

6 Let's take a look at what we can find\
As we can see the /enlist page is back but this time with an ID\
![image](https://github.com/user-attachments/assets/f39ad533-5dca-41a1-a485-e8a50da0d57c)

7 Now lets look for other accommodation ID's\
We can look for this by just going to the landing page we can see all the accommodations\
![image](https://github.com/user-attachments/assets/2c81d2b5-fef8-4459-954f-76c437fdb27e)

8 Lets choose one and look how it is structured\
When looking at the accommodation we can find the ID in the url\
![image](https://github.com/user-attachments/assets/cdd77fe3-4770-4cb7-807b-922f10cc0918)

9 Lets try going to the enlist page with the ID of the accommodation\
![image](https://github.com/user-attachments/assets/d06483be-6ec1-481e-a8d6-4915d0f38540)

10 We now have broken access for editing an accommodation of an host\
Lets test this\
Try changing from best house in Hoofddorp to worst\
![image](https://github.com/user-attachments/assets/eca621ea-850b-4397-b94d-ed41f895083b)

11 Here we can see the change\
![image](https://github.com/user-attachments/assets/80feced6-1ee4-4965-9220-9fb11475b06d)

12 Now confirm and update\
![image](https://github.com/user-attachments/assets/bcd0ce18-84de-4958-80db-1332482ae7a8)

13 Let's take a look at the results\
![image](https://github.com/user-attachments/assets/c089bb68-b85e-4568-b1e7-93f1a714f1e0)

As we can see we have successfully implemented an Insecure Direct Object Reference(IDOR) attack.


## 3.2 Cryptographic failure

A cryptographic failure happens when cryptographic protections (like encryption, hashing, or signing) fail due to improper implementation or use of weak algorithms. These failures can result in attackers:

1 Decrypting sensitive data, like passwords or personal information.

2 Bypassing security mechanisms, like authentication.

3 Impersonating other users or systems, by forging signatures or tokens.


![image](https://github.com/user-attachments/assets/7341e928-d7ed-4f39-8052-c81e76fc99c3)

### 3.2.1 Algorithms

## 3.3 Injection
Here we will be checking that no injection methods are possible for hackers to exploit.\
Tools: Burpsuite

Step 1: Launch burpsuite and go to the proxy\
![image](https://github.com/user-attachments/assets/9fa33bfd-9da1-43ad-a398-ba18c1c106ac)

Step 2: Launch browser and go to the target site (www.domits.com). \
![image](https://github.com/user-attachments/assets/800851f6-4e50-48f9-977f-a96a30d3c464)

Step 3: Find input fields in the website.\
![image](https://github.com/user-attachments/assets/93f87feb-38ee-446c-800b-69bf2c6252e0)

Step 4: Turn on intercepts.\
![image](https://github.com/user-attachments/assets/fd73eed5-c1e6-4cda-a707-3281cb1952d5)

Step 5: Intercept te request that accesses the input field.\
![image](https://github.com/user-attachments/assets/5ffc5add-5354-424e-af78-27a49248bd20)

Step 6: Send to intruder.\
![image](https://github.com/user-attachments/assets/f0abdf48-4bc8-4127-a009-d4775a09fbdc)

Step 7: Add the input text to payload.\
![image](https://github.com/user-attachments/assets/dd6fd25c-1d07-4913-9668-4cce32ae027a)

#### Now the testing for injection can begin.

### 3.3.1  Broad injection
Here we will be checking that no injection methods are possible for hackers to exploit.
To test this we will 

### 3.3.2 XSS injection
   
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