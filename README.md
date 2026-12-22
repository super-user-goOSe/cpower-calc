# compat-calc
A very powerful calculator built to work on old devices, legacy browsers and E-ink readers. Either download it to run it offline, or open [this](https://) link to use it online. If you are looking for a modern version of this, go to [this](https://github.com/super-user-goOSe/mpower-calc) repo I made. (It's the same thing as this, except it looks nicer and is not as compatible with old devices). 

# Usage
## Downloading:
- Opening compat-calc is pretty easy, all you have to do is download the HTML file from the [releases page](https://github.com/super-user-goOSe/compat-calc/releases) and then run it.
- Alternatively, download the project as a zip file buy clicking the green "Code" button at the top of [this page](https://github.com/super-user-goOSe/compat-calc) and clicking "Download Zip". Once you have downloaded the source, extract it and open calculator.html.
- If you want, you can also install the packaged and compiled versions from the [releases page](https://github.com/super-user-goOSe/compat-calc/releases). It includes:
  - APK (Android package file) to install as an app on android.
  - IPA (iOS App Store Package) to run as an app on iOS
  - exe (x86_64/32 and ARM_64/32) (Executable) to run as an executable on Windows.
  - 
  Don't know what architecture you have?
    - On Linux, run `uname -m` and if it returns "x86_64" - then you're using x64, and if it returns "i686" or "i386" then you are using x32. If it returns aarch64 or arm64 - you are using ARM64 architecture, and if it returns "armv7l" or "armv6l" then you are using ARM32.
    - On windows, you can check by going to Settings > System > About > System type or open powershell and run `$env:PROCESSOR_ARCHITECTURE`. If it returns "AMD64" - then you have an x64 processor, and if it returns x86, then you have a x32 processor. If it returns ARM64 - then you have an ARM64 processor, and if it returns ARM, you have an ARM32 processor.

## How to use
### Basics:
Once you have successfully opened calculator.html, using it is pretty straightforward.
- At the top of the screen are buttons to switch between the different calculator types:
    - Scientific calculator
    - Algebra calculator
    - Time calculator
    - Ratio calculator
These switch between different modes to help you do different types of calculations. There is also a help button which displays this README.md file.
- Whitespaces (Spaces) are ignored so that you can make your input question more readable.
- Everything has a number-pad (0-9) so you can input numbers into your calculation.
- The box at the top displays the output of your calculation.
- If your device supports a keyboard, you can use that to type in your calculation. Use the arrow keys to navigate through your question.
- AC means "All clear". This clears the output and the input but leaves the memory untouched.
- DEL deletes the last character in the input.
- All calculators except algebra have an Ans button - this allows you to execute further calculations. e.g. You perform 1+1=2, pressing ans will allow you to do 2 (ans) + 3 = 5.
- The calculator uses JavaScript numeric arithmetic internally, so extremely precise values are ultimately limited by floating-point precision.

### Using scientific calculator:
- MC means "Memory clear". This means that it erases the value that is stored in memory.
- MR means "Memory read". This outputs the value/array currently stored in memory.
- M+ means "Add to memory". This means that it will add the current output to memory.
For example - if you have the number `5` in your output, M+ will add it to memory; now if you execute MR, it will read `5`. If you then have `12` in your output and add it to memory - now MR will read `17`. Only one value/array can be stored in memory.
- M- does the opposite of M+; it subtracts whatever value is in the output from memory.
- DEG/RAD switches between degree and radian mode. (Degree is the number of degrees in a circle - which is 360, radian is the number of radians in a circle - which is 2π radians (or ~6.2832).
- % Inserts percentage of syntax, e.g. you can do 45% of 50 and it will output 22.5.
- ( or ) inserts an opening or closing parenthesis used for functions.
- sin/cos/tan (Sine/Cosine/Tangent) executes different trigonometric calculations. e.g.

| Function | What it computes | Example |
|--------|-----------------|---------|
| sin | opposite ÷ hypotenuse | sin(30) = 0.5 |
| cos | adjacent ÷ hypotenuse | cos(60) = 0.5 |
| tan | opposite ÷ adjacent | tan(45) = 1 |

- sin^-1/cos^-1/tan^-1 are the inverse operation to sin/cos/tan.

| Function | What it computes | Example |
|--------|-----------------|---------|
| sin⁻¹ (arcsin) | "which angle has this sine?" | sin⁻¹(0.5) = 30° |
| cos⁻¹ (arccos) | "which angle has this cosine?" | cos⁻¹(0.5) = 60° |
| tan⁻¹ (arctan) | "which angle has this tangent?" | tan⁻¹(1) = 45° |

- ln calculates what you have to raise `e` to the power of to get the target output. for example, ln(9) outputs ~2.197 because `e^2.197` = ~9.
- log computes the base-10 logarithm ("10 to what power = x?"). e.g. log(1000) = 3 because 10^3 = 1000.
- sqrt calculates the square root of a number. e.g. sqrt(81) outputs 9 because 9*9 is 81.
- x^y inserts the exponentiation character so you can calculate powers. e.g. 10^3 = 1000 because (10*10)*10 = 1000.
- pi inserts the constant π, used for calculating radians in circles, 2π = ~6.283186.
- e inserts Euler's number constant, which is ~ 2.718282.
- n! calculates factorial, e.g. 4! = 24 because 4*3*2*1 = 24.
- abs returns the absolute value of a number, always non-negative.
- . inserts a decimal place.
- +/- changes any number from a positive to a negative. e.g. 5 might become -5 or +5.
- /, *, -, + are basic mathematical operators used for division (/), multiplication (*), subtraction (-) and addition (+).
- = executes the input.
- The dropdown above Ans changes the formatting of your output.

#### SHIFT mode:
You can press the shift button or hold shift on your keyboard to toggle shift mode, shift mode just changes some buttons to other functions.
- a/b is used for fractions.
- ; is used in functions as the argument separator. For example, if you use round(12.345;2) then ; separates the number you are rounding from how many decimal places you want it rounded to.
- : is used to separate regular functions or numbers from special functions such as Ans/memory from an indexed list or recurring decimals.
- arcsin/arccos/arctan is covered in the table above.
- undo/redo
- n-root (nth-root) calculates the root of any number to any power (root index). In the first box you type the number you want to take root of, in the second box - put the root index (2 to do square root, 3 to do cube root, etc)
- Rndsf rounds any number you put in to any significant figure. When you click it, a box should open asking what number you want to round and how many significant figures you want to round it to.
- Rnd rounds any number to any place. A box should appear asking what number you want to round and what you want to round it to. Negative numbers in the second box round the integers in the number, Positive numbers round the decimal places. e.g. round(3248.326;-2) outputs 3200 and round(3248.326;2) outputs 3248.33.
- Ran# generates a random number in between 0 and 1.
- Ranint generates a random integer number in between two integer values you input.
- index() is a special custom function used when dealing with comma separated lists/arrays and can be used to access the index of an item in that array and perform mathematical operations on it. For example, if you have the list 1, 2, 3 - you can use index(0) to access the first item, then you can use ; to add your arguments. e.g. index(0;+2) will add 2 to the item in index 0 so the new array is 3, 2, 3. MR supports this.
- All the numbers in the number-pad become recurring decimals. This calculator supports appending finite or more recurring decimals, but it's meaningless as those numbers are indefinitely small because they are in front of something that already carries on forever.
- , is used for creating separated lists (arrays) and can be used regularly (e.g. 1, 2, 3+4, 8*2) or inside of functions (e.g. round(3.23;1, 4.1256+4;0))

### Using scientific calculator by typing:
- Press TAB to cycle through the different calculators
- Type mc# to clear memory.
- Type memory or mr# to read memory.
- Type mp# or mm# in an empty input to add or subtract the current given output to memory.
- Type todeg# or torad# and hit enter to covert between degrees and radius mode.
- Press ESC to activate AC.
- Press Backspace to activate DEL.
- To use percentage, type how much percentage you want to calculate and then of what number. you can use a%b, a%(b) or a% of b
- Type sin()/cos()/tan() to use sin/cos/tan (put your argument(s) inside the parenthesis).
- Type asin()/acos()/atan() to use sin^-1/cos^-1/tan^-1 (put your argument(s) inside the parenthesis).
- Type ln() to use ln (put your argument(s) inside the parenthesis).
- Type log() to use log (put your argument(s) inside the parenthesis).
- Type sqrt() to use square root (put your argument(s) inside the parenthesis).
- Type ^ to use power.
- Type pi to use pi.
- Type e to use e.
- Type fact(x) to use factorial (put your argument(s) inside the parenthesis) or put ! after your number.
- Type abs() to use the absolute function. (put your argument(s) inside the parenthesis).
- Type any number to input any number.
- Type / or * or - or + to use any basic mathematical operator.
- Type Ans to use ans.
- Type + or - to make a number positive or negative (Numbers with no sign are automatically interpreted as positive)
- Type . to use decimal point.
- Type , to use list separator character.
- Press enter to use =.
- Type frac(a/b) to output division in a fractional form.
- Type ; or : to use semicolon or colon.
- Press Ctrl+Z to undo and Ctrl+Y to redo and Ctrl+C to copy anything and Ctrl+V to paste anything in.
- Type root(a;b) to find the root of any number using any index.
- Type rndsf(a;b) to use Round a to b significant figures.
- Type rnd(a;b) to use round a to b amount of decimal/integer places.
- Type Ran# to generate a random decimal between 0 and 1.
- Type ranint(a;b) to generate a random integer between a and b.
- Type index(a;b, x;y) to use index.
- Type :rec(x): to use recurring decimal.
- Use the arrow keys to navigate your input.


### Using algebra calculator:

The algebra calculator is designed for working with expressions containing variables, as well as solving and rearranging equations.
- Type your algebraic expression into the input box. The tools below it will use whatever is in the box.
- You can use letters as variables, such as x, y and a.
- Use ^ for powers. For example, x^2 means x squared.
- You can use brackets to group expressions. For example, 3(x+2) means 3 multiplied by everything inside the brackets.
- Use = to create an equation. For example, 3x+3=2x-1.
- You can use multiple variables in the same expression.

### Equation solving and rearranging:

The equation solver can find the value of a selected variable or rearrange an equation to make a particular variable the subject.

For example:

| Equation | Variable to solve for | Result |
|---|---|---|
| `3x+3=2x-1` | `x` | `x=-4` |
| `3x=a+5` | `x` | `x=(a+5)/3` |
| `3x=a+5` | `a` | `a=3x-5` |

This is useful when you have a formula containing multiple variables and want to rearrange it.

#### Advanced polynomial tools:

The advanced polynomial tools let you perform operations on algebraic expressions.

**Differentiation**

Differentiation calculates the derivative of an expression.

For example:

```text
Expression: 3x^2 + 2x - 5
Variable: x
Result: 6x + 2
```

**Integration**

Integration calculates the indefinite integral of an expression.

For example:

```text
Expression: 3x^2 + 2x - 5
Variable: x
Result: x^3 + x^2 - 5x + C
```

`C` represents the integration constant.

**Factorization**

Factorization rewrites an expression as a product of simpler expressions.

For example:

```text
Expression: x^2 - 5x + 6
Variable: x
Result: (x - 3)(x - 2)
```

Another example:

```text
Expression: 6x^2 + 9x
Variable: x
Result: 3x(2x + 3)
```

**Substitution**

Substitution replaces a variable with a value and calculates the result.

For example:

```text
Expression: 3x^2 + 2x - 5
Variable: x
Value: 2
Result: 11
```

Because:

```text
3(2^2) + 2(2) - 5
= 12 + 4 - 5
= 11
```

### Using time calculator:

The Time calculator is designed to work with durations, time units and time-based mathematical operations. It supports everything from days and hours down to nanoseconds and picoseconds.

Unlike a normal clock, this calculator works with **durations and time quantities**, rather than the current time of day.

You can add, subtract, multiply, divide, compare, average, sum and convert time values.

#### Basics:

- The input box is at the top of the calculator.
- Enter a time expression using the keypad or a physical keyboard.
- The answer is displayed underneath the input.
- `AC` clears the current expression.
- `DEL` deletes the character immediately before the caret.
- `Ans` inserts the previous time-calculation answer, replacing the current expression.
- `=` executes the expression.
- Parentheses can be used to group calculations and control the order of operations.
- Spaces are ignored.

The Time calculator stores values internally using seconds as its base unit. This allows different units to be combined without manually converting them first.

### Time input format:

The calculator supports several different time input formats.

Its full output format is:

```text
DDD:HH:MM:SS:mmm:μμμ:nnn:pppppp
```

| Component | Meaning |
|---|---|
| DDD | Days |
| HH | Hours |
| MM | Minutes |
| SS | Seconds |
| mmm | Milliseconds |
| μμμ | Microseconds |
| nnn | Nanoseconds |
| pppppp | Picoseconds |

The output is zero-padded so that the different fields remain easy to distinguish.

#### Entering time values:

The number of fields you enter determines how the input is interpreted.

**Two fields: DDD:HH**

Two-field input represents days and hours.

For example:

```text
003:22
```

Means 3 days and 22 hours.

**Three fields: HH:MM:SS**

Three-field input represents hours, minutes and seconds.

For example:

```text
01:30:45
```

Means 1 hour, 30 minutes and 45 seconds.

**Four to eight fields: DDD:HH:MM:SS:mmm:μμμ:nnn:pppppp**

Four or more fields use the full format.

For example:

```text
001:02:03:04
```

Means 1 day, 2 hours, 3 minutes and 4 seconds.

You can also enter the smaller time units:

```text
000:00:00:01:001:002:003:000004
```

This represents 1 second, 1 millisecond, 2 microseconds, 3 nanoseconds and 4 picoseconds.

#### Automatic normalisation:

The calculator automatically carries excess values into the next larger unit.

For example:

```text
49:61:70
```

Is interpreted as 49 hours, 61 minutes and 70 seconds.

It normalises to:

```text
002:02:02:10:000:000:000:000000
```

This is equivalent to 2 days, 2 hours, 2 minutes and 10 seconds.

You do not have to manually convert overflowing minutes or seconds.

### Time units:

The calculator supports eight time units.

| Button | Unit | Equivalent in seconds |
|---|---|---:|
| ps | Picoseconds | 0.000000000001 |
| ns | Nanoseconds | 0.000000001 |
| μs | Microseconds | 0.000001 |
| ms | Milliseconds | 0.001 |
| sec | Seconds | 1 |
| min | Minutes | 60 |
| hr | Hours | 3600 |
| day | Days | 86400 |

The unit buttons append the corresponding unit to your input.

For example:

```text
60min
```

Means 60 minutes.

You can also type unit names directly. The calculator recognises common alternatives such as `s`, `sec`, `seconds`, `min`, `minutes`, `hr`, `hours`, `day` and `days`.

The microsecond button displays `μs`, but inserts `us` into the expression for compatibility.

### Time keypad buttons:

The main keypad contains the following buttons.

| Button | What it does | Example |
|---|---|---|
| AC | Clears the current input and resets the current time answer. | Clears `60min + 30min` |
| DEL | Deletes the character before the caret. | Deletes the final `n` from `min` |
| Ans | Inserts the last calculated time result. | `Ans + 30min` |
| `(` | Opens a parenthesis. | `(60min + 30min)` |
| `)` | Closes a parenthesis. | `2 * (30min)` |
| 0–9 | Inserts a number. | `120` |
| `:` | Separates fields in a formatted time value. | `01:30:00` |
| `;` | Separates function arguments. | `avg(60min;30min)` |
| `+` | Adds two compatible values. | `30min + 45min` |
| `-` | Subtracts two compatible values. | `90min - 30min` |
| `*` | Multiplies values. | `60min * 2` |
| `/` | Divides values. | `120min / 2` |
| `=` | Executes the expression. | Calculates the current input |

### Additional time buttons:

The button area underneath the main keypad contains additional functions and units.

| Button | What it does | Example |
|---|---|---|
| Avg | Calculates the average of multiple values. | `avg(60min;30min)` |
| Sum | Adds multiple values together. | `sum(60min;30min)` |
| ps | Appends picoseconds. | `5ps` |
| ns | Appends nanoseconds. | `5ns` |
| μs | Appends microseconds. | `5us` |
| ms | Appends milliseconds. | `5ms` |
| sec | Appends seconds. | `5s` |
| min | Appends minutes. | `5min` |
| hr | Appends hours. | `5hr` |
| day | Appends days. | `5day` |
| Power | Inserts exponentiation. | `(2min)^2` |
| toseconds() | Converts time to seconds | toseconds(5min) |
| tominutes() | Converts time to seconds | toseconds(5min) |
| tohours() | Converts time to seconds | toseconds(5min) |

There are also three function buttons on the main keypad:

| Button | What it does | Example |
|---|---|---|
| Diff | Calculates the absolute difference between two time values. | `diff(2hr;45min)` |
| Min | Returns the smallest of two or more values. | `min(2hr;45min)` |
| Max | Returns the largest of two or more values. | `max(2hr;45min)` |

### Basic arithmetic:

The calculator supports the four basic mathematical operations.

**Addition**

Adds two time values.

```text
30min + 45min
```

Result:

```text
75 min
```

Different units can be added together:

```text
1hr + 30min
```

Result:

```text
1.5 h
```

**Subtraction**

Subtracts the second value from the first.

```text
90min - 30min
```

Result:

```text
60 min
```

**Multiplication**

Multiplies time values or multiplies a time value by a normal number.

```text
60min * 2
```

Result:

```text
120 min
```

Multiplying two time quantities creates a squared time dimension:

```text
60min * 60min
```

Result:

```text
3600 min^2
```

**Division**

Divides one value by another.

```text
120min / 2
```

Result:

```text
60 min
```

Dividing a time quantity by another time quantity can produce a dimensionless number:

```text
120min / 60min
```

Result:

```text
2
```

### Powers:

The Power button inserts `^`.

It allows you to raise a time value to a power - however you cannot raise a unit of time to a power using another unit of time. e.g. 2min^2min will error. You can do 2min^2 though.


For example:

```text
(2min)^2
```

Produces:

```text
4 min^2
```

The resulting unit is raised to the same power as the value.

### Time functions:

Functions are written with parentheses. Use `;` to separate their arguments.

**Average — avg()**

Calculates the arithmetic mean of two or more time values.

For example:

```text
avg(60min;30min)
```

Result:

```text
45 min
```

You can use more than two arguments:

```text
avg(60min;30min;90min)
```

Result:

```text
60 min
```

**Sum — sum()**

Adds one or more time values.

For example:

```text
sum(60min;30min;15min)
```

Result:

```text
105 min
```

**Difference — diff()**

Calculates the absolute difference between exactly two values.

For example:

```text
diff(2hr;45min)
```

Result:

```text
1.25 h
```

**Minimum — min()**

Returns the smallest value from two or more arguments.

```text
min(2hr;45min;1hr)
```

Result:

```text
45 min
```

**Maximum — max()**

Returns the largest value from two or more arguments.

```text
max(2hr;45min;1hr)
```

Result:

```text
2 h
```

These functions allow mixed units, provided all arguments represent time quantities.

### Unit conversions:

The calculator includes functions for converting a time value into a numerical quantity.

| Function | What it converts to | Example | Result |
|---|---|---|---:|
| `tohours()` | Hours | `tohours(90min)` | 1.5 |
| `tominutes()` | Minutes | `tominutes(2hr)` | 120 |
| `toseconds()` | Seconds | `toseconds(1min)` | 60 |

These functions return ordinary numbers, rather than time quantities with units.

This is useful when you want to use a converted value in another mathematical expression. You can also just type in a time (e.g. 3hr or 03:00:00) and in the bottom left of the output rectangle - it automatically shows the converted times.

### Notes:

- Addition and subtraction require compatible dimensions. For example, you cannot add a plain number directly to a duration.
- Multiplication and division can create higher or lower time dimensions.
- Function arguments are separated using semicolons, not commas.
- `Ans` retains the previous result's time dimension and unit information.
- The calculator uses JavaScript numeric arithmetic internally, so extremely precise values are ultimately limited by floating-point precision.
- Time calculations are based on durations, not calendar dates, time zones or daylight-saving changes.
- You cannot raise a unit of time to a power using another unit of time. e.g. 2min^2min will error. You can however do 2min^2.
