## Introduction

Formula Scheduler is used to locate the formula that needs to be evaluated in the dataspread. It will find the cell that needs to be evaluated and call the `parser()` and `decomposer()` from respective files, transform into **CollectiveQueryPlan**, then `evaluate()` the cell and return to the frontend.

## Description

[*Formulascheduler.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/formulascheduler.go) uses `On-the-fly Scheduling algorithm` [(Anti-Freeze for Large and Complex Spreadsheets: Asynchronous Formula Computation, p1286)](https://dl.acm.org/doi/abs/10.1145/3299869.3319876) that handles and schedules formulas defined in dataspread sheet. **Formulascheduler** is called by `UpdateCell()` that will detect if the cell is formula (if the string starts with "="), then register that formula in the **Formulascheduler**. Then for all the formula registered, **formulaScheduler** will call `CreateCompressedDependencyTable()` that creates compressed dependency table (introduced below) that is used in `LoadDataSpreadSheet()` under *utils.go*. Then, dataspread will evaluate the formula. It can be done in two ways: 
1. `EvaluateAll()` will evaluate all formulas and update each formula cell, it will only be called when the user opens the dataspread for the first time; `EvaluateNecessary()` will only evaluate formulae that are newly registered or changed. 
2. `EvaluateNecessary()` will be called from `updateCell()` in *routes.go*. 

`updateCell()` and `EvaluateNecessary()` are two key functions containing the main logic of the formulae scheduler.
- `updateCell()` will first check the message from the frontend: if the value from the message contains "=", then it is a newly registered formula and will add it to **sheet.Formulas**; otherwise, it will set the data. Then, `updateCell()` will call `EvaluateNecessary()`. 

- `EvaluateNecessary()` will accept the **sheet.Formulas** and convert it into a map of dependencies. Then it will call `addUnstableDependents()` to check which cells need to be reevaluated based on formula dependency. Then, it will create a new **CollectiveQueryPlan**, evaluate, and return to the cell.

[*dependencygraph.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencygraph.go) is used to create a dependency graph, mainly serve for the dependencytable that is used in the formulascheduler. It will treat *CellReference*, *RangeReference*, *OperationNode*, and *FunctionNode* as Nodes to the graph and add directed edges if there is any dependency. For example, A1 = B1 + C1 will be decomposed into graph with `A1`, `B1`, `C1` as the nodes and edges `B1 -> A1` and `C1 -> A1`.

[*dependencytable.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencytable.go) is used to create a dependency table. `CreateDependencyTable()` will call the function `addTableDependencies()`. And `addTableDependencies()` will recursively go through the dependency graph and adds the dependents for each visited node (same as **dependencygraph**) to the table. It will return a **set** of all the dependents, with the dependencyNode itself included in the set. The dependency table will detect the cycle and return with error messages if there is one. For example, A1 = B1 + C1 will turns into the set `{A1, B1, C1}` (Because `A1` is dependent on `B1` and `C1`).

### File List

* [`pkg/formulascheduler/dependencygraph.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencygraph.go)
* [`pkg/formulascheduler/dependencytable.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/dependencytable.go)
* [`pkg/formulascheduler/formulascheduler.go`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/formulascheduler/formulascheduler.go)

### Dependencies

[*utils.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/utils/utils.go) and [*routes.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go) will call functions in *FormulaScheduler.go* to register formulas from cells that the user entered, and **FormulaScheduler** will schedule those formulas in evaluation order on-the-fly and decompose it to **CollectiveQueryPlan** at the same time. And will evaluate the value with **CollectiveQueryPlan** and returns the result back to the frontend.

## Limitation and Improvement

Dependency table created in the `Addformula()` needs to be stabilized by implementing goroutine in *formulascheduler.go* (see line 168 in `AddFormula()`)

## Related Pull Requests

N/A