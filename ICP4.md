**Login Activity Code: This is the JAVA code that works back-end for login page** 
https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Source/TranslateApp/app/src/main/java/tutorial/cs5551/com/translateapp/LoginActivity.java

**Translate Activity code: This is the JAVA code for Translate Activity Page which contains the convert button and Logout button and drop down list** 
https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Source/TranslateApp/app/src/main/java/tutorial/cs5551/com/translateapp/TranslateActivity.java

**Login XML code: This is the XML code that displays the login page** 
https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Source/TranslateApp/app/src/main/res/layout/activity_login.xml

**Translate XML code: This is the XML code that displays the Translate Activity page which contains drop down box,convert button and logout button** 
https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Source/TranslateApp/app/src/main/res/layout/content_translate.xml

**Translate Activity Image: This is the image 1 of Translate Activity JAVA code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/Translateavtivity1.png)

**Translate Activity Image: This is the image2  of Translate Activity JAVA code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/Translateactivity2.png)

**Translate Activity Image: This is the image3  of Translate Activity JAVA code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/TranslateActivity3.png)

**This is the image 1 of Content Translate XML code that is the backend code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/contenttranslate.xml.png)

**This is the image 2 of Content Translate XML code that is the backend code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/contenttranslate.xml2.png)

**This is the image 1 of Content Login XML code that is the backend code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/content-login.xml1.png)

**This is the image 2 of Content Login XML code that is the backend code**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/content-login.xml2.png)

**This is the image of strings XML code that is the backend code which is is used to display the list of languages in the drop down list**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/strings.xml.png)

**This is the Output image which shows the Login Page**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/ICP4output1.png)

**This is the Output image which shows the Login Page with my Credentials**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/ICP4output2.png)

**This is the Output image which shows the Translate Activity Page**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/ICP4output3.png)

**This is the example of the Output image which shows the Translate Activity Page after converting the word from english to the language we choose**
![](https://github.com/Praneeththota30/cs5551_team12_icp/blob/e206f3c8bad7c7c20f24b604969d2c4d9024cf52/ICP4/Documentation/ICP4output4.png)

# Differentiate –Linear, Framed, Relative & Constrained layouts.
LinearLayout means you can align views one by one (vertically/ horizontally).
RelativeLayout means based on relation of views from its parents and other views.
ConstraintLayout is similar to a RelativeLayout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.
FrameLayout to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame

# Differentiate –implicit and explicit intent
 Implicit activity call
In intent filter you create action for you activity, so other app can call your activity via this action 
Explicit activity call
Explicit intents are used in the application itself wherein one activity can switch to other activty...Example Intent intent = new Intent(this,Target.class); this causes switching of activity from current context to the target activity. Explicit Intents can also be used to pass data to other activity using putExtra method and retrieved by target activity by getIntent().getExtras() methods

