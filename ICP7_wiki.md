Github Link: [PRIVATE REPO](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty)

Video Link: [VIDEO]()

Wiki Link: [WIKI FOR ICP-07](https://github.com/Manojdesetty/CS-490-002-WEB-MOBILE-PROGRAMMING/wiki/ICP7_wiki)

### Topic: MEAN Stack
In this ICP, there is a task that we have to add two functionalities DELETE and UPDATE functions in the Library Management System.

### MongoDB
Install the latest version of MongoDB and set the path in the environment variables. Then connect to the MongoDB Compass. Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. <br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/ENV.png)

**Steps to SetUp MongoDB: <br>**
Install MongoDB using https://www.mongodb.com/try/download/community
1. Follow the default steps to install
1. Open the MongoDB folder > Server > 5.0 > bin  **->**
1. Double click on mongod.exe to connect to the database 
1. Open the MongoDB Compass and enter the connection path that we use in our node(app.js).
1. Click on connect and then we can see the DB and the collections.<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/InkedAPPJSURLCONNECTION_LI.jpg) <br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/DBNODATA.png)

_**MongoDB Compass with established connection**_

**Book.js** <br>
The node is used to connect to the database and accepts all the requests one-by-one from a client and based on the path, the response is sent to the client.

The following screenshot shows the book.js code where I have added the code part for DELETE and UPDATE functions.<br>
Book.js can be found in the module routes
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/APPJSCODE.png)

**Output before adding a book to the system**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/MAINOP.png)


### Following are the code snippets for the main components in the Library Management System. These are: book, book-edit, and book-delete

### book component
In this component, we can add a book to the database and save it through the HTML for submission by the user. After user submission, there will be an API call and this data will be saved in the database.
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKHTML.png)<br><br><br>

**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/ADDSCREEN.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/CREATEBOOK.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKSAVED1.png)

### book-edit component
Once saving a book into the database, the user is able to edit the details of the book by clicking on the edit button. This functionality is attached with the book-edit component.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKEDITHTML.png)<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKEDITTS.png)
**Output**
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKDETAILS.png)

### book-details component
This component enables the user to delete a book from the database. This deletion is done with the unique id matching in the datbse and user required record.<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKDETAILSHTML.png)<br><br>
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/BOOKDETAILTS.png)

### UI CHANGES
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/UICHANGE.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/CSSINCREATE.png)
![](https://github.com/UMKC-APL-WebMobileProgramming/ICP7-Manojdesetty/blob/main/Documentation/MAINOP.png)
***
# THE END