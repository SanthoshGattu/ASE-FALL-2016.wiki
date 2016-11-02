ASE Assignment 10

Task-1
Deployed the application in AWS
URL: http://aseassignment10.jydx3rp3m6.us-west-2.elasticbeanstalk.com/ 

Below are the screenshots of deployement
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/Quick%20start.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/Create%20app1.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/create%20app2.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/create%20environment.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/environment%20created.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/update%20and%20deploy.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/deploy%20grey.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/deploy%20green.png)

![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/elastic%20beanstalk.png)

After the deployment is done, if we click on the link http://aseassignment10.jydx3rp3m6.us-west-2.elasticbeanstalk.com/ the application will be launched.
Below is the home page of the application, it is a mashup application with two private REST services. By using this application, the user can find the area and perimeter of the square easily!
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/Home%20page.png)

After giving the side value, upon clicking the 'Find Area' button, the area of the square will be displayed.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/home%20page%20output1.png)

After giving the side value, upon clicking the 'Find perimeter' button, the perimeter of the square will be displayed.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/AWS/home%20page%20output2.png)

Task-2

Creating REST services for CRUD operation in Mongo DB

Login Screen of our application
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/login%20page.png)

A user can create a new account by clicking the register button
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/registtration%20page.png)

When the user enters invalid email/telephone number, it throws an error.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/registtration%20page%20error.png)

After giving all the valid details, the user is successfully registered
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/registration%20page%20success.png)

All the details are stored into our Mongo database
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/mongo%20user%20creation.png)

Now the user is redirected back to the login page.Errors are thrown when the user does not input anything in the username/password filed and tries to login.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/login%20error%20page1.png)

Error is also thrown when the username and password do not match
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/login%20error%20page2.png)

After successful login, we get a login success message and the window redirects to the
homepage of our application
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/login%20success.png)

Home page of our application
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/home%20page.png)

Below is the Mashup ‘ZipCode Teller’ application of Zipcode with text to speech combination. Web page has a text field to enter the location for which Zipcode is to be founded and two buttons, one to display the zipcode and another button to read the result zipcode. For this mashup I have used google map API for getting the zipcode based on given location and IBM Watson services API for text to speech conversion. 
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/home%20page.png)

We need to enter our desired location for which we want to find the zipcode in the text field and by clicking on ‘Get my zipcode’ button the application will display the respective location’s zipcode
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/home%20page%20output1.png)

After getting the desired location’s zipcode, if clicked on Tell my Zipcode, application will read the zipcode text like in this example it will read as “Your location Zipcode is 64110’ 
https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/home%20page%20output2.png

The user can update the password by clicking “Update your password” in the login screen.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/login%20page.png)

Upon clicking the link a new window opens
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/update%20password%20page.png)

The user can enter the required details update the new password by clicking on the Reset
button.The Old password can be found as “ganesha92992” in the database as below
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/mongo%20user%20before%20update.png)

Upon hitting the 'Update' button
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/update%20password%20success.png)

Once the user hits the Reset button, the database gets updated with the new password
“aselab123” as below.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/mongo%20user%20password%20update.png)

The user can also delete the account by clicking the deactivate button
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/deactivate%20account%20page.png)

After providing the account details and clicking the deactivate button the user’s account is
deleted.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/deactivate%20account%20success.png)

Santhosh’s data has been deleted from the database and it immediately gets reflected as below. As we can see below only users Srinivas and Test are present in our collection.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab10/Documentation/REST%20MongoDB/mongo%20user%20deleted.png)