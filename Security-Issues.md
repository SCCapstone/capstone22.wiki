**Identify sensitive information kept by your software. Explain how you plan to protect it.**

- User data collected:

1. First 
2. Last name 
3. Date of birth
4. Email
5. Phone number
6. Biometrics 
7. Credit and/or debit cards
8. Messages 
9. Order transaction history 
10. Login Password Credentials 
11. Geolocation

**Identify possible attack vectors, that is, ways malicious users could try to use your software to escalate their privileges. This includes root access to your server, access to other user's sensitive information (say via XSS attacks), root access to your database, etc. Explain protection plan.**

Possible attack vectors
* Compromised Credentials
* Missing or Poor Encryption
* Phishing
* XSS Attacks
* Man-in-the-middle Attacks

Our protection plan's key items will be a successful encryption system that keeps user information safe from the moment it was entered into our application's database. In the case of compromised credentials, users will be able to change their account information by contacting support. Common usernames and passwords will also not be allowed during the sign-in portion in the application, and the user must make a password of suitable strength. Their payment information should be unable to be accessed directly for use outside the app because of the encryption. To avoid phishing, all important emails and messages will be sent using the Inbox page on the application that can only be sent messages from administrators. 