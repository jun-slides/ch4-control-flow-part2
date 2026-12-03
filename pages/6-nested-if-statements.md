---
layout: quote
---

# Nested If Statements

You can put `if` statements inside other `if` statements.

<v-click>

Let's say the requirement for riding the rollercoaster is that you need to be **taller than 120 centimeters** and **older than 12 years old**.

</v-click>

<v-click>

In the first example we ask both questions and then tell the result. In the second example we start with height and only ask for age if the height requirement is satisfied.

</v-click>


---
layout: quote
---

# Example 1: ask both questions

```python
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))
age = int(input("What is your age? "))

if height >= 120 and age > 12:
    print("You can ride the rollercoaster!")
else:
    print("Sorry, you cannot ride the rollercoaster")
```


---
layout: quote
---

# Example 2: nested

```python
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

<v-click>

The `age` question is only asked **inside** the first `if`.

</v-click>


---
layout: quote
zoom: 0.8
---

# Example: tall enough and old enough

Say the user types `150` and `14`:

````md magic-move {lines:true}
```python {*|2}
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {2}
print("Welcome to the rollercoaster!")
height = int('150')

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {2}
print("Welcome to the rollercoaster!")
height = 150

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {4}
print("Welcome to the rollercoaster!")
height = 150

if 150 >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {4}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {5}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = int('14')

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {5}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = 14

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {7}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = 14

    if 14 > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {7}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = 14

    if True:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {8}
print("Welcome to the rollercoaster!")
height = 150

if True:
    age = 14

    if True:
        print("You can ride the rollercoaster!")   # You can ride the rollercoaster!
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {*}
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```
````


---
layout: quote
zoom: 0.8
---

# Example: too short

This time the user types `100`:

````md magic-move {lines:true}
```python {*|2}
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {2}
print("Welcome to the rollercoaster!")
height = int('100')

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {2}
print("Welcome to the rollercoaster!")
height = 100

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {4}
print("Welcome to the rollercoaster!")
height = 100

if 100 >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {4}
print("Welcome to the rollercoaster!")
height = 100

if False:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```

```python {12}
print("Welcome to the rollercoaster!")
height = 100

if False:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")   # Sorry, you have to grow taller.
```

```python {*}
print("Welcome to the rollercoaster!")
height = int(input("What is your height in cm? "))

if height >= 120:
    age = int(input("What is your age? "))

    if age > 12:
        print("You can ride the rollercoaster!")
    else:
        print("You are too young")
else:
    print("Sorry, you have to grow taller.")
```
````

<v-click>

The whole inner block was skipped, so the age question was never asked.

</v-click>
