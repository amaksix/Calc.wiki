This was a calculator developed on the C# by specific task:

Implement * two modes of operation of the "Calculator":

1) User input in the console of simple operations (without brackets). Execution of the calculation with the observance of the priority of operations * / + -
For instance:
entering the expression "2 + 2 * 3" from the keyboard. The program outputs the answer: "8"
entering the expression "2/0" from the keyboard. The program should print a division by zero error message

2) Reading from a file line by line expressions (to implement the calculation of expressions with brackets).
Each line must be calculated, the result must be output to a separate file.
For example the contents of the incoming file:
1 + 2 * (3 + 2)
1 + x + 4
2 + 15/3 + 4 * 2
Result file:
1 + 2 * (3 + 2) = 11
1 + x + 4 = expression error
2 + 15/3 + 4 * 2 = 15

* Implement parsing, expression parsing, calculation taking into account the mathematical priorities of operations without using third-party libraries, or components that produce a finished result (such as DataTable.Compute or similar)
