Github Link:**https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty**

Video Link:**https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=60e63fcc-eea1-419f-bbca-adb70087122b**

Wiki Link: **https://github.com/Manojdesetty/CS-490-002-WEB-MOBILE-PROGRAMMING/wiki/ICP6_wiki**

***


ICP6, 
 
This ICP is an introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

* Foursquare API: 

  Sign-up an account to use API (https://foursquare.com/developers/apps)
  
  Use the client id and client secret for the API request that you make.
  
  The below screenshot displays my id and secret key after creating the account.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image1.png)






* EDAMAM API: 

  Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

  Use Recipe Search API
  
  Use the App id and Application Keys for the API request that you make.

  The below screenshot displays my id and secret key after creating the account.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image2.png)



* To run the application, navigate through the source folder in command prompt and run "ng-serve --open"


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image3.png)

* This command will redirect to the output page and you can go for manual testing.

***

**Task 1**

* To Create an application in Angular using EDAMAM API to search and display recipes

* Creating UI which  displays recipes name, serving size, calories, diet type, and list of ingredients

**Task 2**

* To Create an application in Angular using Foursquare API to display nearby restaurants

* Creating UI which  displays restaurant name, location, and link to map

***

Code: <br>

## Html Code snippet:

Some of the Changes made in html code for the UI:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image4.png)


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image5.png)



## Typescript code snippet:


 Changes made in Search recipe component

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image6.png)


The code part that is required to bridge API calls from the separate APIs is included into the two if statements below.


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image7.png)




## Output:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image8.png)

**Output displayed when both location and recipe are given as input.**<br><br>

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image9.png)


![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image10.png)

**Output displayed when recipe is given as input**<br><br>

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image11.png)



**The user can navigate by clicking on the link to view the recipe.**<br><br>

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image12.png)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image13.png)


**The user can navigate directly to the maps on click to view the distance.**<br><br>

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP6-Manojdesetty/blob/main/Documentation/image14.png)




