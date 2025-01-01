To access the Admin Panel, you must be logged into a user account which holds the role of 'Administrator'. If this is the case, your User Dashboard should look like the screenshot below:

![image](https://github.com/user-attachments/assets/21f6348c-1bc6-47f8-9fb0-ea6ef95ec8fd)

Begin by clicking on the 'Admin Panel' button. That will redirect you to this screen:

![image](https://github.com/user-attachments/assets/eb4263c4-14fe-4d42-abac-7ed036832bfd)

On the Admin Panel, you have three options: 'Manage Users', 'Manage Incidents' and 'Dashboard'. Dashboard will return you to your User Dashboard. Let's explore the 'Manage Users' and 'Manage Incidents' functions, and what an Administrator can do.

# User Management

After clicking on 'Manage Users' from within the Admin Panel, you will be greeted with this screen:

![image](https://github.com/user-attachments/assets/ee1e8aa0-cbb6-4c33-bdd3-ef156ab6665f)

Here at a glance you can see information about each user: Their User ID, their Username, First/Last Name, E-mail Address, Role and Manager. You will also have several options as an Administrator: 'Edit', and 'Delete' for each user. Finally at the bottom of the screen you will have an option to 'Add User', which we will now explore.

## Adding a User

Clicking on 'Add User' will show you this screen:

![image](https://github.com/user-attachments/assets/6c85fa17-1b01-4b2a-9e4a-a03dcd8d7c1e)

Here you can enter the information required for the new user:

**First Name** - The first name of the user. This will be displayed in the application.

**Last Name** - The last name of the user. This will be displayed in the application.

**Email** - The email address of the user. Please enter a valid and accessible email address as this will be used for notifications and account recovery.

**Password** - This will be a temporary password as the new user will be asked to change their password upon first login.

**Role** - Manager is the highest role which can be granted. The 'Administrator' role is reserved, and not available to be assigned from within the application.

**Manager** - This is a simple text field currently, allowing for queries to be run.

![image](https://github.com/user-attachments/assets/e06a98a3-71b5-44a9-95ad-0f88f941ccd5)


Once you have entered the necessary information (see Joe Bloggs above), click on 'Add User'. You should then see a screen like the below with a message stating "User added successfully" and the new user visible in the table.

![image](https://github.com/user-attachments/assets/ef98bcea-78ef-4d0d-b133-06456bf4749d)


**Note:** The User ID and Username field are populated automatically by the application. The User ID will be the next available number in sequence, whereas the Username will consist of the first 2 characters of the first name + the full last name. 


## Editing a User

Lets now examine Editing a user, by clicking on the 'Edit' button beside their name. Once you have done so, you will be presented with this screen:

![image](https://github.com/user-attachments/assets/acdaa34c-6c50-4449-b2b0-cf2cc278bf83)

There is a lot that can be done here, so let's break it down.

The first section as seen below, allows you to edit fields such as First Name, Last Name, Email and Manager. Whilst shown, it does not allow you to edit the Username (this is a locked field).

![image](https://github.com/user-attachments/assets/7a8f989d-9adc-495d-a4fe-413fc7829167)

The second section allows you to set the permissions for the user. The fields of 'Is_Admin', 'Is_Manager', 'Is_Responder' and 'MFA_Required' are visible here, but not editable. These are populated based on the users role. In this section you can set both the User's Role (Manager, Responder or Reporter) and a true/false value for 'Security Questions Set' and 'MFA Setup Completed'. These last two options are so that Administrators can allow a user to reset their Security Questions or Multi-Factor Authentication.

![image](https://github.com/user-attachments/assets/8a9e04d1-f5f1-49c7-a38c-5d0214f4a169)


The third and final function within this Edit User page is the ability to reset a user's password. This can be done if a user has forgotten their password and is unable to reset it using the Forgot Password feature. By clicking this button and once authenticated, the application will send the user an e-mail containing a new temporary password, and will force them to change it once they login with it.

As briefly mentioned, in order for this function to proceed, the administrator will be required to re-authenticate within the application through a secondary MFA one-time password, as seen in the screenshot below. This ensures that a user's password cannot be mistakenly reset.

![image](https://github.com/user-attachments/assets/94caaab4-20b6-476c-aed6-fdbbc2d40552)

Once you have completed making changes on the user, you should click on 'Update User' to save these changes. If successful, you should see the following screen:

![image](https://github.com/user-attachments/assets/8deb17af-9780-4e89-98f5-2e46450b94bb)


## Deleting a User

Deleting a user is a straightforward process. An Administrator simply clicks on the 'delete' button as shown below:

![image](https://github.com/user-attachments/assets/1fd1d10b-b85d-46b2-843e-ec861e47e5a9)

Once they have clicked on 'Delete' they will be presented with this screen:

![image](https://github.com/user-attachments/assets/66b0df50-341a-4da3-99f8-41e5a9ec0797)

At which point they will need to enter a OTP from their authenticator app to confirm the deletion. This is to ensure users cannot be deleted mistakenly.

Once deletion has been successful, they will see a message on the Manage Users screen stating 'User deleted successfully' as seen below.

![image](https://github.com/user-attachments/assets/fd5c2825-cb03-4908-af8a-67cad5d091cf)


# Incident Management

After clicking on 'Manage Incidents' from within the Admin Panel, you will be greeted with this screen:

![image](https://github.com/user-attachments/assets/9b147bb6-0413-4fbb-97a7-65974d6ff0a5)

Here at a glance you can see information about each incident: The Incident ID, Incident Title, Description, Category, Severity, Status, Assigned To, Created Timestamp and Updated Timestamp. You will also see several options which can differ depending on your User Role. The below graphic gives an idea of what options you should expect to see based on your User Role.

![image](https://github.com/user-attachments/assets/46df1682-1292-4423-933b-a0b75021a1f4)


## Modifying an Incident

## Deleting an Incident