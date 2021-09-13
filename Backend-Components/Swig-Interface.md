## Introduction

Swig connects the backend (c++ files under swig_inteface) with go (files under pkg/transfer) such that the functions and structures written in c++ can be used in go (structures can also be used but the type must be implemented in the *transfer.swigcxx*). The Frontend sends requests to the Backend go code and go needs to call the functions in the c++, which handles the database. 

## File List
```
cpp/include/swig_interface
├── extend_instantiators.h
└── swig_interface.h

cpp/include/util
├── error_handler.h
└── exceptions.h

pkg/transfer
├── transfer.go
└── transfer.swigcxx
```

[cpp/include/swig_interface/extend_instantiators.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/swig_interface/extend_instantiators.h)\
[cpp/include/swig_interface/swig_interface.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/swig_interface/swig_interface.h)\
[cpp/include/swig_interface/data_manager_adapter.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/swig_interface/data_manager_adapter.h)\
[cpp/include/util/error_handler.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/util/error_handler.h)\
[cpp/include/util/exceptions.h](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/util/exceptions.h)\
[pkg/transfer/transfer.go](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/transfer/transfer.go)\
[pkg/transfer/transfer.swigcxx](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/transfer/transfer.swigcxx)

(cpp/include/graph/collective_query_plan.h is also included for go code to call evaluate function. CollectiveQueryPlan is talked in a separate section.)

## Description

*data_manager.h* contains functions that connect the backend data structures with the databases using the **SOCI** package. It contains functions to access information of the table, such as table names, table list, column names, data. It can also codify data in a cell with `SetData()`. Some of the functions implemented are `GetTable()`, `GetColumn()`, `GetData()`, etc. (All function names start with capitalized letter due to the fact that it is used as functions in go transfer package. Recall that only functions with capitalized name can be used in other packages.)

*data_manager_adapter.h* contains functions that handle user request from go code to manage dataspread database. Differ from *data_manager.h*, *data_manager_adapter.h* contains functions to both access and operate database, such as `AddDataspread()`, `InsertDataColumn()`, `GetTableList()`

*extend_instantiators.h* holds declarations of several functions that can be used in *swig_interface.cpp*. This folder currently has only two functions implemented: `CreateExtendMedian()` and `CreateNeweExtenSeqConcat()`. 

*swig_interface.h* mainly responsible for node creation of formula input before evaluation with the database. It has function `InitAll()` that is used in `StartWebServer() (pkg/webserver/webserver.go)` to initialize operators in aggregation (and will end with `UnInitAll()`). Other functions such as `CreateAggregate()`, `CreateFilter()`, `CreateExtendInt()` will add node to the formula AST described in parser and decomposer. 

*transfer.go* contains `transferPrimitiveAST()` to read AST from *parser.go* and change it to **Graph** structure that CollectiveQUeryPlan accepts. It also contains function that decomposes **errorWrapper** into return data and error message. 

All functions under files covered by swig_interface have ErrorHandler which will return both the corresponding data and the error message if there is any. The error message is exceptions thrown during the c++ code execution. Returns from those functions need to be carefully handled in go code (check `ErrorWrapperHandler()` under pkg/transfer/transfer.go)

### Dependencies

*error_handler.h* under *util* is used to transfer data with an error message to go code, needs to be included first. *swig_interface.h* is used as an interface for node creation and formula transformation; *data_manager_adapter.h* is used to manage database (both files are under swig_interface folder). *collective_query_plan.h* under *graph* is used to optimize the formula and evaluation order and evaluate.

transfer.go can directly use the code in files under the include list of transfer.swigcxx. And other go files need to import the transfer package regularly as if the code was written under transfer.go (same rules apply to golang also apply to the code written in c++ files under include list of transfer.swigcxx. E.g. Capitalized function name, etc.)

The function in transfer.go (includes those in the swig_interface folder and collective query plan) is used in *routes.go* under *pkg/routes* and *formulascheduler.go* under *formulascheduler*.

## Limitation and Improvement

Currently not report for files under swig_interface

ErrorHandler:
1. Memory created by New::primitive might not be correctly deleted after the program ends with ErrorWrapper
2. Because SWIG will self create types from c++ code, type comparison currently uses if/else if instead of switch for cases. (`ErrorWrapperHandler` under *transfer.go*)
3. User has to manually change the type of returns from *pkg/transfer/transfer.go/ErrorWrapperHandler()* into desired type.
4. `getData()` and `setData()` can only locate one cell at a time, changing the data structure sent between c++ and go might improve the performance.
5. Error Handler has not connected to the frontend. It only prints in the terminal

## Related Pull Requests

[Pull Request #70 ErrorHandling](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/70)