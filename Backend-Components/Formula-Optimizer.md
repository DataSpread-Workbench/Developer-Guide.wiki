## Introduction

After a computational graph (i.e., [`CollectiveQueryPlan`](Collective-Query-Plan)) is generated, the query plan is optimized. To optimize an instance of `CollectiveQueryPlan`, we use the class **`QueryOptimizer`**. Simply use 
```
optimizer = QueryOptimizer(query_plan);
optimizer.optimize();
```

Please refer to Lu's paper Query Optimization for the pseudo-code of optimization's algorithm.

## Description

### Notation Map

- **QueryOptimizer** [`cpp/include/optimization/query_optimizer.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/optimization/query_optimizer.h)

### Concepts and Detailed Description

> Note: in the implementation we refer to a node's in-nodes as its parents, and its out-nodes as its children.

In the current implementation, query optimization has the following steps:

1. Call `QueryOptimizer::MergeStartNodes`. This step aims at merging `Access` nodes and preparing for the next step.
2. Call `QueryOptimizer::MergeChildren` for each Primitive (except `ExtendValue`) in the query plan in topological order. This step aims at: rotating intermediate `Access` nodes so that all its children are connected to its parent directly (in this way the write access has no children); merging mergeable aggregate and filters into group aggregates and group filters; grouping mergeable transforms by redirecting its parents and children while calculating the offsets.

Note that `QueryOptimizer::PushAndCollapseFilters` is deprecated in future optimization algorithms, and thus it is an empty interface that has not been implemented.

#### `QueryOptimizer::MergeStartNodes`

This method handles all start nodes.
It firstly merges all "mergeable" `Access` nodes. Two or more `Access` nodes are "mergeable" if:
1. They have the same column
2. Their ranges of rows are overlapping, i.e., the union of the ranges of rows is a continuous interval.

Meanwhile, it calls the `NotifyInputAvailable` method of all out-nodes of `ExtendValue` Primitives.

Also, it puts all `Access` nodes (with in-degree = 0) into a `traverse_queue_`. This queue is used in `QueryOptimizer::MergeChildren` for maintaining the topological order.

#### `QueryOptimizer::MergeChildren`

This method takes a node as parameter.

This method does the following things: 
1. It checks whether each child node of the parameter is `Access` node. If yes, then it "rotates" all children of the `Access` node (these children are grandchildren of the parameter) so that they become the parameter's children. The process is implemented with `QueryOptimizer::Rotate` 
2. It checks if children nodes can be merged (using a classification string as in Lu's paper, or equivalently, the `unique_string` as in source code). If yes, then the children nodes are merged.
3. Add the parameter's children to the `traverse_queue_`.

### File List

- [`cpp/include/optimization/query_optimizer.h`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/optimization/query_optimizer.h)

### Dependencies

This component alters the graph in `CollectiveQueryPlan`; thus it depends on `CollectiveQueryPlan` and extends query plan's dependencies. 


## Limitation and Improvement

Also see Limitation of `CollectiveQueryPlan`

- Push filter to the left is not implemented (this would never be implemented because this optimization strategy is deprecated in future design of the system). See `cpp/include/optimization/query_optimizer.h`, at `QueryOptimizer::PushAndCollapseFilters`. Omitted test case: `cpp/tests/optimization/graph_data/filter_m1.dot`.

- Cycle is not supported in the current system, see [CollectiveQueryPlan's wiki](Collective-Query-Plan) for more detail. In the current implementation nodes in cycles would be omitted by the optimizer, and this may induce unexpected behavior or errors; future implementations should handle cycles correctly. Omitted test cases are: `access_merge10.dot`, `access_merge11.dot`, and `access_merge6.dot` under `cpp/tests/optimization/graph_data`.

- Merge parent filter with children filter is not implemented. For example, `FILTER(FILTER(A1:A10, <20, >5), >10)`. In the current implementation these filters would not be merged, but in future implementations they can be merged into `FILTER(A1:A10, <20, >10)`. See `cpp/include/optimization/query_optimizer.h`. Omitted test case: `cpp/tests/optimization/graph_data/filter_m5.dot`.

- Merging extend values is not implemented. For example, merge `ExtendValue(1)` and `ExtendValue(1)` into a single `ExtendValue` primitive. In the current implementation they are not merged, and they could be merged in future implementations, if needed. Please recheck whether this feature is necessary. See `cpp/include/optimization/query_optimizer.h`. Omitted test case: `cpp/tests/optimization/graph_data/filter_m8_1.dot`.

- Merging filters with overlapping ranges is not supported. For example, merging `FILTER(A1:A100, A1:A100 > 10)` and `FILTER(A51:A150, A51:A150 > 10)` is not supported. In the current implementation these filters would not be merged, but they can be merged in future implementations. See `cpp/include/optimization/query_optimizer.h`. Omitted test cases: `stress_filter_3.dot` and `stress_filter_4.dot` under `cpp/tests/optimization_evaluation/graph_data`.

- Many test cases are not strong enough to identify hidden bugs: most nodes have only one child after optimization. See `cpp/tests/optimization/graph_data/*.dot`. 

## Related Pull Requests

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/69

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/66 (this PR is deprecated)

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/42

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/30

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/29

