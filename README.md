
 JS Assignment — CSE 106: Fundamentals of Web Design

This repository contains my solutions for Assignment 4 (JavaScript).
Each program takes input using `prompt()` and displays output using `alert()`.


Q1: Digit Gatekeeper (`q1_digit_gatekeeper.js`)

Instead of checking every number in the range, I optimized the approach by jumping directly through multiples of **K** within `[L, R]`.

For each number, I verify:

 It doesn’t contain the digit `0`
 The sum of its digits is a **prime number**


 Q2: Roll-Seed Lock (`q2_roll_seed_lock.js`)

The number goes through a transformation process **exactly 3 times**, depending on whether it's even or odd.

After that:

I check if it’s a **3-digit number (100–999)**
 Then extract the **middle digit** and compare it with the given seed

 Q3: Mirror Corridor (`q3_mirror_corridor.js`)

Starting from `X = 0`, I keep checking:

If `N + X` is a **palindrome**
And if it’s divisible by **K**

The first valid match is returned. If nothing is found within the limit, return `-1`.
Q4: Fare Calculator (`q4_fare_calculator.js`)

The fare is calculated step-by-step:

1. Base fare
2. Late surcharge (if applicable)
3. Distance surcharge (using floor)
4. Seed-based adjustment
5. Final rounding to nearest multiple of 5

Everything is handled in sequence for clarity.

 Q5: Skipping Numbers (`q5_skipping_numbers.js`)

I keep incrementing numbers and adding them to a running sum — but with a twist:

Skip numbers divisible by `(seed + 2)`

The process stops once the sum reaches or exceeds **N**.

 Q6: Contest Score Judge (`q6_contest_score_judge.js`)

The score is calculated using:

score = 3a + b − 2c

Then:

 If negative → set to 0
 If total attempts > 50 → subtract 10
 Final decision: **PASS** if score ≥ 60, else **FAIL**

Straightforward logic.

 Notes

 Focus was on keeping logic **simple and readable**
 Used basic JavaScript concepts only (as per syllabus)
 Avoided advanced features to stay aligned with coursework



If you want, I can also make this look even more polished (with badges, folder structure, or GitHub-style formatting).
