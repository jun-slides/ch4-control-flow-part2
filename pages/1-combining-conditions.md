---
layout: quote
---

# Combining Conditions

Sometimes a single comparison isn't enough. Real decisions often depend on:

<v-clicks>

- **multiple things being True at the same time**
- **at least one of several things being True**

</v-clicks>

<v-click>

Python gives us two operators to handle this: `and` and `or`.

</v-click>


---
layout: quote
---

# and: both sides must be True

<v-click>

`and` means **every condition must be True** for the whole thing to be `True`. If even one side is `False`, the entire result is `False`.

</v-click>

<table>
  <thead>
    <tr><th>Expression</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>True and True</code></td><td><code>True</code></td></tr>
    <tr v-click><td><code>True and False</code></td><td><code>False</code></td></tr>
    <tr v-click><td><code>False and True</code></td><td><code>False</code></td></tr>
    <tr v-click><td><code>False and False</code></td><td><code>False</code></td></tr>
  </tbody>
</table>

<v-click>

Think of `and` like a checklist: **every box must be ticked**.

</v-click>


---
layout: quote
---

# Example 1: Movie rating check

A cinema only lets you watch a rated-R movie if you're 17+ AND you have a ticket.

<v-click>


```python
age = int(input("How old are you? "))
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

</v-click>


<v-click>

[TRY IT] Test with these inputs:

</v-click>

<v-clicks>

- age 20, ticket yes → should enter
- age 20, ticket no → rejected (no ticket)
- age 14, ticket yes → rejected (too young)
- age 14, ticket no → rejected (both fail)

</v-clicks>


---
layout: quote
---

# Example: allowed in

Say the user types `20` and `yes`:

````md magic-move {lines:true}
```python {*|1}
age = int(input("How old are you? "))
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {1}
age = int('20')
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {1|2}
age = 20
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```



```python {2|4}
age = 20
has_ticket = 'yes'

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 20
has_ticket = 'yes'

if 20 >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 20
has_ticket = 'yes'

if True and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 20
has_ticket = 'yes'

if True and 'yes' == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 20
has_ticket = 'yes'

if True and True:
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 20
has_ticket = 'yes'

if True:
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {5}
age = 20
has_ticket = 'yes'

if True:
    print("Enjoy the movie!")   # Enjoy the movie!
else:
    print("Sorry, you can't watch this movie.")
```

```python {*}
age = int(input("How old are you? "))
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```
````

<v-click>

Both sides were `True`, so the whole condition is `True`.

</v-click>


---
layout: quote
---

# Example: too young

This time the user types `14` and `yes`:

````md magic-move {lines:true}
```python {*|1}
age = int(input("How old are you? "))
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {1}
age = int('14')
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {1|2}
age = 14
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {2|4}
age = 14
has_ticket = 'yes'

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 14
has_ticket = 'yes'

if 14 >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 14
has_ticket = 'yes'

if False and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 14
has_ticket = 'yes'

if False and 'yes' == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 14
has_ticket = 'yes'

if False and True:
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {4}
age = 14
has_ticket = 'yes'

if False:
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```

```python {7}
age = 14
has_ticket = 'yes'

if False:
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")   # Sorry, you can't watch this movie.
```

```python {*}
age = int(input("How old are you? "))
has_ticket = input("Do you have a ticket? (yes/no): ")

if age >= 17 and has_ticket == "yes":
    print("Enjoy the movie!")
else:
    print("Sorry, you can't watch this movie.")
```
````

<v-click>

One side was `False`, so the whole `and` is `False`, even though the ticket was fine.

</v-click>



---
layout: quote
---

# Example 2: Username and password login

A login system needs BOTH the username AND password to be correct.

<v-click>


```python
correct_user = "admin"
correct_pass = "secret123"

username = input("Username: ")
password = input("Password: ")

if username == correct_user and password == correct_pass:
    print("Login successful! Welcome.")
else:
    print("Invalid username or password.")
```

</v-click>



<v-click>

[TRY IT] Try correct credentials, wrong password, wrong username, both wrong.

</v-click>

<v-click>

[QUESTION] Why does the else message say "Invalid username or password" instead of telling you which one was wrong?

</v-click>

<v-click>

**Answer:** For security. You don't want to reveal which one was correct.

</v-click>




---
layout: quote
---

# or: at least one side must be true

<v-click>

`or` means **at least one condition must be true** for the whole thing to be `True`. It's only `False` when **both** sides are `False`.

</v-click>

<table>
  <thead>
    <tr><th>Expression</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>True or True</code></td><td><code>True</code></td></tr>
    <tr v-click><td><code>True or False</code></td><td><code>True</code></td></tr>
    <tr v-click><td><code>False or True</code></td><td><code>True</code></td></tr>
    <tr v-click><td><code>False or False</code></td><td><code>False</code></td></tr>
  </tbody>
</table>

<v-click>

Think of `or` like having multiple keys to a door: **any one of them will open it**.

</v-click>


---
layout: quote
---

# Example 1: Weekend check

<v-click>

```python
day = input("What day is it? ")

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

</v-click>

<v-click>

[TRY IT] Test with "Monday", "Saturday", "sunday", "SUNDAY".

</v-click>


---
layout: quote
---

# Example: Sunday

Say the user types `sunday`:

````md magic-move {lines:true}
```python {*|1}
day = input("What day is it? ")

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {1|3}
day = 'sunday'

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'sunday'

if 'sunday' == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'sunday'

if False or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'sunday'

if False or 'sunday' == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'sunday'

if False or True:
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'sunday'

if True:
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {4}
day = 'sunday'

if True:
    print("It's the weekend! No work.")   # It's the weekend! No work.
else:
    print("It's a weekday. Time to go to work.")
```

```python {*}
day = input("What day is it? ")

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```
````

<v-click>

The first side was `False`, but the second was `True`, and that is enough for `or`.

</v-click>


---
layout: quote
---

# Example: Monday

This time the user types `monday`:

````md magic-move {lines:true}
```python {*|1}
day = input("What day is it? ")

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {1}
day = 'monday'

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'monday'

if 'monday' == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'monday'

if False or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'monday'

if False or 'monday' == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'monday'

if False or False:
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {3}
day = 'monday'

if False:
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```

```python {6}
day = 'monday'

if False:
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")   # It's a weekday. Time to go to work.
```

```python {*}
day = input("What day is it? ")

if day == "saturday" or day == "sunday":
    print("It's the weekend! No work.")
else:
    print("It's a weekday. Time to go to work.")
```
````

<v-click>

Both sides were `False`, so the whole `or` is `False`.

</v-click>





---
layout: quote
---

# Example 2: Free shipping

An online store gives free shipping if you spend \$50+ OR if you're a premium member.

```python
total = float(input("Order total: $"))
membership = input("Are you a premium member? (yes/no): ")

if total >= 50 or membership == "yes":
    shipping = 0
else:
    shipping = 7.99

if shipping > 0:
    print(f"Shipping fee: ${shipping}")
else:
    print("You get free shipping!")
```

<v-click>

[TRY IT] Test: \$60 non-member, \$30 premium, \$80 premium, \$20 non-member.

</v-click>


