---
layout: quote
---

# not: flips True to False and vice versa

<v-click>

`not` simply reverses a boolean value.

</v-click>

<table>
  <thead>
    <tr v-click><th>Expression</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>not True</code></td><td><code>False</code></td></tr>
    <tr v-click><td><code>not False</code></td><td><code>True</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 1.3
---

# Example 1: Checking the weather



````md magic-move {lines:true}
```python {*|3}
is_raining = True

if not is_raining:
    print("Great weather! Let's go to the park.")
else:
    print("Better stay inside.")
```

```python {3}
is_raining = True

if not True:
    print("Great weather! Let's go to the park.")
else:
    print("Better stay inside.")
```

```python {3}
is_raining = True

if False:
    print("Great weather! Let's go to the park.")
else:
    print("Better stay inside.")
```

```python {6}
is_raining = True

if False:
    print("Great weather! Let's go to the park.")
else:
    print("Better stay inside.")   # Better stay inside.
```

```python {*}
is_raining = True

if not is_raining:
    print("Great weather! Let's go to the park.")
else:
    print("Better stay inside.")
```
````


---
layout: quote
zoom: 1.3
---

# Example 2: Account access

```python
account_suspended = False
username = "jun_dev"

if not account_suspended:
    print(f"Welcome back, {username}!")
else:
    print("Your account has been suspended. Contact support.")
```

<v-click>

[TRY IT] Change `account_suspended` to `True` and see what happens.

</v-click>
