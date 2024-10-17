# jtiki Wiki

## Summary

jtiki is an Interpreter for my language 'Tiki'. Tiki is a dynamically typed, pseudo-object-oriented language. Tiki follows closely with C-style syntax, with notable exceptions being the `let` keyword, used to declare variables, the `fn` keyword to declare functions, all class related keywords, and several (many even) missing operators.

## Values

- `nil`: refers to an empty reference. It points to 'nothing'.
- Booleans: `true` and `false`
> [!NOTE]
> Any value can be used as a boolean, that is, all values are 'truthy' except for `false` and `nil`.
> Anywhere a boolean literal (`true` or `false`) is expected, any other value can substitute for it.
- Numbers: all numerical values from 4.94065645841246544e-324d to 1.79769313486231570e+308d (positive or negative)
  - TLDR numbers
- Strings: A collection of characters surrounded by double quotes.

## Operators

The operators supported by Tiki and their precedence in order:
- Unary
  - `!` The bang operator works as a logical not. Ex. `!true // false`
  - `-` The minus operator negates a number. Ex. `-10 // -10`
- Factor
  - `*` The star operator multiplies two numbers. Ex. `10 * 3 // 30`
  - `/` The slash operator divides two numbers. Ex. `10 / 2 // 5`
- Term
  - `+` The plus operator adds two numbers. Ex. `10 + 3 // 13`
  - `-` The minus operator subtracts two numbers. Ex. `10 - 3 // 7`
- Comparison
  - `<` The less operator results in `true` if the first operand is less than the second. Ex. `3 < 10 // true`
  - `>` The less operator results in `true` if the first operand is greater than the second. Ex. `3 < 10 // false`
  - `<=` The less equal operator results in `true` if the first operand is less than or equal to the second. Ex. `5 <= 5 // true`
  - `>=` The greater equal operator results in `true` if the first operand is greater than or equal to the second. Ex. `7 >= 4 // true`
- Equality
  - `==` The equal equal operator results in `true` if the two operands are equal. Ex. `5 == 5 // true`
  - `!=` The bang equal operator results in `true` if the two operands are not equal. Ex. `5 != 4 // true`
- And
  - `and` The and keyword results in the first falsey operand or `true` otherwise. Ex. `true and nil // nil`
- Or
  - `or` The or keyword results in the first truthy operand or `false` otherwise. Ex. `false and "Hello" // "Hello"`
- Conditional
  - `?:` The ternary operator results in the second operand if the first operand is truthy, the third operand otherwise. Ex. `true ? 1 : 2 // 1`
- Assignment
  - `=` The equal operator results in the second operand. It also has the side effect of assigning that value to the first operand. This operation works only with traditional [l-values and r-values](https://www.learncpp.com/cpp-tutorial/value-categories-lvalues-and-rvalues/).