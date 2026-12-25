# 🌡️ Temperature Converter Using C

## 📌 Project Overview

The Temperature Converter is a menu-driven C application that converts temperature values between Celsius and Fahrenheit.

The user selects the required conversion, enters a temperature value, and receives the converted result.

This project uses conditional statements, arithmetic operators, loops, and user-defined functions in C programming.

## 🎯 Aim

To develop a menu-driven C program to convert Celsius to Fahrenheit and Fahrenheit to Celsius using conditional statements and functions.

## 🎯 Objectives

- To understand decision-making using if-else statements.
- To perform temperature conversions using arithmetic operators.
- To organize the program using user-defined functions.
- To create a simple menu-driven application.

## 📐 Conversion Formulae

**1. Celsius to Fahrenheit**

F = (C × 9 / 5) + 32

**2. Fahrenheit to Celsius**

C = (F − 32) × 5 / 9

Where:
- C represents temperature in Celsius.
- F represents temperature in Fahrenheit.

## 🛠️ Technologies Used

- Programming Language: C
- Compiler: GCC
- Editor: Visual Studio Code
- Operating System: Windows / Linux

## ⚙️ Features

- Celsius to Fahrenheit conversion.
- Fahrenheit to Celsius conversion.
- Menu-driven interface.
- Conditional statements for decision-making.
- User-defined functions for modular programming.
- Invalid menu choice handling.
- Repeated conversion until the user exits.

## 📂 Project Structure

```text
temperature-converter-c/
│
├── main.c
├── README.md
└── mini_project_report.pdf
```

## ▶️ How to Run

**Step 1:** Clone the repository.

```bash
git clone https://github.com/YOUR-USERNAME/temperature-converter-c.git
```

**Step 2:** Open the project folder.

```bash
cd temperature-converter-c
```

**Step 3:** Compile the program.

```bash
gcc main.c -o converter
```

**Step 4:** Run the program.

```bash
./converter
```

For Windows:

```bash
converter.exe
```

## 💻 Sample Output

```text
--- TEMPERATURE CONVERTER ---
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
3. Exit
Enter your choice: 1

Enter temperature in Celsius: 100

Temperature in Fahrenheit = 212.00

--- TEMPERATURE CONVERTER ---
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
3. Exit
Enter your choice: 2

Enter temperature in Fahrenheit: 98.6

Temperature in Celsius = 37.00

Enter your choice: 3

Thank you for using the converter!
```

## 🧪 Test Cases

| Test No. | Input | Expected Output |
|---|---|---|
| 1 | 100°C | 212°F |
| 2 | 0°C | 32°F |
| 3 | 98.6°F | 37°C |
| 4 | 32°F | 0°C |
| 5 | Invalid menu choice | Invalid choice message |

## 🌍 Applications

- Weather monitoring and reporting.
- Science and laboratory experiments.
- Temperature measurement systems.
- Educational demonstrations of temperature scales.

## 👥 Team Members

1. **BHAVATARINI S.** – 7376261EC141
2. **ANU PRABHA P S** – 7376261EC120
3. **DANUSHRI N.** – 7386261EC146

## 📚 Course Details

- Institution: Bannari Amman Institute of Technology
- Department: Electronics and Communication Engineering
- Course Code: 26GE005
- Course Name: Problem Solving Using C
- Module: Module 1
- Project Number: 5
- Academic Year: 2026–2027

## 🏁 Conclusion

The Temperature Converter mini project was developed using C programming. It converts Celsius to Fahrenheit and Fahrenheit to Celsius using arithmetic operations, conditional statements, loops and user-defined functions.

The project demonstrates the use of modular programming and basic decision-making in C.

## 📖 References

- E. Balagurusamy, Programming in ANSI C.
- 26GE005 – Problem Solving Using C course materials.
- GCC Compiler Documentation: https://gcc.gnu.org/
