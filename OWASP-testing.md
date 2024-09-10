# OWASP testing Domits

Writer: Robin van Dijk Date: [10-9-2024] 
Version:[0.2] 
Table of contents

Table of contents	2
1. Introduction	2
2. OWASP	2
2.1 Broken Access Control	3
2.2 Vulnerability 2	3
2.3	Vulnerability 3	3
3. Testing	3
3.1 Broken Access Control	3
3.1.1 Parameter-based  (BAC)	3
3.1.2 Authorization (BAC)	5
4. Results	5
5. Conclusion	5
6. Sources	5


1. Introduction



 https://www.domits.com/ 
2. OWASP 
 
(OWASP, 2021)
[text]

2.1 Broken Access Control
The first vulnerability we will be testing is Broken Access Control.

 
(Sucuri, 2024)


2.2 Vulnerability 2
[text]
2.3	Vulnerability 3
[text]

    3. Testing

3.1 Broken Access Control
To test for vulnerabilities regarding Broken Access Control a few different kinds of testing will need to be performed to ensure the website is secure.


3.1.1 Parameter-based  (BAC) 
“Ensure that the application enforces its access control model by ensuring that any parameters available to an attacker would not afford additional service.” (OWASP, 2004)
Intercepting packages:
 



Looking for weak parameters that can be exploited like read and false:
 
After testing parameter-based (BAC) there where no dangerous parameters found assuring the security of this vulnerability.




3.1.2 Authorization (BAC)

To Check for Authorization regarding Broken access Control

3.2 Cryptographic failure
    4. Results

    5. Conclusion

    6. Sources

OWASP Top Ten | OWASP Foundation. (2021, Septembre). https://owasp.org/www-project-top-ten/ 
What is Broken Access Control. (2024, January 2). Sucuri. https://sucuri.net/guides/what-is-broken-access-control/