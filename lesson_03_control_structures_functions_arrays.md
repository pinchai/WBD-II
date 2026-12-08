# Lesson 3 -- PHP Control Structures, Functions and Arrays

**Course:** PHP Web Development with MySQL Database\
**Session:** 3 of 10\
**Duration:** 2 Hours\
**Level:** Beginner to Intermediate\
**Teaching Method:** Theory (30%) + Practical (70%)

------------------------------------------------------------------------

## 1. Learning Objectives

By the end of this lesson, students will be able to:

1.  Use `if`, `else`, and `elseif` to make decisions in PHP.
2.  Use `for`, `while`, `do...while`, and `foreach` loops.
3.  Create reusable functions with parameters and return values.
4.  Create and access indexed, associative, and multidimensional arrays.
5.  Combine conditions, loops, functions, and arrays to solve a
    practical problem.
6.  Build a student score calculator that calculates totals, averages,
    and grades.

## 2. Prerequisites and Tools

Students should understand:

-   PHP variables and data types.
-   PHP operators and basic arithmetic.
-   Basic HTML.
-   How to run a PHP file using a local PHP development environment.

Recommended environment:

-   PHP 8.x
-   VS Code or another code editor
-   XAMPP, MAMP, or PHP built-in development server
-   A web browser

Create a working folder named `lesson03` inside the web server's
document root, or use the PHP built-in server from that folder.

``` bash
php -S localhost:8000
```

Open `http://localhost:8000` in a browser.

------------------------------------------------------------------------

## 3. PHP Conditional Statements

Conditional statements allow a program to make decisions. PHP executes
different code depending on whether a condition evaluates to `true` or
`false`.

### 3.1 The `if` Statement

Use `if` when a block of code should run only when a condition is true.

``` php
$score = 85;

if ($score >= 50) {
    echo "Passed";
}
```

**Explanation:**

-   `$score >= 50` is the condition.
-   If the condition is `true`, PHP executes the code inside the braces.
-   If the condition is `false`, PHP skips that block.

### 3.2 The `if...else` Statement

Use `else` to define what happens when the `if` condition is false.

``` php
$score = 42;

if ($score >= 50) {
    echo "Passed";
} else {
    echo "Failed";
}
```

### 3.3 The `if...elseif...else` Statement

Use `elseif` to test additional conditions in order.

``` php
$score = 78;

if ($score >= 90) {
    echo "Grade A";
} elseif ($score >= 80) {
    echo "Grade B";
} elseif ($score >= 70) {
    echo "Grade C";
} elseif ($score >= 60) {
    echo "Grade D";
} elseif ($score >= 50) {
    echo "Grade E";
} else {
    echo "Grade F";
}
```

**Important:** Put the highest score range first. PHP stops checking
once it finds the first true condition.

### 3.4 Combining Conditions

Use logical operators to combine conditions.

``` php
$score = 85;
$attendance = 90;

if ($score >= 50 && $attendance >= 80) {
    echo "Passed";
} else {
    echo "Not passed";
}
```

Common logical operators:

  Operator   Meaning
  ---------- -------------------------------------------
  `&&`       AND -- both conditions must be true
  `||`       OR -- at least one condition must be true
  `!`        NOT -- reverses a Boolean value

### 3.5 Nested Conditions

A conditional statement can be placed inside another conditional
statement.

``` php
$score = 85;
$submittedProject = true;

if ($score >= 50) {
    if ($submittedProject) {
        echo "Passed the course";
    } else {
        echo "Project submission is required";
    }
} else {
    echo "Failed the course";
}
```

Use nested conditions only when they make the decision logic easier to
understand. For complex rules, consider simplifying the conditions.

### Practice 1 -- Pass or Fail

Create `condition.php`:

``` php
<?php

$studentName = "Dara";
$score = 72;

echo "Student: " . $studentName . "<br>";
echo "Score: " . $score . "<br>";

if ($score >= 50) {
    echo "Result: Passed";
} else {
    echo "Result: Failed";
}
```

**Task:** Change the score to `35`, `50`, and `95`. Observe the output.

------------------------------------------------------------------------

## 4. PHP Loops

Loops repeat a block of code while a condition is satisfied or for each
item in a collection.

### 4.1 The `for` Loop

Use `for` when you know how many times the loop should run.

**Syntax:**

``` php
for (initialization; condition; increment) {
    // Code to repeat
}
```

Example:

``` php
for ($i = 1; $i <= 5; $i++) {
    echo "Number: " . $i . "<br>";
}
```

How it works:

1.  `$i = 1` runs once before the loop starts.
2.  `$i <= 5` is checked before each iteration.
3.  The loop body runs when the condition is true.
4.  `$i++` increases the counter after each iteration.

### 4.2 The `while` Loop

Use `while` when the number of repetitions is not necessarily known in
advance. The condition is checked before the loop body runs.

``` php
$i = 1;

while ($i <= 5) {
    echo "Number: " . $i . "<br>";
    $i++;
}
```

Make sure the loop condition can eventually become false. Otherwise, the
program may enter an infinite loop.

### 4.3 The `do...while` Loop

A `do...while` loop runs its body at least once because the condition is
checked after the body.

``` php
$i = 1;

do {
    echo "Number: " . $i . "<br>";
    $i++;
} while ($i <= 5);
```

**Difference:**

-   `while`: checks the condition before executing the body.
-   `do...while`: executes the body once, then checks the condition.

### 4.4 The `foreach` Loop

Use `foreach` to iterate through arrays.

``` php
$students = ["Dara", "Sokha", "Malis"];

foreach ($students as $student) {
    echo $student . "<br>";
}
```

To access both the key and value:

``` php
$students = [
    "ST001" => "Dara",
    "ST002" => "Sokha",
    "ST003" => "Malis"
];

foreach ($students as $studentId => $studentName) {
    echo $studentId . " - " . $studentName . "<br>";
}
```

### 4.5 `break` and `continue`

`break` stops the current loop.

``` php
for ($i = 1; $i <= 10; $i++) {
    if ($i === 6) {
        break;
    }

    echo $i . "<br>";
}
```

`continue` skips the current iteration and moves to the next one.

``` php
for ($i = 1; $i <= 5; $i++) {
    if ($i === 3) {
        continue;
    }

    echo $i . "<br>";
}
```

### Practice 2 -- Display Even Numbers

``` php
for ($i = 1; $i <= 20; $i++) {
    if ($i % 2 === 0) {
        echo $i . "<br>";
    }
}
```

**Task:** Modify the program to display odd numbers from 1 to 20.

------------------------------------------------------------------------

## 5. PHP Functions

A function is a reusable block of code that performs a specific task.
Functions help reduce repeated code and make programs easier to organize
and maintain.

### 5.1 Creating and Calling a Function

``` php
function sayHello()
{
    echo "Hello, PHP Students!";
}

sayHello();
```

-   `function` declares a function.
-   `sayHello` is the function name.
-   The braces contain the function body.
-   `sayHello()` calls the function.

### 5.2 Function Parameters

Parameters allow a function to receive values.

``` php
function greetStudent($name)
{
    echo "Hello, " . $name;
}

greetStudent("Dara");
```

A function can receive multiple parameters:

``` php
function displayStudent($name, $age)
{
    echo "Name: " . $name . "<br>";
    echo "Age: " . $age;
}

displayStudent("Sokha", 20);
```

### 5.3 Default Parameter Values

A parameter can have a default value. The default is used when the
caller does not provide that argument.

``` php
function greet($name = "Student")
{
    echo "Hello, " . $name;
}

greet();
echo "<br>";
greet("Malis");
```

### 5.4 Return Values

Use `return` to send a result back to the code that called the function.

``` php
function add($a, $b)
{
    return $a + $b;
}

$result = add(10, 20);

echo $result; // 30
```

A function can return a calculated value instead of printing it
directly. This makes the function easier to reuse.

### 5.5 Type Declarations

PHP supports parameter and return type declarations.

``` php
function calculateTotal(float $price, int $quantity): float
{
    return $price * $quantity;
}

$total = calculateTotal(12.50, 3);

echo $total;
```

Here:

-   `float $price` declares the expected parameter type.
-   `int $quantity` declares the expected parameter type.
-   `: float` declares the return type.

For this lesson, students should understand the syntax and use simple
types consistently. More advanced type behavior can be studied later.

### 5.6 Function Scope

A variable declared inside a function is local to that function.

``` php
$name = "Dara";

function showName()
{
    $studentName = "Sokha";
    echo $studentName;
}

showName();

// $studentName is not available here.
```

Pass values as parameters rather than relying on global variables
whenever possible.

### Practice 3 -- Calculate Average

``` php
function calculateAverage($score1, $score2, $score3)
{
    return ($score1 + $score2 + $score3) / 3;
}

$average = calculateAverage(80, 90, 70);

echo "Average: " . $average;
```

**Task:** Create a function named `getGrade($score)` that returns a
grade based on these rules:

       Score Grade
  ---------- -------
     90--100 A
      80--89 B
      70--79 C
      60--69 D
      50--59 E
    Below 50 F

Also check that the score is within the valid range of 0 to 100.

------------------------------------------------------------------------

## 6. PHP Arrays

An array stores multiple values in one variable. PHP provides several
array forms.

### 6.1 Indexed Arrays

An indexed array uses numeric indexes. Indexes normally start at `0`.

``` php
$students = ["Dara", "Sokha", "Malis"];

echo $students[0]; // Dara
echo $students[1]; // Sokha
echo $students[2]; // Malis
```

Create an array using the `array()` syntax:

``` php
$colors = array("Red", "Green", "Blue");
```

Add a new item:

``` php
$students[] = "Bopha";
```

Count the items:

``` php
echo count($students);
```

### 6.2 Associative Arrays

An associative array uses named keys instead of numeric indexes.

``` php
$student = [
    "id" => "ST001",
    "name" => "Dara",
    "age" => 20,
    "major" => "IT"
];

echo $student["name"];
echo $student["major"];
```

Add or update a value:

``` php
$student["email"] = "dara@example.com";
$student["age"] = 21;
```

### 6.3 Multidimensional Arrays

A multidimensional array contains other arrays.

``` php
$students = [
    [
        "id" => "ST001",
        "name" => "Dara",
        "score" => 85
    ],
    [
        "id" => "ST002",
        "name" => "Sokha",
        "score" => 92
    ],
    [
        "id" => "ST003",
        "name" => "Malis",
        "score" => 76
    ]
];

echo $students[0]["name"];  // Dara
echo $students[1]["score"]; // 92
```

### 6.4 Loop Through an Array

Indexed array:

``` php
$subjects = ["PHP", "MySQL", "HTML", "CSS"];

foreach ($subjects as $subject) {
    echo $subject . "<br>";
}
```

Associative array:

``` php
$student = [
    "name" => "Dara",
    "age" => 20,
    "major" => "IT"
];

foreach ($student as $key => $value) {
    echo $key . ": " . $value . "<br>";
}
```

Multidimensional array:

``` php
$students = [
    ["name" => "Dara", "score" => 85],
    ["name" => "Sokha", "score" => 92],
    ["name" => "Malis", "score" => 76]
];

foreach ($students as $student) {
    echo $student["name"] . " - " . $student["score"] . "<br>";
}
```

### 6.5 Useful Array Functions

  ----------------------------------------------------------------------------------
  Function                Purpose                 Example
  ----------------------- ----------------------- ----------------------------------
  `count()`               Counts array elements   `count($students)`

  `array_push()`          Adds one or more        `array_push($students, "Bopha")`
                          elements to the end     

  `array_pop()`           Removes the last        `array_pop($students)`
                          element                 

  `in_array()`            Checks whether a value  `in_array("PHP", $subjects)`
                          exists                  

  `array_sum()`           Calculates the sum of   `array_sum($scores)`
                          numeric values          

  `sort()`                Sorts an indexed array  `sort($scores)`
                          in ascending order      

  `rsort()`               Sorts an indexed array  `rsort($scores)`
                          in descending order     
  ----------------------------------------------------------------------------------

Example:

``` php
$scores = [80, 65, 90, 75];

echo "Number of scores: " . count($scores) . "<br>";
echo "Total score: " . array_sum($scores) . "<br>";

sort($scores);

foreach ($scores as $score) {
    echo $score . "<br>";
}
```

**Note:** `sort()` and `rsort()` re-index the array. For associative
arrays, other sorting functions such as `asort()` and `ksort()` preserve
or sort keys in different ways.

------------------------------------------------------------------------

## 7. Practical Project -- Student Score Calculator

### 7.1 Project Requirements

Create a PHP program that stores student names and their scores, then
displays:

1.  Student name.
2.  Student score.
3.  Student grade.
4.  Pass or fail result.
5.  Total number of students.
6.  Class average score.
7.  Number of students who passed and failed.

Use:

-   An array to store student records.
-   A function to calculate grades.
-   A function to calculate pass/fail status.
-   A loop to display student records.
-   Conditions to determine grades and results.

### 7.2 Complete Example

Create `student_scores.php`:

``` php
<?php

$students = [
    ["name" => "Dara", "score" => 85],
    ["name" => "Sokha", "score" => 92],
    ["name" => "Malis", "score" => 45],
    ["name" => "Bopha", "score" => 68],
    ["name" => "Vannak", "score" => 78]
];

function getGrade(float $score): string
{
    if ($score < 0 || $score > 100) {
        return "Invalid";
    }

    if ($score >= 90) {
        return "A";
    } elseif ($score >= 80) {
        return "B";
    } elseif ($score >= 70) {
        return "C";
    } elseif ($score >= 60) {
        return "D";
    } elseif ($score >= 50) {
        return "E";
    }

    return "F";
}

function getResult(float $score): string
{
    return $score >= 50 ? "Passed" : "Failed";
}

$totalScore = 0;
$passedCount = 0;
$failedCount = 0;

echo "<h2>Student Score Report</h2>";

echo "<table border='1' cellpadding='8'>";
echo "<tr>";
echo "<th>No.</th>";
echo "<th>Name</th>";
echo "<th>Score</th>";
echo "<th>Grade</th>";
echo "<th>Result</th>";
echo "</tr>";

foreach ($students as $index => $student) {
    $name = $student["name"];
    $score = $student["score"];

    $grade = getGrade($score);
    $result = getResult($score);

    $totalScore += $score;

    if ($result === "Passed") {
        $passedCount++;
    } else {
        $failedCount++;
    }

    echo "<tr>";
    echo "<td>" . ($index + 1) . "</td>";
    echo "<td>" . htmlspecialchars($name, ENT_QUOTES, "UTF-8") . "</td>";
    echo "<td>" . $score . "</td>";
    echo "<td>" . $grade . "</td>";
    echo "<td>" . $result . "</td>";
    echo "</tr>";
}

echo "</table>";

$studentCount = count($students);
$average = $studentCount > 0 ? $totalScore / $studentCount : 0;

echo "<h3>Summary</h3>";
echo "Total Students: " . $studentCount . "<br>";
echo "Class Average: " . number_format($average, 2) . "<br>";
echo "Passed: " . $passedCount . "<br>";
echo "Failed: " . $failedCount . "<br>";

?>
```

### 7.3 Expected Output

The report should show five students with their scores, grades, and
pass/fail results. The summary should show:

-   Total students: 5
-   Total score: 368
-   Class average: 73.60
-   Passed: 4
-   Failed: 1

### 7.4 Teacher Discussion

Ask students:

1.  Why do we store student records in an array?
2.  Why do we use `foreach` instead of writing each student manually?
3.  Why is grade calculation placed inside a function?
4.  What happens if a student has a score of 105?
5.  Why do we use `htmlspecialchars()` when displaying a name?

**Teaching note:** The example uses fixed data in a PHP array. In a
later lesson, students will learn to receive user input through HTML
forms and then store records in a MySQL database.

------------------------------------------------------------------------

## 8. Additional Student Exercises

### Exercise 1 -- Number Checker

Write a program that stores a number in a variable and displays whether
it is:

-   Positive
-   Negative
-   Zero

### Exercise 2 -- Multiplication Table

Use a `for` loop to display the multiplication table for a number from 1
to 10.

Example for 5:

``` text
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

### Exercise 3 -- Function Calculator

Create four functions:

-   `add($a, $b)`
-   `subtract($a, $b)`
-   `multiply($a, $b)`
-   `divide($a, $b)`

For division, check that the second number is not zero.

### Exercise 4 -- Product Array

Create an associative array for one product containing:

-   Product ID
-   Product name
-   Price
-   Quantity

Calculate the total price using a function.

### Exercise 5 -- Student Statistics

Given an array of student scores:

``` php
$scores = [75, 90, 45, 82, 68, 95, 50];
```

Display:

-   All scores.
-   The highest score.
-   The lowest score.
-   The total score.
-   The average score.
-   The number of students who passed.

------------------------------------------------------------------------

## 9. Knowledge Check

### Questions

1.  What is the purpose of an `if` statement?
2.  What is the difference between `if...else` and `if...elseif...else`?
3.  What is the difference between `while` and `do...while`?
4.  When should we use a `foreach` loop?
5.  What does `break` do?
6.  What is a PHP function?
7.  What is the difference between a parameter and a return value?
8.  What is an indexed array?
9.  What is an associative array?
10. What is a multidimensional array?
11. What does `count()` return?
12. Why should we use functions instead of repeating the same code?

### Suggested Answers

1.  It executes a block of code when a condition is true.
2.  `if...else` handles two paths; `elseif` allows multiple conditions
    to be tested.
3.  `while` checks before running; `do...while` runs once before
    checking.
4.  When iterating through array elements.
5.  It immediately stops the current loop.
6.  A reusable block of code that performs a task.
7.  A parameter receives input; a return value sends a result back to
    the caller.
8.  An array accessed using numeric indexes.
9.  An array accessed using named keys.
10. An array that contains other arrays.
11. The number of elements in an array.
12. Functions reduce duplication and make code easier to maintain and
    reuse.

------------------------------------------------------------------------

## 10. Suggested 2-Hour Teaching Schedule

  -----------------------------------------------------------------------
  Time                    Topic                   Activity
  ----------------------- ----------------------- -----------------------
  0--10 min               Review Lesson 2         Review operators and
                                                  data types

  10--30 min              Conditional Statements  Explain and practice
                                                  `if`, `else`, `elseif`

  30--50 min              Loops                   Practice `for`,
                                                  `while`, `do...while`,
                                                  `foreach`

  50--70 min              Functions               Create functions with
                                                  parameters and return
                                                  values

  70--90 min              Arrays                  Practice indexed,
                                                  associative, and
                                                  multidimensional arrays

  90--115 min             Student Score           Build the practical
                          Calculator              project

  115--120 min            Review and Homework     Knowledge check and
                                                  assignment
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 11. Homework

Build a **Student Score Management Report** using PHP.

Requirements:

1.  Store at least 8 students in a multidimensional array.
2.  Each student must have an ID, name, and score.
3.  Create a function to calculate the grade.
4.  Create a function to determine pass/fail status.
5.  Use `foreach` to display all students.
6.  Calculate the total score and average score.
7.  Display the highest and lowest scores.
8.  Count how many students passed and failed.
9.  Validate that every score is between 0 and 100.

**Submission:**

-   `homework.php`
-   Screenshot of the program output.
-   Short explanation of the functions and arrays used.

## 12. Lesson Completion Checklist

Students should be able to:

-   [ ] Write `if`, `else`, and `elseif` statements.
-   [ ] Combine conditions using logical operators.
-   [ ] Use `for`, `while`, and `do...while` loops.
-   [ ] Iterate through arrays using `foreach`.
-   [ ] Use `break` and `continue`.
-   [ ] Create functions with parameters.
-   [ ] Return values from functions.
-   [ ] Create indexed arrays.
-   [ ] Create associative arrays.
-   [ ] Create multidimensional arrays.
-   [ ] Use common array functions.
-   [ ] Complete the Student Score Calculator.

------------------------------------------------------------------------

## 13. Next Lesson

**Lesson 4 -- PHP Object-Oriented Programming (OOP)**

Topics:

-   What is OOP?
-   Classes and Objects
-   Constructors
-   Access Modifiers
-   Inheritance

**Practical:** Create a `Student` class with properties and methods.
