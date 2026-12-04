---
layout: quote
---

# .lower() and Handling Input

<v-click>

User input can be unpredictable. Use `.lower()` to handle different capitalizations:

</v-click>

<v-click>

```python
answer = input("Do you want a photo? ")

# User might type: "yes", "Yes", "YES", "yEs"
if answer.lower() == "yes":
    print("Say cheese!")
```

</v-click>

<v-click>

`.lower()` converts any string to lowercase:

</v-click>

<v-clicks>

- `"YES".lower()` → `"yes"`
- `"Yes".lower()` → `"yes"`
- `"yEs".lower()` → `"yes"`

</v-clicks>

<v-click>

[TRY IT] Create a program that asks "Is it raining?" and handles "Yes", "yes", "YES" etc.

</v-click>


---
layout: quote
zoom: 1.3
---

# Example: .lower()

Say the user types `yEs`:

````md magic-move {lines:true}
```python {*|1}
answer = input("Do you want a photo? ")

if answer.lower() == "yes":
    print("Say cheese!")
```

```python {1}
answer = 'yEs'

if answer.lower() == "yes":
    print("Say cheese!")
```

```python {3}
answer = 'yEs'

if 'yEs'.lower() == "yes":
    print("Say cheese!")
```

```python {3}
answer = 'yEs'

if 'yes' == "yes":
    print("Say cheese!")
```

```python {3}
answer = 'yEs'

if True:
    print("Say cheese!")
```

```python {4}
answer = 'yEs'

if True:
    print("Say cheese!")   # Say cheese!
```

```python {*}
answer = input("Do you want a photo? ")

if answer.lower() == "yes":
    print("Say cheese!")
```
````





---
layout: quote
---

# Removing extra spaces with .strip()

<v-click>

Sometimes users accidentally add extra spaces when typing, for example `"yes "`, `" yes"` or `" yes "`. Even though it looks like `"yes"`, Python sees it as a different string.

</v-click>

<v-click>

Use `.strip()` to remove spaces from the beginning and end of input:

</v-click>


<v-click>

```python
answer = input("Do you agree? ")

# User might type: " yes ", "yes ", "  YES  "
if answer.strip().lower() == "yes":
    print("Great!")
```

</v-click>

<v-clicks>

- `" yes ".strip()` → `"yes"`
- `" hello".strip()` → `"hello"`
- `"world ".strip()` → `"world"`

</v-clicks>

<v-click>

You can combine `.strip()` and `.lower()` to safely handle messy user input.

</v-click>




---
layout: quote
zoom: 1.3
---

# Example: .strip() and .lower()

Say the user types `'  YES  '` (with spaces):

````md magic-move {lines:true}
```python {*|1}
answer = input("Do you agree? ")

if answer.strip().lower() == "yes":
    print("Great!")
```

```python {1}
answer = '  YES  '

if answer.strip().lower() == "yes":
    print("Great!")
```

```python {3}
answer = '  YES  '

if '  YES  '.strip().lower() == "yes":
    print("Great!")
```

```python {3}
answer = '  YES  '

if 'YES'.lower() == "yes":
    print("Great!")
```

```python {3}
answer = '  YES  '

if 'yes' == "yes":
    print("Great!")
```

```python {3}
answer = '  YES  '

if True:
    print("Great!")
```

```python {4}
answer = '  YES  '

if True:
    print("Great!")   # Great!
```

```python {*}
answer = input("Do you agree? ")

if answer.strip().lower() == "yes":
    print("Great!")
```
````
