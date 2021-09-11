## Introduction

**Evaluator** provides a list of algorithms for [**CollectiveQueryPlan**](Collective-Query-Plan) to evaluate groupers. 
A grouper is a node resolving the computation of a set of nodes in the collective query plan.
It is the mechanism in our framework to utilize shared computation and execute them efficiently and jointly.
While [**CollectiveQueryPlan**](Collective-Query-Plan) focuses on handling the massive graph structure and the complicated dependencies between spreadsheet formulae to form groupers,
**Evaluator** focuses on abstracted problems of how to evaluate a set of primitives of the same type most efficiently without worrying about their dependencies and relationships.

## Description

### Notation Map
Below is a map between a list of concepts(they are classes or important functions) we will introduce and their location in the system.
* **Algorithm** ( [cpp/include/evaluation/algorithm/algorithm.h][algorithm])
* **FilterAlgorithm** ( [cpp/include/evaluation/algorithm/filter_algorithm.h][filter_algorithm])
* **AggregateAlgorithm** ( [cpp/include/evaluation/algorithm/aggregate_algorithm.h][aggregate_algorithm])
* **BruteForceAggregate** ( [cpp/include/evaluation/algorithm/brute_force_aggregate.h][brute_force_aggregate])
* **RunningTotalAggregate** ( [cpp/include/evaluation/algorithm/running_total_aggregate.h][running_total_aggregate])
* **UnionFindAggregate** ( [cpp/include/evaluation/algorithm/union_find_aggregate.h][union_find_aggregate])
* **BruteForceFilter** ( [cpp/include/evaluation/algorithm/brute_force_filter.h][brute_force_filter])
* **SortedByHashFilter** ( [cpp/include/evaluation/algorithm/sorted_by_hash_filter.h][sorted_by_hash_filter])
* **SortedFilter** ( [cpp/include/evaluation/algorithm/sorted_filter.h][sorted_filter])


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

* [cpp/include/evaluation/algorithm/aggregate_algorithm.h][aggregate_algorithm]
* [cpp/include/evaluation/algorithm/algorithm.h][algorithm]
* [cpp/include/evaluation/algorithm/brute_force_aggregate.h][brute_force_aggregate]
* [cpp/include/evaluation/algorithm/brute_force_filter.h][brute_force_filter]
* [cpp/include/evaluation/algorithm/filter_algorithm.h][filter_algorithm]
* [cpp/include/evaluation/algorithm/running_total_aggregate.h][running_total_aggregate]
* [cpp/include/evaluation/algorithm/sorted_by_hash_filter.h][sorted_by_hash_filter]
* [cpp/include/evaluation/algorithm/sorted_filter.h][sorted_filter]
* [cpp/include/evaluation/algorithm/union_find_aggregate.h][union_find_aggregate]

### Dependencies

**Evaluator** interacts with only [**CollectiveQueryPlan**](Collective-Query-Plan).
**Algorithm**s in **Evaluator** are called by ``graph::Primitive::Evaluate()`` method in [**CollectiveQueryPlan**](Collective-Query-Plan).
To evaluate a grouper, ``graph::Primitive::Evaluate()`` is responsible for preparing input data and select a proper **Algorithm**.
And **Algorithm** do the job of computation.

## Limitation and Improvement

1. Currently **SortedByHashFilter** and **SortedFilter** support resolving filters on only one single column. For example, the following two formulae: 
    * ``FILTER(A1:A5, A1:A5 < 5, B1:B5 <6)``
    * ``FILTER(A1:A5, A1:A5 > 4, B1:B5 >3)``

    can not be handled together as they have criteria on multiple columns.

    To overcome this limitation, algorithms in **SortedFilter** need to be upgraded to a multi-dimensional data structure like kd-tree.
    And algorithms in **SortedByHashFilter** can be changed by updating the number of hash tables.
    
    Please note that the following formulae are supported:
    * ``FILTER(A1:A5, A1:A5 < 5, A1:A5 <6)``
    * ``FILTER(A1:A5, A1:A5 > 4, A1:A5 >3)``

2. Currently **SortedByHashFilter** and **SortedFilter** requires the input data column to be exactly the same. For example, the following two formulae: 
    * ``FILTER(A1:A4, A1:A4 < 5)``
    * ``FILTER(A1:A5, A1:A5 > 4)``

    can not be handled together as ``A1:A4`` and ``A1:A5`` are different.

    To overcome this limitation, algorithms in **SortedFilter** need to be upgraded to a multi-dimensional data structure like kd-tree.
    And more implementation details need to be added to **SortedByHashFilter** to handle different cases.

3. Currently **SortedFilter** will reorder the original data. Thus order sensitive filter function can not be implemented by **SortedFilter**. When we directly output the result of FILTER to a range (e.g., ``B1:B5 = FILTER(A1:A5, A1:A5 < 5, A1:A5 <6)``), the filter is order-sensitive and the data after filtering need to be kept in the original order. However, in most of the cases, when the results of filters are passed to an Aggregate (e.g., ``B1 = SUM(FILTER(A1:A5, A1:A5 < 5, A1:A5 <6))``), the order is unimportant and **SortedFilter** can be used.

    To overcome this limitation,  there needs to be a new type of primitive called order-sensitive filter.
    New algorithms are needed and [**Parser**](Parser-and-Decomposer) needs to distinguish order-sensitive filters and normal filters during decomposition.

## Related Pull Requests

https://github.com/DataSpread-Workbench/DataspreadBackend/pull/53

[cloud-hosted site][siteinfo]

[siteinfo]: http://www.dataspread.io:3002/
[aggregate_algorithm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/aggregate_algorithm.h
[algorithm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/algorithm.h
[brute_force_aggregate]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/brute_force_aggregate.h
[brute_force_filter]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/brute_force_filter.h
[filter_algorithm]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/filter_algorithm.h
[running_total_aggregate]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/running_total_aggregate.h
[sorted_by_hash_filter]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/sorted_by_hash_filter.h
[sorted_filter]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/sorted_filter.h
[union_find_aggregate]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/evaluation/algorithm/union_find_aggregate.h