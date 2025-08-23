### 1. **Palindrome Check**
- A number/string is palindrome if it reads the same forwards & backwards.
- Formula: Reverse the number/string → check equality.
```python
num = 121
if str(num) == str(num)[::-1]:
    print("Palindrome")
```
# 
### 2. **Prime Number**
- A number is prime if divisible only by 1 and itself.
- Formula: Check divisibility from 2 → sqrt(n).
```python
def is_prime(n):
    if n < 2:
        return False
    return all(n % i != 0 for i in range(2, int(n**0.5)+1))
```
#
### 3. **What is Factorial (n!)?**
- Factorial of a number n (written as n!) is the product of all positive integers from 1 to n.
- Fromula: n!=n×(n−1)×(n−2)×⋯×2×1
- 🔹 Special cases:
  - 0! = 1 (by definition)
  - 1! = 1
- Examples:
  - 3! = 3 × 2 × 1 = 6
```python
def factorial_iterative(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

print(factorial_iterative(5))  # Output: 120
```
#
### 4. **Fibonacci Sequence**
- The Fibonacci Sequence is a series of numbers where each number is the sum of the two preceding ones.
- Formula: F(n) = F(n-1) + F(n-2) with F(0)=0, F(1)=1.
- Starts with: 0,1,1,2,3,5,8,13,21,34,…
```python
def fib_iterative(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print(fib_iterative(6))  # Output: 8
```
#
### 5. **Armstrong Number**
- Number that is equal to the sum of its own digits each raised to the power of the number of digits.
- Formula: Sum of digits^number_of_digits == number.
- Examples:
  - 153: 1^3+5^3+3^3 = 1+125+27 = 153✅
  - 370: 3^3+7^3+0^3 = 27+343+0 = 370✅
  - 9474: 9^4+4^4+7^4+4^4 = 6561+256+2401+256 = 9474✅
  - 123: 1^3+2^3+3^3 = 1+8+27 = 36❌
```python
def is_armstrong(n):
    digits = str(n)
    power = len(digits)
    total = sum(int(d)**power for d in digits)
    return total == n

# Example usage
print(is_armstrong(153))   # True
print(is_armstrong(123))   # False
```
#
### 6. **Greatest Common Divisor (GCD)**
- Two or more integers is the largest number that divides all of them without leaving a remainder.
- Formula: gcd(a, b) = gcd(b, a % b) (Euclidean Algorithm).
- Examples:
  - GCD(12, 18) = 6
  - Because 6 is the largest number that divides both 12 and 18.
  - GCD(7, 13) = 1
  - They are co-prime (no common divisors except 1).
```python
def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

print(gcd(48, 18))  # Output: 6
```
#
### 7. **Least Common Multiple (LCM)**
- Two integers is the smallest positive number that is a multiple of both.
- Formula: lcm(a, b) = (a * b) / gcd(a, b).
- Examples:
  - LCM(4, 6) = 12
  - (12 is the smallest number divisible by both 4 and 6)
  - LCM(5, 7) = 35
  - (Because 35 is the first number that 5 and 7 both divide evenly)
```python
def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

def lcm(a, b):
    return abs(a * b) // gcd(a, b)

# Example usage:
print(gcd(48, 18))  # Output: 6
print(lcm(48, 18))  # Output: 144
```
#
### 8. **Perfect Number**
- Positive integer that is equal to the sum of its proper divisors (excluding itself).
- Formula: Sum of divisors (excluding itself) = number.
- Examples:
  - 6: -> Divisors: 1, 2, 3  -> Sum: 1 + 2 + 3 = 6 → Perfect number!
  - 28: -> Divisors: 1, 2, 4, 7, 14 -> Sum: 1 + 2 + 4 + 7 + 14 = 28 → Perfect number!
```python
def is_perfect(n):
    if n == 1:
        return False
    divisors_sum = 1  # 1 is always a divisor
    i = 2
    while i * i <= n:
        if n % i == 0:
            divisors_sum += i
            if i != n // i:
                divisors_sum += n // i
        i += 1
    return divisors_sum == n

print(is_perfect(28))  # True
print(is_perfect(12))  # False
```
#
### 9. **Sum of n natural numbers**
- The natural numbers are: 1, 2, 3, ..., n
- Fromula: S = n × (n + 1) / 2
- Examples:
  - Sum of first 5 natural numbers: 1+2+3+4+5 = (5×6) / 2 = 15
```python
​def sum_natural(n):
    return n * (n + 1) // 2

print(sum_natural(5))  # Output: 15
print(sum_natural(10)) # Output: 55
```
#
### 10. **Sum of square**
- Formula: `S = n(n + 1)(2n + 1) / 6`
- Examples:
  - Sum of squares up to 3: 1^2+2^2+3^2 = 1+4+9 = 14
```python
def sum_of_squares(n):
    return n * (n + 1) * (2 * n + 1) // 6

print(sum_of_squares(3))  # Output: 14
print(sum_of_squares(5))  # Output: 55
```
#
### 11. **Sum of cubes**
- Formula: `S = (n(n + 1) / 2)^2`
- Examples:
  - For n=3: 1^3+2^3+3^3 = 1+8+27 =36
```python
def sum_of_cubes(n):
    return (n * (n + 1) // 2) ** 2

print(sum_of_cubes(3))  # Output: 36
print(sum_of_cubes(5))  # Output: 225
```
#
