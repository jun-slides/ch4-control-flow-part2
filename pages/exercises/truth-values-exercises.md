---
layout: quote
---

# truthiness exercises


<v-click>

1. Is the username set?

```python
username = ""

# if username is not empty -> Print "Welcome, {username}!"
# otherwise  Print "Please enter a username"
# Use truthiness, don't use len()
```

</v-click>


<v-click>

2. Non-zero score

```python
score = 0

# if score is falsy Print "No points scored yet"
# otherwise Print "Your score: {score}"
# Use truthiness
```

</v-click>

---
layout: quote
---

# truthiness exercises

<v-click>

3. Spot the bug

```python
command = "quit"

# What does this print? Why is it a bug?
if command == "start" or "quit":
    print("Valid command")
else:
    print("Invalid command")

# Fix the bug so it only prints "Valid command" for "start" or "quit"
```

</v-click>


<v-click>

4. Cart check

```python
cart = []

# Print "Your cart is empty" if cart is empty
# Print "You have {len(cart)} item(s)" if it's not
# Use truthiness
```

</v-click>