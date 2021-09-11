## Introduction

This page is used to explain some detailed implementation of `GroupAggregate` and `GroupFilter`.

## `GroupAggregate`

Each `GroupAggregate` is bound with a single operator (which means, the `SingleAggregate` nodes that constitute the `GroupAggregate` have the same operator). The operator might have inverse (for example, `-` is the inverse of `+`) and it might be relation-like. Judging from the type of the operator, there might be different algorithms that can accelerate the evaluation of `GroupAggregate`. These algorithms are described in [the Evaluator Page](Evaluator).

When evaluating a `GroupAggregate`, we check the type of the operator and create a list of available algorithms. We then estimate the time consumption of these algorithms and select the best one. Finally, we run the optimal algorithm.

## `GroupFilter`

Like `GroupAggregate`, we have different types of filters and different algorithms that might accelerate the evaluation. 

Currently there are three filters that can be applied to algorithms: 
1. equal filter (with only `=` operator)
2. ranged filter (with `=`, `>=`, `<=`, `<`, `>` only)
3. and general filter (with other types of operator). 

And there are three algorithms:
1. `SortedByHashFilter`: it supports only equal filters
2. `SortedFilter`: it supports equal filters and ranged filters
3. `BruteForceFilter`: it supports all filters

Note that filter `i` can be applied to algorithm `j`, where `j <= i`. 

When evaluating `GroupFilter`, we first group all the filters by the above filter types, and then we enumerate all possible maps from filter types to algorithms. (In our implementation we call each map a "plan" or "application plan"). Each plan is a vector of `FilterAlgorithmApplication`, which is a container that binds an algorithm to a set of filters. We estimate the time consumption of each of these plans and executes the best one.

Note: it can be proven that we can trim the set of all possible plans by only considering an "ordered" partition of the filter types, and for each element of the partition (which is a non-empty set of filter types) applies filters of these filter types to the algorithm corresponding to the most general filter type. For example, in the current implementation all ordered partitions and applied algorithms are 

|Ordered partition of filters (in indices)| Algorithm index|
|:---:|:---:|
|{{1}, {2}, {3}}|{1, 2, 3}|
|{{1, 2}, {3}}|{2, 3}|
|{{1}, {2, 3}}|{1, 3}|
|{{1, 2, 3}}|{3}|


