---
layout: quote
zoom: 1.3
---

# Truth Values

<v-clicks>

Python doesn't just evaluate `True` and `False`. It also treats other values as **truthy** or **falsy** whenever they appear in an `if` condition.

This is called **implicit boolean conversion**.

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Falsy values

These act like `False`:

```python {*|1|2|3|4|5|6}
None
0          # zero
""         # empty string
[]         # empty list
{}         # empty dict
()         # empty tuple
```

<v-click>

Everything else is **truthy**: non-zero numbers, non-empty strings, non-empty collections.

</v-click>


---
layout: quote
zoom: 1.3
---

# Checking with bool()

```python {*|1-4|6-8}
bool(None)     # False
bool(0)        # False
bool("")       # False
bool([])       # False

bool(42)       # True
bool("hello")  # True
bool([1, 2])   # True
```

<v-click>

[TRY IT] Try `bool("Sunday")` in Python. What do you get?

</v-click>


---
layout: quote
zoom: 1.2
---

# Writing cleaner code

Instead of checking `len()` or comparing to zero, you can check the value directly:

```python {*|1-3|5-7}
# These two are equivalent:
if len(username) > 0:  # verbose
if username:           # cleaner: reads "if username is set"

# And these:
if len(cart) == 0:     # verbose
if not cart:           # cleaner: reads "if cart is empty"
```


---
layout: quote
zoom: 1.2
---

# Truthiness in action

<v-click>

```python 
name = ""
if name:
    print(f"Hello, {name}!")
else:
    print("Please enter your name.")
```

</v-click>


<v-click>

```python
score = 0
if score:
    print(f"Your score: {score}")
else:
    print("No points scored yet.")
```

</v-click>

<v-click>

```python
items = ["apple", "banana"]
if items:
    print(f"You have {len(items)} item(s) in your bag.")
```

</v-click>

<v-click>

[TRY IT] Change `name` to `"Alice"` and `score` to `100`. What changes?

</v-click>


---
layout: quote
zoom: 1.3
---

# The trap: a bare literal in a boolean test

This is why the `or "sunday"` mistake is so sneaky:

```python {*|1-3|5-7}
# WRONG: "sunday" is a non-empty string, so it's always truthy
if day == "saturday" or "sunday":   # this is ALWAYS True!
    print("Weekend")

# CORRECT
if day == "saturday" or day == "sunday":
    print("Weekend")
```


---
layout: quote
zoom: 1.3
---

# Watch it go wrong

Say `day` is `"monday"`:

````md magic-move {lines:true}
```python {*|3}
day = "monday"

if day == "saturday" or "sunday":   # WRONG
    print("Weekend")
else:
    print("Weekday")
```

```python {3}
day = "monday"

if "monday" == "saturday" or "sunday":   # WRONG
    print("Weekend")
else:
    print("Weekday")
```

```python {3}
day = "monday"

if False or "sunday":   # WRONG
    print("Weekend")
else:
    print("Weekday")
```

```python {3}
day = "monday"

if "sunday":   # WRONG
    print("Weekend")
else:
    print("Weekday")
```

```python {3}
day = "monday"

if True:   # a non-empty string is truthy
    print("Weekend")
else:
    print("Weekday")
```

```python {4}
day = "monday"

if True:   # a non-empty string is truthy
    print("Weekend")   # Weekend (even on a Monday!)
else:
    print("Weekday")
```

```python {*}
day = "monday"

if day == "saturday" or "sunday":   # WRONG
    print("Weekend")
else:
    print("Weekday")
```
````

<v-click>

Python evaluates `"sunday"` on its own, not `day == "sunday"`. A non-empty string is always truthy, so the whole condition passes every time, regardless of what `day` is.

</v-click>