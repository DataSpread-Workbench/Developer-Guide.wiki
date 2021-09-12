Dataspread Workbench system can be divided into 3 parts: [**front-end**][dataspreadfrontend], [**middle-end**][dataspreadbackend], and [**back-end**][dataspreadbackend]. Here we will give an overview of them.

## FrontEnd

The front-end is written in JavaScript, mainly responsible for interacting with users and converting user operations into requests.
The front-end code is located in the front-end repository https://github.com/Dataspread Workbench/DataspreadFrontend.
@Zhenyu

## MiddleEnd and Backend

### Overview

The middle-end and back-end are located in the back-end repository https://github.com/Dataspread Workbench/DataspreadBackend.
Below is a brief description of each folder in the back-end repository:

* [cmd][cmd]: this folder contains the main files for initiating the system.
* [cpp][cpp] : this folder contains all the back-end code written in C++.
* [dbdata][dbdata] : this folder stores the relationship between database tables and the dataspreads.
* [docs][docs] : this folder is out-dated, will be removed soon.
* [userdata][userdata] : this folder stores the user information as an array of username and password pairs for the Dataspread Workbench credentials.
* [scripts][scripts] : @yunqian
* [pkg][pkg] : this folder contains all the components of the middle-end which is written Go.

### MiddleEnd

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.
The middle-end code is located in the [pkg][pkg] folder of the back-end repository.
Below is a brief description of each folder in the middle-end :

* [pkg/decomposer][decomposer]: this contains the decomposer code which is part of the [**Parser**](Parser-and-Decomposer) component.
* [pkg/formula][formula]
* [pkg/formulascheduler][formulascheduler]
* [pkg/parser][parser]
* [pkg/payload][payload]
* [pkg/routes][routes]
* [pkg/transfer][transfer]
* [pkg/utils][utils]
* [pkg/webserver][webserver]

### BackEnd

The back-end is written in C++, mainly responsible for performing intensive computation.
The back-end code is located in the cpp folder of the back-end repository https://github.com/Dataspread Workbench/DataspreadBackend.

* [cpp/apps][apps]
* [cpp/cmake-build-debug][cmake-build-debug]
* [cpp/docs][docs]
* [cpp/extern][extern]
* [cpp/include][include]
* [cpp/src][src]
* [cpp/tests][tests]


* [cpp/include/data_manager][data_manager]
* [cpp/include/evaluation][evaluation]
* [cpp/include/graph][graph]
* [cpp/include/memory][memory]
* [cpp/include/operators][operators]
* [cpp/include/optimization][optimization]
* [cpp/include/primitives][primitives]
* [cpp/include/swig_interface][swig_interface]
* [cpp/include/util][util]

## Middle End

![Architecture](./Images/SystemArch.png)

Dataspread Workbench system can be further divided into the following components, with a relationship shown in the figure above:
* **FrontEnd**: Interact with users and convert user operations into requests(To be improved by Zhenyu)
* [**Scheduler**](Formula-Scheduler): Whenever there is an update on cells, [**Scheduler**](Formula-Scheduler) will automatically collect a set of formulae to be reevaluated and schedule the computation. 
[**Parser**](Parser-and-Decomposer) is called to construct an initial plan. 
Then [**CollectiveQueryPlan**](Collective-Query-Plan) is called to evaluate those formulae. 
Finally, The results after evaluation will be collected from [**DataManager**](Data-Manager).
* [**Parser**](Parser-and-Decomposer): Transform a set of formulae presented as strings into an abstract syntax tree. Then further decompose the tree into a graph of _primitives_(building blocks to white box spreadsheet formulae) which we called a _collective query plan_.
* [**CollectiveQueryPlan**](Collective-Query-Plan): A graph structure consists of primitives. Each primitive is computed by its corresponding [**Evaluator**](Evaluator). After a [**CollectiveQueryPlan**](Collective-Query-Plan) is evaluated, the results will be updated through [**DataManager**](Data-Manager).
* [**Optimizer**](Formula-Optimizer): Manipulate and transform a [**CollectiveQueryPlan**](Collective-Query-Plan) to the one with best efficiency based on the cost model defined in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [**Evaluator**](Evaluator): Contains a list of algorithms to evaluate primitives jointly.
* [**DataManager**](Data-Manager): Keep and manage data in both memory and disks. 
It provides necessary data to [**CollectiveQueryPlan**](Collective-Query-Plan) during formulae evaluation.
Then send the updated cells/results to [**Scheduler**](Formula-Scheduler).

## Example

Here we illustrate how each component works by demonstrating the steps involved in evaluating ``B1 = SUM(A1:A100)``.

1. **FrontEnd**: Users interact with the front-end and type ``= SUM(A1:A100)`` in ``B1``. Then a request to update cell ``B1`` will be sent to [**Scheduler**](Formula-Scheduler).
2. [**Scheduler**](Formula-Scheduler): Collect all the formulae depend on ``B1`` and send them to [**Parser**](Parser-and-Decomposer). In this example, there is only one formula which is ``B1 = SUM(A1:A100)``.
3. [**Parser**](Parser-and-Decomposer): First decompose ``B1 = SUM(A1:A100)`` into an AST consists of nodes ``B1``, ``SUM`` and ``A1:A100``. 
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
14. **FrontEnd**: Reflect the updated cells in the user interface.



[dataspreadfrontend]: https://github.com/Dataspread Workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/Dataspread Workbench/DataspreadBackend


[cmd]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cmd
[cpp]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp
[dbdata]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/dbdata
[docs]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/docs
[pkg]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg
[userdata]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/userdata
[scripts]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/scripts

[apps]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/apps
[cmake-build-debug]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/cmake-build-debug
[docs]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/docs
[extern]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/extern
[include]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include
[src]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/src
[tests]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/tests


[data_manager]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/data_manager
[evaluation]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/evaluation
[graph]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/graph
[memory]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/memory
[operators]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/operators
[optimization]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/optimization
[primitives]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/primitives
[swig_interface]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/swig_interface
[util]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/cpp/include/util

[decomposer]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/decomposer
[formula]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/formula
[formulascheduler]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/formulascheduler
[parser]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/parser
[payload]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/payload
[routes]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/routes
[transfer]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/transfer
[utils]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/utils
[webserver]: https://github.com/Dataspread Workbench/DataspreadBackend/blob/master/pkg/webserver
