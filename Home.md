![Dataspread logo](./Images/Dataspread-Logo.png)

Dataspread-workbench is a _spreadsheet-database hybrid system_ with a spreadsheet front end and a database backend. Thus, Dataspread-workbench inherits the flexibility and ease-of-use of spreadsheets, as well as the scalability and power of databases. DataSpread is a multi-year project supported by the National Science Foundation via award number 1633755.

You can directly use Dataspread-workbench via our [cloud-hosted site][siteinfo] (available via Illinois VPN). 

### Motivation
Spreadsheet software is the tool of choice for ad-hoc tabular data management with adoption by billions of users. However, spreadsheets are not scalable, unlike database systems. Dataspread-workbench is a system that **holistically unifies databases and spreadsheets** with the goal of interactively operating on large datasets.

Dataspread-workbench retains all of the advantages of spreadsheets, including ease of use, ad-hoc analysis and visualization capabilities, and a schema-free nature, while also adding the expressiveness, scalability and collaboration abilities of traditional relational databases. Dataspread-workbench has a spreadsheet front-end and a regular relational database back-end.

### Features

Dataspread-workbench is a web-based spreadsheet tool, allowing users to access, manipulate and analyze their backend databases in a spreadsheet way.

With Dataspread-workbench, users can view their databases with **billions** of data in a spreadsheet which we call a _dataspread_.
Like a book in traditional spreadsheet software, a _dataspread_ is associated with a collection of sheets.
Sheets in a dataspread can be bound with a backend database table. 
Standard spreadsheet sheet operations like rename, delete are also supported in Dataspread-workbench.

Like traditional spreadsheet software, Dataspread-workbench supports standard spreadsheet operations like direct manipulation of data and analysis via spreadsheet formulae.
The current version Dataspread-workbench supports the use of 120+ spreadsheet functions, along with formatting and styling operations while scaling to *arbitrarily large* spreadsheets.
It also supports row and column operations like insert, delete, cut, copy, and paste.
Any updates to the spreadsheets are automatically reflected in the underlying database.

Dataspread-workbench has a batch formulae evaluation engine. 
Multiple formulae on highly overlapping data ranges can be computed as fast as computing any single one of them.
This enables interactive experiences on large-scale data and intensive collaboration on shared databases.

### Key Design Innovations

Dataspread-workbench supports the holistic integration of spreadsheets and database systems with the following innovations:
* **Flexible Storage Model**. Due to the variety of structures that can be found in spreadsheets, Dataspread-workbench uses a flexible storage model that can adapt to any existing spreadsheet structure.
* **Positional Awareness**. Unlike relational databases, since spreadsheets are ordered, Dataspread-workbench uses positional indexes to locate and order data very efficiently.
* **Shared Computation**. Instead of computing formulae individually, Dataspread-workbench uses shared computation to batch formulae computation, achieving order-of-magnitude speedups.

Due to these features, Dataspread-workbench can scale to billions of cells, providing interactive response times.

### Future Plan

* Fully supports all common spreadsheet functionalities.
* Further enhance query optimization component for better user experience.
* Allow for multi-user sharing/collaboration of spreadsheets.

### Learning More
Use the user guide on the side to learn more about setup instructions, architecture, and other information.

[siteinfo]: http://www.dataspread.io:3002/
