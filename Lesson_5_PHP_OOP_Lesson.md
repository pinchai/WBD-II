# Session 4 – PHP Object-Oriented Programming (OOP)

**Course:** PHP Web Development with MySQL Database  
**Session:** 4 of 10  
**Duration:** 2 Hours  
**Level:** Beginner to Intermediate

---

## 1. Learning Objectives

By the end of this lesson, students will be able to:

1. Explain the meaning and benefits of Object-Oriented Programming (OOP).
2. Define a PHP class and create objects from that class.
3. Declare properties and methods.
4. Use a constructor to initialize an object.
5. Apply `public`, `protected`, and `private` access modifiers.
6. Create a child class using inheritance.
7. Build a simple `Student` class with properties and methods.

## 2. Lesson Schedule

| Time | Topic | Activity |
|---|---|---|
| 0–10 min | Introduction to OOP | Discuss procedural vs. object-oriented programming |
| 10–30 min | Classes and Objects | Create a class and instantiate objects |
| 30–45 min | Properties and Methods | Add data and behavior to a class |
| 45–60 min | Constructors | Initialize objects with `__construct()` |
| 60–80 min | Access Modifiers | Compare `public`, `protected`, and `private` |
| 80–100 min | Inheritance | Create and extend a parent class |
| 100–120 min | Practical Lab | Build a `Student` class |

---

## 3. Introduction to OOP

Object-Oriented Programming (OOP) is a programming approach that organizes code around **classes** and **objects**.

An object can represent a real-world thing, such as:

- A student
- A product
- A customer
- A bank account
- A vehicle

An object commonly contains:

- **Properties:** Data or characteristics of the object.
- **Methods:** Functions or actions that the object can perform.

### Procedural vs. Object-Oriented Programming

**Procedural example:**

```php
<?php
$studentName = "Dara";
$studentAge = 20;

function displayStudent($name, $age) {
    echo "Name: " . $name . "<br>";
    echo "Age: " . $age;
}

displayStudent($studentName, $studentAge);
```

**Object-oriented example:**

```php
<?php
class Student {
    public $name;
    public $age;

    public function displayInfo() {
        echo "Name: " . $this->name . "<br>";
        echo "Age: " . $this->age;
    }
}

$student = new Student();
$student->name = "Dara";
$student->age = 20;
$student->displayInfo();
```

OOP groups related data and behavior together. This can make larger applications easier to organize, reuse, and maintain.

---

## 4. Classes and Objects

### 4.1 What is a Class?

A **class** is a blueprint or template used to create objects. It defines the properties and methods that its objects can have.

### 4.2 What is an Object?

An **object** is an instance of a class. Multiple objects can be created from the same class, and each object can hold different property values.

### 4.3 Class Syntax

```php
<?php
class ClassName {
    // Properties

    // Methods
}
```

### 4.4 Creating an Object

Use the `new` keyword to create an object.

```php
<?php
class Student {
    public $name;
    public $age;
}

$student1 = new Student();
$student1->name = "Dara";
$student1->age = 20;

$student2 = new Student();
$student2->name = "Sokha";
$student2->age = 21;

echo $student1->name; // Dara
echo "<br>";
echo $student2->name; // Sokha
```

### 4.5 Properties and Methods

- A **property** is a variable declared inside a class.
- A **method** is a function declared inside a class.

The `$this` keyword refers to the current object.

```php
<?php
class Product {
    public $name;
    public $price;

    public function showProduct() {
        echo "Product: " . $this->name . "<br>";
        echo "Price: $" . $this->price;
    }
}

$product = new Product();
$product->name = "Keyboard";
$product->price = 25;

$product->showProduct();
```

**Important syntax:**

- Use `->` to access an object's property or method.
- Use `$this->` inside an instance method to access the current object's properties or methods.
- Do not put `$` before a property name after `->`: write `$student->name`, not `$student->$name` when referring to the declared property `name`.

---

## 5. Constructors

A **constructor** is a special method that PHP calls automatically when an object is created.

In PHP, the constructor method is named `__construct()`.

### Example

```php
<?php
class Student {
    public $name;
    public $age;

    public function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    public function displayInfo() {
        echo "Name: " . $this->name . "<br>";
        echo "Age: " . $this->age;
    }
}

$student1 = new Student("Dara", 20);
$student2 = new Student("Sokha", 21);

$student1->displayInfo();

echo "<hr>";

$student2->displayInfo();
```

### Why Use a Constructor?

A constructor helps initialize an object when it is created. It avoids having to assign the initial property values one by one after creating the object.

### Constructor with Default Values

```php
<?php
class Product {
    public $name;
    public $price;

    public function __construct($name = "Unknown", $price = 0) {
        $this->name = $name;
        $this->price = $price;
    }

    public function display() {
        echo $this->name . " - $" . $this->price;
    }
}

$product1 = new Product("Mouse", 15);
$product2 = new Product();

$product1->display();
echo "<br>";
$product2->display();
```

---

## 6. Access Modifiers

Access modifiers control where class properties and methods can be accessed.

PHP provides three main access modifiers:

| Modifier | Inside the Same Class | In a Child Class | Outside the Class |
|---|---|---|---|
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |
| `private` | Yes | No, not directly | No |

### 6.1 Public

A `public` property or method can be accessed from inside or outside the class.

```php
<?php
class Student {
    public $name = "Dara";
}

$student = new Student();
echo $student->name;
```

### 6.2 Private

A `private` property or method can only be accessed directly from within the class where it is declared.

```php
<?php
class BankAccount {
    private $balance = 100;

    public function getBalance() {
        return $this->balance;
    }
}

$account = new BankAccount();

echo $account->getBalance(); // 100

// This causes an error because balance is private:
// echo $account->balance;
```

### 6.3 Protected

A `protected` property or method can be accessed inside its class and by child classes, but not directly from outside.

```php
<?php
class Person {
    protected $name = "Dara";
}

class Student extends Person {
    public function showName() {
        echo $this->name;
    }
}

$student = new Student();
$student->showName();

// This causes an error because name is protected:
// echo $student->name;
```

### 6.4 Encapsulation

Encapsulation means keeping data and the methods that work with that data together, while controlling access to internal data.

A common pattern is to make a property `private` and provide public methods to read or update it.

```php
<?php
class BankAccount {
    private $balance = 0;

    public function deposit($amount) {
        if ($amount > 0) {
            $this->balance += $amount;
        }
    }

    public function getBalance() {
        return $this->balance;
    }
}

$account = new BankAccount();
$account->deposit(50);

echo "Balance: $" . $account->getBalance();
```

The `deposit()` method checks the amount before changing the balance. This is safer than allowing any code to change the property directly.

---

## 7. Inheritance

**Inheritance** allows a class to reuse and extend the properties and methods of another class.

- **Parent class:** The class being inherited from.
- **Child class:** The class that inherits from the parent.
- Use the `extends` keyword to create inheritance.

### Example

```php
<?php
class Person {
    public $name;
    public $age;

    public function __construct($name, $age) {
        $this->name = $name;
        $this->age = $age;
    }

    public function showInfo() {
        echo "Name: " . $this->name . "<br>";
        echo "Age: " . $this->age . "<br>";
    }
}

class Student extends Person {
    public $studentId;

    public function __construct($name, $age, $studentId) {
        parent::__construct($name, $age);
        $this->studentId = $studentId;
    }

    public function showStudentInfo() {
        $this->showInfo();
        echo "Student ID: " . $this->studentId;
    }
}

$student = new Student("Dara", 20, "ST001");
$student->showStudentInfo();
```

### Understanding `parent::__construct()`

`parent::__construct()` calls the constructor of the parent class. In this example, it initializes the inherited `name` and `age` properties.

### Inheritance Structure

```text
             Person (Parent)
             /            \
        Student          Teacher
        (Child)           (Child)
```

A child class can add its own properties and methods while reusing accessible members from its parent class.

---

## 8. Practical Lab – Create a Student Class

**Objective:** Create a PHP class named `Student` with properties and methods.

### Requirements

1. Create a class named `Student`.
2. Declare these properties:
   - `studentId`
   - `name`
   - `gender`
   - `age`
   - `score`
3. Use a constructor to initialize all five properties.
4. Create a method named `displayInfo()` to display the student's information.
5. Create a method named `getResult()`:
   - Score greater than or equal to 50: display `Pass`.
   - Score less than 50: display `Fail`.
6. Create at least three student objects with different data.
7. Call `displayInfo()` and `getResult()` for each student.

### Starter Code

```php
<?php
class Student {
    public $studentId;
    public $name;
    public $gender;
    public $age;
    public $score;

    public function __construct($studentId, $name, $gender, $age, $score) {
        // Initialize the properties here
    }

    public function displayInfo() {
        // Display student information here
    }

    public function getResult() {
        // Check the score and display Pass or Fail
    }
}

// Create three student objects here.

// Call the methods for each object.
```

### Sample Output

```text
Student ID: ST001
Name: Dara
Gender: Male
Age: 20
Score: 85
Result: Pass

------------------------

Student ID: ST002
Name: Sopheak
Gender: Female
Age: 19
Score: 45
Result: Fail
```

---

## 9. Additional Exercises

### Exercise 1 – Product Class

Create a class named `Product` with:

- Properties: `id`, `name`, `price`, `quantity`
- Constructor: initialize all properties
- Method `getTotal()`: return `price * quantity`
- Method `displayInfo()`: display product details and total amount

Create at least three product objects.

### Exercise 2 – Bank Account

Create a class named `BankAccount` with:

- Private property: `balance`
- Constructor: initialize the balance
- Method `deposit($amount)`: add a positive amount
- Method `withdraw($amount)`: subtract the amount only if it is positive and does not exceed the balance
- Method `getBalance()`: return the current balance

Create an account, deposit money, withdraw money, and display the final balance.

### Exercise 3 – Inheritance

1. Create a parent class named `Person` with `name` and `age`.
2. Create a child class named `Teacher` that extends `Person`.
3. Add a `subject` property to `Teacher`.
4. Use constructors to initialize all properties.
5. Create a method named `displayInfo()`.
6. Create and display at least two teacher objects.

---

## 10. Review Questions

1. What is Object-Oriented Programming?
2. What is the difference between a class and an object?
3. What is a property?
4. What is a method?
5. What does the `new` keyword do?
6. What is the purpose of `__construct()`?
7. What is the difference between `public`, `protected`, and `private`?
8. What does `$this` refer to?
9. What is inheritance?
10. What is the purpose of the `extends` keyword?
11. Why might a class use private properties with public methods?
12. What does `parent::__construct()` do?

---

## 11. Key Takeaways

- A class is a blueprint; an object is an instance of a class.
- Properties store an object's data.
- Methods define an object's behavior.
- The `new` keyword creates an object.
- `__construct()` initializes an object.
- Access modifiers control visibility.
- Encapsulation helps protect and manage object data.
- Inheritance allows a child class to reuse and extend a parent class.

## 12. Suggested Homework

Create a simple **Employee Management** program using OOP.

### Requirements

- Create an `Employee` class.
- Properties: `employeeId`, `name`, `position`, `salary`.
- Use a constructor to initialize the properties.
- Create a method `displayInfo()`.
- Create a method `getAnnualSalary()` that returns monthly salary multiplied by 12.
- Create at least three employee objects and display their information and annual salaries.

**Submission:** Submit the PHP source file and a screenshot of the program output.
