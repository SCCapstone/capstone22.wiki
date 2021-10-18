**1. List all the languages/frameworks/libraries/services/APIs you plan to use.**

* This will be a native Android app written in java, using the android.graphics library, using firebase real-time database for cloud data, and firebase authentication for user accounts.

**2. What package/build manager will you use?**

* Android Studio APK

**3. List what each person will work on.**

* The link listed below will direct you to a scrum master where classes are assigned to each individual. 
* https://trello.com/invite/b/Qr5arcIR/c4ff5011d67ae774488b05eee190f7b2/carolina-coffee

**4. Release: How will you create and deliver a binary to testers? The testers include us (the teachers of this class, when we grade your app). You must deliver a simple to install app: double-click to install.**

* We will build the APK and publish on Github - the testers can install the app from github.

**5. Are you using Virtual Machines (vmware, vbox, etc) or Containers (docker) for development? If so, explain.**

* Android Virtual Device - built in emulator from Android Studio

**6. How will your app maintain state? in memory? or database? or both? Note this in your Model Classes.**

* Firebase

**7. If you are using a db-backend (say firebase) then include the Database schema: set of tables/documents with list of attributes and their types.**

**List of common queries you expect will be needed. Do any of then need to join tables?**
* Queries we will be using is to authenticate user account, reward points and update reward points, and payment methods.

* User database: int userID, String username, String password, ArrayList<Order> historyOrders, int rewardPoints, ArrayList<Payments> payments

* Store database: int storeID, String storeName, String location, String phoneNumber, ArrayList<String> supplyShortages

--------------------------------------------------------------


**MODEL SECTION**

![CSCE 492](https://user-images.githubusercontent.com/59952634/137657970-c2131ff5-b53f-4364-8477-283e271d4d44.png)


--------------------------------------------------------------

**VIEWS SECTION**



**Header View**

<img height="400" alt="Screen Shot 2021-10-17 at 5 58 11 PM" src="https://user-images.githubusercontent.com/55643633/137646816-480717d9-5dae-4ca4-b531-67399be3af96.png">

* Description: The header view will contain the image background with the written text "Carolina Coffee" and "make your morning your own".

This view requires:

* N/A
--------------------------------------------------------------

**Login View:**

<img height="400" alt="Screen Shot 2021-10-17 at 5 58 11 PM" src="https://user-images.githubusercontent.com/55643633/137646816-480717d9-5dae-4ca4-b531-67399be3af96.png">

* Description: The login view will contain a username and password text box to collect the users unique data and a login button to login in the application. 

This view requires:

* TEXT: Password
* TEXT: Username
* BUTTON: Login 

--------------------------------------------------------------

**Sign Up View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 24 PM" src="https://user-images.githubusercontent.com/55643633/137646818-25ad6778-a874-454f-b169-b5f560956667.png">

* Description: The sign up view will contain fields: first name, last name, email, and password. This fields will be used to collect user data, and has two buttons "I accept Terms of Use" and "Create Account".

This view requires:

* TEXT: First name
* TEXT: Last name
* TEXT: Email
* TEXT: Password
* BUTTON: I accept the Terms of Use
* BUTTON: Create Account

--------------------------------------------------------------

**Welcome Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 34 PM" src="https://user-images.githubusercontent.com/55643633/137646819-517540ce-dd4c-4ebf-b88f-df4dab590adb.png">

* Description: The welcome header view contains the image text "Welcome to the Carolina Club!"

This view requires:

* N/A

--------------------------------------------------------------
**Welcome View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 34 PM" src="https://user-images.githubusercontent.com/55643633/137646819-517540ce-dd4c-4ebf-b88f-df4dab590adb.png">

* Description: The welcome view contains two buttons: Inbox and Saved 

This view requires:

* BUTTON: Inbox
* BUTTON: Saved

--------------------------------------------------------------
**Rewards Points View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 34 PM" src="https://user-images.githubusercontent.com/55643633/137646819-517540ce-dd4c-4ebf-b88f-df4dab590adb.png">

* Description: The rewards points view contains a button represented as a meter of accumulated points earned to receive free items.

This view requires:

* BUTTON: Coffee points meter

--------------------------------------------------------------
**Promotions View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 34 PM" src="https://user-images.githubusercontent.com/55643633/137646819-517540ce-dd4c-4ebf-b88f-df4dab590adb.png">

* Description: The promotions view will contain a image of a promotional item, its description and a button to view the promotions details. 

This view requires:

* BUTTON: Details 

--------------------------------------------------------------
**Home Footer**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 58 34 PM" src="https://user-images.githubusercontent.com/55643633/137646819-517540ce-dd4c-4ebf-b88f-df4dab590adb.png">

* Description: The home footer view will contain four base buttons listed: home(takes user to welcome screen), pay(takes user to wallet), order(takes user to menu), account(takes user to profile). 

This view requires:

* BUTTON: home
* BUTTON: pay
* BUTTON: order
* BUTTON: account

--------------------------------------------------------------
**Inbox Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 04 PM" src="https://user-images.githubusercontent.com/55643633/137646820-26c9a2d9-006c-4abc-a8c0-d52b7214ec58.png">

Description: The inbox header view will contain the image text background with the written text "Inbox" and "We'll keep you up to date".

This view requires:

* N/A

--------------------------------------------------------------

**Inbox View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 04 PM" src="https://user-images.githubusercontent.com/55643633/137646820-26c9a2d9-006c-4abc-a8c0-d52b7214ec58.png">

Description: The inbox view will contain user electronic mail and a details button to review the details of the mail received. 

This view requires:

* BUTTON: Details

--------------------------------------------------------------

**Account Footer View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 04 PM" src="https://user-images.githubusercontent.com/55643633/137646820-26c9a2d9-006c-4abc-a8c0-d52b7214ec58.png">

* Description: The account footer view will contain four base buttons listed: home(takes user to welcome screen), pay(takes user to wallet), order(takes user to menu), account(takes user to profile). 

This view requires:

* BUTTON: home
* BUTTON: pay
* BUTTON: order
* BUTTON: account

--------------------------------------------------------------

**Wallet Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 16 PM" src="https://user-images.githubusercontent.com/55643633/137646821-4066302f-17b8-442f-88d5-f7a20e1347e7.png">

Description: The wallet header view will contain the text image "Wallet" and "Scan & Pay".

This view requires:

* N/A

--------------------------------------------------------------

**Wallet View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 16 PM" src="https://user-images.githubusercontent.com/55643633/137646821-4066302f-17b8-442f-88d5-f7a20e1347e7.png">

Description: The wallet view will contain a QR code to be scanned that will be linked to the wallet. 

This view requires:

* N/A

--------------------------------------------------------------

**Pay Footer View**

* Description: The pay footer view will contain four base buttons listed: home(takes user to welcome screen), pay(takes user to wallet), order(takes user to menu), account(takes user to profile). 

This view requires:

* BUTTON: home
* BUTTON: pay
* BUTTON: order
* BUTTON: account

--------------------------------------------------------------

**Menu Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 31 PM" src="https://user-images.githubusercontent.com/55643633/137646822-8b512d13-d400-4000-8c4b-e1936693f174.png">


Description: The menu header view will contain a image text "Menu" and "Customize your drink".

This view requires:

* N/A

--------------------------------------------------------------

**Menu Navigator View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 31 PM" src="https://user-images.githubusercontent.com/55643633/137646822-8b512d13-d400-4000-8c4b-e1936693f174.png">


Description: The menu navigator view will contain four buttons: Menu(takes user to menu), Featured(takes user to promotions), previous(takes user to previous page), and favorites(takes user to order history). 

This view requires:

* BUTTON: Menu
* BUTTON: Featured
* BUTTON: Previous
* BUTTON: Favorites 

--------------------------------------------------------------

**Menu View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 31 PM" src="https://user-images.githubusercontent.com/55643633/137646822-8b512d13-d400-4000-8c4b-e1936693f174.png">


Description: The menu view will contain current items that user may select from to begin their order and a nutrition button to direct the user to the nutrition page. 

This view requires:

* SCROLL VIEW: Listed items act as independent buttons. 
* BUTTON: Nutrition

--------------------------------------------------------------

**Order Footer View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 31 PM" src="https://user-images.githubusercontent.com/55643633/137646822-8b512d13-d400-4000-8c4b-e1936693f174.png">

* Description: The order footer view will contain four base buttons listed: home(takes user to welcome screen), pay(takes user to wallet), order(takes user to menu), account(takes user to profile). 

This view requires:

* BUTTON: home
* BUTTON: pay
* BUTTON: order
* BUTTON: account

--------------------------------------------------------------

**Customize Your Drink View**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 44 PM" src="https://user-images.githubusercontent.com/55643633/137646823-fa4981e0-eaf2-4282-80f2-a1348327abe4.png">

* Description: The customize your drink view will contain 12 buttons listed: Select temperature(User selects "cold" or "hot"), select type(User selects "decaf" or "caffeinated"), select size(User selects "short" or "tall" or "grande"), additional options(user selects "cream" or "sugar" or "add ins"), continue(takes user to checkout), nutrition(takes user to nutrition page).  

This view requires:
* BUTTON: Cold
* BUTTON: Hot
* BUTTON: Decaf
* BUTTON: Caffeinated
* BUTTON: Short
* BUTTON: Tall
* BUTTON: Grande
* SCROLL DOWN: option selected (Default: cream), options actually available(2% milk, whole milk, non fat milk, almond milk, oat milk, soy milk, and coconut milk).
* SCROLL DOWN: option selected (sugar), options actually available(classic syrup, caramel syrup, vanilla syrup, cinnamon dolce syrup, raspberry syrup, pumpkin spice syrup, mocha sauce, white mocha sauce, chi concentrate, sweet n low, equal, Splenda, and stevia).
* SCROLL DOWN: option selected (Default: Add-ins), options actually available(whipped cream, caramel crunch topping, cookie crumble topping, cinnamon dolce, nutmeg, caramel drizzle, mocha drizzle, and white mocha drizzle).
* BUTTON: Continue 
* BUTTON: Nutrition  

Note: Cream and Add-ins is a default set equal to no options selected.

--------------------------------------------------------------
--------------------------------------------------------------

**Nutrition**

<img  height="400" alt="Screen Shot 2021-10-17 at 5 59 54 PM" src="https://user-images.githubusercontent.com/55643633/137646824-d24f399c-173a-41e9-bb0b-c89d37bdf87c.png">

Description: The nutrition page will contain one button listed: Back(takes user back to previous page).

This view requires:

* BUTTON: Back
--------------------------------------------------------------

**Payment Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 04 PM" src="https://user-images.githubusercontent.com/55643633/137646825-3f5527c3-06c3-4226-bd94-65034ce6d1a9.png">

Description: The Payment header view will the image text background with the written text "Payment" and "Select your form of payment".

This view requires:
* N/A

--------------------------------------------------------------

**Payment View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 04 PM" src="https://user-images.githubusercontent.com/55643633/137646825-3f5527c3-06c3-4226-bd94-65034ce6d1a9.png">

Description: The Payment View page will contain three buttons listed: Add(takes user to payment plans page), Add(takes user to menu), continue(takes user to checkout page).

This view requires:
* BUTTON: Add
* BUTTON: Add
* BUTTON: Continue

--------------------------------------------------------------

**Checkout Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 14 PM" src="https://user-images.githubusercontent.com/55643633/137646827-e296e48a-ba68-48c7-a155-055fc940f942.png">

* Description: The checkout header view will have image text background with the written text “Checkout” and “Review your Order”.

This view requires:
* N/A

--------------------------------------------------------------

**Checkout View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 14 PM" src="https://user-images.githubusercontent.com/55643633/137646827-e296e48a-ba68-48c7-a155-055fc940f942.png">

* Description: The checkout view page will contain one button listed: Place Order(takes user to home page).

This view requires:
* BUTTON: Place Order

--------------------------------------------------------------

**Saved Orders Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 22 PM" src="https://user-images.githubusercontent.com/55643633/137646828-aecdcf48-8763-48a4-aa62-dcedd857132f.png">

* Description: The Saved Orders Header View will have image text background with written text “Saved Orders” and “Order your favorites again!”.

This view requires:
* N/A

--------------------------------------------------------------

**Saved Orders View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 22 PM" src="https://user-images.githubusercontent.com/55643633/137646828-aecdcf48-8763-48a4-aa62-dcedd857132f.png">

* Description: The Saved Orders View page will contain one button listed: Details(takes user to details page).

This view requires:
* BUTTON: Details

--------------------------------------------------------------

**Settings Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 38 PM" src="https://user-images.githubusercontent.com/55643633/137646829-fae7001b-9b82-4c2b-b577-a9076f2d0589.png">

* Description: The Settings Header View will have image text background with written text “Settings” and “Change your app settings”.

This view requires:
* N/A

--------------------------------------------------------------

**Settings View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 38 PM" src="https://user-images.githubusercontent.com/55643633/137646829-fae7001b-9b82-4c2b-b577-a9076f2d0589.png">

* Description: The Setting View page contains four buttons listed: Location Services(enable or disable button), Biometrics(enable or disable button), Notification Settings(takes user notifications page), About App(takes user to about app page).

This view requires:
* BUTTON: Location Services
* BUTTON:  Biometrics
* BUTTON: Notifications Settings
* BUTTON: About App

--------------------------------------------------------------

**Account Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 52 PM" src="https://user-images.githubusercontent.com/55643633/137646830-e9753de0-b1f3-4dc3-a811-65d2ff41b379.png">

* Description: The Account Header View will have image text background with written text “Account” and “Your account details and more”.

This view requires:
* N/A

--------------------------------------------------------------

**Profile Information View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 52 PM" src="https://user-images.githubusercontent.com/55643633/137646830-e9753de0-b1f3-4dc3-a811-65d2ff41b379.png">

* Description: The Profile Information View will contain written text “Hi Emma Church!” and “EmmaChurch@gmail.com”.

This view requires:
* N/A

--------------------------------------------------------------

**History View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 52 PM" src="https://user-images.githubusercontent.com/55643633/137646830-e9753de0-b1f3-4dc3-a811-65d2ff41b379.png">

* Description: The History View portion contains image text “History” and “Track your order history and receipts” and it also contains one button listed: History(takes user to previous order page).

This view requires:
* BUTTON: History

--------------------------------------------------------------

**Payment Plans View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 52 PM" src="https://user-images.githubusercontent.com/55643633/137646830-e9753de0-b1f3-4dc3-a811-65d2ff41b379.png">

* Description: The Payment Plans View contains image text “Payment Plans” and “Add/Remove a payment method” and it also contains one button listed: Payment Plans(takes user to payment plans page).

This view requires:
* BUTTON: Payment Plans

--------------------------------------------------------------

**Account View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 00 52 PM" src="https://user-images.githubusercontent.com/55643633/137646830-e9753de0-b1f3-4dc3-a811-65d2ff41b379.png">

* Description: The Account View contains four buttons listed: Profile(takes user to profile page), Change Password(takes user to change password page), Customer Support(takes user to costumer support page), Settings(takes user to Settings page).

This view requires:
* BUTTON: Profile
* BUTTON: Change Password
* BUTTON: Customer Support
* BUTTON: Settings

--------------------------------------------------------------

**Purchase History Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 03 PM" src="https://user-images.githubusercontent.com/55643633/137646831-a4998099-10f8-41f4-b3ef-f803db6fa7b8.png">

* Description: The purchase history header view will contain written text "Purchase History" and "See your Past Orders".

This view requires:
* N/A

--------------------------------------------------------------

**Purchase History View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 03 PM" src="https://user-images.githubusercontent.com/55643633/137646831-a4998099-10f8-41f4-b3ef-f803db6fa7b8.png">

* Description: The purchase history view will contain custom listed buttons: (Recent Drink Purchased) with a picture of the item. For exmaple, there will be a button listed Water(Click on drink to have it added to the cart). Followed by the 3 most recently orders items/drinks will be a button listed Details(see a larger search history of past orders)

This view requires:
* BUTTON: (Recent Drink 1)
* BUTTON: (Recent Drink 2)
* BUTTON: (Recent Drink 3)
* BUTTON: Details

--------------------------------------------------------------
**Payment Plans Header View**

<img height="400" alt="Screen Shot 2021-10-17 at 7 56 10 PM" src="https://user-images.githubusercontent.com/55643633/137649635-47f3cbcd-ffe9-4d45-bd98-3076861070fd.png">

* Description: The payment plans header view will contain written text "Payment Plans" and "Change your methods of payment".

This view requires:
* N/A

--------------------------------------------------------------

**Wallet Pay Plans View**

<img height="400" alt="Screen Shot 2021-10-17 at 7 56 10 PM" src="https://user-images.githubusercontent.com/55643633/137649635-47f3cbcd-ffe9-4d45-bd98-3076861070fd.png">

* Description: The wallet pay plans view will contain 3 buttons listed: Add PayPal(lets the user add their PayPal account), Add a new card(lets user add a new debit/credit card), and Purchase Gift card(allows user to purchase a gift card). There will also be written text "Information" and "click on a payment plan to learn more about it", Followed by a listed button: Contact(allows user to contact store for assistance).

This view requires:
* BUTTON: Add PayPal
* BUTTON: Add a new card
* BUTTON: Purchase Gift Card
* BUTTON: Contact

--------------------------------------------------------------

**Profile Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 22 PM" src="https://user-images.githubusercontent.com/55643633/137646833-ab43d8ba-f78e-4173-a3e7-9cee08043b18.png">

* Description: The profile header view will contain written text "Profile" and "Your personal information".

This view requires:
* N/A

--------------------------------------------------------------

**Profile View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 22 PM" src="https://user-images.githubusercontent.com/55643633/137646833-ab43d8ba-f78e-4173-a3e7-9cee08043b18.png">

* Description: The profile view will contain a written text "Personal" and also fields of data previously collected from the user when they signed up for the account listed: Email, First Name, Last Name, Phone Number, and Birthday. There will also be a button listed: Edit(allows the user to edit their current information on their profile.

This view requires:
* BUTTON: Edit

--------------------------------------------------------------

**Change Password Header View**

<img height="400" alt="Screen Shot 2021-10-17 at 6 01 31 PM" src="https://user-images.githubusercontent.com/55643633/137646834-b632c389-1900-4107-8e52-50b55ec75f6b.png">

* Description: The change password header view will contain written text "Change Password" and "Keep your account safe".

This view requires:
* N/A

--------------------------------------------------------------

**Change Password View**

<img height="400" alt="Screen Shot 2021-10-17 at 6 01 31 PM" src="https://user-images.githubusercontent.com/55643633/137646834-b632c389-1900-4107-8e52-50b55ec75f6b.png">

* Description: The change password view will contain written text " New Password" and "Current password", followed fields, Current Password, New Password, Confirm Password. These fields will be used to collect user data and will have a button "Confirm Changes".

This view requires:
* TEXT: Current Password
* TEXT: New Password
* TEXT: Confirm Password
* BUTTON: Confirm Changes

--------------------------------------------------------------

**Support Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 43 PM" src="https://user-images.githubusercontent.com/55643633/137646835-de831304-a823-4765-916d-6c7d900e3082.png">

* Description: The support header view will contain written text "Support" and "Contact us!".

This view requires:
* N/A

--------------------------------------------------------------

**Support View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 43 PM" src="https://user-images.githubusercontent.com/55643633/137646835-de831304-a823-4765-916d-6c7d900e3082.png">

* Description: The support view will contain written text "Need help?" and will have listed buttons: FAQs(take users to github repository FAQs's), Rate Us(takes the user github repsitory to rate the app), and Contact us(a page to the inbox).

This view requires:
* BUTTON: FAQs
* BUTTON Rate Us
* BUTTON: Contact Us

--------------------------------------------------------------

**Promotions Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 50 PM" src="https://user-images.githubusercontent.com/55643633/137646837-f322a40b-eaf3-428d-940b-dea54aa75f98.png">

* Description: The promotions header view will display written text " Promotions" and "our current offers".

This view requires:
* N/A

--------------------------------------------------------------

**Promotions View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 01 50 PM" src="https://user-images.githubusercontent.com/55643633/137646837-f322a40b-eaf3-428d-940b-dea54aa75f98.png">

* Description: The promotions view will display written text " you do not have any new offers at this time. Check back with us soon for more updates!" or "You have a new offer of: (insert promotional offer here) ". it will also have a button listed: Details (which will show the user details of the promotion).

This view requires:
* BUTTON: Details

--------------------------------------------------------------

**Rewards Header View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 02 01 PM" src="https://user-images.githubusercontent.com/55643633/137646838-4dd6ea9f-c1a1-4117-9e2b-f0db33c5e043.png">

* Description: The rewards header view will display a written text "Rewards" and "Earn points for free items".

This view requires:
* N/A

--------------------------------------------------------------

**Rewards Points View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 02 01 PM" src="https://user-images.githubusercontent.com/55643633/137646838-4dd6ea9f-c1a1-4117-9e2b-f0db33c5e043.png">

* Description: The rewards points view will contain a display bar that has written text "(insert points here) Points collected!", followed by the display bar that shows the users progress of points collected. Followed by written text "You have enough points to redeem" or "you are (insert points here) away from your next redemption".

This view requires:

* N/A

--------------------------------------------------------------

**Rewards View**

<img  height="400" alt="Screen Shot 2021-10-17 at 6 02 01 PM" src="https://user-images.githubusercontent.com/55643633/137646838-4dd6ea9f-c1a1-4117-9e2b-f0db33c5e043.png">

* Description: The rewards view will contain a button listed: Details(which will take the user to a screen to display and explain their acquired reward).

This view requires:
* BUTTON: Details

--------------------------------------------------------------








