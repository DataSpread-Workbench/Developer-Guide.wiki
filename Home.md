![Dataspread logo](./Images/DataSpread-Logo.png)

Dataspread Workbench is a _spreadsheet-database hybrid system_ empowering analysis and manipulation of databases in a spreadsheet way. 
With Dataspread Workbench, users can access various backend databases(e.g., MySQL, PostgreSQL, SQLite) as easily as opening a spreadsheet (e.g., Microsoft Excel, Google sheet) and perform data analysis and direct manipulation there.
Dataspread Workbench inherits the flexibility and ease of use of spreadsheets, as well as the scalability and power of databases. Dataspread is a multi-year project supported by the National Science Foundation via award number 1633755.

You can directly use Dataspread Workbench via our [cloud-hosted site][siteinfo] (available via Illinois VPN). 

### Motivation
Spreadsheet software is the tool of choice for ad-hoc tabular data management with adoption by billions of users. 
However, spreadsheets are not scalable, unlike database systems. 
On the other hand, relational database systems offer significant power, expressivity, and efficiency over spreadsheet software for data management, while lacking in ease of use and ad-hoc analysis capabilities.
Therefore, we propose to dress up relational databases with spreadsheets.
<!-- Dataspread Workbench is a system that **holistically unifies databases and spreadsheets** with the goal of eliminating the gap between spreadsheets and databases. -->


Dataspread Workbench provides a spreadsheet interface for users to access their backend databases.
All of the advantages of spreadsheets, including ease of use, ad-hoc analysis and visualization capabilities, and a schema-free nature are retained in the spreadsheet interface.
Meanwhile, users can benefit from the expressiveness, scalability and collaboration abilities that originated in their relational databases. 
Dataspread Workbench empower analysis and manipulation of large scale data in a spreadsheet way which can be done by neither spreadsheet nor relational databases.

### Features
Dataspread Workbench is a web-based spreadsheet tool, allowing users to access, manipulate and analyze their backend databases in a spreadsheet way.
Dataspread Workbench also integrates spreadsheets and database systems holistically, and it would support operations in both spreadsheets and relational databases.

With Dataspread Workbench, users can view their databases with **billions** of data in a spreadsheet which we call a _dataspread_.
Like a book in traditional spreadsheet software, a _dataspread_ is associated with a collection of sheets.
Sheets in a dataspread can be bound with a backend database table. 
Standard spreadsheet sheet operations like rename, delete are also supported in Dataspread Workbench.

Like traditional spreadsheet software, Dataspread Workbench supports standard spreadsheet operations like direct manipulation of data and analysis via spreadsheet formulae.
The current version Dataspread Workbench supports the use of 120+ spreadsheet functions, along with formatting and styling operations while scaling to *arbitrarily large* spreadsheets.
It also supports row and column operations like insert, delete, copy, and paste.
Any updates to the spreadsheets are automatically reflected in the underlying database.

Dataspread Workbench has a batch formulae evaluation engine. 
Multiple formulae on highly overlapping data ranges can be computed as fast as computing any single one of them.
This enables interactive experiences on large-scale data and intensive collaboration on shared databases.

### Key Design Innovations

Dataspread Workbench supports the holistic integration of spreadsheets and database systems with the following innovations:
* **Flexible Storage Model**. Due to the variety of structures that can be found in spreadsheets, Dataspread Workbench uses a flexible storage model that can adapt to any existing spreadsheet structure.
* **Positional Awareness**. Unlike relational databases, since spreadsheets are ordered, Dataspread Workbench uses positional indexes to locate and order data very efficiently.
* **Shared Computation**. Instead of computing formulae individually, Dataspread Workbench uses shared computation to batch formulae computation, achieving order-of-magnitude speedups.

Due to these features, Dataspread Workbench can scale to billions of cells, providing interactive response times.

### Future Plan

* Fully supports all common spreadsheet functionalities.
* Further enhance query optimization component for better user experience.
* Allow for multi-user sharing/collaboration of spreadsheets.

### Learning More
Use the user guide on the side to learn more about setup instructions, architecture, and other information.

[siteinfo]: http://www.dataspread.io:3002/
