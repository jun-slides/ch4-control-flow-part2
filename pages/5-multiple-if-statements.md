---
layout: quote
---

# Multiple If Statements

<v-clicks depth="2">

Using multiple `if` statements and using `if/elif` are **NOT the same thing**. They produce different results.

**The key difference:**

- `if/elif/else`: Python checks conditions **top to bottom and stops at the first match**
- Multiple `if` statements: Python checks **every single condition, regardless of previous matches**

</v-clicks>


---
layout: quote
zoom: 1.1
---

# When you need multiple if

**Example: Health check report.** A doctor's program checks a patient's vitals and reports ALL issues found.

```python
heart_rate = int(input("Heart rate (bpm): "))
temperature = float(input("Body temperature (°C): "))
blood_pressure = int(input("Systolic blood pressure: "))

print("\n--- Health Report ---")

if heart_rate > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

<v-click>

[TRY IT] Enter: heart rate 110, temperature 38.5, blood pressure 150. You should see ALL THREE warnings printed.

</v-click>


---
layout: quote
zoom: 1.2
---

# Health report: all three warnings

Say the user types `110`, `38.5` and `150`:

````md magic-move {lines:true}
```python {*|1-3}
heart_rate = int(input("Heart rate (bpm): "))
temperature = float(input("Body temperature (°C): "))
blood_pressure = int(input("Systolic blood pressure: "))

print("\n--- Health Report ---")

if heart_rate > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {1-3}
heart_rate = int('110')
temperature = float('38.5')
blood_pressure = int('150')

print("\n--- Health Report ---")

if heart_rate > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {1-3}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if heart_rate > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {7}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if 110 > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {7}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {8}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {10}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if 38.5 > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {10}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if True:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {11}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if True:
    print("WARNING: You have a fever.")   # WARNING: You have a fever.

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {13}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if True:
    print("WARNING: You have a fever.")   # WARNING: You have a fever.

if 150 > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {13}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if True:
    print("WARNING: You have a fever.")   # WARNING: You have a fever.

if True:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```

```python {14}
heart_rate = 110
temperature = 38.5
blood_pressure = 150

print("\n--- Health Report ---")

if True:
    print("WARNING: Heart rate is too high.")   # WARNING: Heart rate is too high.

if True:
    print("WARNING: You have a fever.")   # WARNING: You have a fever.

if True:
    print("WARNING: Blood pressure is elevated.")   # WARNING: Blood pressure is elevated.

print("--- End of Report ---")
```

```python {*}
heart_rate = int(input("Heart rate (bpm): "))
temperature = float(input("Body temperature (°C): "))
blood_pressure = int(input("Systolic blood pressure: "))

print("\n--- Health Report ---")

if heart_rate > 100:
    print("WARNING: Heart rate is too high.")

if temperature > 37.5:
    print("WARNING: You have a fever.")

if blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")

print("--- End of Report ---")
```
````


---
layout: quote
zoom: 1.3
---

# What if we used elif instead?

```python {*|2-3|4-7}
# WRONG for this use case: only reports the FIRST issue!
if heart_rate > 100:
    print("WARNING: Heart rate is too high.")
elif temperature > 37.5:
    print("WARNING: You have a fever.")           # SKIPPED if heart rate was high!
elif blood_pressure > 140:
    print("WARNING: Blood pressure is elevated.")  # SKIPPED too!
```

<v-click>

With `elif`, if heart rate is high, Python **stops checking** and never reports the fever or blood pressure. A patient with 3 problems only gets told about 1. That could be dangerous!

</v-click>


---
layout: quote
zoom: 0.88
---

# When you need multiple if

**Example: Restaurant order toppings.** A burger place lets you add multiple toppings. Each topping is independent.

```python {*|8-10|12-14|16-18}
print("=== Burger Builder ===")
cheese = input("Add cheese? (yes/no): ").lower()
bacon = input("Add bacon? (yes/no): ").lower()
lettuce = input("Add lettuce? (yes/no): ").lower()

price = 5.00  # base burger price

if cheese == "yes":
    price += 1.00
    print("+ Cheese added")

if bacon == "yes":
    price += 2.00
    print("+ Bacon added")

if lettuce == "yes":
    print("+ Lettuce added")
    price += 0.50

print(f"Total: ${price:.2f}")
```

<v-click>

If we used `elif`, you could only ever add ONE topping, because Python stops after the first match. Each topping decision is **independent**, so each needs its own `if`.

</v-click>


---
layout: quote
zoom: 1.1
---

# When you need elif

**Example: Ticket pricing by age.** A movie theatre charges different prices by age group. Each person belongs to exactly ONE age group.

```python
age = int(input("Enter your age: "))

if age >= 65:
    print(f"Senior ticket: $10")
elif age >= 13:
    print(f"Adult ticket: $15")
elif age >= 5:
    print(f"Child ticket: $8")
else:
    print("Free admission! (Under 5)")
```

<v-click>

[TRY IT] Enter age 3. You should see "Free admission!" and pay \$0.

</v-click>


---
layout: quote
zoom: 1.1
---

# What if we replace elif with if?

```python {*|4-5|7-8|10-11}
# WRONG for this use case: a 70-year-old gets the wrong price!
age = int(input("Enter your age: "))

if age >= 65:
    print(f"Senior ticket: $10")

if age >= 13:         # 70 is >= 13, so this ALSO runs!
    print(f"Adult ticket: $15")

if age >= 5:          # 70 is >= 5, so this ALSO runs!
    print(f"Child ticket: $8")
```

<v-click>

A 70-year-old matches `age >= 65`, AND `age >= 13`, AND `age >= 5`, so they see **three** messages with three different prices.

</v-click>

<v-click>

[TRY IT] Run the multiple-if version with age 70. Notice it prints THREE messages. That's the bug.

</v-click>


---
layout: quote
zoom: 0.9
---

# elif for grades

```python {*|5-6}
score = int(input("Enter your score: "))

# CORRECT: with elif, only the first matching grade is assigned
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Your grade: {grade}")
```

<v-click>

If you got a 95, only `score >= 90` triggers, and you get an "A".

</v-click>

<v-click>

With multiple `if`s, a score of 95 would match `>= 90`, `>= 80`, `>= 70`, AND `>= 60`, so the grade would keep getting overwritten and you'd end up with a "D" instead of an "A"!

</v-click>


---
layout: quote
---

# The Rule of Thumb

<table>
  <thead>
    <tr><th>Use this...</th><th>When...</th></tr>
  </thead>
  <tbody>
    <tr v-click><td>Multiple <code>if</code>s</td><td>Each condition is independent, you want to check them ALL</td></tr>
    <tr v-click><td><code>if/elif/else</code></td><td>The conditions are mutually exclusive, only ONE should match</td></tr>
  </tbody>
</table>

<v-click>

Ask yourself: **"Can more than one of these be true at the same time, and should I act on all of them?"**

</v-click>

<v-clicks>

- Yes → use separate `if` statements
- No → use `if/elif/else`

</v-clicks>
