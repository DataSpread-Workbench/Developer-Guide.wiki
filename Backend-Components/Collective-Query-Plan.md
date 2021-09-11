## Introduction

After users input formulae in the frontend, the formulae is decomposed into operators, operands, and functions. The formulae would eventually be parsed into a computational graph ([`CollectiveQueryPlan`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/collective_query_plan.h)). The query plan is optimized and then evaluated.

## Description

A computational graph is a DAG (in the current implementation). The nodes of the DAG are operators, operands, and functions, while edges denote the relationship between the nodes (i.e., how the operands or data are fed into functions and operators). The fundamental components of a computational graph are the [`Node`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/types.h) class and the [`Edge`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/types.h) class (and [`WriteEdge`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/types.h), which shall be explained later). In our implementation, a computational graph is an instance of [`CollectiveQueryPlan`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/collective_query_plan.h), which contains all the nodes and edges.

Each node may represent a range of data or an operation in the formula, and each node must be a typed [`Primitive`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/types.h), while subclasses of `Primitive` include access, filter, aggregate, etc. Here is a list of primitives:
- [`Access`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/access.h): it represents a range of data in the database, it can read from database (if its out-degree > 0) or write to database (if its in-degree > 0)
- Transform: transform converts one or two lists of data into a new list of data; [`UnaryTransform`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/unary_transform.h) only has one parameter (for example, SQRT); [`BinaryTransform`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/binary_transform.h) takes two parameters, (for example, +, -, *, and /)
- Aggregate: a [`SingleAggregate`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/single_aggregate.h) applies an operation on a list of data (for example, SUM is an aggregate with + operation); [`GroupAggregate`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/group_aggregate.h) is the group primitive form of `SingleAggregate`
- Filter: a [`SingleFilter`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/single_filter.h) applies a list of criteria to its parameters, and filters out rows that satisfies all criteria; [`GroupFilter`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/group_filter.h) is the group primitive form of `SingleFilter`
- [`Extend`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend.h): it is an abstract class, its subclasses are customized primitives
    - [`ExtendValue`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_value.h): a holder of a single scalar (could be a number or a string)
    - [`ExtendMedian`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_median.h): it takes a list and returns the median
    - [`Extend`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_seq_concat.h): it takes a list of strings and returns a concatenated string

All group primitives (`GroupFilter` and `GroupAggregate`) extend a [`Grouper`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/grouper.h) class. The `Grouper` class is a special primitive that merges a set of single primitives; it resolves the merging process (during query optimization) and evaluation of the set of single primitives.

All nodes in the graph are evaluated in topological order. Each `Primitive` has a `results_` field, which stores the evaluation result of the Primitive. 

`Edge` connects nodes and may include additional information about inter-node relationship. Note that an `Edge` must be `WriteEdge` iff. the end node of the edge is an `Access` instance.

Each `Edge` has a `offset_` field, which indicates which ranges of data in the `results_` field of in-node are fed into the out-node for evaluating out-node. For `WriteEdge`, a `write_offset_` field is used to indicate which ranges of data is written into the database. A [`StaticOffset`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/static_offset.h) is a holder of list of deterministic intervals, and they are determined before evaluation; a [`DynamicOffset`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/dynamic_offset.h) also holds the same information, but the intervals are calculated during evaluation (typically during evaluation of in-node). Note that the in-node of an edge with `DynamicOffset` must be a subclass of [`DynamicOffsetProvider`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/dynamic_offset_provider.h).

### File List

<!--
cpp/include/graph/collective_query_plan.h
cpp/include/graph/dynamic_offset.h
cpp/include/graph/dynamic_offset_provider.h
cpp/include/graph/operations.h
cpp/include/graph/static_offset.h
cpp/include/graph/types.h
-->

- [`cpp/include/graph/collective_query_plan.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/collective_query_plan.h)

- [`cpp/include/graph/dynamic_offset.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/dynamic_offset.h)

- [`cpp/include/graph/dynamic_offset_provider.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/dynamic_offset_provider.h)

- [`cpp/include/graph/operations.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/operations.h)

- [`cpp/include/graph/static_offset.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/static_offset.h)

- [`cpp/include/graph/types.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/graph/types.h)

<!--
cpp/include/primitives/access.h
cpp/include/primitives/binary_transform.h
cpp/include/primitives/extend.h
cpp/include/primitives/extend_median.h
cpp/include/primitives/extend_seq_concat.h
cpp/include/primitives/extend_value.h
cpp/include/primitives/group_aggregate.h
cpp/include/primitives/group_filter.h
cpp/include/primitives/grouper.h
cpp/include/primitives/single_aggregate.h
cpp/include/primitives/single_filter.h
cpp/include/primitives/unary_transform.h
-->

- [`cpp/include/primitives/access.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/access.h)

- [`cpp/include/primitives/binary_transform.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/binary_transform.h)

- [`cpp/include/primitives/extend.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend.h)

- [`cpp/include/primitives/extend_median.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_median.h)

- [`cpp/include/primitives/extend_seq_concat.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_seq_concat.h)

- [`cpp/include/primitives/extend_value.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/extend_value.h)

- [`cpp/include/primitives/group_aggregate.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/group_aggregate.h)

- [`cpp/include/primitives/group_filter.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/group_filter.h)

- [`cpp/include/primitives/grouper.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/grouper.h)

- [`cpp/include/primitives/single_aggregate.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/single_aggregate.h)

- [`cpp/include/primitives/single_filter.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/single_filter.h)

- [`cpp/include/primitives/unary_transform.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/primitives/unary_transform.h)


### Dependencies

`Access` primitives depend on Data Manager. `Access::Evaluate` calls functions and methods in Data Manager to read or write data from/to the database.

Evaluation of group primitives depends on Execution Algorithm. The `Evaluate` method selects execution algorithm, feeds data to the algorithm, and calls algorithm's evaluation method.

## Limitation and Improvement

- Cycle is not supported in the current system. For example, `B1:B1 = SUM(A1:A5),  A1:A1 = COS(A5:A5)` (see figure below for optimized graph). This shall be a new functionality. Omitted test cases are: `access_merge10.dot`, `access_merge11.dot`, and `access_merge6.dot` under `cpp/tests/optimization/graph_data`.
![Example](./Images/collective_query_plan_limitation_cycle_example.png)

- Binary transform evaluation with scalar operand has not been tested. For example, `A1:A100 + 1`. See `cpp/include/primitives/binary_transform.h`

- Performance might be improved by reducing copying input data when evaluating each node. See `Primitive:GetAllMergedData` in `cpp/include/graph/types.h` and `GroupAggregate::GetData` in `cpp/include/primitives/group_aggregate.h`. Both of these functions copy input data, which might be avoided by using the `Iterable` class in `cpp/include/util/util.h`.

- In `Access::Evaluate`, results_ is read from sheet and overwritten by parent nodes; this might be improved by firstly flagging which intervals should be read from sheet and which read from parent nodes and then copying data. See `cpp/include/primitives/access.h`.

- Many test cases are not strong enough to identify hidden bugs: most nodes have only one child after optimization. See `cpp/tests/optimization_evaluation/graph_data/*.dot`.

## Related Pull Requests

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/69

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/52

