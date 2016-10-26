The main aim of this tutorial is to create a Private REST service that is Mashup of at least two public REST services and the private web service is used in Web Application.

APIs used : Google map API for getting the zipcode based on given location and IBM Watson services API for text to speech conversion.

Application is a mashup of 2 public REST services, it consists of a login page and home page. When user successfully logs in the home page will be displayed. By using this application user can find the location's zip code and also can hear the zip code multiple times.

Below is the login page
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab9/Documentation/login.png)
Home page with one text field and 2 buttons. User can enter any location to find zip code. Upon clicking the 'Get zipcode' button the respective location's zip code will be displayed. Upon clicking 'Tell Zipcode' respective zip code will be read by a voice and the user can listen to the voice multiple times.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab9/Documentation/home%20page.png)
We need to enter our desired location for which we want to find the zipcode in the text field and by clicking on ‘Get my zipcode’ button the application will display the respective location’s zipcode.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab9/Documentation/zip%20code%20output.png)
After getting the desired location’s zipcode, if clicked on Tell my Zipcode, application will read the zipcode text like in this example it will read as “Your location Zipcode is 64112’ 
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab9/Documentation/zip%20code%20voice%20over.png)