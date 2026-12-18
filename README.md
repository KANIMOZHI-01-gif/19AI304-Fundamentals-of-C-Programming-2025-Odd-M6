# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

// Function declaration: parameterized void function
void trackCalls(int value);

int main() {
    int n, num;

    // 1. Input how many times the function will be called
    printf("Enter the number of values to process: ");
    scanf("%d", &n);

    // 2. Call the function repeatedly with user-entered arguments
    for (int i = 0; i < n; i++) {
        printf("Enter value %d: ", i + 1);
        scanf("%d", &num);
        trackCalls(num);
    }

    return 0;
}

// Function definition using the static storage class
void trackCalls(int value) {
    // Static variables are initialized only once and retain their values across calls
    static int callCount = 0;
    static int runningTotal = 0;

    callCount++;
    runningTotal += value;

    printf("Call #%d | Received: %d | Cumulative Total: %d\n", callCount, value, runningTotal);
}

# Output:
<img width="1431" height="741" alt="image" src="https://github.com/user-attachments/assets/6621fb05-88be-47b7-85cc-97da44da7bec" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

// Arithmetic function declarations
int add(int a, int b);
int subtract(int a, int b);
int multiply(int a, int b);
int divide(int a, int b);

int main() {
    int choice, num1, num2, result;

    // Array of function pointers matching signature: int func(int, int)
    int (*operations[4])(int, int) = {add, subtract, multiply, divide};

    // 1. Display operation menu
    printf("Arithmetic Operations:\n");
    printf("1. Addition\n");
    printf("2. Subtraction\n");
    printf("3. Multiplication\n");
    printf("4. Division\n");
    printf("Enter your choice (1-4): ");
    scanf("%d", &choice);

    // 2. Validate menu choice
    if (choice < 1 || choice > 4) {
        printf("Invalid choice! Please select a number between 1 and 4.\n");
        return 1;
    }

    // 3. Input two integers
    printf("Enter two integers: ");
    scanf("%d %d", &num1, &num2);

    // 4. Guard against division by zero
    if (choice == 4 && num2 == 0) {
        printf("Error: Division by zero is not allowed.\n");
        return 1;
    }

    // 5. Invoke the chosen function dynamically via the function pointer array
    result = operations[choice - 1](num1, num2);

    printf("Result: %d\n", result);

    return 0;
}

// Function definitions
int add(int a, int b) {
    return a + b;
}

int subtract(int a, int b) {
    return a - b;
}

int multiply(int a, int b) {
    return a * b;
}

int divide(int a, int b) {
    return a / b;
}

# Output:
<img width="1467" height="821" alt="image" src="https://github.com/user-attachments/assets/35c60375-0381-4cda-9fd3-000a4ed6c0b8" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>
#include <string.h>

// Define the Employee structure
struct Employee {
    int empNo;
    char name[50];
    double salary;
};

int main() {
    int n;
    struct Employee emp[100];
    double maxSalary;

    // 1. Input the number of employees
    printf("Enter the number of employees: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Please enter a valid number of employees (1-100).\n");
        return 1;
    }

    // 2. Input details for each employee
    for (int i = 0; i < n; i++) {
        printf("\nEnter details for Employee %d:\n", i + 1);
        
        printf("Employee Number: ");
        scanf("%d", &emp[i].empNo);

        printf("Name: ");
        scanf(" %49[^\n]", emp[i].name); // Reads full name including spaces

        printf("Salary: ");
        scanf("%lf", &emp[i].salary);
    }

    // 3. Find the highest salary
    maxSalary = emp[0].salary;
    for (int i = 1; i < n; i++) {
        if (emp[i].salary > maxSalary) {
            maxSalary = emp[i].salary;
        }
    }

    // 4. Display all employee(s) matching the highest salary
    printf("\n--- Employee(s) with Highest Salary ---\n");
    for (int i = 0; i < n; i++) {
        if (emp[i].salary == maxSalary) {
            printf("Employee Number : %d\n", emp[i].empNo);
            printf("Name            : %s\n", emp[i].name);
            printf("Salary          : %.2lf\n\n", emp[i].salary);
        }
    }

    return 0;
}

# Output:
<img width="1297" height="682" alt="image" src="https://github.com/user-attachments/assets/dd784f9e-adac-4002-8785-4e5b44ac0442" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

// Define the Date structure
struct Date {
    int day;
    int month;
    int year;
};

// Function declaration: accepts structures by reference (pointers)
void calculateAge(const struct Date *birth, const struct Date *current, struct Date *age);
int getDaysInMonth(int month, int year);

int main() {
    struct Date birthDate, currentDate, age;

    // 1. Input the date of birth
    printf("Enter Date of Birth (DD MM YYYY): ");
    scanf("%d %d %d", &birthDate.day, &birthDate.month, &birthDate.year);

    // 2. Input the current date
    printf("Enter Current Date (DD MM YYYY): ");
    scanf("%d %d %d", &currentDate.day, &currentDate.month, &currentDate.year);

    // 3. Validate that current date is not earlier than birth date
    if (currentDate.year < birthDate.year ||
       (currentDate.year == birthDate.year && currentDate.month < birthDate.month) ||
       (currentDate.year == birthDate.year && currentDate.month == birthDate.month && currentDate.day < birthDate.day)) {
        printf("Invalid input: Current date cannot be earlier than birth date.\n");
        return 1;
    }

    // 4. Pass structure addresses (call by reference) to compute age
    calculateAge(&birthDate, &currentDate, &age);

    // 5. Display the calculated age
    printf("\nPresent Age: %d years, %d months, and %d days\n", age.year, age.month, age.day);

    return 0;
}

// Helper function to return the exact number of days in a given month
int getDaysInMonth(int month, int year) {
    int daysPerMonth[] = {0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};

    // Check for leap year in February
    if (month == 2 && ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))) {
        return 29;
    }
    return daysPerMonth[month];
}

// Function definition: computes age using structure pointers
void calculateAge(const struct Date *birth, const struct Date *current, struct Date *age) {
    int currDay = current->day;
    int currMonth = current->month;
    int currYear = current->year;

    // 1. Borrow days from the previous month if current day is smaller than birth day
    if (currDay < birth->day) {
        currMonth--;
        if (currMonth == 0) {
            currMonth = 12;
            currYear--;
        }
        currDay += getDaysInMonth(currMonth, currYear);
    }
    age->day = currDay - birth->day;

    // 2. Borrow 12 months from the current year if current month is smaller than birth month
    if (currMonth < birth->month) {
        currYear--;
        currMonth += 12;
    }
    age->month = currMonth - birth->month;

    // 3. Calculate difference in years
    age->year = currYear - birth->year;
}

# Output:
<img width="1536" height="766" alt="image" src="https://github.com/user-attachments/assets/3eb07f02-2f50-45aa-8379-c386b3e20ded" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

// Define a union where int and char share the same memory location
union Data {
    int num;
    char ch;
};

int main() {
    union Data data;          // Declare a union variable
    union Data *ptr = &data;  // Declare a pointer to the union

    // 1. Input an integer value using the union pointer
    printf("Enter an integer value (e.g., 65 for 'A'): ");
    scanf("%d", &ptr->num);

    // 2. Display the stored value in both integer and character formats
    printf("\n--- Union Output via Pointer ---\n");
    printf("Integer format   : %d\n", ptr->num);
    printf("Character format : '%c'\n", ptr->ch);

    return 0;
}

# Output:
<img width="1432" height="782" alt="image" src="https://github.com/user-attachments/assets/4001f574-7002-4160-bf05-00e052b16604" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


