## Introduction

Formula Scheduler is used to create a dependency graph that is used to evaluate from **CollectiveQueryPlan**

## Description

*Formulascheduler.go* contains functions that handles formulas defined in dataspread sheet. `CreateCompressedDependencyTable()` is used to create compressed dependency table that is used in `LoadDataSpreadSheet()` under *utils.go*. `EvaluateAll()` and `EvaluateNecessary()` is used to return the data evaluated from **CollectiveQueryPlan** to the cell that needs to load or updated

*dependencygraph.go* and *dependencytable.go* are two functional files that is used to create dependency graph and dependency table respectively with functions `CreateDependencyGraph()` and `CreateDependencyTable()`. 

### File List

* [`pkg/formulascheduler/dependencygraph.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencygraph.go)
* [`pkg/formulascheduler/dependencytable.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencytable.go)
* [`pkg/formulascheduler/formulascheduler.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/formulascheduler.go)

### Dependencies

*utils.go* and *routes.go* will call functions in Formula Scheduler to update for obtain cell information such as values calculated in the backend. And Formula Scheduler uses **CollectiveQueryPlan** as the tool to speed up the formula evaluation in dataspread.

## Limitation and Improvement

implement goroutine that will stabilize the table when calling `Addformula()` in *formulascheduler.go*

## Related Pull Requests

N/A