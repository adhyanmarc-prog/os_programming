# Technical Documentation: Classification of C Functions by Arguments and Return Values

## Objective
The objective of this lab task is to examine how C functions are classified based on two binary design properties whether they accept input arguments and whether they return a value to the caller and to verify each classification using minimal, independently compiled programs.

## Conceptual Background
In C, a function's interface is defined by its signature (return type, identifier, and parameter list). Treating parameter acceptance and value return as independent properties yields four categories:

    Type 1: No arguments, no return value (void parameters, void return)

    Type 2: No arguments, with return value (void parameters, non-void return)

    Type 3: With arguments, no return value (typed parameters, void return)

    Type 4: With arguments, with return value (typed parameters, non-void return)

## Implimentation and Analysis
Type 1: Without Arguments and Without Return Value

    Signature: void print_something(void)

    Behavior: Executes printf("No_arguments_and_No_return!\n"); and returns control implicitly with no value.

    Expected Output: No arguments and No return!

Type 2: Without Arguments, With Return Value

    Signature: int get_fixed_number(void)

    Behavior: Produces the constant 42 and returns it to main, which stores it in n and prints it.

    Expected Output: Got: 42

Type 3: With Arguments, Without Return Value

    Signature: void print_sum(int a, int b)

    Behavior: Receives 5 and 3 by value, computes a + b, and prints the result directly without handing a value back to the caller.

    Expected Output: Sum is: 8

Type 4: With Arguments, With Return Value

    Signature: int add(int a, int b)

    Behavior: Receives 5 and 3 by value, returns a + b to main, and stores the result in result for subsequent use or display.

    Expected Output: Result: 8

## Observation and technical takeaways
1. void as a return type enforces that callers cannot meaningfully consume a return value; void in the parameter list prevents accidental extra arguments.

2. return expr; terminates execution of the callee immediately and transfers the evaluated value back to the caller.

3. Pass-by-value semantics mean modifying a or b inside print_sum or add does not alter variables in main.

4. Choosing the right signature improves modularity: use Type 4 when callers need to reuse or test computed values, and reserve Type 1/Type 3 for I/O boundaries.

## Conclusion
Classifying C functions by argument and return behavior clarifies data boundaries, reduces coupling, and helps prevent common defects such as ignored outputs, mismatched call sites, and unclear ownership of side effects.

