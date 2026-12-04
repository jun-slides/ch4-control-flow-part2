---
layout: quote
---

# Exercise: Simulating a pizza kiosk

Simulates a restaurant kiosk for ordering a pizza.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/ce3a3c8850d7?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.8
---

# Instructions

Congratulations, you've got a job at Python Pizza!

<v-click>

Your first job is to build an automatic pizza order program. Based on a user's order, work out their final bill.

</v-click>

<v-clicks>

- Small pizza (S): \$15
- Medium pizza (M): \$20
- Large pizza (L): \$25
- Add pepperoni for small pizza (Y or N): +\$2
- Add pepperoni for medium or large pizza (Y or N): +\$3
- Add extra cheese for any size pizza (Y or N): +\$1

</v-clicks>





---
layout: quote
---

# Example

Input:

```text
Pizza size: L
Add pepperoni: Y
Add cheese: N
```

Output:

```text
Your final bill is: $28.
```


---
layout: quote
zoom: 0.8
---

# Starting code

```python
print("Thank you for choosing Python Pizza Deliveries!")

# ask the user for the pizza size (S, M, or L)
# ask if they want pepperoni (Y or N)
# ask if they want extra cheese (Y or N)

# create a variable called bill and set it to 0

# If size is "S"
    # add 15 to the bill
# Else if size is "M"
    # add 20 to the bill
# Else (size must be "L")
    # add 25 to the bill

# If user wants pepperoni
    # If size is "S"
        # add 2 to the bill
    # Otherwise (M or L)
        # add 3 to the bill

# If user wants extra cheese
    # add 1 to the bill

# print the final bill using an f-string
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()
```

```python {6-12}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25
```

```python {14-18}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3
```

```python {20-21}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1
```

```python {23}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {*}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```
````


---
layout: quote
zoom: 0.8
---

# Example: large, pepperoni, no cheese

Say the user types `l`, `y` and `n`:

````md magic-move {lines:true}
```python {*|2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'l'.upper()
add_pepperoni = 'y'.upper()
extra_cheese = 'n'.upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {7}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if 'L' == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {7}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {9}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif 'L' == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {9}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {12}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {14}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if 'Y' == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {14}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {15}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if 'L' == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {15}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {18}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3   # bill is now 28

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {20}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3   # bill is now 28

if 'N' == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {20}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3   # bill is now 28

if False:
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {23}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3   # bill is now 28

if False:
    bill += 1

print(f"Your final bill is: ${28}.")
```

```python {23}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'L'
add_pepperoni = 'Y'
extra_cheese = 'N'

bill = 0
if False:
    bill += 15
elif False:
    bill += 20
else:
    bill += 25   # bill is now 25

if True:
    if False:
        bill += 2
    else:
        bill += 3   # bill is now 28

if False:
    bill += 1

print(f"Your final bill is: ${28}.")   # Your final bill is: $28.
```

```python {*}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```
````


---
layout: quote
zoom: 0.8
---

# Example: small, pepperoni, cheese

This time the user types `s`, `y` and `y`:

````md magic-move {lines:true}
```python {*|2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = 's'.upper()
add_pepperoni = 'y'.upper()
extra_cheese = 'y'.upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {2-4}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {7}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if 'S' == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {7}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {8}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {14}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if 'Y' == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {14}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {15}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if 'S' == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {15}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {16}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {20}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if 'Y' == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {20}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if True:
    bill += 1

print(f"Your final bill is: ${bill}.")
```

```python {21}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if True:
    bill += 1   # bill is now 18

print(f"Your final bill is: ${bill}.")
```

```python {23}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if True:
    bill += 1   # bill is now 18

print(f"Your final bill is: ${18}.")
```

```python {23}
print("Thank you for choosing Python Pizza Deliveries!")
size = 'S'
add_pepperoni = 'Y'
extra_cheese = 'Y'

bill = 0
if True:
    bill += 15   # bill is now 15
elif size == "M":
    bill += 20
else:
    bill += 25

if True:
    if True:
        bill += 2   # bill is now 17
    else:
        bill += 3

if True:
    bill += 1   # bill is now 18

print(f"Your final bill is: ${18}.")   # Your final bill is: $18.
```

```python {*}
print("Thank you for choosing Python Pizza Deliveries!")
size = input("Pizza size S/M/L: ").upper()
add_pepperoni = input("Add pepperoni Y/N: ").upper()
extra_cheese = input("Add cheese Y/N: ").upper()

bill = 0
if size == "S":
    bill += 15
elif size == "M":
    bill += 20
else:
    bill += 25

if add_pepperoni == "Y":
    if size == "S":
        bill += 2
    else:
        bill += 3

if extra_cheese == "Y":
    bill += 1

print(f"Your final bill is: ${bill}.")
```
````


---
layout: quote
---

# Version 2

This version has a slightly better user experience.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/015efccb17d8?outputOnly=true&runOption=run&start=result"
    class="w-full h-90 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


