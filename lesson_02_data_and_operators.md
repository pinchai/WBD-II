# Lesson 2 --- PHP Fundamentals II: Data and Operators

## Strings, Numbers, Type Casting, Math, Constants and Operators

**Course:** PHP Web Development with MySQL Database\
**Session:** 2 of 10\
**Duration:** 2 Hours\
**Level:** Beginner\
**Teaching approach:** 30% theory + 70% practical

------------------------------------------------------------------------

## 1. Lesson Overview

In this lesson, students continue learning PHP fundamentals by working
with strings, numbers, type casting, mathematical functions, constants,
and operators. They will learn how to manipulate text, perform
calculations, convert values, and build expressions that are useful in
web applications.

At the end of the lesson, students will create a Product Price
Calculator that calculates a subtotal, discount, and final amount.

## 2. Learning Objectives

By the end of this lesson, students should be able to:

1.  Create and manipulate strings in PHP.
2.  Use common PHP string functions.
3.  Work with integer and floating-point numbers.
4.  Convert values using type casting.
5.  Perform calculations using PHP math functions.
6.  Define and use constants.
7.  Apply arithmetic, assignment, comparison, logical, and string
    operators.
8.  Build a simple calculator using PHP variables and operators.

## 3. Prerequisites

Students should already understand:

-   PHP syntax and comments.
-   Variables and variable naming rules.
-   `echo` and `print`.
-   Basic PHP data types.
-   How to run PHP files through a local web server.

## 4. Required Tools

-   PHP 8.x
-   Local PHP development environment
-   Visual Studio Code or another code editor
-   Web browser

------------------------------------------------------------------------

# 5. Lesson Content

## Topic 1 --- PHP Strings

### 1.1 What is a string?

A string is a sequence of characters used to represent text.

Examples:

``` php
<?php
$name = "Dara";
$course = "PHP Web Development";
$country = "Cambodia";
```

PHP supports both single-quoted and double-quoted strings.

### 1.2 Single quotes and double quotes

Single-quoted string:

``` php
<?php
$name = "Dara";

echo 'Hello, $name';
```

Output:

``` text
Hello, $name
```

Double-quoted string:

``` php
<?php
$name = "Dara";

echo "Hello, $name";
```

Output:

``` text
Hello, Dara
```

**Key point:** Variables are interpolated inside double-quoted strings,
but not in the same way inside single-quoted strings.

### 1.3 String concatenation

Use the dot (`.`) operator to join strings.

``` php
<?php
$firstName = "Dara";
$lastName = "Sok";

$fullName = $firstName . " " . $lastName;

echo $fullName;
```

Output:

``` text
Dara Sok
```

The concatenation assignment operator (`.=`) appends text:

``` php
<?php
$message = "Hello";
$message .= " PHP";
$message .= " Students";

echo $message;
```

Output:

``` text
Hello PHP Students
```

### 1.4 Common string functions

  --------------------------------------------------------------------------------------
  Function                Purpose                 Example
  ----------------------- ----------------------- --------------------------------------
  `strlen()`              Get string length in    `strlen("Hello")`
                          bytes                   

  `strtoupper()`          Convert to uppercase    `strtoupper("php")`

  `strtolower()`          Convert to lowercase    `strtolower("PHP")`

  `trim()`                Remove whitespace from  `trim(" Dara ")`
                          both ends               

  `str_replace()`         Replace part of a       `str_replace("PHP", "MySQL", $text)`
                          string                  

  `substr()`              Extract part of a       `substr("Welcome", 0, 4)`
                          string                  
  --------------------------------------------------------------------------------------

Examples:

``` php
<?php
$text = "  Welcome to PHP  ";

echo trim($text);
echo "<br>";

echo strtoupper("php");
echo "<br>";

echo strtolower("MYSQL");
echo "<br>";

echo str_replace("PHP", "MySQL", "Learn PHP");
echo "<br>";

echo substr("Welcome", 0, 4);
```

**Important:** `strlen()` counts bytes, not necessarily visible
characters. For UTF-8 text such as Khmer, use the `mb_strlen()` function
when the `mbstring` extension is available.

``` php
<?php
$text = "សួស្តី";

echo mb_strlen($text, "UTF-8");
```

### 1.5 String interpolation

Variables can be inserted into double-quoted strings.

``` php
<?php
$product = "Laptop";
$price = 500;

echo "Product: $product";
echo "<br>";
echo "Price: $price";
```

For more complex expressions, use concatenation or curly-brace
interpolation syntax supported by PHP:

``` php
<?php
$user = [
    "name" => "Dara"
];

echo "Hello, {$user['name']}";
```

------------------------------------------------------------------------

## Topic 2 --- PHP Numbers

PHP commonly works with two numeric types:

-   Integer: a whole number.
-   Float: a number with a decimal component.

### 2.1 Integer

``` php
<?php
$age = 20;
$quantity = 5;
$year = 2026;

var_dump($age);
```

### 2.2 Float

``` php
<?php
$price = 12.50;
$average = 85.75;

var_dump($price);
```

### 2.3 Numeric operations

``` php
<?php
$a = 20;
$b = 5;

echo $a + $b; // 25
echo "<br>";

echo $a - $b; // 15
echo "<br>";

echo $a * $b; // 100
echo "<br>";

echo $a / $b; // 4
```

### 2.4 Check whether a value is numeric

Use `is_numeric()`:

``` php
<?php
var_dump(is_numeric("100"));   // true
var_dump(is_numeric("12.50")); // true
var_dump(is_numeric("Hello")); // false
```

When processing form input, remember that submitted values are commonly
strings. Validate them before using them in calculations.

------------------------------------------------------------------------

## Topic 3 --- PHP Type Casting

### 3.1 What is type casting?

Type casting converts a value from one data type to another.

### 3.2 Common casting types

``` php
<?php
$value = "100";

$integerValue = (int) $value;
$floatValue = (float) $value;
$stringValue = (string) 250;
$booleanValue = (bool) 1;

var_dump($integerValue);
var_dump($floatValue);
var_dump($stringValue);
var_dump($booleanValue);
```

### 3.3 Casting examples

String to integer:

``` php
<?php
$quantity = "10";
$result = (int) $quantity;

var_dump($result);
```

String to float:

``` php
<?php
$price = "19.99";
$result = (float) $price;

var_dump($result);
```

Number to string:

``` php
<?php
$studentId = (string) 1001;

var_dump($studentId);
```

### 3.4 Type conversion versus validation

Casting does not prove that user input is valid.

For example:

``` php
<?php
$value = "hello";
$number = (int) $value;

var_dump($number);
```

The result is `0`, but that does not mean the original input was a valid
number.

For form input, validate first:

``` php
<?php
$input = "125";

if (filter_var($input, FILTER_VALIDATE_INT) !== false) {
    $quantity = (int) $input;
    echo $quantity;
} else {
    echo "Please enter a valid integer.";
}
```

------------------------------------------------------------------------

## Topic 4 --- PHP Math Functions

PHP provides built-in functions for common mathematical operations.

### 4.1 Common math functions

  Function    Purpose                     Example
  ----------- --------------------------- --------------------
  `round()`   Round a number              `round(10.567, 2)`
  `ceil()`    Round up                    `ceil(10.2)`
  `floor()`   Round down                  `floor(10.8)`
  `abs()`     Return absolute value       `abs(-15)`
  `max()`     Return the largest value    `max(10, 20, 30)`
  `min()`     Return the smallest value   `min(10, 20, 30)`
  `sqrt()`    Calculate square root       `sqrt(64)`
  `pow()`     Raise a number to a power   `pow(2, 3)`

### 4.2 Examples

``` php
<?php
echo round(10.567, 2); // 10.57
echo "<br>";

echo ceil(10.2); // 11
echo "<br>";

echo floor(10.8); // 10
echo "<br>";

echo abs(-15); // 15
echo "<br>";

echo max(10, 20, 30); // 30
echo "<br>";

echo min(10, 20, 30); // 10
echo "<br>";

echo sqrt(64); // 8
echo "<br>";

echo pow(2, 3); // 8
```

### 4.3 Number formatting

Use `number_format()` to display a number with thousands separators and
decimal places.

``` php
<?php
$price = 12345.678;

echo number_format($price, 2);
```

Output:

``` text
12,345.68
```

Formatting a number for display does not make it a numeric value for
calculations. Keep numeric values separate from formatted strings.

------------------------------------------------------------------------

## Topic 5 --- PHP Constants

### 5.1 What is a constant?

A constant is a named value that cannot be changed after it has been
defined.

Constants are useful for values that should remain fixed during the
execution of a script.

### 5.2 Define a constant using `define()`

``` php
<?php
define("SITE_NAME", "My PHP Website");

echo SITE_NAME;
```

### 5.3 Define a constant using `const`

``` php
<?php
const TAX_RATE = 0.10;

echo TAX_RATE;
```

### 5.4 Constant naming conventions

-   Use meaningful names.
-   By convention, constant names are often written in uppercase.
-   Do not use `$` before a constant name.
-   Avoid redefining constants.

Example:

``` php
<?php
define("SITE_NAME", "Student Management System");
define("MAX_STUDENTS", 100);

echo SITE_NAME;
echo "<br>";
echo MAX_STUDENTS;
```

### 5.5 Variables versus constants

  Feature                   Variable          Constant
  ------------------------- ----------------- ----------------------------
  Prefix                    `$`               No `$`
  Value can be reassigned   Yes               No
  Example                   `$price = 100;`   `define("TAX_RATE", 0.1);`

------------------------------------------------------------------------

## Topic 6 --- PHP Operators

Operators perform operations on values and variables.

### 6.1 Arithmetic operators

  Operator   Meaning               Example
  ---------- --------------------- ------------
  `+`        Addition              `$a + $b`
  `-`        Subtraction           `$a - $b`
  `*`        Multiplication        `$a * $b`
  `/`        Division              `$a / $b`
  `%`        Modulus (remainder)   `$a % $b`
  `**`       Exponentiation        `$a ** $b`

Example:

``` php
<?php
$a = 10;
$b = 3;

echo $a + $b; // 13
echo "<br>";

echo $a % $b; // 1
echo "<br>";

echo $a ** $b; // 1000
```

### 6.2 Assignment operators

  Operator   Example     Equivalent
  ---------- ----------- ---------------
  `=`        `$x = 10`   Assign 10
  `+=`       `$x += 5`   `$x = $x + 5`
  `-=`       `$x -= 5`   `$x = $x - 5`
  `*=`       `$x *= 5`   `$x = $x * 5`
  `/=`       `$x /= 5`   `$x = $x / 5`
  `%=`       `$x %= 3`   `$x = $x % 3`

Example:

``` php
<?php
$total = 100;

$total += 50;
echo $total; // 150

$total -= 20;
echo $total; // 130
```

### 6.3 Comparison operators

Comparison operators compare two values and produce a boolean result.

  Operator   Meaning
  ---------- -------------------------------------------------------
  `==`       Equal in value, with type conversion where applicable
  `===`      Identical in value and type
  `!=`       Not equal
  `!==`      Not identical
  `>`        Greater than
  `<`        Less than
  `>=`       Greater than or equal to
  `<=`       Less than or equal to
  `<=>`      Spaceship comparison

Example:

``` php
<?php
$a = 10;
$b = "10";

var_dump($a == $b);  // true
var_dump($a === $b); // false
var_dump($a != 5);   // true
var_dump($a > 5);    // true
```

**Best practice:** Prefer strict comparisons (`===` and `!==`) when you
need to compare both value and type.

### 6.4 Logical operators

  Operator   Meaning
  ---------- --------------
  `&&`       AND
  `||`       OR
  `!`        NOT
  `and`      AND
  `or`       OR
  `xor`      Exclusive OR

Example:

``` php
<?php
$age = 20;
$hasId = true;

if ($age >= 18 && $hasId) {
    echo "Access allowed";
} else {
    echo "Access denied";
}
```

### 6.5 Increment and decrement operators

``` php
<?php
$count = 5;

$count++;
echo $count; // 6

$count--;
echo $count; // 5
```

### 6.6 String operators

The dot (`.`) joins strings.

``` php
<?php
$firstName = "Dara";
$lastName = "Sok";

$fullName = $firstName . " " . $lastName;

echo $fullName;
```

The `.=` operator appends to an existing string:

``` php
<?php
$message = "Hello";
$message .= " PHP";

echo $message;
```

### 6.7 Null coalescing operator

The null coalescing operator (`??`) returns the left value if it exists
and is not `null`; otherwise, it returns the right value.

``` php
<?php
$username = $_GET["username"] ?? "Guest";

echo htmlspecialchars($username, ENT_QUOTES, "UTF-8");
```

This is useful when reading optional input, but it does not replace
input validation.

------------------------------------------------------------------------

# 6. Complete Practical: Product Price Calculator

## 6.1 Project requirements

Create a PHP page named `product-calculator.php`.

The program should store:

-   Product name
-   Unit price
-   Quantity
-   Discount rate

It should calculate:

1.  Subtotal = Unit price × Quantity
2.  Discount amount = Subtotal × Discount rate
3.  Final total = Subtotal − Discount amount

## 6.2 Example solution

``` php
<?php
$productName = "Keyboard";
$unitPrice = 25.50;
$quantity = 3;
$discountRate = 0.10;

$subtotal = $unitPrice * $quantity;
$discountAmount = $subtotal * $discountRate;
$finalTotal = $subtotal - $discountAmount;
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Price Calculator</title>
</head>
<body>
    <h1>Product Price Calculator</h1>

    <p>
        Product:
        <?= htmlspecialchars($productName, ENT_QUOTES, "UTF-8") ?>
    </p>

    <p>Unit Price: $<?= number_format($unitPrice, 2) ?></p>
    <p>Quantity: <?= $quantity ?></p>
    <p>Subtotal: $<?= number_format($subtotal, 2) ?></p>
    <p>Discount: <?= number_format($discountRate * 100, 2) ?>%</p>
    <p>Discount Amount: $<?= number_format($discountAmount, 2) ?></p>

    <h2>Final Total: $<?= number_format($finalTotal, 2) ?></h2>
</body>
</html>
```

### Expected result

For a keyboard priced at \$25.50, quantity 3, and discount 10%:

  Item                     Amount
  ----------------- -------------
  Unit price              \$25.50
  Quantity                      3
  Subtotal                \$76.50
  Discount rate               10%
  Discount amount          \$7.65
  **Final total**     **\$68.85**

**Instructor note:** This introductory example uses floating-point
arithmetic for simplicity. Financial applications should use a
deliberate decimal or integer-minor-unit strategy to avoid
floating-point precision issues.

## 6.3 Student tasks

1.  Change the product name to another product.
2.  Change the unit price and quantity.
3.  Change the discount rate to 5%.
4.  Add a tax rate constant.
5.  Calculate tax and the final amount after discount and tax.
6.  Format all displayed amounts to two decimal places.

------------------------------------------------------------------------

# 7. Additional Exercises

## Exercise 1 --- String Manipulation

Create variables for a student's first name and last name.

Requirements:

-   Join the names into a full name.
-   Convert the full name to uppercase.
-   Convert the full name to lowercase.
-   Display the string length.
-   Remove unnecessary whitespace from a sample string.

## Exercise 2 --- Number and Type Casting

Create a variable containing the string `"250"`.

Requirements:

-   Convert it to an integer.
-   Convert it to a float.
-   Display both values using `var_dump()`.
-   Check whether `"250"` is numeric.
-   Check whether `"Hello"` is numeric.

## Exercise 3 --- Math Functions

Write a PHP program that:

-   Stores three numbers.
-   Displays the largest number.
-   Displays the smallest number.
-   Calculates the average.
-   Rounds the average to two decimal places.

## Exercise 4 --- Operator Practice

Given:

``` php
<?php
$a = 15;
$b = 4;
```

Write PHP expressions to calculate:

1.  Addition
2.  Subtraction
3.  Multiplication
4.  Division
5.  Remainder
6.  Exponentiation

Then compare the values using `==` and `===`.

## Exercise 5 --- Product Invoice

Create a small invoice calculation using:

-   Product name
-   Unit price
-   Quantity
-   Discount percentage
-   Tax percentage

Display subtotal, discount, tax, and final total.

------------------------------------------------------------------------

# 8. Knowledge Check

Answer these questions after completing the lesson.

1.  What is a string in PHP?
2.  What is the difference between single-quoted and double-quoted
    strings?
3.  Which operator joins strings in PHP?
4.  What is the difference between an integer and a float?
5.  What does type casting mean?
6.  Does casting an invalid string guarantee valid numeric input?
7.  What is the purpose of `round()`?
8.  What is the difference between `ceil()` and `floor()`?
9.  What is a constant?
10. What is the difference between `==` and `===`?
11. What does the `%` operator return?
12. What is the purpose of the `??` operator?

## Suggested answers

1.  A string is a sequence of characters representing text.
2.  Double-quoted strings interpolate variables; single-quoted strings
    generally treat variable names as literal text.
3.  The dot (`.`) operator.
4.  An integer is a whole number; a float can contain a fractional part.
5.  Converting a value from one data type to another.
6.  No. Validate input before using it.
7.  It rounds a number to a specified precision.
8.  `ceil()` rounds upward; `floor()` rounds downward.
9.  A named value that cannot be reassigned after definition.
10. `==` compares values with type conversion where applicable; `===`
    compares value and type.
11. The remainder after division.
12. It provides a fallback value when the left operand is missing or
    `null`.

------------------------------------------------------------------------

# 9. Suggested 2-Hour Teaching Plan

  Time           Teaching activity                               Duration
  -------------- ------------------------------------------ -------------
  00:00--00:10   Review Lesson 1 and introduce objectives          10 min
  00:10--00:30   Strings and string functions                      20 min
  00:30--00:45   Numbers and type casting                          15 min
  00:45--01:00   Math functions and number formatting              15 min
  01:00--01:10   Constants                                         10 min
  01:10--01:35   PHP operators                                     25 min
  01:35--01:55   Product Price Calculator practical                20 min
  01:55--02:00   Knowledge check and review                         5 min
  **Total**                                                   **120 min**

------------------------------------------------------------------------

# 10. Homework

Create a PHP page named `invoice-calculator.php`.

### Requirements

1.  Declare a product name.
2.  Declare a unit price.
3.  Declare a quantity.
4.  Define a tax rate constant.
5.  Calculate the subtotal.
6.  Calculate a discount amount.
7.  Calculate tax.
8.  Calculate the final total.
9.  Use at least three PHP math or string functions.
10. Format currency values to two decimal places.

### Submission

Submit:

-   `invoice-calculator.php`
-   Any CSS file used
-   A screenshot of the result in a browser

------------------------------------------------------------------------

# 11. Lesson Completion Checklist

-   [ ] I can create and manipulate PHP strings.
-   [ ] I can use common string functions.
-   [ ] I understand integers and floats.
-   [ ] I can convert values using type casting.
-   [ ] I know that casting is not a replacement for validation.
-   [ ] I can use common PHP math functions.
-   [ ] I can format numbers for display.
-   [ ] I can define and use constants.
-   [ ] I understand common PHP operators.
-   [ ] I can build a Product Price Calculator.

------------------------------------------------------------------------

**Next lesson:** Lesson 3 --- PHP Control Structures, Functions and
Arrays.

**End of Lesson 2**
