## Introduction

Our system will support nearly 500 functions, each of which could be decomposed into formulae consists of **operators** and primitives. Thus, the operator is one of the smallest units, and their implementation forms the foundation for the massive function support. **Operators**, in general, perform operations. For example, the type of operator can be basic or complex mathematical operations, string concat, or obtaining the system's time. Additionally, **operators** enhances the extensibility of our system's function library. Combined with various powerful primitives, we can always develop new **operators** to support new functions.

## Description

### Notation Map

Below is a map between a list of concepts(they are classes or important functions) we will introduce and their location in the system.

* **Operators** ([cpp/include/operators/operators.h][operators])
* **Primitives** ([cpp/include/graph/types.h][https://github.com/DataSpread-Workbench/DataspreadBackend/tree/master/cpp/include/primitives])
* **ClosedNumericBinaryOperators** ([cpp/include/operators/binary_impls/closed_numeric_binary_operator.h][closed_numeric_binary_operator])
* **ComparisonOperators** ([cpp/include/operators/binary_impls/comparison_operator.h][comparison_operator])
* **FloatUnaryOperator** ([cpp/include/operators/unary_impls/float_unary_operator.h][float_unary_operator])
* **OtherOperators**
    1. **ConstantOne** ([cpp/include/operators/unary_impls/constant_1.h][constant_1])
    2. **FactorialOperator**([cpp/include/operators/unary_impls/factorial_operator.h][factorial_operator])
    3. **Truncator**([cpp/include/operators/unary_impls/implicit_type_converter.h][implicit_type_converter])
    4. **Promotor**([cpp/include/operators/unary_impls/implicit_type_converter.h][implicit_type_converter])
    5. **SquareOperator**([cpp/include/operators/unary_impls/square_operator.h][square_operator])
    6. **ConcatOperator**([cpp/include/operators/binary_impls/concat_operator.h][concat_operator])
    7. **PowerOperator**([cpp/include/operators/binary_impls/numeric_binary_operator.h][numeric_binary_operator])
    8. **ModulusOperator**([cpp/include/operators/binary_impls/modulus_operator.h][modulus_operator])
    9. **PermutOperator**([cpp/include/operators/binary_impls/permut_operator.h][permut_operator])


### Concepts and Detailed Description

Currently, 26 **operators** have been implemented in code. For more information, see the file [cpp/include/operators/operators.h][operators].

* **Closed Numeric Binary Operators**:
   
   All closed numeric binary operators take two arguments and support `int` and `double` types. Refer to [cpp/include/operators/binary_impls/closed_numeric_binary_operator.h][closed_numeric_binary_operator] for more information.
   
   ```c++
   kAdd : "+"       
   kSubtract : "-"  
   kMultiply : "*"      
   kDivide : "/"   
   kMin : "Min"     
   kMax : "Max"    
    ```
   `operators::kAdd, operators::kSubtract, operators::kMultiply, operators::kDivide` implement the basic arithmetic function. Keep in mind that when the two arguments to `operators::kDivide` are `int`, the function performs integer division.
   
   `operators::kMin` returns the smaller of the two arguments, while `operators::kMax` returns the larger.

* **Comparison Operators**:

    All comparison operators take two arguments and support `int`, `double` and `std::string` types. Refer to [cpp/include/operators/binary_impls/comparison_operator.h][comparison_operator] for more information.
    ```C++
    kEqual : "="
    kDifferent : "<>"
    kGreater : ">"
    kLess : "<"
    kGreaterEqual : ">="
    kLessEqual : "<="
    ```
    `operators::kEqual` and `operators::kDifferent` should return opposite results for the same two parameters.
    
    Comparison operators can also be used to compare `std::string`. However, `operators::kGreater`, `operators::kLess`, `operators::kGreaterEqual` and `operators::kLessEqual` appear to be incorrect for some strings that begin or end with a space. For details, please refer to the associated test file [cpp/tests/operators/comparison_operators.cpp][comparison_operators_test].

* **Float Unary Operators**:
    
    All float unary operators take only one argument and only support `double` type. Refer to [cpp/include/operators/unary_impls/float_unary_operator.h][float_unary_operator]
    ```C++
    kSqrt : "SQRT"          // returns square root
    kExp : "EXP"            // Exponential function
    kGamma : "GAMMA"        // Gamma function
    kGammaLn : "GAMMALN"    // the natural logarithm of the Gamma Function
    kLn : "LN"
    ```
* **Others**:    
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
    `operators::kModule` takes two `int` as argument and returns the modulus of the first `int` divided by the second `int`.

    `operators::kConcat` ?? the function of this operator is not tested

    `operators::kPower` takes two `int`s or `double`s as argument and returns the result that uses the first number as base and the second number as power.

    `operators::kPermut` takes two `int` that says `(a, b)` as argument and returns `a permute b`.

    `operators::k1` takes one argument that could be an `int`, a `double` or a `std::string`, and always return 1.

    `operators::kFact` takes one `int` and return its factorial.

    `operators::kInt` takes one `double` and truncates it。
    
    `operators::kPromoter` takes one `int` and convert it to a `double`.

    `operators::kSquare` takes an `int` or a `double` and returns its square.


### File List
**File Structure:**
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
**Links:**
* ([cpp\include\operators\binary_impls\closed_numeric_binary_operator.h][closed_numeric_binary_operator])
* ([cpp\include\operators\binary_impls\comparison_operator.h][comparison_operator])
* ([cpp\include\operators\binary_impls\concat_operator.h][concat_operator])
* ([cpp\include\operators\binary_impls\modulus_operator.h][modulus_operator])
* ([cpp\include\operators\binary_impls\numeric_binary_operator.h][numeric_binary_operator])
* ([cpp\include\operators\binary_impls\permut_operator.h][permut_operator])
* ([cpp\include\operators\unary_impls\constant_1.h][constant_1])
* ([cpp\include\operators\unary_impls\factorial_operator.h][factorial_operator])
* ([cpp\include\operators\unary_impls\float_unary_operator.h][float_unary_operator])
* ([cpp\include\operators\unary_impls\implicit_type_converter.h][implicit_type_converter])
* ([cpp\include\operators\unary_impls\square_operator.h][square_operator])
* ([cpp\include\operators\binary_operator_decl.h][binary_operator_decl])
* ([cpp\include\operators\binary_operator.h][binary_operator])
* ([cpp\include\operators\closed_binary_operator_decl.h][closed_binary_operator_decl])
* ([cpp\include\operators\closed_binary_operator.h][closed_binary_operator])
* ([cpp\include\operators\operators.h][operators])
* ([cpp\include\operators\typeless_operators.h][typeless_operators])
* ([cpp\include\operators\unary_operator.h][unary_operator])


### Dependencies

Except for `Access`, **operators** are almost exclusively associated with primitives. For example, `Aggregate("+", range_of_cells)` means `SUM(range_of_cells)`, while `Aggregate("*", range_of_cells)` means `PRODUCT(range_of_cells)`. When combined with primitives, **operators** can now operate on values in multiple cells rather than just one or two arguments.

**Operators** can be used with `Aggregate, Transform, Extend`, and `Filter`. And the primitive header files in the ([cpp/include/primitives/][https://github.com/DataSpread-Workbench/DataspreadBackend/tree/master/cpp/include/primitives]) folder contain detailed information about these primitives. There are some examples in ([pkg/decomposer/replacement.txt][https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/decomposer/replacements.txt]) to demonstrate how to decompose formulas using primitives and **operators**.

## Limitation and Improvement

Although our system aims to implement nearly 500 functions classified by different types, we are currently only implementing operators that involve mathematical operations.

Numerous operators with non-mathematical functions remain unimplemented. For a complete list of missing operators and unimplemented functions, please check out the function documentation of Google Sheets as well as the [function list](https://docs.google.com/spreadsheets/d/14Falpjuy3rH2u-2DkVqmY6Js0sYqdnMpMH0jQ1V85jE/edit#gid=0) we created.

## Related Pull Requests
[Kunping/single primitive test #71](https://github.com/DataSpread-Workbench/DataspreadBackend/pull/71)


[operators]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/operators.h
[closed_numeric_binary_operator]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/closed_numeric_binary_operator.h
[comparison_operators_test]: https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/tests/operators/comparison_operators.cpp
[concat_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/concat_operator.h
[modulus_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/modulus_operator.h
[numeric_binary_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/numeric_binary_operator.h
[permut_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/permut_operator.h
[constant_1]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_impls/constant_1.h
[factorial_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_impls/factorial_operator.h
[float_unary_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_impls/float_unary_operator.h
[implicit_type_converter]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_impls/implicit_type_converter.h
[square_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_impls/square_operator.h
[binary_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_operator.h
[binary_operator_decl]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_operator_decl.h
[closed_binary_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/closed_binary_operator.h
[closed_binary_operator_decl]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/closed_binary_operator_decl.h
[typeless_operators]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/typeless_operators.h
[unary_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/unary_operator.h
[comparison_operator]:https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/cpp/include/operators/binary_impls/comparison_operator.h