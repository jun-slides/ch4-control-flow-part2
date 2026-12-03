---
layout: quote
---

# Exercise: Simulating an ATM Machine

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/db07ce251050?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

```mermaid {scale: 0.7}
flowchart LR
    A["💵 Enter withdrawal<br>amount"] --> B{"Is it a<br>number?"}
    B -->|No| C["❌ Error:<br>Only numbers"]
    B -->|Yes| D{"Amount ><br>balance?"}
    D -->|Yes| E["❌ Error:<br>Too much"]
    D -->|No| H{"Amount<br>== 0?"}
    H -->|Yes| I["😑 You withdrew<br>nothing"]
    H -->|No| J["✅ Dispense bills<br>Show remaining balance"]
```


---
layout: quote
---

# Instructions

<v-clicks depth="2">

1. Set a starting balance of \$5000
2. Display the current balance to the user
3. Ask the user how much they want to withdraw
4. Validate the input:
    - If it's not a number → show an error and stop
    - If it's more than the balance → show an error and stop
    - If it's zero → show a message and stop
5. Subtract the withdrawal from the balance
6. Break the withdrawal into the largest bills possible (\$1000, \$500, \$100, \$50, \$10, \$5, \$1)
7. Display only the bills that are needed (skip any with a count of 0)
8. Show the remaining balance

</v-clicks>


---
layout: quote
---

# Example

Input: `1765`

Output:

```text
Here's your cash
1x $1000
1x $500
2x $100
1x $50
1x $10
1x $5
Remaining balance: $3235
```


---
layout: quote
zoom: 0.8
---

# Starting code

```python
import sys

# Set the starting balance to 5000

# Display the ATM header and current balance

# Ask the user for the withdrawal amount

# Validate: is it a number? (use .isdigit())
# If not, print an error and sys.exit()

# Convert to integer

# Validate: is it more than the balance?
# Validate: is it zero?
# For each invalid case, print a message and sys.exit()

# Subtract the withdrawal from the balance

# Break into bills using // (integer division) and % (modulo):
# $1000, $500, $100, $50, $10, $5, $1

# Print "Here's your cash"
# For each bill type, only print if count > 0

# Print the remaining balance
```


---
layout: quote
zoom: 0.9
---

# Solution, part 1: validate the input

````md magic-move {lines:true}
```python {*}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal_input = input("Please enter the withdrawal amount: $")
withdrawal = 0
print()
```

```python {11-15}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal_input = input("Please enter the withdrawal amount: $")
withdrawal = 0
print()

if withdrawal_input.isdigit():
    withdrawal = int(withdrawal_input)
else:
    print("Only numbers please.")
    sys.exit()
```

```python {17-23}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal_input = input("Please enter the withdrawal amount: $")
withdrawal = 0
print()

if withdrawal_input.isdigit():
    withdrawal = int(withdrawal_input)
else:
    print("Only numbers please.")
    sys.exit()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()
```

```python {*}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal_input = input("Please enter the withdrawal amount: $")
withdrawal = 0
print()

if withdrawal_input.isdigit():
    withdrawal = int(withdrawal_input)
else:
    print("Only numbers please.")
    sys.exit()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()
```
````


---
layout: quote
---

# How the bills are counted

Say the user withdraws `1765`:

````md magic-move {lines:true}
```python {*|3}
withdrawal = 1765

thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {3}
withdrawal = 1765

thousand_count = 1765 // 1000
remainder = withdrawal % 1000
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {3}
withdrawal = 1765

thousand_count = 1
remainder = withdrawal % 1000
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {4}
withdrawal = 1765

thousand_count = 1
remainder = 1765 % 1000
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {4}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {5}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {7}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = 765 // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {7}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = 1
remainder = withdrawal % 500
withdrawal = remainder
```

```python {8}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = 1
remainder = 765 % 500
withdrawal = remainder
```

```python {8}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = 1
remainder = 265
withdrawal = remainder
```

```python {9}
withdrawal = 1765

thousand_count = 1
remainder = 765
withdrawal = 765

five_hundred_count = 1
remainder = 265
withdrawal = 265
```

```python {*}
withdrawal = 1765

thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```
````

<v-click>

The same pattern repeats for \$100, \$50, \$10, \$5 and \$1, each time working on whatever is left over.

</v-click>



---
layout: quote
zoom: 0.7
---

# Solution, part 2: break into bills

````md magic-move {lines:true}
```python {*}
balance -= withdrawal
```

```python {3-6}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder
```

```python {8-11}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {13-16}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder
```

```python {18-21}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder
```

```python {23-26}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder
```

```python {28-31}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder
```

```python {33-34}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal
```

```python {*}
balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal
```
````




---
layout: quote
zoom: 0.8
---

# Solution, part 3: print the cash

````md magic-move {lines:true}
```python
print("Here's your cash")

print(f"{thousand_count}x $1000")
print(f"{five_hundred_count}x $500")
print(f"{hundred_count}x $100")
print(f"{fifty_count}x $50")
print(f"{ten_count}x $10")
print(f"{five_count}x $5")
print(f"{one_count}x $1")
```

```python
print("Here's your cash")

print(f"{thousand_count}x $1000")
print(f"{five_hundred_count}x $500")
print(f"{hundred_count}x $100")
print(f"{fifty_count}x $50")
print(f"{ten_count}x $10")
print(f"{five_count}x $5")
print(f"{one_count}x $1")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```


```python
print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")

if five_count > 0:
    print(f"{five_count}x $5")

if one_count > 0:
    print(f"{one_count}x $1")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```
````
