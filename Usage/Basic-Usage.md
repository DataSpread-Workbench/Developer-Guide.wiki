Here we describe commonly used functionality in DataSpread Workbench and how to use them. Currently, our current system is still in development. See the Limitation session for more information.

To access docker-based local deployments, navigate to `localhost:3002` in your browser.

To access deployments followed by the development setup guide, see the section `Locally deploying` in the setup instruction.

## Table of Contents
1. [Login](#Login)
2. [Add Credentials and Database (Deploy by Docker)](#Add-Credentials-and-Database-(Deploy-by-Docker))
3. [Add Credentials and Database (Deploy for development)](#Add-Credentials-and-Database-(Deploy-for-development))
4. [Spreadsheet Basics](#Spreadsheet-Basics)
5. [Limitation](#Limitation)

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
│   ├── Free-form Row (Data Row)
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

1. New: See Limitation.
2. Open: See Limitation.
3. Print: Print the current page as pdf (?).
4. Download as: When downloading as a csv, a window will pop up as shown below. When downloaded as a pdf, the function is the same as Print (?).

    ![download_as_csv](./Images/download_as_csv.png)

### Edit

1. Copy: Copy the currently selected cell. You then can paste the copied cell by Ctrl-V.
2. Cut: See Limitation.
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

### Insert

This is a table used to keep track of student grades. Each row of the table corresponds to a student and is represented by a tuple of five elements. The information in the table is organized as follows.

```markdown
Column A: Student's netid
Column B: Student's name
Column C: The student's grade of the first assignment
Column D: The student's grade of the second assignment
Column E: The student's grade of the machine project 
```


![demo_table](./Images/demo_table.png)

1. Free-Form Row (Data Row): When you select a blank cell, you can add a blank (Free-Form) row above or below it. When select a non-blank cell, you can insert a row of the same type above or below it.

2. Data Column: When selecting a cell, you can add a column to its left or right. You must name the column and specify the column type (int, double, or string).

![data_column_left](./Images/data_column_left.png)

For example, we are going to add a column of double type. As shown below, clicking on the Left button brings up a popup window. In this example, we'll add a new column named grade_of_hw0 to the left of column grade_of_hw1 and set its type to double.

![data_column_pop_up](./Images/data_column_pop_up.png)

A new column of type double will be created immediately, as indicated by the red box below. The original column C (grade_of_hw1) and the columns to its right are shifted to the right automatically. You can then populate this column with data for later use.

![add_column_left](./Images/add_column_left.png)

3. Derived Column: A new column is created to the left or right of the selected cell. The data populated in this newly created column is derived from the formula given by the user.

![derived_column_pop_up](./Images/derived_column_pop_up.png)

4. Formula: See the Limitation.

### Format:

Presently, our system can bold, italicize, colorize, and perform other functions (see options in Format) on the filled data. The following picture displays some of the functionality in Format.

![format](./Images/format.png)

### Data:

1. Sort by column X ascending: See the Limitation.
2. Sort by column Y ascending: See the Limitation.

### Session:

1. Close: The user will be redirected to the dataspread managers' page after clicking Close.
2. Log out: See the Limitation.

### Other:

If there are multiple hosts, the cells selected by other users will also be displayed on the page, as shown in the figure below.

![multiple_hosts]](./Images/multiple_hosts.png)

# Limitation

1. Clicking on New in File should be able to create a new dataspread. However, it is not functioning at the moment. Clicking on New will have no effect.

2. Clicking on Open in File should be able to open a existing dataspread. However, it is not functioning at the moment. Clicking on Open will have no effect.

3. Cut in Edit lacks functionality at the moment.

4. After adding a new column, using Undo and Redo will result in unexpected behavior. In other words, the operation of adding a new column cannot be reversed or redone.

5. Formula in Insert has no effect. However, our current system is capable of calculating data by applying formulae. This can be accomplished by directly entering a formula from the Formula Bar.

6. Currently, Text Align in Format can cause our system to crash.

7. The insert link is not functioning properly. Whatever URL is entered, it will always redirect to the current dataspread page.

8. Currently, Sort by column X ascending and Sort by column X descending will cause our system to crash.

9. Log out is not functioning properly. Currently, clicking Log out in Session redirects the user in a blank page.

10. When there is a large amount of data, derived columns can cause backend crashes.

11. When multiple hosts are present, the page's top right corner should display multiple avatars. However, this feature is not functional currently.
