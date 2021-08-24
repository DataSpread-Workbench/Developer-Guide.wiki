## Introduction

Swig connects the backend (c++ files under swig_inteface) with go (files under pkg/transfer) such that the functions and structures written in c++ can be used in go (structures can also be used but the type must be implemented in the *transfer.swigcxx*). The Frontend sends requests to the Backend go code and go needs to call the functions in the c++, which handles the database. 

## Description

*data_manager.h* contains functions that connect the backend data structures with the databases using *SOCI* package. It contains functionality like *GetTable()*, *GetColumn()*, *GetData()*, etc.

### File List

pkg/transfer

cpp/include/swig_interface

### Dependencies

*error_handler.h* under *util* is used to transfer data with an error message to go code, needs to be included first. *swig_interface.h* is used as an interface for node creation and formula transformation; *data_manager_adapter.h* is used to manage database (both files are under swig_interface folder). *collective_query_plan.h* under *graph* is used to optimize the formula and evaluation order and evaluate.

transfer.go can directly use the code in files under the include list of transfer.swigcxx. And other go files need to import the transfer package regularly as if the code was written under transfer.go (same rules apply to golang also apply to the code written in c++ files under include list of transfer.swigcxx. E.g. Capitalized function name, etc.)

The function in transfer.go (includes those in the swig_interface folder and collective query plan) is used in *routes.go* under *pkg/routes* and *formulaschedular.go* under *formulaschedular*.

## Limitation and Improvement

Currently not apply

## Related Pull Requests

Currently not apply