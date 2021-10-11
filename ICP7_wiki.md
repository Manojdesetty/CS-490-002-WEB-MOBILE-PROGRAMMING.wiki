## ICP 7

### ICP Group 32
### Name : Manoj Desetty
### Email : mdkmy@umsystem.edu

## My partner 

### Partner Name : Ravi Krishna Teja Dachepalli
### Partner Email: rdbgm@umsystem.edu
### Partner Repository:https://github.com/UMKC-APL-WebMobileProgramming/ICP7-ravi4080

## My Report ,Source code and video links :

### Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty)

### Video Link: [VIDEO](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=bb8f6e27-5473-45e5-84cb-adbe008e648b)

### Wiki Link: [WIKI FOR ICP-07](https://github.com/Manojdesetty/CS-490-002-WEB-MOBILE-PROGRAMMING/wiki/ICP7_wiki)

### Topic: MEAN Stack
In this ICP, there is a task that we have to add two functionalities DELETE and UPDATE functions in the Library Management System.

### MongoDB
Install the latest version of MongoDB and set the path in the environment variables. Then connect to the MongoDB Compass. Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. <br><br>

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image1.png) <br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image2.png)

_**MongoDB Compass with established connection**_

**Book.js** <br>
The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.

The following screenshot shows the book.js code where I have added the code part for DELETE and UPDATE functions.<br>
Book.js can be found in the module routes
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image3.png)

**Output before adding a book to the system**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image4.png)

### Following are the code snippets for the main components in the Library Management System. These are: book, book-edit, and book-delete

### book component
In this component, we can add a book to the database and save it through the HTML for submission by the user. After user submission, there will be an API call and this data will be saved in the database.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image5.png)<br><br><br>

**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image6.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image7.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image8.png)

### book-edit component
Once saving a book into the database, the user is able to edit the details of the book by clicking on the edit button. This functionality is attached with the book-edit component.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image9.png)<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image10.png)
**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image11.png)

### book-details component
This component enables the user to delete a book from the database. This deletion is done with the unique id matching in the datbse and user required record.<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image12.png)<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/image13.png)

### UI CHANGES
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/imGW14.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/Image15.png)
***
# THE END