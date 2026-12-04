---
layout: quote
---

# Exercise: Leap year

Python logic to check if a year is a leap year or not.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/76fc3a348e48?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-click>

Write a program that works out whether a given year is a leap year.

</v-click>

<v-click>

A normal year has 365 days, leap years have 366, with an extra day in February. To learn why we have leap years, check out [this video](https://www.youtube.com/watch?v=xX96xng7sAE).

</v-click>

<v-click>

This is how you work out whether a particular year is a leap year:

</v-click>

<v-clicks>

- on every year that is divisible by 4 with no remainder
- **except** every year that is evenly divisible by 100 with no remainder
- **unless** the year is also divisible by 400 with no remainder

</v-clicks>


---
layout: quote
zoom: 0.8
---

# Worked examples

<v-click>

**The year 2000:**

</v-click>

<v-clicks>

- 2000 ÷ 4 = 500 (Leap)
- 2000 ÷ 100 = 20 (Not Leap)
- 2000 ÷ 400 = 5 (Leap!)

</v-clicks>

<v-click>

So the year 2000 is a leap year.

</v-click>

<v-click>

**But the year 2100 is not a leap year because:**

</v-click>

<v-clicks>

- 2100 ÷ 4 = 525 (Leap)
- 2100 ÷ 100 = 21 (Not Leap)
- 2100 ÷ 400 = 5.25 (Not Leap)

</v-clicks>


---
layout: quote
---

# Flow chart

```mermaid {scale: 0.7}
flowchart LR
    A["📅 Enter year"] --> B{"year % 4<br>== 0?"}
    B -->|No| C["❌ Not a<br>leap year"]
    B -->|Yes| D{"year % 100<br>== 0?"}
    D -->|No| E["✅ Leap year"]
    D -->|Yes| F{"year % 400<br>== 0?"}
    F -->|Yes| G["✅ Leap year"]
    F -->|No| H["❌ Not a<br>leap year"]
```


---
layout: quote
---

# Examples

Input: `2400`

Output: `Leap year`

<v-click>

Input: `1989`

Output: `Not leap year`

</v-click>


---
layout: quote
---

# Starting code

```text
# ask the user to enter a year (as an integer)

# If the year is divisible by 4
    # Then check if the year is divisible by 100
        # If it is also divisible by 400
            # print "Leap year"
        # Otherwise
            # print "Not leap year"
    # Otherwise (not divisible by 100)
        # print "Leap year"

# Otherwise (not divisible by 4)
    # print "Not leap year"
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
# Which year do you want to check?
year = int(input("Enter year: "))
```

```python {4}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
```

```python {5}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
```

```python {6-9}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
```

```python {10-11}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
```

```python {12-13}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {*}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```
````


---
layout: quote
---

# Example: 2400

Say the user types `2400`:

````md magic-move {lines:true}
```python {*|2}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {2}
# Which year do you want to check?
year = int('2400')

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {2|4}
# Which year do you want to check?
year = 2400

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4}
# Which year do you want to check?
year = 2400

if 2400 % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4}
# Which year do you want to check?
year = 2400

if 0 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4|5}
# Which year do you want to check?
year = 2400

if True:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5}
# Which year do you want to check?
year = 2400

if True:
    if 2400 % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5}
# Which year do you want to check?
year = 2400

if True:
    if 0 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5|6}
# Which year do you want to check?
year = 2400

if True:
    if True:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6}
# Which year do you want to check?
year = 2400

if True:
    if True:
        if 2400 % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6}
# Which year do you want to check?
year = 2400

if True:
    if True:
        if 0 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6|7}
# Which year do you want to check?
year = 2400

if True:
    if True:
        if True:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {7}
# Which year do you want to check?
year = 2400

if True:
    if True:
        if True:
            print("Leap year")   # Leap year
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {*}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```
````


---
layout: quote
---

# Example: 2100

This time the user types `2100`:

````md magic-move {lines:true}
```python {*|2}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {2}
# Which year do you want to check?
year = int('2100')

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {2|4}
# Which year do you want to check?
year = 2100

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4}
# Which year do you want to check?
year = 2100

if 2100 % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4}
# Which year do you want to check?
year = 2100

if 0 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {4|5}
# Which year do you want to check?
year = 2100

if True:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5}
# Which year do you want to check?
year = 2100

if True:
    if 2100 % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5}
# Which year do you want to check?
year = 2100

if True:
    if 0 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {5|6}
# Which year do you want to check?
year = 2100

if True:
    if True:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6}
# Which year do you want to check?
year = 2100

if True:
    if True:
        if 2100 % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6}
# Which year do you want to check?
year = 2100

if True:
    if True:
        if 100 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {6|9}
# Which year do you want to check?
year = 2100

if True:
    if True:
        if False:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {9}
# Which year do you want to check?
year = 2100

if True:
    if True:
        if False:
            print("Leap year")
        else:
            print("Not leap year")   # Not leap year
    else:
        print("Leap year")
else:
    print("Not leap year")
```

```python {*}
# Which year do you want to check?
year = int(input("Enter year: "))

if year % 4 == 0:
    if year % 100 == 0:
        if year % 400 == 0:
            print("Leap year")
        else:
            print("Not leap year")
    else:
        print("Leap year")
else:
    print("Not leap year")
```
````

<v-click>

Divisible by 4 and by 100, but **not** by 400, so 2100 is not a leap year.

</v-click>



---
layout: quote
zoom: 1.2
---

# Simpler solution


```python {*|1|3-4|5-6|7-8|9-10|*} {lines:true}
year = int(input("Enter year: "))

if year % 400 == 0:
    print("Leap year")
elif year % 100 == 0:
    print("Not Leap year")
elif year % 4 == 0:
    print("Leap year")
else:
    print("Not leap year")
```