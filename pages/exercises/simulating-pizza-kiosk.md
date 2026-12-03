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

# Instructions

```mermaid {scale: 0.55}
flowchart LR
    A["🍕 Pick size<br>S / M / L"] --> B["🌶️ Pepperoni?<br>Y / N"]
    B --> C["🧀 Cheese?<br>Y / N"]
    C --> D{"Size?"}
    D -->|S| E["$15"]
    D -->|M| F["$20"]
    D -->|L| G["$25"]
    E --> H{"Pepperoni?"}
    F --> H
    G --> H
    H -->|Y, size S| I["+$2"]
    H -->|Y, size M/L| J["+$3"]
    H -->|N| K["no charge"]
    I --> L{"Cheese?"}
    J --> L
    K --> L
    L -->|Y| M["+$1"]
    L -->|N| N["no charge"]
    M --> O["🧾 Print total"]
    N --> O
```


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
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.7
---

# Version 2 solution, part 1: the price chart

```python
import sys

print("=== Python Pizza Kiosk 🍕 ===")
print()
print("Pricing Chart.")
print('----------------')
print("Pizza Prices")
print("Small  | $15")
print("Medium | $20")
print("Large  | $25")
print('----------------')
print("Extra pepperoni")
print("  +$2 for small")
print("  +$3 for medium or large")
print("Extra cheese")
print("  +$1 for any size")
print('---------------')
print()

pizza_price = 0
pepperoni_price = 0
cheese_price = 0
```


---
layout: quote
zoom: 0.7
---

# Version 2 solution, part 2: validating the size

```python
size = input("Pizza size S/M/L: ").strip().upper()

if len(size) > 0:
    size = size[0]
else:
    print("You typed nothing.")
    sys.exit()

if size == 'S':
    pizza_price = 15
elif size == 'M':
    pizza_price = 20
elif size == 'L':
    pizza_price = 25
else:
    print("Invalid size provided.")
    sys.exit()

print(f"Selected ({size}) | ${pizza_price}")
print()
```


---
layout: quote
zoom: 0.7
---

# Version 2 solution, part 3: pepperoni and cheese

```python
if size == 'S':
    add_pepperoni = input("Add extra pepperoni for $2 Y/N: ").strip().upper()
else:
    add_pepperoni = input("Add extra pepperoni for $3 Y/N: ").strip().upper()

if add_pepperoni == 'Y':
    print("Added extra pepperoni.")
    print()
    if size == 'M' or size == 'L':
        pepperoni_price = 3
    else:
        pepperoni_price = 2
elif add_pepperoni == 'N':
    pepperoni_price = 0
else:
    print("Incorrect input provided, only Y/y and N/n are allowed")
    sys.exit()

add_cheese = input("Add extra cheese for $1 Y/N: ").strip().upper()

if add_cheese == 'Y':
    print('Added extra cheese.')
    cheese_price = 1
elif add_cheese == 'N':
    cheese_price = 0
else:
    print("Incorrect input provided, only Y/y and N/n are allowed")
    sys.exit()
```


---
layout: quote
zoom: 0.7
---

# Version 2 solution, part 4: the receipt

```python
total = pizza_price + pepperoni_price + cheese_price

print()
print("==== RECEIPT ===")
print(f"Pizza ({size})  | ${pizza_price}")

if add_pepperoni == 'Y':
    print(f"Pepperoni  | ${pepperoni_price}")

if add_cheese == 'Y':
    print(f"Cheese     | ${cheese_price}")
print("-------------------")
print(f"TOTAL --------- ${total}")
```

