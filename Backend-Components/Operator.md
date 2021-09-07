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
    
    Comparison operators can also be used to compare `std::string`. However, `kGreater`, `kLess`, `kGreaterEqual` and `kLessEqual` appear to be incorrect for some strings that begin or end with a space. For details, please refer to the associated test file `cpp/tests/operators/comparison_operators.cpp`.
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
    kConcat : "SeqConcat"   // not testsd
    kPower : "^"
    kPermut : ?             // no specific symbol assigned currently
    k1 : "=1"
    kFact : "FACT"
    kInt : "kInt"
    kPromoter : ?           // no specific symbol assigned currently
    kSquare : "kSquare"
    ```
    `kModule` takes two `int` as argument and returns the modulus of the first `int` divided by the second `int`.

    `kConcat` ?? the function of this operator is not tested

    `kPower` takes two `int`s or `double`s as argument and returns the result that uses the first number as base and the second number as power.

    `kPermut` takes two `int` that says `(a, b)` as argument and returns `a permute b`.

    `k1` takes one argument that could be an `int`, a `double` or a `std::string`, and always return 1.

    `kFact` takes one `int` and return its factorial.

    `kInt` takes one `double` and truncates it。
    
    `kPromoter` takes one `int` and convert it to a `double`.

    `kSquare` takes an `int` or a `double` and returns its square.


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

Except for `Access`, operators are almost exclusively associated with primitives. For example, `Aggregate("+", range_of_cells)` means `SUM(range_of_cells)`, while `Aggregate("*", range_of_cells)` means `PRODUCT(range_of_cells)`. When combined with primitives, operators can now operate on values in multiple cells rather than just one or two arguments.

Operators can be used with `Aggregate, Transform, Extend`, and `Filter`. And the primitive header files in the `cpp/include/primitives/` folder contain detailed information about these primitives. There are some examples in `pkg/decomposer/replacement.txt` to demonstrate how to decompose formulas using primitives and operators.

## Limitation and Improvement

Although our system aims to implement nearly 500 functions classified by different types, we are currently only implementing operators that involve mathematical operations.

Numerous operators with non-mathematical functions remain unimplemented. For a complete list of missing operators and unimplemented functions, please check out the function documentation of Google Sheets as well as the [function list](https://docs.google.com/spreadsheets/d/14Falpjuy3rH2u-2DkVqmY6Js0sYqdnMpMH0jQ1V85jE/edit#gid=0) we created.

## Related Pull Requests
[Kunping/single primitive test #71](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/71)