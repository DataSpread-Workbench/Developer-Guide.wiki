
## Introduction

Data Manager uses different data models to store and manage data in a dataspread (both memory and disk). Data models used to store data are the Row-Oriented Model, Column-Oriented Model, and Row-Column-Value Model for strong data. And Formula is stored in Special BTree. All different data models are oriented around *sheet.h*.

## Description

### Notation Map

- **DataManager** [***(cpp/include/data_manager/data_manager.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_manager.h)
- **Dataspread** [***(cpp/include/data_manager/dataspread.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/dataspread.h)
- **Sheet** [***(cpp/include/data_manager/sheet.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/sheet.h)
- **ColumnOrientedModel** [***(cpp/include/data_manager/data_models/column_oriented_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/column_oriented_model.h)
- **DatabaseDataModel** [***(cpp/include/data_manager/data_models/database_data_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/database_data_model.h)
- **EmbeddedDataModel** [***(cpp/include/data_manager/data_models/embedded_data_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/embedded_data_model.h)
- **RcvDataModel** [***(cpp/include/data_manager/data_models/rcv_data_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/rcv_data_model.h)
- **RowOrientedModel** [***(cpp/include/data_manager/data_models/row_oriented_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/row_oriented_model.h)
- **SimpleDataModel** [***(cpp/include/data_manager/data_models/simple_data_model.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/simple_data_model.h)
- **DynamicArray** [***(cpp/include/data_manager/data_structure/dynamic_array.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_structure/dynamic_array.h)
- **RangeReference** [***(cpp/include/data_manager/range_reference.h)***](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/range_reference.h)

### Concepts and Detailed Description

*data_manager.h* contains the main structure, **DataManager**, for holding the database. It holds global mapping from dataspread IDs to Dataspread objects, which can be obtained via `GetDataspreads()`. The sheet can also be obtained from sheet ID and dataspread ID with `GetSheet()`.

*dataspread.h* is the **DataSpread** object that **DataManager** holds. A **DataSpread** contains information about sheets and a connection string. **DataSpread** can also create, get and save **Sheet** objects.

*sheet.h* contains **Sheet** object, which is held by **DataManager**. **Sheet** is the most basic class that holds data. It contains basic functionality like `InsertRows()`, `GetData()`, `SetData()`, `DeleteColumns()`, etc., which the execution is based on the model used to hold the data.

*database_data_model* is the interface that queries and updates row and column information via SOCI connection. It is down through sending SQL statements to the database.

*dynamic_array.h* contains adaptive **DynamicArray** (very similar to B+Tree) that keeps items in order, support query, update and order manipulation.

*serialization-util.h* provides specializations of Write and Read for uint32_t, uint64_t, int, double, std::string, and CellValue.

*range_reference.h* holds self-defined **RangeReference** with the format [start_col, start_row, end_col, end_row] that is used in different data_models

*embedded_data_model.h* is the basis of data_model, which all the other data_models are integrated from the **EmbeddedDataModel**. Only `SetData()` and `GetData()` are implemented in EmbeddedDataModel. Currently, there are 4 data model derived from the **EmbeddedDataModel**: **SimpleDataModel**, **RowOrientedModel**, **ColumnOrientedModel**, and **RcvDataModel**

- **SimpleDataModel** is also included as a baseline for SetData/GetData times and is backed by a simple 2-dimensional row-major array.

- **RowOrientedModel** (ROM) and **ColumnOrientedModel** (COM) data models cover a rectangular region of the Sheet and store data as rows/columns as entries in a dynamic array.

- **RcvDataModel** (RCV) data models use a hash map from row-column position to cell value. Each Sheet has only one RCV data model that stores any data not stored in another data model.\
Database Table access was factored out of the Sheet class into the DatabaseDataModel, which is fixed in the upper-left corner of the Sheet.

*formula_data_model.h* contains the structure **FormulaModel** that holds the Formula in desired cells. It is implemented with map that stores column as the key and the Rows' information as the value. The map is used to have quick access to the column. The formulas in rows are stored with a special counted Tree with a forward pointer to have quick access to the data (as range reference) in rows to minimize the space allocation and time complexity. 

### File List
- data_models
  - [cpp/include/data_manager/data_models/column_oriented_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/column_oriented_model.h)
  - [cpp/include/data_manager/data_models/database_data_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/database_data_model.h)
  - [cpp/include/data_manager/data_models/embedded_data_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/embedded_data_model.h)
  - [cpp/include/data_manager/data_models/rcv_data_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/rcv_data_model.h)
  - [cpp/include/data_manager/data_models/row_oriented_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/row_oriented_model.h)
  - [cpp/include/data_manager/data_models/simple_data_model.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_models/simple_data_model.h)
- data_structure
  - [cpp/include/data_manager/data_structure/rom_com_util.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_structure/rom_com_util.h)
  - [cpp/include/data_manager/data_structure/dynamic_array.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_structure/dynamic_array.h)
- [cpp/include/data_manager/range_reference.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/range_reference.h)
- [cpp/include/data_manager/data_manager.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/data_manager.h)
- [cpp/include/data_manager/dataspread.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/dataspread.h)
- [cpp/include/data_manager/sheet.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/sheet.h)
- [cpp/include/data_manager/serialization-util.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/serialization-util.h)
- [cpp/include/data_manager/types.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/data_manager/types.h)

### Dependencies

*sheet.h* contains information about the current database; it controls and returns the information regarding the sheet opened in the backend. files under *data_models* are used to hold data is desired structure such that the performance in access data is optimized. 

## Limitation and Improvement

- The dataspread will read data and save schema into SQLite. Changing row IDs or column names via other systems than our own will not notify and change the schema stored in SQLite by our system, causing the system to break. (`DatabaseDataModel()` under *database_data_model.h*)
- Database data is queried through individual row IDs. (`GetData()` in *database_data_model*)
- Data models are not automatically created, destroyed, or expanded. The exception is the DatabaseDataModel, which has a special interface for inserting rows inside or outside of it. (almost all data models)
- Prepared statements for all database transactions are not cached. That is, every call to the data manager that needs to interact with the database will prepare a new statement. (`GetData()` and `SetData()` under *database_data_model)
- In ROM, rows are stored in the DynamicArray as pointers to vectors, so data access has poor spatial locality. Likewise for COM. (*column_oriented_model.h* and *row_oriented_model.h*)
Only single-column access is supported in the database table region. The system will throw DatabaseAccessError("Multicolumn access not yet implemented." in *database_data_model*. (`GetData()` in *database_data_model*)
- When loading data from a SOCI blob to a data model, it is moved/copied 4 times, but ideally it would be copied only 1 time. It takes 3 copies of data to transform a blob into a stream in the *data_manager::BlobToStream* function, and then there is 1 more copy into the data model. When saving data from a data model to a SOCI blob, it is copied 3 times, but ideally it would be copied only 1 time. There is 1 copy from the data model into a stream, and then 2 more from the stream to a blob, which can be seen a few times in *data_manager::Sheet::Save*. It is not very difficult to get this down to 2 copies to load and 2 copies to save. However, it is possible to get it down to 1 copy by either implementing a stream interface directly on top of a SOCI blob or passing a position in the blob to every function.
- Changing the position of a ROM/COM is constant-time, but will cause all the data contained in it to be sent to the user database when it is saved. (`InsertRows()` in almost all data models)
- The order of the Sheets in a Dataspread is always sent to the user data database when the Dataspread is Saved, even when nothing needs to be updated. (`Save()` under *sheet.h*)
- The order of row IDs and of columns in the table region is always sent to the user data database, even when nothing needs to be updated. (`Save()` under *sheet.h*)

## Related Pull Requests

[Pull Request #34 New data manager and database access, using Sheet class](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/34)\
[Pull Request #40 Add data models and serialization](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/40)\
[Pull Request #50 Formula model](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/50)