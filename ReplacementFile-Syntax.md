# Introduction
This page is designated for explaining replacement.txt ([pkg/decomposer/replacements.txt](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/decomposer/replacements.txt)) file. This file is used in `Init()` under [*decomposer.go*](https://github.com/DataSpread-Workbench/DataspreadBackend/blob/master/pkg/decomposer/decomposer.go) to initialize formulae that our system currently accepts.

(Regrettably, it is much easier to understand this by looking at examples than by reading the below description.)

# Syntax
The file is a POSIX text file (line ending is '\n', the last character in the file is '\n').
Each line in the file is either empty or starts with '#' (in which case it is skipped), or it describes a function.
Function descriptions begin with the name of the function. Then, in parentheses, its argument list is described.
Functions may take 0 or more distinct arguments, and they may or may not accept a group of any number of arguments at the end of the argument list.
The distinct arguments must be provided with placeholders A, B, C, and so on. Variadic functions have ... as the last argument placeholder in the description of the argument list.
A number of distinct arguments at the end of the argument list can have a default value, which is provided by adding an '=' after the letter, and then an expression, which can depend on arguments that come before it.
After the argument list is a separator. In most cases, this is '='. Functions whose root is Aggregate and whose argument list is (...) can be treated as if they are called separately with each argument, and the results of each call are Aggregated based on the same aggregator. In this case, a '+' can be put before the '='. The single argument can be used after the '=' as A, and the ... is still available, representing all the arguments.
There must be no space between the end of the argument list and the separator, since the parser for the file looks for ")=" or "+=" when looking for the separator.
The characters between the separator and the newline are parsed as a regular spreadsheet formula. The "column references" A, B, C, and so on can be used to refer to the value of the parameters, as declared on the left of the '=' on that line. The variadic placeholder "..." can be used to refer to all arguments that occur after the distinct arguments after the placeholder, and can only be used as the last argument in a call to another function.

# Content
Besides other functions whose decompositions are defined in the same file, the following special functions are available to be used to define decompositions:
 * Aggregate(operation, sequence)
   operation is a string that corresponds to a key in BinaryOperators.
   sequence1 is a single parameter of any type, including range references, cell references, numbers, and strings.
   Scalar values are returned unchanged.
   The types of the elements of the sequences should be compatible with the operation.

 * Transform(operation, sequence1[, sequence2])
   operation is a string that corresponds to a key in UnaryOperators, if one sequence is provided, or in BinaryOperators, if two sequences are provided.
   All sequences must have the same number of elements, except scalars or sequences that have one element, which are considered a sequence of the same length as the others with a copy of the scalar as all its elements.

 * Filter(output_range, criteria_range1, operation1, comparison_scalar1[, criteria_range2, operation2, comparison_scalar2[, ...]])
   All ranges should have the same number of elements.
   All operations must be provided as literal strings. They must be one of "=", "<>", ">", "<", ">=", or "<=".
   All comparison scalars should be expressions that evaluate to a single value.
   After the first argument, arguments are taken 3 at a time and interpreted as criteria to be AND-ed.
   A certain element of output_range is included in the output if and only if, for all criteria, the corresponding element of the criteria range satisfies the condition imposed by the operation and comparison scalar.

 * Extend(operation[, arg1[, arg2[, ...]]])
   operation is a string that corresponds to a key in Extenders.
   Any number of arguments can be provided, according to what the Extender accepts.

IF functions in decompositions with simple conditions will be decided before decomposing the branch(es).

# Style
All-caps function names should be the only ones are accessible to end-users.
Function names in UpperCamelCase are primitives.
Functions with all-lowercase names can be used to define helper functions and should not be exported.

Separate exported functions from non-exported ones, and keep alphabetical order within both categories.