# Lesson 1 --- PHP Fundamentals I

## PHP Introduction, Installation, Syntax, Comments, Variables, Output and Data Types

**Course:** PHP Web Development with MySQL Database\
**Session:** 1 of 10\
**Duration:** 2 Hours\
**Level:** Beginner\
**Teaching approach:** 30% theory + 70% practical

------------------------------------------------------------------------

## 1. Lesson Overview

In this lesson, students are introduced to PHP and learn how to run a
PHP script in a local web development environment. They will practice
PHP syntax, comments, variables, output statements, and the basic PHP
data types.

At the end of the lesson, students will create a simple Student Profile
page using PHP and HTML.

## 2. Learning Objectives

By the end of this lesson, students should be able to:

1.  Explain what PHP is and where it is used.
2.  Describe the basic request flow between a browser, web server, and
    PHP interpreter.
3.  Set up or use a local PHP development environment.
4.  Create and run a PHP file through a web server.
5.  Write basic PHP syntax and comments.
6.  Declare variables and assign values.
7.  Display output using `echo` and `print`.
8.  Identify common PHP data types.

## 3. Prerequisites

Students should:

-   Know how to use a computer and a web browser.
-   Understand basic HTML tags and page structure.
-   Be able to create and save files in a folder.
-   Have basic familiarity with a code editor.

## 4. Required Tools

-   PHP 8.x
-   A local web server, such as Apache, or PHP's built-in development
    server
-   Visual Studio Code or another code editor
-   A modern web browser
-   XAMPP, MAMP, or a separately installed PHP environment

**Instructor preparation:** Confirm PHP is installed and the web server
can serve a PHP file before class. If using XAMPP or MAMP, identify the
document root folder students should use.

------------------------------------------------------------------------

# 5. Lesson Content

## Topic 1 --- Introduction to PHP

### 1.1 What is PHP?

PHP is a server-side scripting language commonly used to build dynamic
websites and web applications.

PHP code runs on the server. The server sends the resulting response,
commonly HTML, to the browser.

PHP can be used to:

-   Generate dynamic web pages.
-   Process form submissions.
-   Read and write files.
-   Manage sessions and cookies.
-   Connect to databases such as MySQL.
-   Build APIs and web applications.

### 1.2 Client-side and server-side processing

**Client-side:** Code such as HTML, CSS, and JavaScript can be delivered
to and processed by the browser.

**Server-side:** PHP runs on the web server. The browser normally
receives the generated response, not the PHP source code.

### 1.3 Basic PHP request flow

1.  A user enters a URL or submits a form in the browser.
2.  The browser sends an HTTP request to the web server.
3.  The web server passes the PHP file to the PHP interpreter.
4.  PHP executes the script.
5.  The server returns the generated response to the browser.
6.  The browser displays the response.

### 1.4 First PHP example

Create a file named `hello.php`:

``` php
<?php
echo "Hello, PHP!";
```

Open the file through your local web server, for example:

``` text
http://localhost/hello.php
```

Do not open a PHP file by double-clicking it or using a `file://` URL.
PHP needs to be processed by a PHP-enabled server.

------------------------------------------------------------------------

## Topic 2 --- PHP Installation and Environment Setup

### 2.1 Check the PHP installation

Open Terminal, Command Prompt, or the terminal inside your code editor
and run:

``` bash
php -v
```

If PHP is installed and available in your PATH, the command displays the
installed PHP version.

### 2.2 Option A: Use XAMPP or MAMP

1.  Install XAMPP or MAMP.
2.  Start the web server.
3.  Find the document root folder.
    -   XAMPP commonly uses `htdocs`.
    -   MAMP commonly uses `htdocs` within its application directory.
4.  Create a project folder, such as `php-course`.
5.  Create `hello.php` inside that folder.
6.  Open the project in a browser using the local server address.

Example:

``` text
http://localhost/php-course/hello.php
```

### 2.3 Option B: Use PHP's built-in development server

Open a terminal in your project directory and run:

``` bash
php -S localhost:8000
```

Then visit:

``` text
http://localhost:8000/hello.php
```

The built-in server is intended for local development and testing, not
public production hosting.

### 2.4 Suggested project structure

``` text
php-course/
├── lesson-01/
│   ├── hello.php
│   └── student-profile.php
└── index.html
```

------------------------------------------------------------------------

## Topic 3 --- PHP Syntax

### 3.1 PHP opening and closing tags

PHP code is written inside PHP tags:

``` php
<?php
// PHP code goes here
```

A PHP-only file usually does not need a closing `?>` tag.

### 3.2 PHP statements

Most PHP statements end with a semicolon:

``` php
<?php
$name = "Dara";
$age = 20;

echo $name;
echo $age;
```

### 3.3 PHP mixed with HTML

PHP can be embedded in an HTML document:

``` php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First PHP Page</title>
</head>
<body>
    <h1>
        <?php echo "Welcome to PHP"; ?>
    </h1>
</body>
</html>
```

### 3.4 Case sensitivity

-   PHP variable names are case-sensitive.
-   PHP keywords and many language constructs are generally
    case-insensitive, but students should consistently use the standard
    lowercase spelling.
-   Function names are generally case-insensitive, but consistent
    lowercase spelling is recommended.

Example:

``` php
<?php
$name = "Dara";

echo $name; // Works
// echo $Name; // Different variable; undefined
```

------------------------------------------------------------------------

## Topic 4 --- PHP Comments

Comments are notes in source code. PHP does not execute comments.

### 4.1 Single-line comments

``` php
<?php
// This is a single-line comment

# This is also a single-line comment
```

### 4.2 Multi-line comments

``` php
<?php
/*
This is a multi-line comment.
It can contain several lines.
*/
```

### 4.3 Why use comments?

-   Explain code that may be difficult to understand.
-   Document the purpose of a section.
-   Leave notes for future development.
-   Temporarily disable code while debugging.

Use comments to explain why code exists, not to repeat every line in
natural language.

------------------------------------------------------------------------

## Topic 5 --- PHP Variables

### 5.1 What is a variable?

A variable stores a value that a program can use or change.

In PHP, a variable begins with the `$` symbol.

``` php
<?php
$name = "Dara";
$age = 20;
$price = 12.50;

echo $name;
```

### 5.2 Variable naming rules

-   A variable starts with `$`.
-   The first character after `$` must be a letter or underscore.
-   It cannot start with a number.
-   Variable names are case-sensitive.
-   Use meaningful names.

Valid examples:

``` php
$name = "Dara";
$studentName = "Sokha";
$_total = 100;
$age2 = 21;
```

Invalid examples:

``` php
// $2age = 21;
// $student-name = "Dara";
```

### 5.3 Assigning and changing values

``` php
<?php
$score = 70;
echo $score;

$score = 85;
echo $score;
```

The second assignment replaces the value stored in `$score`.

### 5.4 Displaying variables in text

``` php
<?php
$name = "Dara";
$age = 20;

echo "Student name: " . $name;
echo "<br>";
echo "Age: " . $age;
```

The dot (`.`) operator joins strings. It will be studied in more detail
in Lesson 2.

------------------------------------------------------------------------

## Topic 6 --- PHP Echo and Print

Both `echo` and `print` can display output.

### 6.1 Using echo

``` php
<?php
echo "Hello World";
echo "<h1>Welcome</h1>";
```

`echo` can output multiple arguments:

``` php
<?php
echo "Hello ", "PHP ", "Students";
```

### 6.2 Using print

``` php
<?php
print "Hello World";
```

`print` accepts one expression and returns `1`.

### 6.3 Displaying HTML from PHP

``` php
<?php
$name = "Dara";

echo "<h2>Student Information</h2>";
echo "<p>Name: " . htmlspecialchars($name, ENT_QUOTES, "UTF-8") . "</p>";
```

**Good practice:** Escape user-provided text before placing it into
HTML. The example uses `htmlspecialchars()` to reduce the risk of HTML
or script injection.

------------------------------------------------------------------------

## Topic 7 --- PHP Data Types

A data type describes the kind of value stored in a variable.

### 7.1 String

A string is text.

``` php
<?php
$name = "Dara";
$course = "PHP Web Development";
```

### 7.2 Integer

An integer is a whole number without a decimal part.

``` php
<?php
$age = 20;
$quantity = 5;
```

### 7.3 Float

A float is a number with a decimal part.

``` php
<?php
$price = 12.50;
$average = 85.75;
```

### 7.4 Boolean

A boolean has one of two values: `true` or `false`.

``` php
<?php
$isActive = true;
$isPaid = false;
```

### 7.5 Array

An array stores multiple values.

``` php
<?php
$subjects = ["PHP", "MySQL", "HTML"];

echo $subjects[0]; // PHP
```

Arrays will be studied in more detail in Lesson 3.

### 7.6 Object

An object is an instance of a class. Classes and objects will be studied
in Lesson 4.

``` php
<?php
class Student
{
    public string $name = "Dara";
}

$student = new Student();

echo $student->name;
```

### 7.7 NULL

`NULL` represents a variable with no value.

``` php
<?php
$middleName = null;
```

### 7.8 Check a variable's type

Use `var_dump()` to inspect a value and its type:

``` php
<?php
$name = "Dara";
$age = 20;
$price = 12.50;
$isActive = true;

var_dump($name);
var_dump($age);
var_dump($price);
var_dump($isActive);
```

------------------------------------------------------------------------

# 6. Complete Practical: Student Profile Page

## 6.1 Requirements

Create a page named `student-profile.php`.

The page should display:

-   Student name
-   Student ID
-   Age
-   Gender
-   Course name
-   Enrollment status

Use PHP variables to store the information and HTML to organize the
page.

## 6.2 Example solution

``` php
<?php
$studentName = "Dara";
$studentId = "ST001";
$age = 20;
$gender = "Male";
$courseName = "PHP Web Development";
$isActive = true;

$status = $isActive ? "Active" : "Inactive";
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student Profile</title>
</head>
<body>
    <h1>Student Profile</h1>

    <p>
        <strong>Student ID:</strong>
        <?= htmlspecialchars($studentId, ENT_QUOTES, "UTF-8") ?>
    </p>

    <p>
        <strong>Name:</strong>
        <?= htmlspecialchars($studentName, ENT_QUOTES, "UTF-8") ?>
    </p>

    <p>
        <strong>Age:</strong>
        <?= $age ?>
    </p>

    <p>
        <strong>Gender:</strong>
        <?= htmlspecialchars($gender, ENT_QUOTES, "UTF-8") ?>
    </p>

    <p>
        <strong>Course:</strong>
        <?= htmlspecialchars($courseName, ENT_QUOTES, "UTF-8") ?>
    </p>

    <p>
        <strong>Status:</strong>
        <?= $status ?>
    </p>
</body>
</html>
```

The `<?= ... ?>` syntax is PHP's short echo tag. It outputs the value of
an expression.

## 6.3 Student tasks

1.  Change the student information to your own sample data.
2.  Add a variable for the student's email address.
3.  Add a variable for the student's phone number.
4.  Add a variable for the enrollment year.
5.  Display all information in a well-structured HTML page.
6.  Use `var_dump()` to inspect at least three variables.

------------------------------------------------------------------------

# 7. Additional Exercises

## Exercise 1 --- Personal Information

Create a PHP page that declares and displays:

-   Full name
-   Age
-   Address
-   Email
-   Phone number

Use an appropriate data type for each value.

## Exercise 2 --- Product Information

Create variables for:

-   Product ID
-   Product name
-   Product price
-   Product quantity
-   Product availability

Display the information in an HTML table.

## Exercise 3 --- Data Type Practice

Declare one variable for each of these types:

-   String
-   Integer
-   Float
-   Boolean
-   Array
-   NULL

Use `var_dump()` to display the type and value.

## Exercise 4 --- Find and Fix Errors

Review this code and identify the errors:

``` php
<?php
$name = "Dara"
$age = 20;

echo $Name;
echo "Age: " $age;
```

Correct the code and explain each correction.

------------------------------------------------------------------------

# 8. Knowledge Check

Answer these questions after completing the lesson.

1.  What is PHP?
2.  Is PHP a client-side or server-side programming language?
3.  Why must PHP files be processed through a web server?
4.  What command can you use to check the PHP version?
5.  Which symbol is used to declare a PHP variable?
6.  What is the difference between `echo` and `print`?
7.  What is the purpose of a PHP comment?
8.  Name at least five PHP data types.
9.  Are PHP variable names case-sensitive?
10. What does `var_dump()` do?

## Suggested answers

1.  PHP is a server-side scripting language commonly used for web
    development.
2.  PHP is primarily a server-side language.
3.  The server needs to execute PHP code and return the generated
    response.
4.  `php -v`.
5.  The dollar sign (`$`).
6.  Both output values; `echo` can accept multiple arguments, while
    `print` accepts one expression and returns `1`.
7.  Comments document code and are not executed.
8.  String, integer, float, boolean, array, object, and NULL.
9.  Yes.
10. It displays information about a variable, including its type and
    value.

------------------------------------------------------------------------

# 9. Suggested 2-Hour Teaching Plan

  ------------------------------------------------------------------------
  Time                  Teaching activity                         Duration
  --------------------- --------------------- ----------------------------
  00:00--00:10          Introduce PHP and                           10 min
                        lesson objectives     

  00:10--00:25          Explain client-side                         15 min
                        and server-side       
                        processing            

  00:25--00:40          PHP installation and                        15 min
                        environment setup     

  00:40--00:55          PHP syntax and                              15 min
                        comments              

  00:55--01:15          Variables, echo and                         20 min
                        print                 

  01:15--01:30          PHP data types                              15 min

  01:30--01:55          Student Profile                             25 min
                        practical exercise    

  01:55--02:00          Knowledge check and                          5 min
                        lesson review         

  **Total**                                                    **120 min**
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 10. Homework

Create a PHP page named `my-profile.php`.

### Requirements

1.  Declare at least eight variables.
2.  Use at least four different PHP data types.
3.  Display the information using HTML.
4.  Use both `echo` and `print`.
5.  Include at least two PHP comments.
6.  Use `var_dump()` to inspect three variables.
7.  Format the page using basic HTML and CSS.

### Submission

Submit:

-   `my-profile.php`
-   Any additional CSS file used
-   A screenshot of the result in a web browser

------------------------------------------------------------------------

# 11. Lesson Completion Checklist

-   [ ] I understand what PHP is.
-   [ ] I can explain how PHP runs on a web server.
-   [ ] I can check my PHP version.
-   [ ] I can create and run a PHP file.
-   [ ] I understand PHP syntax and comments.
-   [ ] I can declare and update variables.
-   [ ] I can display output using `echo` and `print`.
-   [ ] I can identify common PHP data types.
-   [ ] I can use `var_dump()` to inspect a variable.
-   [ ] I can create a Student Profile page.

**Next lesson:** Lesson 2 --- PHP Fundamentals II: Strings, Numbers,
Type Casting, Math, Constants and Operators.

------------------------------------------------------------------------

**End of Lesson 1**
