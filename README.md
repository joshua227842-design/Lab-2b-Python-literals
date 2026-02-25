# Lab-2b-Python-literals
Joshua vega 

## 1. Literals - Predicted Outputs
Below are my predictions for the code outputs based on the reading
```python
* `print(5 + 2 - 2)` -> **5**
* `print(5 / 2)` -> **2.5**
* `print(6 // 2)` -> **3**
* `print(2. * 3)` -> **6.0**
* `print(2 < 4)` -> **True**
* `print(2 >= 2)` -> **True**
* `print("Hello"+"World")` -> **HelloWorld**
* `print("bla" * 3)` -> **blablabla**
* `print(2 * 3 ** 3)` -> **54**
* `print(5 * 25 // 13 + 100 / 2 % 13 // 2)` -> **11.0**
* `print(2 * 3 % 5)` -> **1**
* `print((2 % -4), (2 % 4), (2 ** 3 ** 2))` -> **-2 2 512**
```

## 2. Data Types - Predicted Outputs
```python
Here are the data types for each literal:

* `type("Hello")` -> **str**
* `type(1+"2")` -> **Error (TypeError)**
* `type(1.)` -> **float**
* `type('A')` -> **str**
* `type(500)` -> **int**
* `type(True)` -> **bool**
* `type("False")` -> **str**
```

## 3. Operator Precedence
```python
**Arithmetic Expression:**
`print(10 + 5 * 2 ** 3 // 4)`

**Explanation:**
1. Power first: `2 ** 3 = 8`
2. Multiplication/Division: `5 * 8 // 4 = 10`
3. Addition last: `10 + 10 = 20`

Result: **20**
```
## Challenges
The biggest challenge was remembering the operator precedence. It was tricky to understand that the power operator (**) goes before multiplication, and that some operations move from right to left. I had to check the table several times to get the correct results.
