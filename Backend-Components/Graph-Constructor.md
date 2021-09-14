## Introduction

The Graph Constructor component can be divided into two sub-components which are parser and decomposer.
They are used to parse the formula string into function nodes and translate those nodes into a graph that CollectiveQueryPlan accepts. Decomposer is used to decompose all nodes in the given subtree according to the replacements defined. Parser parses the formula into an AST with the proper execution order. 

## File List

[pkg/parser/parser.go](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/parser/parser.go)\
[pkg/decomposer/decomposer.go](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/decomposer/decomposer.go)\
[pkg/parser/replacement.txt](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/decomposer/replacements.txt)


## Description

*Parser.go* contains function `Parse()` will parse the formula into an AST, each node can be of type int64, float64, string, *rangeReference, *cellReference, operation (*operationNode), and function (*functionNode). The function will go through the formula string char by char and queue up each portion. For example, the formula SUM(A1:A6) will be traversed char by char: S -> U -> M -> (, etc. then queued up into 'SUM', '(', 'A1:A6', ')' and each will be stored into *tempString*, and each component will be organized by operation priority defined in the *opPriority*. In the example above, 'SUM' and 'A1:A6' will be queued up into nodes (but 'A1:A6' will take priority due to the '()'). \
(Note that `CellReferenceValidator()` and `RangeReferenceValidator()` are self-created validators that check if the input is the **cell** and **rangeReference** format that dataspread accepts.)

*Decomposer.go* contains function `Init()` that initializes formula that is currently supported by the DataSptread, which are stored in the file *replacement.txt*. The function will parse the lefthand-side (defined as lhs) and the righthand-side (defined as rhs) for each supporting formula. `DecomposeTree()` will decompose the Tree previously created into an organized tree by operation and function (which the function is organized by function `decomposerFunc()` in the same file) 

### Dependencies

`StartWebServer()` under webserver.go will first initialize the *replacement.txt*. `OpenDataSpread()`, `insertColumn()`, or `updateCell()` under *routes.go* will begin the formula decompose and parse process (calling of `EvaluateAll()` or `EvaluateNecessary()` under *formulaScheduler.go*), which the decomposer and parser is used. After the formula is translated into an AST, `transferPrimitiveAST()` under *transfer.go* will transfer the AST into Graph_Node, which is the equivalent of c++ structure Graph::Node. Then the formula is optimized and evaluated under CollectiveQueryPlan and the result is updated in `EvaluateAll()` or `EvaluateNecessary()`.

## Limitation and Improvement

- The current decomposer and parser (and transfer) are under go files, which will need to transfer to the c++ end to improve the performance and connect with **formula_data_model**
- Documentation is needed for parser and decomposer
- Basic test is needed for parser and decomposer
- We can only parse self-defined cellReference or rangeReference ((A1:A10) for example, but cannot parse (A:A)), any other form is not accepted by our system.
- Only a few of the functions are supported in the spreadsheet (see [link](https://docs.google.com/spreadsheets/d/14Falpjuy3rH2u-2DkVqmY6Js0sYqdnMpMH0jQ1V85jE/edit?usp=sharing) for all the formulas supported by the dataspread)

## Related Pull Requests

N/A