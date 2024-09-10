# OWASP testing Domits

Writer: Robin van Dijk 

Date: [10-9-2024] 

Version:[0.2] 



#### Table of contents	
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


https://www.domits.com/ 

# 2. OWASP 
 
![image](https://github.com/user-attachments/assets/4d4da812-ee78-483d-82ea-858f548bec3b)

[text]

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

To Check for Authorization regarding Broken access Control

### 3.2 Cryptographic failure
    
# 4. Results

# 5. Conclusion

# 6. Sources

OWASP Top Ten | OWASP Foundation. (2021, September). https://owasp.org/www-project-top-ten/ 

What is Broken Access Control. (2024, January 2). Sucuri. https://sucuri.net/guides/what-is-broken-access-control/