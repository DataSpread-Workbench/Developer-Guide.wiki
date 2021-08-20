## Introduction

Our system will support nearly 500 functions, each of which could be decomposed into formulae consists of operators and primitives. Thus, the operator is one of the smallest units, and their implementation forms the foundation for the massive function support. Operators, in general, perform operations. For example, the type of operator can be basic or complex mathematical operations, string concat, or obtaining the system's time. Additionally, operators enhances the extensibility of our system's function library. Combined with various powerful primitives, we can always develop new operators to support new functions.

## Description

~ 300 words

### File List
```
cpp/include/operators
├── binary_impls
│   ├── closed_numeric_binary_operator.h
│   ├── comparison_operator.h
│   ├── concat_operator.h
│   ├── modulus_operator.h
│   ├── numeric_binary_operator.h
│   └── permut_operator.h
├── unary_impls
│   ├── constant_1.h
│   ├── factorial_operator.h
│   ├── float_unary_operator.h
│   ├── implicit_type_converter.h
│   └── square_operator.h
├── binary_operator_decl.h
├── binary_operator.h
├── closed_binary_operator_decl.h
├── closed_binary_operator.h
├── operators.h
├── typeless_operators.h
└── unary_operator.h
```

### Dependencies

Describe how the current component interacts with others.

## Limitation and Improvement

Detailed descriptions for each limitation and possible improvement. Use example to illustrate when possible.

## Related Pull Requests

List all the pull requests related to the current component.