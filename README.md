# JavaScript Sprint Exercises

---

## Sprint 1 – Beginner Level

### Section 1: Variables & Data Types

**Exercise 1**
Declare a variable using `let` called `myName` and assign it your name as a string. Then declare a variable using `const` called `birthYear` and assign it a number. Log both variables to the console.

**Exercise 2**
Declare the following variables and assign them appropriate values:
- A `boolean` variable called `isStudent`
- A `number` variable called `age`
- A `string` variable called `city`

Use `typeof` on each variable and log the results to the console.

**Exercise 3**
Declare a variable `score` using `let` and assign it the value `100`. Then reassign it to `200`. Log the value before and after the reassignment.

**Exercise 4**
Declare a variable using `const` called `pi` and assign it the value `3.14`. Then try to reassign it to a different value. What happens? Write a comment in your code explaining why.

**Exercise 5**
Declare a string variable called `greeting` and assign it the value `"Hello"`. Log its `.length` to the console. Then use string concatenation (`+`) to combine it with the string `" World"` and log the result.

---

### Section 2: Operators

**Exercise 6**
Declare two number variables, `num1 = 20` and `num2 = 6`. Using arithmetic operators, log the result of:
- Adding them
- Subtracting them
- Multiplying them
- Dividing them
- Finding the remainder (modulo)

**Exercise 7**
Declare a variable `x = 10`. Write a comparison using `===` to check if `x` is equal to `10`. Write another comparison using `!==` to check if `x` is not equal to `5`. Log both results.

**Exercise 8**
Using the logical AND (`&&`) operator, check if `5 > 3` AND `10 > 7`. Log the result.  
Using the logical OR (`||`) operator, check if `5 > 10` OR `3 > 1`. Log the result.

---

### Section 3: Conditionals

**Exercise 9**
Declare a variable `temperature = 30`. Write an `if` statement that logs `"It's hot!"` if the temperature is greater than `25`.

**Exercise 10**
Declare a variable `isRaining = false`. Write an `if...else` statement that logs `"Bring an umbrella"` if it is raining, and `"Enjoy the sunshine"` if it is not.

**Exercise 11**
Declare a variable `hour = 14`. Write an `if...else if...else` statement that logs:
- `"Good morning"` if `hour` is less than `12`
- `"Good afternoon"` if `hour` is less than `18`
- `"Good evening"` otherwise

---

### Section 4: Functions

**Exercise 12**
Define a function called `sayHello` that logs `"Hello, World!"` to the console. Then call the function.

**Exercise 13**
Define a function called `addNumbers` that takes two parameters, `a` and `b`, and returns their sum. Call the function with the arguments `4` and `7` and log the result.

**Exercise 14**
Define a function called `isEven` that takes one parameter `number` and returns `true` if the number is even and `false` if it is odd. (Hint: use the `%` operator). Call it with a few different numbers and log the results.

**Exercise 15**
Rewrite the function from Exercise 12 as a **function expression** stored in a variable called `sayHello`. Call it and log the result.

---

## Sprint 2 – Slightly Challenging

### Section 1: Combining Variables, Data Types & Operators

**Exercise 1**
Declare two variables: `firstName = "Sara"` and `lastName = "Ali"`. Using string concatenation, create a third variable called `fullName` that combines them with a space in between. Log `fullName` and its `.length` to the console.

**Exercise 2**
Declare a variable `price = 50`. Using the `+` operator, try concatenating `price` with the string `"$"` and log the result. Then explain in a comment why the result might be unexpected, based on what you learned about mixing types.

**Exercise 3**
Declare three variables: `a = 5`, `b = 10`, `c = 3`. Without changing the variable values, write a single expression using arithmetic operators and parentheses that evaluates to `25`. Log the result.

**Exercise 4**
Declare a variable `value` without assigning it a value. Log its type using `typeof`. Then assign it the number `42` and log its type again. What does this tell you about JavaScript's dynamic typing?

---

### Section 2: Combining Conditionals & Operators

**Exercise 5**
Declare a variable `age = 20`. Using `&&` and comparison operators, write an `if...else` statement that checks if `age` is greater than or equal to `18` AND less than `65`. Log `"Working age"` if true, and `"Not working age"` if false.

**Exercise 6**
Declare a variable `grade = 75`. Write an `if...else if...else` chain that logs:
- `"Excellent"` if grade is `90` or above
- `"Good"` if grade is `70` or above
- `"Needs improvement"` otherwise

**Exercise 7**
Rewrite Exercise 6 using the **ternary operator** for just the first two conditions (90+ and 70+). Assign the result to a variable called `result` and log it.

**Exercise 8**
Declare a variable `day = "Monday"`. Write a `switch` statement with cases for `"Monday"`, `"Friday"`, and `"Sunday"`. Each case should log a different message. Add a `default` case for any other day.

---

### Section 3: Combining Functions & Conditionals

**Exercise 9**
Define a function called `checkAge` that takes a parameter `age` and:
- Returns `"Minor"` if age is less than `18`
- Returns `"Adult"` if age is `18` or older

Call the function with at least two different arguments and log the results.

**Exercise 10**
Define a function called `describeNumber` that takes a parameter `num` and:
- Returns `"positive"` if the number is greater than `0`
- Returns `"negative"` if the number is less than `0`
- Returns `"zero"` if the number equals `0`

Call it with three different values and log each result.

**Exercise 11**
Define a function called `greetUser` that takes a parameter `name` and returns the string `"Hello, "` concatenated with the name. Then define the same function as an **arrow function** stored in a variable called `greetUserArrow`. Call both and confirm they produce the same result.

**Exercise 12**
Define a function called `calculateTotal` that takes two parameters: `price` and `quantity`. The function should return the total cost (`price * quantity`). Declare a `const` variable called `total` to store the result of calling the function with `price = 15` and `quantity = 4`. Log `total` to the console.

---

### Section 4: Scope Challenge

**Exercise 13**
Look at the following scenario and answer by writing code:

Declare a variable `username = "admin"` in the **global scope**.  
Define a function called `showUser` that declares its own variable `message = "Welcome, "` inside the function body, concatenates it with `username`, and logs the result.  
Call `showUser`. Then try to log `message` outside the function. Write a comment explaining what happens and why, based on what you learned about function scope.

**Exercise 14**
Define a function called `getDiscount` that takes two parameters: `price` and `discountPercent`. Inside the function, declare a variable `discountAmount` to hold the calculated discount (`price * discountPercent / 100`). Return the final price after the discount is subtracted. Call the function with `price = 200` and `discountPercent = 10` and log the result.

---