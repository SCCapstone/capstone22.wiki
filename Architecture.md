**1. List all the languages/frameworks/libraries/services/APIs you plan to use.**

* This will be a native Android app written in java, using the android.graphics library, using firebase real-time database for cloud data, and firebase authentication for user accounts.

**2. What package/build manager will you use?**

* Android Studio APK

**3. Release: How will you create and deliver a binary to testers? The testers include us (the teachers of this class, when we grade your app). You must deliver a simple to install app: double-click to install.**

* We will build the APK and publish on Github - the testers can install the app from github.

**4. Are you using Virtual Machines (vmware, vbox, etc) or Containers (docker) for development? If so, explain.**

* Android Virtual Device - built in emulator from Android Studio

**5. How will your app maintain state? in memory? or database? or both? Note this in your Model Classes.**

* Firebase

**6. If you are using a db-backend (say firebase) then include the Database schema: set of tables/documents with list of attributes and their types.

* User database: int userID, String username, String password, ArrayList<Order> historyOrders, int rewardPoints, ArrayList<Payments> payments
* Store database: int storeID, String storeName, String location, String phoneNumber, ArrayList<String> supplyShortages




**MODEL SECTION**



**VIEWS SECTION**


**Login View:**

* Description: The login view will contain a username and password text box to collect the users unique data and a login button to login in the application. 

This view requires:

* TEXT: Password
* TEXT: Username
* BUTTON: Login 

--------------------------------------------------------------

**Sign Up View**

* Description: The sign up view will contain a first name, last name, email, and password text field. As well as a "accept terms" to accept legal terms button, and a "create account" creates account button.  

This view requires:

* TEXT: First name 
* TEXT: Last name
* TEXT: Email
* TEXT: Password
* BUTTON: Accept terms
* BUTTON: Create account




--------------------------------------------------------------

**Welcome View**



* Description: The welcome view is where it will contain two sub views which are awards and promotion views. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* WIDGET:
--------------------------------------------------------------

**Inbox View**

This view requires: The inbox view is where it will contain the electronic mail of the account holder.

* Description:
* BUTTON: //message a button?
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
--------------------------------------------------------------

**Wallet View**


* Description: The wallet view is where it will contain a QR code for the user to scan. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Menu View**



* Description: The menu view is where it will contain a list of items that the user may select from.***

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* SCROLL DOWN: //CHECK TO SEE IF WIDGET
--------------------------------------------------------------

**Customize Your Drink View**

* Description: The customize our drink view is where it will contain the drink modification options buttons: temperature(cold or hot), type(decaf or caffeinated), size(short, tall, and grande), and additional options drop down tabs will have the following: cream(milk, fat free milk, half & half, almond milk, and soy milk), sugar(Splenda, sugar, syrup, honey, and low), and add-ins(nutmeg, cinnamon, and pumpkin spice).

This view requires: 

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* DROP DOWN:
* DROP DOWN: 
* DROP DOWN: 
--------------------------------------------------------------


**Nutrition View**


* Description: The nutrition view is where it will contain the nutritional facts for the items selected. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
--------------------------------------------------------------

**Payment View:**



* Description: The payment view is where the user can select payment methods(card or rewards), add a payment method, review items selected, add more items if the order is not complete, and review the total after tax of the items selected. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON://REWARDS
* BUTTON://PAYMENT
--------------------------------------------------------------

**Checkout View:**


* Description: The checkout view is where the user can view following: items selected, subtotal, tax, total and place order button. 

This view requires: This

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Saved Orders View**

* Description:

This view requires:

* BUTTON://DRINKS
* BUTTON://DRINKS
* BUTTON://DRINKS
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------
**Settings View**

* Description: The saved orders view is where the user can review previous orders that where placed and a details button for selected favorites. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Account View**

* Description:

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Purchase History View**

* Description:

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Payment Plans View**


* Description: The payment plans view is where payment methods can be added(PayPal and card) as well as gift card purchases. 

********* review contact button


This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Profile View**


* Description: The profile view is where the user unique personal data is store and where it can be changed by hitting the edit button. 

This view requires:

* TEXT:
* TEXT:
* TEXT:
* TEXT:
* TEXT:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Change Password View**


* Description: The change password view is where the user can change there current password. 

This view requires:

* TEXT:
* TEXT:
* TEXT:
//WHY IS THERE NO BUTTON TO SAVE??????
--------------------------------------------------------------

**Support View**


* Description: The support view is where the following query buttons are listed: FAQ's, Rate Us, and Contact Us.

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:

--------------------------------------------------------------

**Promotions View**


* Description: The promotions view is where the promotional offers will be listed if any and a details button for specific details of that promotion. 

This view requires:

* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
--------------------------------------------------------------

**Rewards View**


* Description:

This view requires: The rewards view is where it will contain the points collected from previous purchases, item awarded and a details button for the awarded item. 

* WIDGET:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
* BUTTON:
--------------------------------------------------------------







