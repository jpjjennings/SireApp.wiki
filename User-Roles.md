# User Roles

SIRE has 4x types of User Role.

**Reporter** - This is the basic role for a user account. It provides permissions to view the Incident List, and will attach a username to any reported incidents from this user. An example of users requiring this role would be the likes of C-Suite executives, who do not require manager permissions, but require visibility.

**Responder** - This is the general responder role. With this role a user can assign themselves to an incident, add work notes etc. Most of the userbase will hold this user role.

**Manager** - This is the general management role. It will allow the user to make edits to incidents, to view analytics and to make basic edits to user accounts.

**Administrator** - This is the overall system administrator role. It is reserved to only be held by the 'sysadmin' account. It provides superuser permissions allowing for account creation/removal, and full incident management.

## First Login and Setup

### Administrator, Manager and Responder

When a user who holds the role of 'Administrator', 'Manager' or 'Responder' first logs in, they will be prompted to firstly set their security questions and answers, after which they will also be taken through Multi-Factor Authentication setup. Instructions on how to complete these steps are shown below.

#### Security Questions Setup

Upon logging in for the first time with your provided username and password, you will be prompted to set 3x Security Questions and Answers for the purposes of Account Recovery, as shown in the screen below.

![image](https://github.com/user-attachments/assets/60a72546-5d64-4a19-a793-27eb5b199397)

Examples of Security Questions on offer are:

_What is your mother’s maiden name?_

_What was the name of your first pet?_

_What was your childhood nickname?_

_What is your dream travel destination?_


Once you have chosen your questions and input your answer, you should click on 'Save Changes'. If successful, you should see the following screen:

![sec_q_setup_qr](https://github.com/user-attachments/assets/bcad4851-edd3-4eac-9553-f1a714247b1c)


**Note that the above screenshot says: 'Security Questions set up successfully!'**


#### Multi Factor Authentication

The next step in the first time login process is to setup your MFA One Time Password. This is a requirement of any user who holds one of the following roles: Responder, Manager or Administrator. This is because these roles hold elevated permission levels and in order to protect the data held within the application, they require an additional layer of security.

Immediately following your setup of the Security Questions, you will be redirected to the Setup MFA screen. This screen (as shown below) will contain a QR code, which you can scan using an Authenticator App on your mobile phone or tablet. This will register the SIRE application into your authenticator app, and will begin to generate six-digit One Time Password codes, for use with SIRE.

If you do not have an authenticator app, or are unsure on how to set one up, I recommend following [this guide] (https://support.google.com/accounts/answer/1066447?hl=en&co=GENIE.Platform%3DAndroid) which will help you set up Google Authenticator. 

Once you've been able to scan the QR code into your authenticator app, it should have begun generating 6-digit One Time Passcodes. You should now enter the current code into the SIRE app, and click 'Complete MFA Setup'.

![new_qr](https://github.com/user-attachments/assets/0fa68e40-b8eb-4c26-bc14-05327231182e)

If done successfully, you should now be logged in, and on the User Dashboard:

![image](https://github.com/user-attachments/assets/31e25d8d-ef93-450d-8f13-6784a7cd62cd)



### Reporter

***

#### Security Questions Setup

Upon logging in for the first time with your provided username and password, you will be prompted to set 3x Security Questions and Answers for the purposes of Account Recovery, as shown in the screen below.

![image](https://github.com/user-attachments/assets/60a72546-5d64-4a19-a793-27eb5b199397)

Examples of Security Questions on offer are:

_What is your mother’s maiden name?_

_What was the name of your first pet?_

_What was your childhood nickname?_

_What is your dream travel destination?_


Once you have chosen your questions and input your answer, you should click on 'Save Changes'. If successful, you should see the following screen:

![image](https://github.com/user-attachments/assets/31e25d8d-ef93-450d-8f13-6784a7cd62cd)

**Note that the above screenshot says: _'MFA set up completed successfully!'_ however if you are a Reporter, you will not see this message.**
