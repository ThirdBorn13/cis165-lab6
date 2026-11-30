# cis165-lab7
# CIS 165 – Lab 6: BMI and Color Mixer

## Program 1: Body Mass Index

### Program Plan

- Ask the user to enter their weight in pounds and height in inches.
- Store both inputs as `double` variables.
- Create a named constant called `BMI_FACTOR` with a value of 703.0.
- Check whether either input is less than or equal to zero.
- Display an error message and end the program if either input is invalid.
- Calculate BMI using the formula `weight * BMI_FACTOR / (height * height)`.
- Store the calculated value in a variable called `bmi`.
- Use an `if`, `else if` and `else` statement to determine the BMI category.
- Classify values below 18.5 as underweight, values between 18.5 and 25.0 inclusive as optimal weight, and values above 25.0 as overweight.
- Use `fixed` and `setprecision(2)` to display the BMI to two decimal places.
- Test all three classifications, invalid inputs and a value close to a classification boundary.

## Program 2: Color Mixer

### Program Plan

- Create a named constant called `COLOR_SIZE` with a value of 20.
- Create two character arrays called `first_color` and `second_color`.
- Ask the user to enter two lowercase primary colors.
- Use `setw(COLOR_SIZE)` to limit the number of characters read into each array.
- Use `strcmp` to compare each input with the valid colors red, blue and yellow.
- Store the validation results in Boolean variables called `first_valid` and `second_valid`.
- Display an error message if either color is invalid.
- Check whether both colors are identical and display the original color if they are.
- Use selection statements to determine the mixed color when the inputs are different.
- Account for both possible input orders for each mixture.
- Test all possible combinations of valid colors and invalid inputs in both positions.

## Testing

### BMI Expected Calculations

The formula used to calculate BMI is:

BMI = weight × 703 / height²

**Test 1: Underweight**

Weight = 100 pounds

Height = 70 inches

BMI = (100 × 703) / 70²

BMI = 14.3469...

Expected result: 14.35 — Underweight

**Test 2: Optimal Weight**

Weight = 150 pounds

Height = 70 inches

BMI = (150 × 703) / 70²

BMI = 21.5204...

Expected result: 21.52 — Optimal weight

**Test 3: Overweight**

Weight = 200 pounds

Height = 70 inches

BMI = (200 × 703) / 70²

BMI = 28.6939...

Expected result: 28.69 — Overweight

**Test 4: Invalid Height**

Weight = 150 pounds

Height = 0 inches

Expected result: Error message because the height is not positive. The BMI calculation should not be performed.

**Test 5: Invalid Weight**

Weight = -150 pounds

Height = 70 inches

Expected result: Error message because the weight is negative. The BMI calculation should not be performed.

**Test 6: Additional Boundary Test**

Weight = 174.26 pounds

Height = 70 inches

BMI = (174.26 × 703) / 70²

BMI = 25.0009755...

Expected result: 25.00 — Overweight

This test checks whether the program uses the original BMI value to determine the category rather than the rounded value displayed to the user.

### BMI Test Results

| Program/test | Inputs | Expected result | Actual result (AI-assisted test) | Match or correction |
|---|---|---|---|---|
| BMI – Underweight | 100, 70 | 14.35 – Underweight | 14.35 – Underweight | Match |
| BMI – Optimal weight | 150, 70 | 21.52 – Optimal weight | 21.52 – Optimal weight | Match |
| BMI – Overweight | 200, 70 | 28.69 – Overweight | 28.69 – Overweight | Match |
| BMI – Invalid height | 150, 0 | Error: weight and height must be positive. | Error: weight and height must be positive. | Match |
| BMI – Invalid weight | -150, 70 | Error: weight and height must be positive. | Error: weight and height must be positive. | Match |
| BMI – Additional test | 174.26, 70 | 25.00 – Overweight | 25.00 – Overweight | Match |

### BMI Boundary Conditions

A BMI of exactly 18.5 belongs in the optimal weight category because the underweight condition only includes values strictly less than 18.5.

A BMI of exactly 25.0 also belongs in the optimal weight category because the second condition includes values less than or equal to 25.0.

The final `else` statement only applies to values greater than 25.0. This means that both endpoints are included in the optimal weight category and there are no gaps between the classifications.

### Color Mixer Test Results

| Program/test | Inputs | Expected result | Actual result (AI-assisted test) | Match or correction |
|---|---|---|---|---|
| Color Mixer – Purple | red, blue | purple | purple | Match |
| Color Mixer – Orange | red, yellow | orange | orange | Match |
| Color Mixer – Green | blue, yellow | green | green | Match |
| Color Mixer – Reversed purple | blue, red | purple | purple | Match |
| Color Mixer – Identical red | red, red | red | red | Match |
| Color Mixer – Invalid first input | orange, blue | Error: enter red, blue, or yellow. | Error: enter red, blue, or yellow. | Match |
| Color Mixer – Invalid second input | red, orange | Error: enter red, blue, or yellow. | Error: enter red, blue, or yellow. | Match |
| Color Mixer – Additional test 1 | yellow, red | orange | orange | Match |
| Color Mixer – Additional test 2 | yellow, blue | green | green | Match |
| Color Mixer – Additional test 3 | blue, blue | blue | blue | Match |
| Color Mixer – Additional test 4 | yellow, yellow | yellow | yellow | Match |

### Additional Color Mixer Tests

The additional tests check that the order of the colors does not affect the result and that all three primary colors can be entered twice without changing the original color. These tests cover the remaining valid combinations that were not included in the assigned tests.

### Final Testing

Both programs were compiled separately using C++17 with the `-Wall` and `-Wextra` compiler options during AI-assisted testing. All 17 tests matched the expected results, and no compiler warnings were produced.

Independent verification: [Record your own compilation and testing results and confirm that you ran both final source files.]

## Code Explanations

### 1. How does the BMI formula use pounds and inches? Why is height * height needed?

The BMI formula divides the weight by the square of the height. Since the weight is measured in pounds and the height is measured in inches, the conversion factor of 703 is used. Multiplying `height` by itself squares the height. The `^` operator cannot be used for exponentiation in C++ because it represents the bitwise XOR operator.

### 2. How do your conditions handle exactly 18.5 and exactly 25.0? Does the order of your conditions matter?

The first condition checks whether the BMI is less than 18.5. If this condition is false, the program checks whether the BMI is less than or equal to 25.0. This includes both 18.5 and 25.0 in the optimal weight category. The final `else` statement handles values greater than 25.0.

The order matters because the second condition relies on the first condition being false. This allows the program to cover all possible BMI values without gaps or overlapping classifications.

### 3. Why do you check weight and height before calculating BMI?

Weight and height must both be positive for the calculation to be valid. A height of zero would cause division by zero, while negative measurements would not make sense in this calculation. Checking the inputs first prevents the program from performing an invalid calculation.

### 4. Why do you classify the unrounded BMI and round only its displayed value?

Rounding the BMI before determining its category could cause a value close to a boundary to be classified incorrectly. For example, a BMI of 25.0009755 would be displayed as 25.00 but is still greater than 25.0. Using `setprecision(2)` only for the output allows the program to display a readable result without changing the stored value.

### 5. What does strcmp return for equal text? Why is == not the correct comparison for character-array contents?

The `strcmp` function returns 0 when two character strings contain the same text. Using `==` to compare character arrays would compare their memory addresses rather than the characters stored in them. The `strcmp` function compares the actual contents of the arrays.

### 6. How do you make each mixture work in either input order and handle two identical primary colors?

The program uses the logical OR operator to check both possible orders of a mixture. For example, red followed by blue and blue followed by red both produce purple. Before checking the mixtures, the program uses `strcmp` to determine whether the two valid inputs are identical. If they are, it displays the original color.

The final `else` statement produces green because the only remaining valid combination is blue and yellow in either order.

### 7. How do you check for an invalid color in either input position?

Each input is compared separately with red, blue and yellow using `strcmp`. The results are stored in two Boolean variables called `first_valid` and `second_valid`. If either variable is false, the program displays an error message and ends before attempting to mix the colors.

### 8. How do named constants and result variables make your programs easier to read and check?

Named constants make it clear what a particular value represents and prevent it from being accidentally changed while the program is running. For example, `BMI_FACTOR` represents the conversion factor used in the BMI formula, while `COLOR_SIZE` represents the size of the character arrays.

Storing calculations and comparison results in variables also makes the programs easier to read and debug because the results can be checked separately before they are used or displayed.

## Compilation and Execution Instructions

Both programs must be compiled and run separately because they each contain their own `main` function.

### BMI Program

Compile using:

`g++ -std=c++17 -Wall -Wextra bmi.cpp -o bmi`

Run using:

`./bmi`

Enter the weight in pounds and height in inches when prompted.

### Color Mixer Program

Compile using:

`g++ -std=c++17 -Wall -Wextra color_mixer.cpp -o color_mixer`

Run using:

`./color_mixer`

Enter two lowercase primary colors when prompted.


## Program Assumptions

The BMI program assumes that the user enters numerical values. The Color Mixer program accepts single lowercase color names. Uppercase colors are treated as invalid. Neither program uses repeated prompting or additional functions, as these are not required for this assignment.
