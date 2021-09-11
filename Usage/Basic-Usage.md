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

# Add Credentials and Database (Deploy by Docker)

By clicking on the green button in the bottom right corner, you'll see a interface where you can add credentials. Before you can click Next, you must enter some required information.

![select_credentials](./Images/select_credentials.png)

Enter the provided information shown below if you locally deploy dataSpread-Workbench by Docker:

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

# Add Credentials and Database (Deploy for development)

If you follow the instructions for deploying a development environment of DataSpread-Workbench, enter the following information:

```C++
Database type: mysql
SQL Host: localhost
SQL Port: 3306
SQL Username: dataspread-user-1
SQL Password: dataspread-pass-1
```

You then should select credential `dataspread-user-1@localhost:3306` and select database `dataspread_local` to add new dataspread.

# Spreadsheet Basics
For basic spreadsheet concepts and operations, please refer to the [Google Sheets User Guide](https://zapier.com/learn/google-sheets/google-sheets-tutorial/). DataSpread Workbench provides most of the functionality of Google Sheets and has a similar interface.

## Create a Spreadsheet

After you've added a dataspread, you're ready to create a sheet.

![create_spreadsheet](./Images/create_spreadsheet.png)

![add_sheet](./Images/adding_sheet.png)

![sheet1](./Images/sheet1.png)

After successfully creating your first sheet in our system, we'll begin exploring the features available.

## Functionality

Following that, this session will demonstrate the current capabilities of our system. 

In the upper left-hand corner of the page, you'll notice a functionality bar organized into seven categories, as illustrated below.

![dataspread_menu](./Images/dataspread_menu.png)

The following tree summarizes the functionality classified into each category:

```markdown
functionality Bar
├── File
│   ├── New
│   ├── Open
│   ├── Print
│   └── Download as
│       ├── CSV
│       └── PDF
├── Edit
│   ├── Copy
│   ├── Cut
│   ├── Undo
│   ├── Redo
│   ├── Delete Row X
│   └── Delete Column Y
├── View
│   ├── Zoom
│   └── Formula Bar
├── Insert
│   ├── Free-form Row
│   ├── Data Column
│   ├── Derived Column
│   └── Formula
├── Format
│   ├── Bold
│   ├── Italic
│   ├── Underline
│   ├── Strikethrough
│   ├── Font Size
│   ├── Toggle Text Wrap
│   ├── Text Align
│   └── Vertical Align
├── Data
│   ├── Sort by Column X ascending
│   ├── Sort by Column X descending
└── Session
    ├── Close
    └── Log out
```

### File

1. New: See Limitation
2. Open: See Limitation
3. Print: Print the current page as pdf (?)
4. Download as: When downloading as a csv, a window will pop up as shown below. When downloaded as a pdf, the function is the same as Print (?)

    ![download_as_csv](./Images/download_as_csv.png)

### Edit

1. Copy: Copy the currently selected cell. You then can paste the copied cell by Ctrl-V.
2. Cut: See Limitation
3. Undo: Withdraws the most recent operation.
4. Redo: Re-run the most recently withdrawn operation.
5. Delete Row X: Remove the Xth row from the table. The X indicates the number of rows of the cell that the cursor has selected.
6. Delete Column Y: Remove the Yth row from the table. The Y indicates the number of columns of the cell that the cursor has selected.

### View

1. Zoom: Zoom in or out to display the entire sheet. The current options are 50%, 75%, 90%, 100% (original size), 125%, 150%, and 200%. The following graphs illustrate the effect of a 50%, 100%, and 200%, respectively.

Zoom out 50%:

![zoom_50](./Images/zoom_50.png)

Original 100%:

![zoom_100](./Images/zoom_100.png)

Zoom in 200%:

![zoom_200](./Images/zoom_200.png)

2. Formula Bar: By checking this box, the formula bar will be displayed, as shown in the red box below.

![formula_bar](./Images/formula_bar.png)





This is a table used to keep track of student grades. Each row of the table corresponds to a student and is represented by a tuple of five elements. The information in the table is organized as follows.

```markdown
Column A: Student's netid
Column B: Student's name
Column C: The student's grade of the first assignment
Column D: The student's grade of the second assignment
Column E: The student's grade of the machine project 
```


![demo_table](./Images/demo_table.png)





# Limitation