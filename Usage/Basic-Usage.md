Here we describe commonly used functionality in DataSpread Workbench and how to use them. Not all features may be supported by the latest release. 

To access docker-based local deployments, navigate to `localhost:3002` in your browser.

## Table of Contents
1. [Login](#Login)
2. [Spreadsheet Basics](#Spreadsheet-Basics)
3. [Book Management](#Book-Management)
4. [Data Operations](#Data-Operations)
5. [User Management](#User-Management)



# Login 

DataSpread Workbench provides simple user management. You can register an account, log in and log out using your own password. In this demo, we will be logged in as a test user.

```bash
# Enter provided username and password to login
Username: testuser
Password: testpassword
```

![login_interface](./Images/login_interface.png)

You will be taken to the dataspreads manager after logging in. At first, there are no dataspreads present.

![dataspread_manager](./Images/dataspread_manager.png)

## Add Credentials and Database

By clicking on the green button in the bottom right corner, you'll see a interface where you can add credentials. Before you can click Next, you must enter some required information.

![select_credentials](./Images/select_credentials.png)

Enter the provided information shown below:

```C++
Database type: mysql
SQL Host: mysql
SQL Port: 3306
SQL Username: root
SQL Password: dsdemo
```

![add_credentials](./Images/add_credentials.png)

![select_database1](./Images/select_database1.png)

![select_database2](./Images/select_database2.png)

After you've selected the newly created credential and clicked Next, you can add dataspreads by selecting a database type.

Now, name your first dataspread appropriately and begin exploring!

# Spreadsheet Basics
For basic spreadsheet concepts and operations, please refer to the [Google Sheets User Guide](https://zapier.com/learn/google-sheets/google-sheets-tutorial/). DataSpread Workbench provides most of the functionality of Google Sheets and has a similar interface.

## Create a Spreadsheet

After you've added a dataspread, you're ready to create a sheet.

![create_spreadsheet](./Images/create_spreadsheet.png)

![add_sheet](./Images/adding_sheet.png)

![sheet1](./Images/sheet1.png)

After successfully creating your first sheet in our system, we'll begin exploring the features available.

## Functionality

TODO: create suitable table to demostrate available functionality





