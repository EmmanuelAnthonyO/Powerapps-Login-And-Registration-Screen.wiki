## Welcome to the Powerapps-Login-And-Registration-Screen wiki!

![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*ri_IQr_oyxf2s7wx8enzGg.png)

# Features include

1. **Password validation:**
Ensuring that passwords include uppercase, lowercase, numbers, and symbols.

2. **Unique username and email address:**
Making sure that each user has a distinct username and email.

3. **Gmail account requirement:**
Allowing only Gmail accounts for registration.

4. **Email confirmation code:**
Sending a code for email confirmation that expires after 5 minutes.

5. **Password recovery:**
Enabling users to recover their accounts if they forget their passwords.


# When should a power app have a login screen?
A Powerapp login screen allows users to enter unique identifier information, usually a username and password before they can access an application. If that username and password validations are correct, then the app will open otherwise it will give a notification error. However, knowing that an Office 365 authentication is required to access the Power Apps portal, it's therefore important to understand why an additional login or registration screen might be useful.

Rejoice Stores is a shopping mall that plans to employ 15 sales personnel who would run different shifts to attend to customers. The management of Rejoice Stores has also decided to build their Purchase Order Application using power apps due to its several benefits. Unfortunately, the need to track activities on the purchase order app would mean that all 15 sales representatives would be provided with individual Office365 user accounts, excluding user accounts for other intended members of staff but this would lead to an increase in overhead cost. However, in a bid to reduce costs, there is an idea to provide all 15 sales representatives with a single Office 365 user account that they can use to access the purchase order and other necessary applications.

In meeting the requirement of Rejoice Stores, there is a need to ensure that the purchase order and every one of their applications must still be able to track every user and essential activity.

New users are required to register or sign up on the app by providing the required information. If this information passes the validation tests, the app navigates to another screen where users are required to confirm their registration using a code sent to their email address. This is to ensure that every user has a valid email for authentication and other activities.