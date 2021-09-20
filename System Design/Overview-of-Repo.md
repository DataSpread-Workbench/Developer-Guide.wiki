Dataspread Workbench system can be divided into 3 parts: [**front-end**][dataspreadfrontend], [**middle-end**][dataspreadbackend], and [**back-end**][dataspreadbackend]. Here we will give an overview of them.

## Frontend

The frontend is written in JavaScript and TypeScript, mainly responsible for interacting with users and converting user operations into requests.
The frontend code is located in the front-end repository https://github.com/dataspread-workbench/DataspreadFrontend.

Below is a brief description of each folder and files in the front-end repository:

* [`src/App.js`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/App.js): This is the main entrance of the frontend and the root component that serves as a container of all "subpages".
* [`src/components`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/components): This folder contains a list of sub-folders, each of which is a component (either a page or a view component).
* [`src/state`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/state): It contains all [react recoil states](https://recoiljs.org/), which can be deem as "global variables" accessible by all components. These states can help flatten the component tree, allowing communication between any two nodes in the component tree. 
* [`src/utils/api`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/api): this folder contains actions bound with API calls.
* [`src/utils/colors`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/colors): this folder contains predefined colors and helper functions for retrieving colors.
* [`src/utils/hooks`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/hooks): this folder contains higher level actions that are not bound with API calls (i.e., these actions would call actions in `src/utils/api` as subroutine).
* [`src/utils/spreadsheet_utils`](https://github.com/DataSpread-Workbench/DataspreadFrontend/blob/master/src/utils/spreadsheet_utils): this folder contains helper functions and data types for the spreadsheet.


## Middle-end and Backend

### Overview

The middle-end and back-end are located in the back-end repository https://github.com/dataspread-workbench/DataspreadBackend.
Below is a brief description of each folder in the back-end repository:

* [`cmd`][cmd]: this folder contains the main files for initiating the system.
* [`cpp`][cpp] : this folder contains all the back-end code written in C++.
* [`dbdata`][dbdata] : this folder stores the relationship between database tables and the dataspreads.
* [`docs`][docs] : this folder is out-dated, will be removed soon.
* [`userdata`][userdata] : this folder stores the user information as an array of username and password pairs for the Dataspread Workbench credentials.
* [`scripts`][scripts] : this folder contains some bash scripts or python scripts that might be useful in deployment, development, and debugging. Currently the folder only contains a python project that converts formulae into computational graphs in GraphViz format (see its readme).
* [`pkg`][pkg] : this folder contains all the components of the middle-end which is written Go.

### Middle-end

The middle-end is written in Go, mainly responsible for handling HTTP requests and interacting with the back-end to resolve them.
The middle-end code is located in the [`pkg`][pkg] folder of the back-end repository.
Below is a brief description of each folder in the middle-end :
1. [**GraphConstructor**](Graph-Constructor)
    * [`pkg/decomposer`][decomposer]: this contains the decomposer code in [**GraphConstructor**](Graph-Constructor).
    * [`pkg/parser`][parser]: this contains the parser code in [**GraphConstructor**](Graph-Constructor).
2. [**Scheduler**](Formula-Scheduler)
    * [`pkg/formula`][formula]: this contains the definition of the formula of the [**Scheduler**](Formula-Scheduler) component.
    * [`pkg/formulascheduler`][formulascheduler]: this contains the main logic for the [**Scheduler**](Formula-Scheduler) component.
3. [**Swig-Interface**](Swig-Interface)
    * [`pkg/transfer`][transfer]: this contains all the interfaces from the C++ back-end.
4. Front-end related component         
    * [`pkg/routes`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/routes/routes.go): this includes functions that process the frontend requests and communicate with the backend (by calling backend functions).
    * [`pkg/payload`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/payload/payload.go): this contains data structures that serve as payloads and headers for the API requests in the webserver.
    * [`pkg/utils`](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/utils/utils.go): this includes utility functions that are used by functions handling API requests.

### Backend

The back-end is written in C++, mainly responsible for performing intensive computation.
The back-end code is located in the cpp folder of the back-end repository https://github.com/dataspread-workbench/DataspreadBackend.
Below is a brief description of each folder in the back-end :

* [`cpp/cmake-build-debug`][cmake-build-debug]: this is the output folder for compiling our system.
* [`cpp/docs`][docs]: this contains the configuration for doxygen, a tool help us generate document automatically from the comments.
* [`cpp/extern`][extern]: this contains the external source code we are using. 
Currently we have introduced json.hpp for json operation and catch.hpp for unit test.
* [`cpp/include`][include]: this is the folder for all the declaration files(.h files). 
Here you can find all the components in our back-end.
* [`cpp/src`][src]: this is the folder for all the source files(.cpp files). 
* [`cpp/tests`][tests]: this holds the code for unit tests. 


The include folders contains all the components in the back-end.
Below is a mapping from the folder to the  component:

* [`cpp/include/data_manager`][data_manager]: [**DataManager**](Data-Manager).
* [`cpp/include/evaluation`][evaluation]: [**Evaluator**](Evaluator).
* [`cpp/include/graph`][graph]: It defines the graph structure of [**CollectiveQueryPlan**](Collective-Query-Plan).
* [`cpp/include/memory`][memory]: this is suppouse to be the component for memory management. It has not been developed yet.
* [`cpp/include/operators`][operators]: A subcomponent [**Operator**](Operator) in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [`cpp/include/optimization`][optimization]: [**Optimizer**](Formula-Optimizer).
* [`cpp/include/primitives`][primitives]: It defines different types of nodes in [**CollectiveQueryPlan**](Collective-Query-Plan).
* [`cpp/include/swig_interface`][swig_interface]: [**Swig-Interface**](Swig-Interface)
* [`cpp/include/util`][util]: It provides util functions for all the components above.


[dataspreadfrontend]: https://github.com/dataspread-workbench/DataspreadFrontend
[dataspreadbackend]: https://github.com/dataspread-workbench/DataspreadBackend


[cmd]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cmd
[cpp]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp
[dbdata]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/dbdata
[docs]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/docs
[pkg]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg
[userdata]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/userdata
[scripts]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/scripts

[apps]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/apps
[cmake-build-debug]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/cmake-build-debug
[docs]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/docs
[extern]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/extern
[include]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include
[src]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/src
[tests]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/tests


[data_manager]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/data_manager
[evaluation]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/evaluation
[graph]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/graph
[memory]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/memory
[operators]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/operators
[optimization]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/optimization
[primitives]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/primitives
[swig_interface]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/swig_interface
[util]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/cpp/include/util

[decomposer]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/decomposer
[formula]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/formula
[formulascheduler]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/formulascheduler
[parser]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/parser
[payload]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/payload
[routes]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/routes
[transfer]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/transfer
[utils]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/utils
[webserver]: https://github.com/dataspread-workbench/DataspreadBackend/blob/master/pkg/webserver
