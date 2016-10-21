CS551 Advanced Software Engineering 

LAB ASSIGNMENT #8

For this assignment I have created web services using Jersey/ JAX RX.

The 2 web services created are calculating area and perimeter of square.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/mashup.png)
Value of area with side = 10.0 is 100.0. The area value has been parsed from xml content and displayed.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/area_tomcat-output.png)
The xml data returned from calculating square area web service has been parsed and the required data has been taken
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/area_xml.png)
Value of perimeter with side = 10.0 is 40.0. The perimeter value has been parsed from xml content and displayed.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/perimeter-tomcat-output.png)
The xml data returned from calculating square perimeter web service has been parsed and the required data has been taken
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/perimeter_xml.png)
Junit test cases

For area: if side=6.0 then area should be = 36.0, which shows correctly by running Junit unit test case which turns green color representing test case has passed
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/junit-area-pass.png)
For area: If side = 6.0 then area should be = 36.0. Here the test case has failed with red color since I have given the expected value intentionally wrong as 60.0, actual value is 36.0. 
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/junit-area-fail.png)
For perimeter: if side=11.0 then perimeter should be = 44.0, which shows correctly by running Junit unit test case which turns green color representing test case has passed.
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/junit-perimeter-pass.png)
For perimeter: If side = 11.0 then perimeter should be = 44.0. Here the test case has failed with red color since I have given the expected value intentionally wrong as 454.0, actual value is 44.0
![](https://github.com/santhoshgattu/ASE-FALL-2016/blob/master/Lab8/Documentation/junit-perimeter-fail.png)