# Algorithmic Thinking

This lesson introduces the essential concepts used in designing, planning, and describing computer programs. These concepts apply to all programming languages and help you think logically about how computers solve problems.

---

## Algorithm (Definition and Overview)

An **algorithm** is a clear, step-by-step set of instructions designed to solve a specific problem or complete a task.
It does not depend on any particular programming language — it’s about *thinking logically* and defining the order of actions needed to reach a goal.

A good algorithm is:

* **Precise** – each step is clear and unambiguous
* **Finite** – it ends after a certain number of steps
* **Effective** – each step can actually be carried out

**Example:**
To make a sandwich:

1. Get two slices of bread.
2. Spread peanut butter on one slice.
3. Spread jam on the other.
4. Put them together.

---

## Input

**Input** is the information a program receives from the outside world.
It can come from the keyboard, sensors, files, or user actions.

**Example:**
Typing a number into a calculator is an input.

---

## Process

**Process** refers to what the computer *does* with the input.
It includes calculations, decisions, and logic that transform input into meaningful results.

**Example:**
Adding two numbers together after they’re entered.

---

## Output

**Output** is the result of the process — the information the computer sends back to the user or another system.
It could appear as text on a screen, printed paper, sound, or stored data.

**Example:**
The calculator displays the sum of the two numbers.

---

## IPO Charting

An **IPO Chart** (Input-Process-Output chart) is a simple way to organize how a program works before writing it.

| Input       | Process                      | Output    |
| ----------- | ---------------------------- | --------- |
| Two numbers | Add the two numbers together | The total |

It helps you think clearly about what data goes in, what happens to it, and what comes out.

---

## Pseudocode (Definition and Importance)

**Pseudocode** is a way of writing out an algorithm using plain, structured English.
It is not actual code — it’s a **planning tool** that focuses on logic, not syntax.

**Why it’s important:**

* Helps you think before coding
* Works across all programming languages
* Makes logic easy to share and understand

**Example:**

``` pgsql
START
INPUT number1, number2
total ← number1 + number2
OUTPUT total
END
```

---

## Flowchart

A **flowchart** is a visual diagram that represents the steps in an algorithm using shapes and arrows.
Each shape has a meaning:

* **Oval:** Start or End
* **Parallelogram:** Input or Output
* **Rectangle:** Process
* **Diamond:** Decision

Flowcharts help visualize the order of operations and decision points in a process.

---

## Program Control Structures

**Control structures** define how instructions in a program are executed.
They determine the order, repetition, or conditional flow of actions.

There are three main types:

1. **Sequence**
2. **Decision**
3. **Iteration**

---

## Sequence

A **sequence** is the simplest control structure.
It means instructions are carried out one after another, in order, from top to bottom.

**Example:**

``` pgsql
Display "Enter your name"
Read name
Display "Hello, " + name
```

---

## Decision

A **decision** structure allows a program to make choices based on a condition or test.
If the condition is true, one path is followed; if false, another may be chosen.

---

## If...

An **If** statement runs a block of instructions *only if* a condition is true.

**Example:**

``` pgsql
IF temperature > 30
    Display "It's hot outside"
END IF
```

---

## If... else...

An **If... else...** statement provides two paths — one if the condition is true, another if it’s false.

**Example:**

``` pgsql
IF score >= 50
    Display "You passed"
ELSE
    Display "You failed"
END IF
```

---

## If... else if... else...

An **If... else if... else...** structure tests multiple conditions in order.
The program stops checking once one condition is true.

**Example:**

``` pgsql
IF grade >= 90
    Display "A"
ELSE IF grade >= 80
    Display "B"
ELSE
    Display "C or below"
END IF
```

---

## Switch Case

A **Switch Case** structure (sometimes called “Select Case”) allows a program to choose one of many actions based on a single value.
It’s cleaner than writing many If statements.

**Example:**

``` pgsql
SWITCH day
    CASE "Monday": Display "Start of week"
    CASE "Friday": Display "Weekend coming"
    CASE "Saturday", "Sunday": Display "Weekend!"
    DEFAULT: Display "Midweek day"
END SWITCH
```

---

## Iteration

**Iteration** means repeating a set of instructions — also known as **looping**.
Loops run while a condition remains true or until a goal is reached.
They are essential for repeating tasks automatically.

---

## For Each

A **For Each** loop runs once for every item in a group or list.
It’s used when you want to perform the same action for each element.

**Example:**

``` pgsql
FOR EACH student IN class
    Display student.name
END FOR
```

---

## For Loop

A **For Loop** repeats instructions a specific number of times.
You know in advance how many iterations are needed.

**Example:**

``` pgsql
FOR i = 1 TO 5
    Display i
END FOR
```

---

## While Loop

A **While Loop** runs as long as a condition is true.
The condition is checked *before* each repetition.

**Example:**

``` pgsql
WHILE counter < 10
    Display counter
    counter ← counter + 1
END WHILE
```

---

## Do Loop

A **Do Loop** (also called **Do While** or **Repeat Until**) runs the block of instructions *at least once*, and then repeats while a condition remains true (or until it becomes true, depending on the variant).

**Example:**

``` pgsql
DO
    Display "Enter password"
    Read input
WHILE input ≠ "secret"
```

