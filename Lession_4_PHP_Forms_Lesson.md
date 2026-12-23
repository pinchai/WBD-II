# Session 5 – PHP Forms and Form Handling

**Course:** PHP Web Development with MySQL Database  
**Session:** 5 of 10  
**Duration:** 2 Hours  
**Level:** Beginner to Intermediate

---

## 1. Learning Objectives

By the end of this lesson, students will be able to:

1. Explain how HTML forms send data to a PHP application.
2. Identify the differences between the GET and POST methods.
3. Receive and process form data using PHP.
4. Check whether required fields have been submitted.
5. Validate URLs and email addresses using PHP filter functions.
6. Display validation errors and safely display submitted values.
7. Build a student registration form with server-side validation.

## 2. Lesson Schedule

| Time | Topic | Activity |
|---|---|---|
| 0–10 min | Introduction to PHP Forms | Explain the form submission process |
| 10–30 min | GET and POST | Submit data using both methods |
| 30–45 min | PHP Form Handling | Read submitted values |
| 45–65 min | Required Fields | Check empty inputs |
| 65–85 min | URL and Email Validation | Use PHP filter functions |
| 85–105 min | Complete Form Processing | Combine form and validation logic |
| 105–120 min | Practical Lab | Build a student registration form |

---

## 3. Introduction to HTML Forms and PHP

An HTML form collects information from users. PHP can receive and process the submitted information on the server.

Common form fields include:

- Text input
- Email input
- Password input
- Number input
- Radio buttons
- Checkboxes
- Select lists
- Textareas
- Submit buttons

### Basic Form Example

Create a file named `index.php`.

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>PHP Form</title>
</head>
<body>

    <h2>Student Information</h2>

    <form action="process.php" method="POST">
        <label>Name:</label>
        <input type="text" name="name">

        <button type="submit">Submit</button>
    </form>

</body>
</html>
```

Create another file named `process.php`.

```php
<?php
$name = $_POST['name'];

echo "Student Name: " . $name;
```

**Explanation:**

- `action` specifies the PHP file that receives the submitted data.
- `method` specifies how the browser sends the data.
- `name` identifies a form field in the submitted data.
- The submit button sends the form.
- PHP reads submitted POST values using `$_POST`.

For a real application, validate the submitted value before using it.

---

## 4. GET and POST Methods

HTML forms commonly use two HTTP methods: `GET` and `POST`.

### 4.1 GET Method

The GET method sends form values as part of the URL query string.

**Example:**

```html
<form action="search.php" method="GET">
    <input type="text" name="keyword" placeholder="Search student">
    <button type="submit">Search</button>
</form>
```

In `search.php`:

```php
<?php
$keyword = $_GET['keyword'] ?? '';

echo "Search keyword: " . htmlspecialchars($keyword);
```

If the user searches for `Dara`, the URL may look like:

```text
search.php?keyword=Dara
```

**Common uses:**

- Search forms
- Filtering records
- Pagination
- Non-sensitive query parameters

### 4.2 POST Method

The POST method sends form values in the HTTP request body rather than putting them in the URL query string.

**Example:**

```html
<form action="register.php" method="POST">
    <input type="text" name="name" placeholder="Enter name">
    <input type="email" name="email" placeholder="Enter email">

    <button type="submit">Register</button>
</form>
```

In `register.php`:

```php
<?php
$name = $_POST['name'] ?? '';
$email = $_POST['email'] ?? '';

echo "Name: " . htmlspecialchars($name) . "<br>";
echo "Email: " . htmlspecialchars($email);
```

**Common uses:**

- Registration forms
- Login forms
- Contact forms
- Creating or updating records

### 4.3 GET vs. POST

| Feature | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Visible in URL | Yes | No |
| Typical purpose | Retrieve or search data | Submit data for processing |
| Bookmarkable URL | Usually yes | Not as a submitted request |
| Suitable for passwords | No | Prefer POST over GET, with HTTPS and proper security |

**Important:** POST does not automatically encrypt data or make it secure. Use HTTPS, validate input, and apply appropriate security controls. GET and POST are not substitutes for authentication or authorization.

---

## 5. PHP Superglobal Variables

PHP provides superglobal arrays to access request data.

| Superglobal | Purpose |
|---|---|
| `$_GET` | Values submitted through the GET method |
| `$_POST` | Values submitted through the POST method |
| `$_REQUEST` | A combined source of request data, depending on PHP configuration |
| `$_SERVER` | Server and request information |

For form processing, prefer `$_GET` or `$_POST` explicitly so the expected input source is clear.

### Checking the Request Method

```php
<?php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    echo "The form was submitted using POST.";
} else {
    echo "Please submit the form.";
}
```

### Using the Null Coalescing Operator

A field may not exist in the request. Use `??` to provide a default value.

```php
<?php
$name = $_POST['name'] ?? '';
$email = $_POST['email'] ?? '';
```

This avoids an undefined array key warning when a field is missing.

---

## 6. Required Field Validation

Validation checks whether submitted data meets the application's requirements.

A required field should not be empty.

### Example: Required Name

```php
<?php
$name = trim($_POST['name'] ?? '');

if ($name === '') {
    echo "Name is required.";
} else {
    echo "Welcome, " . htmlspecialchars($name);
}
```

**Explanation:**

- `trim()` removes whitespace from the beginning and end of a string.
- `=== ''` checks whether the resulting string is empty.
- `htmlspecialchars()` helps prevent submitted text from being interpreted as HTML when displayed.

### Example: Multiple Required Fields

```php
<?php
$name = trim($_POST['name'] ?? '');
$email = trim($_POST['email'] ?? '');
$phone = trim($_POST['phone'] ?? '');

$errors = [];

if ($name === '') {
    $errors[] = "Name is required.";
}

if ($email === '') {
    $errors[] = "Email is required.";
}

if ($phone === '') {
    $errors[] = "Phone is required.";
}

if (count($errors) > 0) {
    foreach ($errors as $error) {
        echo htmlspecialchars($error) . "<br>";
    }
} else {
    echo "Form submitted successfully.";
}
```

---

## 7. Email Validation

PHP provides `filter_var()` and `FILTER_VALIDATE_EMAIL` to check whether a value has a valid email format.

### Example

```php
<?php
$email = trim($_POST['email'] ?? '');

if ($email === '') {
    echo "Email is required.";
} elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    echo "Invalid email format.";
} else {
    echo "Valid email format.";
}
```

**Explanation:**

- `filter_var()` applies a filter to a value.
- `FILTER_VALIDATE_EMAIL` checks whether the value has a valid email address format.
- Email format validation does not prove that the mailbox exists or that the user owns it.

---

## 8. URL Validation

Use `FILTER_VALIDATE_URL` to validate URL syntax.

### Example

```php
<?php
$website = trim($_POST['website'] ?? '');

if ($website === '') {
    echo "Website is required.";
} elseif (!filter_var($website, FILTER_VALIDATE_URL)) {
    echo "Invalid URL.";
} else {
    echo "Valid URL.";
}
```

A simple form:

```html
<form action="validate-url.php" method="POST">
    <label>Website:</label>
    <input type="text" name="website" placeholder="https://example.com">

    <button type="submit">Validate</button>
</form>
```

**Note:** URL validation checks syntax. It does not guarantee that the website exists or is safe to visit.

---

## 9. Complete Form Processing

The following example combines:

- POST request checking
- Required field validation
- Email validation
- URL validation
- Error messages
- Safe output using `htmlspecialchars()`

Create `register.php`.

```php
<?php
$name = '';
$email = '';
$website = '';

$errors = [];
$success = false;

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $name = trim($_POST['name'] ?? '');
    $email = trim($_POST['email'] ?? '');
    $website = trim($_POST['website'] ?? '');

    // Validate name
    if ($name === '') {
        $errors[] = "Name is required.";
    }

    // Validate email
    if ($email === '') {
        $errors[] = "Email is required.";
    } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        $errors[] = "Invalid email format.";
    }

    // Validate website
    if ($website !== '' && !filter_var($website, FILTER_VALIDATE_URL)) {
        $errors[] = "Invalid website URL.";
    }

    if (empty($errors)) {
        $success = true;
    }
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student Registration</title>
</head>
<body>

    <h2>Student Registration</h2>

    <?php if ($success): ?>
        <p style="color: green;">Registration information is valid.</p>
        <p>Name: <?= htmlspecialchars($name) ?></p>
        <p>Email: <?= htmlspecialchars($email) ?></p>
        <p>Website: <?= htmlspecialchars($website) ?></p>
    <?php else: ?>

        <?php if (!empty($errors)): ?>
            <ul style="color: red;">
                <?php foreach ($errors as $error): ?>
                    <li><?= htmlspecialchars($error) ?></li>
                <?php endforeach; ?>
            </ul>
        <?php endif; ?>

        <form action="" method="POST">
            <div>
                <label>Name:</label>
                <input
                    type="text"
                    name="name"
                    value="<?= htmlspecialchars($name) ?>"
                >
            </div>

            <br>

            <div>
                <label>Email:</label>
                <input
                    type="text"
                    name="email"
                    value="<?= htmlspecialchars($email) ?>"
                >
            </div>

            <br>

            <div>
                <label>Website (optional):</label>
                <input
                    type="text"
                    name="website"
                    value="<?= htmlspecialchars($website) ?>"
                >
            </div>

            <br>

            <button type="submit">Register</button>
        </form>

    <?php endif; ?>

</body>
</html>
```

**Important security notes:**

1. Always validate submitted data on the server, even when HTML attributes such as `required` and `type="email"` are used.
2. Escape user-provided values when displaying them in HTML.
3. Do not trust hidden inputs or values submitted by the browser.
4. Use HTTPS when transmitting sensitive information.
5. This lesson validates form input only; it does not yet save registration data to MySQL.

---

## 10. Practical Lab – Student Registration Form

**Objective:** Build a student registration form using HTML and PHP.

### Requirements

Create a form with these fields:

| Field | Input Type | Validation |
|---|---|---|
| Student ID | Text | Required |
| Full Name | Text | Required |
| Gender | Radio | Required |
| Date of Birth | Date | Required |
| Email | Email/Text | Required and valid email |
| Phone | Text | Required |
| Website | URL/Text | Optional, but valid if provided |
| Address | Textarea | Required |

### Tasks

1. Create a file named `student_register.php`.
2. Design the registration form using HTML.
3. Set the form method to `POST`.
4. Check the request method before processing.
5. Read all submitted values using `$_POST`.
6. Validate all required fields.
7. Validate the email address using `FILTER_VALIDATE_EMAIL`.
8. Validate the website using `FILTER_VALIDATE_URL` when it is provided.
9. Display all validation errors.
10. If there are no errors, display the submitted student information.
11. Use `htmlspecialchars()` when displaying user input.

### Suggested Folder Structure

```text
session_5/
│
└── student_register.php
```

### Sample Output

```text
Student Registration Successful

Student ID: ST001
Full Name: Dara
Gender: Male
Date of Birth: 2005-05-10
Email: dara@example.com
Phone: 012345678
Website: https://example.com
Address: Phnom Penh, Cambodia
```

### Test Cases

| Test | Input | Expected Result |
|---|---|---|
| 1 | Submit all fields empty | Show required field errors |
| 2 | Enter a valid name and invalid email | Show email error |
| 3 | Enter an invalid website URL | Show URL error |
| 4 | Enter valid required information | Display successful registration |
| 5 | Enter HTML tags in the name | Display them as text, not executable HTML |

---

## 11. Additional Exercises

### Exercise 1 – Contact Form

Create a contact form with:

- Name
- Email
- Subject
- Message

Requirements:

1. Use POST.
2. All fields are required.
3. Validate the email address.
4. Display validation errors.
5. Display the submitted information if valid.

### Exercise 2 – Login Form

Create a simple login form with:

- Username
- Password

Requirements:

1. Use POST.
2. Check whether both fields are empty.
3. Compare the submitted values with sample credentials defined in PHP.
4. Display `Login Successful` or `Invalid Username or Password`.

**Note:** This is only a form-handling exercise. Real login systems should use password hashing, sessions, and appropriate authentication protections.

### Exercise 3 – Product Form

Create a product form with:

- Product ID
- Product Name
- Category
- Price
- Quantity
- Description

Requirements:

1. Use POST.
2. Validate required fields.
3. Ensure price and quantity are numeric.
4. Ensure price and quantity are not negative.
5. Display the product information.
6. Calculate and display the total amount (`price * quantity`).

---

## 12. Review Questions

1. What is an HTML form?
2. What is the purpose of the `action` attribute?
3. What is the difference between GET and POST?
4. What is the purpose of the `name` attribute in an input?
5. What is `$_GET`?
6. What is `$_POST`?
7. How can PHP check the request method?
8. What does `trim()` do?
9. What is form validation?
10. What does `filter_var()` do?
11. What is the purpose of `FILTER_VALIDATE_EMAIL`?
12. What is the purpose of `FILTER_VALIDATE_URL`?
13. Why should server-side validation be used?
14. Why should `htmlspecialchars()` be used when displaying user input?
15. Does POST automatically encrypt submitted data?

---

## 13. Key Takeaways

- HTML forms collect information from users.
- PHP processes submitted form data on the server.
- GET sends data in the URL query string.
- POST sends data in the request body.
- `$_GET` and `$_POST` access submitted form values.
- `$_SERVER['REQUEST_METHOD']` identifies the request method.
- `trim()` helps remove unwanted surrounding whitespace.
- `filter_var()` can validate email addresses and URLs.
- Server-side validation is essential.
- `htmlspecialchars()` helps safely display user input in HTML.

## 14. Suggested Homework

Create a **Course Registration Form** using PHP.

### Required Fields

- Registration ID
- Student Name
- Gender
- Email
- Phone Number
- Course Name
- Study Shift (Morning / Afternoon / Evening)
- Address

### Requirements

1. Use the POST method.
2. Validate all required fields.
3. Validate email format.
4. Validate phone number according to a clearly defined format.
5. Display validation errors.
6. Display a registration summary when all fields are valid.
7. Preserve entered values when validation fails.
8. Use `htmlspecialchars()` when displaying submitted values.

**Submission:** Submit the PHP source file and screenshots showing both validation errors and successful form submission.
