---
layout: quote
zoom: 1.1
---

# Combining multiple and / or together

<v-clicks>

Real programs often need more than two conditions. You can chain as many `and` and `or` checks as you need.

When you mix `and` and `or`, use **parentheses** `()` to make your logic clear, just like in math.

</v-clicks>


---
layout: quote
---

# Example 1: Zodiac sign check

Zodiac signs span across two months. Scorpio runs from October 23 to November 21. So a date is Scorpio if:

<v-clicks>

- The month is October AND the day is 23 or later, OR
- The month is November AND the day is 21 or earlier

</v-clicks>


<v-click>

````python
month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
````

</v-click>

<v-click>

The parentheses group the logic: `(October AND day >= 23)` is one check, `(November AND day <= 21)` is another. Either group being true is enough.

</v-click>


---
layout: quote
zoom: 1.3
---

# Example: a Scorpio

Say the user types `11` and `5`:

````md magic-move {lines:true}
```python {*|1-2}
month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {1-2}
month = int('11')
day = int('5')

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {1-2|4}
month = 11
day = 5

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if (11 == 10 and 5 >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if (False and False) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if False or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if False or (11 == 11 and 5 <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if False or (True and True):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if False or True:
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 11
day = 5

if True:
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {5}
month = 11
day = 5

if True:
    print("You're a Scorpio!")   # You're a Scorpio!
else:
    print("You're not a Scorpio.")
```

```python {*}
month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```
````

<v-click>

The first group was `False`, but the second was `True`, so the whole `or` is `True`.

</v-click>






---
layout: quote
zoom: 1.3
---

# Example: not a Scorpio

This time the user types `10` and `15`:

````md magic-move {lines:true}
```python {*|1-2}
month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {1-2}
month = int('10')
day = int('15')

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {1-2|4}
month = 10
day = 15

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if (10 == 10 and 15 >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if (True and False) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if False or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if False or (10 == 11 and 15 <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if False or (False and True):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if False or False:
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {4}
month = 10
day = 15

if False:
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```

```python {7}
month = 10
day = 15

if False:
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")   # You're not a Scorpio.
```

```python {*}
month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 10 and day >= 23) or (month == 11 and day <= 21):
    print("You're a Scorpio!")
else:
    print("You're not a Scorpio.")
```
````

<v-click>

October matched, but day 15 is too early. November didn't match. Both groups were `False`, so the whole `or` is `False`.

</v-click>





---
layout: quote
zoom: 1.2
---

# Example 2: Preply lesson reschedule

On Preply, the reschedule rules are:

<v-clicks>

- A **student** can only reschedule if the lesson is **more than 12 hours away**
- A **tutor** can reschedule **anytime**

</v-clicks>


<v-click>

```python
role = input("Are you the student or tutor? (student/tutor): ").lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

</v-click>

<v-click>

[QUESTION] Why doesn't the tutor side need an `and`?

</v-click>

<v-click>

**Answer:** Tutors have no time restriction, so just being a tutor is enough. There's nothing else to check.

</v-click>


---
layout: quote
zoom: 1.3
---

# Example: a student, 6 hours away

Say the user types `Student` and `6`:

````md magic-move {lines:true}
```python {*|1}
role = input("Are you the student or tutor? (student/tutor): ").lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {1}
role = 'Student'.lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {1}
role = 'student'
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {2}
role = 'student'
hours_left = int('6')

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {2|4}
role = 'student'
hours_left = 6

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if ('student' == "student" and 6 >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if (True and False) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if False or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if False or 'student' == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if False or False:
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'student'
hours_left = 6

if False:
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {7}
role = 'student'
hours_left = 6

if False:
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")   # Sorry, you can't reschedule
```

```python {*}
role = input("Are you the student or tutor? (student/tutor): ").lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```
````


---
layout: quote
zoom: 1.3
---

# Example: a tutor, 2 hours away

This time the user types `TUTOR` and `2`:

````md magic-move {lines:true}
```python {*|1}
role = input("Are you the student or tutor? (student/tutor): ").lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {1}
role = 'TUTOR'.lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {1}
role = 'tutor'
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {2}
role = 'tutor'
hours_left = int('2')

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {2|4}
role = 'tutor'
hours_left = 2

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if ('tutor' == "student" and 2 >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if (False and False) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if False or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if False or 'tutor' == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if False or True:
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {4}
role = 'tutor'
hours_left = 2

if True:
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```

```python {5}
role = 'tutor'
hours_left = 2

if True:
    print("Reschedule allowed!")   # Reschedule allowed!
else:
    print("Sorry, you can't reschedule")
```

```python {*}
role = input("Are you the student or tutor? (student/tutor): ").lower()
hours_left = int(input("How many hours until the lesson? "))

if (role == "student" and hours_left >= 12) or role == "tutor":
    print("Reschedule allowed!")
else:
    print("Sorry, you can't reschedule")
```
````

