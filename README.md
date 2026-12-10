# Student Result Processing System

A Java Swing desktop application that allows users to input student marks, automatically calculates total marks, percentage-based CGPA, grades, and class ranks, and exports formatted report cards to a text file.

## Features

* **GUI Input Form:** Clean Swing interface (`JFrame`, `JPanel`, `JTextField`) for entering roll numbers, student names, and marks for three subjects.
* **Automated Calculations:**
  * **Total Marks:** Sum of three subjects (out of 300).
  * **CGPA:** Calculated on a 10-point scale ($\text{Percentage} / 9.5$, capped at `10.0`).
  * **Grade Assignment:** Maps percentages to letter grades (`O`, `A+`, `A`, `B`, `C`, `D`, `F`).
* **Dynamic Class Ranking:** Implements `Comparable<Student>` to automatically sort students in descending order of total marks and assign live ranks in a merit list.
* **Input Validation & Exception Handling:** Validates empty fields, enforces the `0–100` mark range, and catches `NumberFormatException` and `IOException` with user-friendly `JOptionPane` dialogs.
* **File Handling:** Exports formatted individual report cards to `ReportCards.txt` using `BufferedWriter` and `FileWriter`.

## Grading & CGPA Criteria

| Percentage Range | Grade |
| :--- | :--- |
| 90% – 100% | **O** |
| 80% – 89.99% | **A+** |
| 70% – 79.99% | **A** |
| 60% – 69.99% | **B** |
| 50% – 59.99% | **C** |
| 40% – 49.99% | **D** |
| Below 40% | **F** |

## Prerequisites

* **Java Development Kit (JDK):** Version 8 or higher.

## How to Run

1. **Save the source code** in a file named `StudentResultSystem.java`.
2. **Open a terminal or command prompt** in the directory containing the file.
3. **Compile the program:**
   ```bash
   javac StudentResultSystem.java

 * Run the application:
   java StudentResultSystem

Usage
 * Enter the Roll Number, Student Name, and marks (0–100) for Subject 1, Subject 2, and Subject 3.
 * Click Calculate & Add Student to add the record to the live Class Merit List & Results table.
 * Repeat for all students; ranks will update automatically after each entry.
 * Click Save Report Cards to File to generate ReportCards.txt in the project directory.
Project Structure
├── StudentResultSystem.java   # Main application (Student model + Swing GUI + File I/O)
├── ReportCards.txt            # Generated output file containing student report cards
└── README.md                  # Project documentation

Sample Output (ReportCards.txt)
========== STUDENT REPORT CARDS ==========

Rank       : 1
Roll No    : 103
Name       : Rohan
Marks      : Sub1=91, Sub2=94, Sub3=96
Total Marks: 281 / 300
CGPA       : 9.86
Grade      : O
------------------------------------------


