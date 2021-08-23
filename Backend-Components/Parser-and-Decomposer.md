## Introduction

Parser and Decomposer will accept the user input formula and parse it into a Tree-like graph for later evaluation in Collective Query Plan. Decomposer is used to initialize the formula supported in the replacement.txt and compare those with the user input. Parser parses the formula into an AST with the proper execution order. 

## Description

~ 300 words

### File List

Parser.go
decomposer.go
formula.go.

### Dependencies

*StartWebServer()* under webserver.go will first initialize the *replacement.txt*. *OpenDataSpread()*, *insertColumn()*, or *updateCell()* under *routes.go* will begin the formula decompose and parse process (calling of *EvaluateAll()* or *EvaluateNecessary()* under *formulaScheduler.go*), which the decomposer and parser is used. After the formula is translated into an AST, *transferPrimitiveAST()* under *transfer.go* will transfer the AST into Graph_Node, which is the equivalent of c++ structure Graph::Node. Then the formula is optimized and evaluated under CollectiveQueryPlan and the result is updated in *EvaluateAll()* or *EvaluateNecessary()*.

## Limitation and Improvement

The current decomposer and parser (and transfer) are under go files, which will need to transfer to the c++ end to improve the performance.

## Related Pull Requests
(List all the pull requests related to the current component.)
None. 