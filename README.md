# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Yonatan Rubin

## GitHub Repository URL
https://github.com/y0natan10/unit8_lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
I included all the files that originated with the start of this lab


## What was the purpose of this commit?
The purpose of this commit was to check 2 things.
1. that the VCS is functional
2. that the workspace has a starting point where all the files are how they are 'supposed' to be
---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
the first test in testGrades and the second test in testEdges


## What was the issue in the code?
Exceeds and Meets were in the wrong order
The second issue was using > instead of >=
the test case expects 90 to be Exceeds, so Exceeds needs >= 90, not just > 90

## What change did you make to fix it?
Reordered Exceeds and Meets to be correct
change > to be >= when applicable
-

## How did the tests help guide your fix?
By reading the tests i was able to identify that a >= was needed instead of just >

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
all tests are failing critically


## What was the issue in the code?
the first issue is using <= when navigating an array such that it causes an out of bounds exception
the second issue is starting the sum at 1 instead of 0

## What change did you make to fix it?
changed the <= to be <
changed sum to start at 0

## How did the tests help guide your fix?
the tests did not directly help aside from the wall of red when they failed 

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
only the middle test with parameters (5,1)

## What was the issue in the code?
the code itself is fine, it simply doesn't handle the case of the first number being bigger than the second

## What change did you make to fix it?
basic logic at the start to swap the variables's values if the first is bigger than the second

## How did the tests help guide your fix?
by seeing that the 'start' value was already past the 'end' value through looking at the test case,
i was instantly able to figure out the issue

---

# Overall Reflection

## Which task was the easiest to fix? Why?
the easiest to fix were the issues in sumEvenNumbers.
I didn't need to look at the test cases to understand what was wrong. 
By simply seeing the sum initialized to 1 instead of 0,
and by seeing the <= instead of < when traversing through an array,
it was very straightforward and clear what needed to be fixed. 
if there were any failed tests past that, then the test cases would have been needed.


## Which task was the most difficult? Why?
task 1 was the most difficult since zybooks simply lists the order as Exceeds, Meets, Does Not Meet.
This does not specify the values or conditions for what is needed to pass the test cases.

## How did Git help you track your progress through the debugging process?
It didn't. The length of these changes was so short that they all should have just been one slightly larger commit.
Doing multiple commits allows a teacher to verify that a student followed and read the instructions

## Why is it important to make small, frequent commits when debugging code?
It is important ot make small frequent commits when debugging code when the changes being made have massive impacts on the project as a whole.
Since any one change might be what completely breaks a system and it's important to be able to target and fixed whichever change broke the system.

## What did you learn about using JUnit tests to guide debugging?
I learned a new way to test my own project in task 3
reversing parameters is a very effective way to render a seemingly solid method completely useless

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
I completed all the questions listed above
A final run through of all the tests
Copying this page in to reflection.md since i don't like leaving questions blank

## Why is it useful to document your work after completing a programming task?
depending on the scenario, it is useful to document your work in order to prove that 
1. you spent time on it
2. you are the one who did the work, not someone else
3. for more complicated projects, the current code being produced might make sense now,
but later down the line when it's time to refactor, having undocumented code is a nightmare.