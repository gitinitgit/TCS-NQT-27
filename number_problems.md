# Number Problems --- Quick Revision

## 1. Armstrong Number

**Definition:** A number is Armstrong if the sum of each digit raised to
the total number of digits equals the original number.

**Example:** `153` → `1³ + 5³ + 3³ = 1 + 125 + 27 = 153` → Armstrong.

### Logic

1.  Store the original number.
2.  Count its digits.
3.  Extract each digit using `% 10`.
4.  Calculate `digit ^ digits` using multiplication.
5.  Add each power to `sum`.
6.  Remove the last digit using `/ 10`.
7.  Check `sum == original`.

### Code formation

``` cpp
bool isArmstrong(int n) {
    if (n < 0) return false;

    int original = n;
    int temp = n;
    int digits = (n == 0) ? 1 : 0;
    int sum = 0;

    // Count digits
    while (temp > 0) {
        digits++;
        temp /= 10;
    }

    // Process each digit
    temp = n;
    while (temp > 0) {
        int digit = temp % 10;

        int power = 1;
        for (int i = 0; i < digits; i++) {
            power *= digit;
        }

        sum += power;
        temp /= 10;
    }

    return sum == original;
}
```

**Edge case:** `0` is Armstrong. The digit count is 1, and the sum
remains 0.

**Time:** `O(d²)` with repeated multiplication, where `d` is the number
of digits.\
**Space:** `O(1)`.

------------------------------------------------------------------------

## 2. Strong Number

**Definition:** A number is Strong if the sum of the factorials of its
digits equals the original number.

**Example:** `145` → `1! + 4! + 5! = 1 + 24 + 120 = 145` → Strong.

### Logic

1.  Store the original number.
2.  Extract each digit using `% 10`.
3.  Calculate the digit's factorial.
4.  Add the factorial to `sum`.
5.  Remove the last digit using `/ 10`.
6.  Check `sum == original`.

### Code formation

``` cpp
int factorial(int digit) {
    int product = 1;

    for (int i = 2; i <= digit; i++) {
        product *= i;
    }

    return product;
}

bool isStrongNumber(int n) {
    if (n < 0) return false;

    int original = n;
    int temp = n;
    int sum = 0;

    // Process each digit
    do {
        int digit = temp % 10;
        sum += factorial(digit);
        temp /= 10;
    } while (temp > 0);

    return sum == original;
}
```

**Edge case:** `0` is not Strong under the standard definition because
`0! = 1`, so `1 != 0`.

**Time:** `O(d)` because each digit's factorial takes at most 9
multiplications.\
**Space:** `O(1)`.

------------------------------------------------------------------------

## 3. Common Digit-Extraction Pattern

``` cpp
while (n > 0) {
    int digit = n % 10;  // Get last digit
    // Process digit
    n /= 10;             // Remove last digit
}
```

-   `% 10` → extracts the last digit.
-   `/ 10` → removes the last digit.
-   `sum` → accumulates each digit's contribution.
-   `original` → preserves the number for final comparison.

## 4. Key Difference

  -----------------------------------------------------------------------
  Armstrong Number                    Strong Number
  ----------------------------------- -----------------------------------
  Raise each digit to the number of   Take factorial of each digit
  digits                              

  `digit ^ digits`                    `digit!`

  Example: `153`                      Example: `145`

  Count digits first                  No digit count needed
  -----------------------------------------------------------------------

**Revision mantra:** Extract digit → Process digit → Add to sum → Remove
digit → Compare with original.
