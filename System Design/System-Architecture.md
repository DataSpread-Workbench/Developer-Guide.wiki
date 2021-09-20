
## Overview

Dataspread-workbench system can be divided into 3 parts: [**front-end**][dataspreadfrontend], [**middle-end**][dataspreadbackend], and [**back-end**][dataspreadbackend].

The front-end is written in JavaScript, mainly responsible for interacting with users and converting user operations into requests.

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.

The back-end is written in C++, mainly responsible for performing intensive computation.

## Components

![Architecture](./Images/SystemArch.png)

Dataspread-workbench system can be further divided into the following components, with a relationship shown in the figure above:
* [**InteractiveComponent**](Interactive-Component): This component interacts with users directly. Every element we can see on the website is a sub-component from [**Interactive Component**](Interactive-Component).
* [**API**](API): This component includes the design of all APIs and the handling of all HTTP results exchanged between the front-end and the middle-end.
* [**Scheduler**](Formula-Scheduler): Whenever there is an update on cells, [**Scheduler**](Formula-Scheduler) will automatically collect a set of formulae to be reevaluated and schedule the computation. 
[**GraphConstructor**](Graph-Constructor) is called to construct an initial plan. 
Then [**CollectiveQueryPlan**](Collective-Query-Plan) is called to evaluate those formulae. 
Finally, The results after evaluation will be collected from [**DataManager**](Data-Manager).
* [**GraphConstructor**](Graph-Constructor): Transform a set of formulae presented as strings into an abstract syntax tree. Then further decompose the tree into a graph of _primitives_(building blocks to white box spreadsheet formulae) which we called a _collective query plan_.
* [**CollectiveQueryPlan**](Collective-Query-Plan): A graph structure consists of primitives. Each primitive is computed by its corresponding [**Evaluator**](Evaluator). After a [**CollectiveQueryPlan**](Collective-Query-Plan) is evaluated, the results will be updated through [**DataManager**](Data-Manager).
* [**Optimizer**](Formula-Optimizer): Manipulate and transform a [**CollectiveQueryPlan**](Collective-Query-Plan) to the one with best efficiency based on the cost model defined in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [**Evaluator**](Evaluator): Contains a list of algorithms to evaluate primitives jointly.
* [**DataManager**](Data-Manager): Keep and manage data in both memory and disks. 
It provides necessary data to [**CollectiveQueryPlan**](Collective-Query-Plan) during formulae evaluation.
Then send the updated cells/results to [**Scheduler**](Formula-Scheduler).

## Example

Here we illustrate how each component works by demonstrating the steps involved in evaluating ``B1 = SUM(A1:A100)``.

1. [**InteractiveComponent**](Interactive-Component): Users interact with the cell component in [**InteractiveComponent**](Interactive-Component) and type ``= SUM(A1:A100)`` in ``B1``. Then a HTTP request of update cell ``B1`` will be sent to [**Scheduler**](Formula-Scheduler).
2. [**Scheduler**](Formula-Scheduler): Collect all the formulae depend on ``B1`` and send them to [**GraphConstructor**](Graph-Constructor). In this example, there is only one formula which is ``B1 = SUM(A1:A100)``.
3. [**GraphConstructor**](Graph-Constructor): First decompose ``B1 = SUM(A1:A100)`` into an AST consists of nodes ``B1``, ``SUM`` and ``A1:A100``. 
Then decompose ``SUM`` into primitives ``Aggregate(+)``.
Finally, return the resulted collective query plan to [**Scheduler**](Formula-Scheduler).
4. [**Scheduler**](Formula-Scheduler): Call the evaluate method in [**CollectiveQueryPlan**](Collective-Query-Plan) to perform formulae evaluation.
5. [**CollectiveQueryPlan**](Collective-Query-Plan): Call [**Optimizer**](Formula-Optimizer) to transform the initial plan into an optimal one.
6. [**Optimizer**](Formula-Optimizer): Find shared computations in the plan and optimize them. In this example, there is only one formula and no shared computation. Thus the optimal plan is the same as the initial one which is ``A1:A100 -> Aggregate(+) -> B1``
7. [**CollectiveQueryPlan**](Collective-Query-Plan): Evaluate primitives in the graph in topological order. It first communicates with [**DataManager**](Data-Manager) to get data in ``A1:A100``. 
8. [**DataManager**](Data-Manager): Query the underlying data models and return values in ``A1:A100``
9. [**CollectiveQueryPlan**](Collective-Query-Plan): Prepare input data from the output of node ``A1:A100`` and feed it to [**Evaluator**](Evaluator) to evaluate ``Aggregate(+)``. 
10. [**Evaluator**](Evaluator): Taking the input data, the values of ``A1:A100`` and compute the sum of them.
11. [**CollectiveQueryPlan**](Collective-Query-Plan): Write the output of node  ``Aggregate(+)`` to ``B1`` through [**DataManager**](Data-Manager).
12. [**DataManager**](Data-Manager): Update the underlying data models to write the result to ``B1``
13. [**Scheduler**](Formula-Scheduler): Fetch the updated cells from [**DataManager**](Data-Manager) and return them to the front-end
14. [**InteractiveComponent**](Interactive-Component): Reflect the updated cells in the user interface.



[dataspreadfrontend]: https://github.com/DataSpread-Workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/DataSpread-Workbench/DataspreadBackend


