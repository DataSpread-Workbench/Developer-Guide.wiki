## Introduction

**Evaluator** provides a list of algorithms for [**CollectiveQueryPlan**](Collective-Query-Plan) to evaluate groupers. 
A grouper is a node resolving the computation of a set of nodes in the collective query plan.
It is the mechanism in our framework to utilize shared computation and execute them efficiently and jointly.
While [**CollectiveQueryPlan**](Collective-Query-Plan) focuses on handling the massive graph structure and the complicated dependencies between spreadsheet formulae to form groupers,
**Evaluator** focuses on abstracted problems of how to evaluate a set of primitives of the same type most efficiently without worrying about their dependencies and relationships.

## Description

### Notation Map
Below is a map between a list of concepts(they are classes or important functions) we will introduce and their location in the system.
* **AddSheetPage** ([`src/components/AddSheetPage`][AddSheetPage])
* **App** ([`src/components/App`][App])
* **Cell** ([`src/components/Cell`][Cell])
* **ContextMenu** ([`src/components/ContextMenu`][ContextMenu])
* **DSPage** ([`src/components/DSPage`][DSPage])
* **FormPopup** ([`src/components/FormPopup`][FormPopup])
* **FieldWithError** ([`src/components/FormPopup/FieldWithError`][FieldWithError])
* **forms** ([`src/components/FormPopup/forms`][forms])
* **AddCredentialsForm** ([`src/components/FormPopup/forms/AddCredentialsForm`][AddCredentialsForm])
* **AddDataSpreadForm** ([`src/components/FormPopup/forms/AddDataSpreadForm`][AddDataSpreadForm])
* **AddSheetForm** ([`src/components/FormPopup/forms/AddSheetForm`][AddSheetForm])
* **InsertDataColumnForm** ([`src/components/FormPopup/forms/InsertDataColumnForm`][InsertDataColumnForm])
* **InsertDerivedColumnForm** ([`src/components/FormPopup/forms/InsertDerivedColumnForm`][InsertDerivedColumnForm])
* **SortRangeForm** ([`src/components/FormPopup/forms/SortRangeForm`][SortRangeForm])
* **FormulaBar** ([`src/components/FormulaBar`][FormulaBar])
* **HoverDropdown** ([`src/components/HoverDropdown`][HoverDropdown])
* **LoginPage** ([`src/components/LoginPage`][LoginPage])
* **NotificationManager** ([`src/components/NotificationManager`][NotificationManager])
* **OpenDataSpreadPage** ([`src/components/OpenDataSpreadPage`][OpenDataSpreadPage])
* **SqlGrid** ([`src/components/SqlGrid`][SqlGrid])
* **StyleBar** ([`src/components/StyleBar`][StyleBar])
* **TabBar** ([`src/components/TabBar`][TabBar])
* **ToolBar** ([`src/components/ToolBar`][ToolBar])


### Concepts and Detailed Description

**Evaluator** consists of a set of **Algorithm**s.
Each **Algorithm** defines the format of its input data, the implementation of the evaluation algorithm, and the cost model.

**Algorithm**s can be further divided into two categories: **AggregateAlgorithm**  and **FilterAlgorithm**.
* **AggregateAlgorithm** is the base class for all the execution algorithms of ``primitives::GroupAggregate``.
It has an input adaptor, **GroupAggregateAdaptor**, responsible for interacting with [**CollectiveQueryPlan**](Collective-Query-Plan) and collect input data in the required format of **AggregateAlgorithm**.

    Each **AggregateAlgorithm** takes an aggregation function, a sequence of data, as well as a set of range queries and returns the aggregation results of those range queries on the data sequence.


* **FilterAlgorithm** is the base class for all the execution algorithms of ``primitives::GroupFilter``.
It has an input adaptor, **GroupFilterAdaptor**,  responsible for interacting with [**CollectiveQueryPlan**](Collective-Query-Plan) and collect input data in the required format of **FilterAlgorithm**.

    Each **FilterAlgorithm** takes a set of data in a rectangular region, a set of criteria specifying the original single filters, and returns a data sequence for each filter.

Currently, there are 3 **AggregateAlgorithm**s:

* **BruteForceAggregate**  computes each aggregate independently without utilizing any shared computation.
It is used when all other algorithms are not applicable.

* **RunningTotalAggregate**  computes running totals
on the data and each aggregate is a subtraction of two running totals.
It is used when the binary operator of Aggregate is invertible(i.e.,
``operators::BinaryOperator::GetInverse() != nullptr``).

* **UnionFindAggregate**  keeps track
of the aggregate result of each subrange with the same end in a union-find data
structure. 
Then moves the end, update the data structure and answer all the
aggregates on subranges with different ends.
Please refer to the draft of query optimization to understand how it works in detail.
It is used when the binary operator of Aggregate is _relation-like_(i.e.,
``operators::TypelessBinaryOperator::IsRelationLike() == True``).


And there are 3 **FilterAlgorithm**s:

* **BruteForceFilter**  computes each filter independently without utilizing any shared computation.
It is used when all other algorithms are not applicable.

* **SortedByHashFilter**  reorders data via a hash table so that elements with the same values will be on a continuous subrange in the new order. Then identifies the subrange for each filter and returns.
It works only when all the filter criteria are equal criteria.

* **SortedFilter**  reorders data in ascending order so that elements falling in an interval will be on a continuous subrange in the new order. 
Then the results of filters are fetched by querying the B-tree built based on the new order.
It is used when all the filter criteria are range criteria (i.e., each criterion corresponds to a continuous subset of **R** ).

### File List

* [`src/components/AddSheetPage`][AddSheetPage]
* [`src/components/App`][App]
* [`src/components/Cell`][Cell]
* [`src/components/ContextMenu`][ContextMenu]
* [`src/components/DSPage`][DSPage]
* [`src/components/FormPopup`][FormPopup]
* [`src/components/FormPopup/FieldWithError`][FieldWithError]
* [`src/components/FormPopup/forms`][forms]
* [`src/components/FormPopup/forms/AddCredentialsForm`][AddCredentialsForm]
* [`src/components/FormPopup/forms/AddDataSpreadForm`][AddDataSpreadForm]
* [`src/components/FormPopup/forms/AddSheetForm`][AddSheetForm]
* [`src/components/FormPopup/forms/InsertDataColumnForm`][InsertDataColumnForm]
* [`src/components/FormPopup/forms/InsertDerivedColumnForm`][InsertDerivedColumnForm]
* [`src/components/FormPopup/forms/SortRangeForm`][SortRangeForm]
* [`src/components/FormulaBar`][FormulaBar]
* [`src/components/HoverDropdown`][HoverDropdown]
* [`src/components/LoginPage`][LoginPage]
* [`src/components/NotificationManager`][NotificationManager]
* [`src/components/OpenDataSpreadPage`][OpenDataSpreadPage]
* [`src/components/SqlGrid`][SqlGrid]
* [`src/components/StyleBar`][StyleBar]
* [`src/components/TabBar`][TabBar]
* [`src/components/ToolBar`][ToolBar]



### Dependencies


[AddSheetPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/AddSheetPage
[App]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/App
[Cell]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/Cell
[ContextMenu]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/ContextMenu
[DSPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/DSPage
[FormPopup]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup
[FieldWithError]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/FieldWithError
[forms]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms
[AddCredentialsForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddCredentialsForm
[AddDataSpreadForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddDataSpreadForm
[AddSheetForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/AddSheetForm
[InsertDataColumnForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/InsertDataColumnForm
[InsertDerivedColumnForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/InsertDerivedColumnForm
[SortRangeForm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormPopup/forms/SortRangeForm
[FormulaBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/FormulaBar
[HoverDropdown]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/HoverDropdown
[LoginPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/LoginPage
[NotificationManager]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/NotificationManager
[OpenDataSpreadPage]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/OpenDataSpreadPage
[SqlGrid]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/SqlGrid
[StyleBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/StyleBar
[TabBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/TabBar
[ToolBar]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/src/components/ToolBar
