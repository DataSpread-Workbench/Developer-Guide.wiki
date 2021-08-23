## Introduction

Our system will support nearly 500 functions, each of which could be decomposed into formulae consists of operators and primitives. Thus, the operator is one of the smallest units, and their implementation forms the foundation for the massive function support. Operators, in general, perform operations. For example, the type of operator can be basic or complex mathematical operations, string concat, or obtaining the system's time. Additionally, operators enhances the extensibility of our system's function library. Combined with various powerful primitives, we can always develop new operators to support new functions.

## Description

Currently, 26 operators have been implemented in code. For more information, see the file `cpp/include/operators/operators.h`.

1. Closed Numeric Binary Operators:
   
   All closed numeric binary operators take two arguments and support `int` and `double` types. Refer to `cpp/include/operators/binary_impls/closed_numeric_binary_operator.h` for more information.
   
   ```c++
   kAdd : "+"       
   kSubtract : "-"  
   kMultiply : "*"      
   kDivide : "/"   
   kMin : "Min"     
   kMax : "Max"    
    ```
   `kAdd, kSubtract, kMultiply, kDivide` implement the basic arithmetic function. Keep in mind that when the two arguments to `kDivide` are `int`, the function performs integer division.
   
   `kMin` returns the smaller of the two arguments, while `kMax` returns the larger.
2. Comparison Operators:

    All comparison operators take two arguments and support `int`, `double` and `std::string` types. Refer to `cpp/include/operators/binary_impls/comparison_operator.h` for more information.
    ```C++
    kEqual : "="
    kDifferent : "<>"
    kGreater : ">"
    kLess : "<"
    kGreaterEqual : ">="
    kLessEqual : "<="
    ```
    `kEqual` and `kDifferent` should return opposite results for the same two parameters.
    
    Comparison operators can also be used to compare `std::string`. However, `kGreater`, `kLess`, `kGreaterEqual` and `kLessEqual` appear to be incorrect for some strings that begin or end with a space. For details, please refer to the Limitation and Improvement section, as well as the associated test file `cpp/tests/operators/comparison_operators.cpp`.
3. Float Unary Operators:
    
    All float unary operators take only one argument and only support `double` type. Refer to `cpp/include/operators/unary_impls/float_unary_operator.h`
    ```C++
    kSqrt : "SQRT"          // returns square root
    kExp : "EXP"            // Exponential function
    kGamma : "GAMMA"        // Gamma function
    kGammaLn : "GAMMALN"    // the natural logarithm of the Gamma Function
    kLn : "LN"
    ```
4. Others:

    
    ```C++
    kModulus : "%"
    kConcat : "SeqConcat"
    kPower : "^"
    kPermut : ?             // no specific symbol assigned currently
    k1 : "=1"
    kFact : "FACT"
    kInt : "kInt"
    kPromoter : ?           // no specific symbol assigned currently
    kSquare : "kSquare"
    ```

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