

---
layout: quote
---

# Example 2: Treasure Island

A choose-your-own-adventure game where the player's choices determine the ending.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/ed2df3c99e17?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

```mermaid {scale: 0.75}
flowchart LR
    A["🏝️ Crossroad<br>left or right?"] -->|left| B["🌊 Lake<br>wait or swim?"]
    A -->|right| C["🕳️ Fell into a hole<br>Game Over"]

    B -->|wait| D["🏠 3 Doors<br>red, yellow, or blue?"]
    B -->|swim| E["🐟 Angry trout attack<br>Game Over"]

    D -->|yellow| F["💰 Found the treasure!<br>You Win!"]
    D -->|red| G["🔥 Room full of fire<br>Game Over"]
    D -->|blue| H["🐉 Room of beasts<br>Game Over"]
    D -->|other| I["🚪 Door doesn't exist<br>Game Over"]
```


---
layout: quote
---

# Starting code

```python
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.")

# Step 1: Ask left or right

# Step 2: if "left" → continue | elif "right" → fell in hole | else → invalid input

# Step 3: if "wait" → continue | elif "swim" → trout attack | else → invalid input

# Step 4: if "yellow" → treasure | elif "red" → fire | elif "blue" → beasts | else → invalid door
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()
```

```python {7-9}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()
```

```python {11-13}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()
```

```python {15-22}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
```

```python {23-26}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
```

```python {27-30}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {*}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```
````


---
layout: quote
zoom: 0.7
---

# Example: the winning path

Say the player types `Left`, `WAIT` and `Yellow`:

````md magic-move {lines:true}
```python {*|5}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {5}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'Left'.lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {5}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {7}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if 'left' == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {7}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {9}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'WAIT'.lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {9}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {11}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if 'wait' == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {11}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {13}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = 'Yellow'.lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {13}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = 'yellow'

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {15}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = 'yellow'

        if 'yellow' == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {15}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = 'yellow'

        if True:
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {16}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = 'left'

if True:
    # Lake
    action = 'wait'

    if True:
        # Doors
        door = 'yellow'

        if True:
            print("💰 You found the treasure! You Win!")   # 💰 You found the treasure! You Win!
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```

```python {*}
print("Welcome to Treasure Island.")
print("Your mission is to find the treasure.\n")

# Crossroad
direction = input("You're at a crossroad. Type 'left' or 'right': ").lower()

if direction == "left":
    # Lake
    action = input("You've come to a lake. Type 'wait' or 'swim': ").lower()

    if action == "wait":
        # Doors
        door = input("There's a house with 3 doors. Red, yellow, or blue? ").lower()

        if door == "yellow":
            print("💰 You found the treasure! You Win!")
        elif door == "red":
            print("🔥 It's a room full of fire. Game Over.")
        elif door == "blue":
            print("🐉 You enter a room of beasts. Game Over.")
        else:
            print("🚪 That door doesn't exist. Game Over.")
    elif action == "swim":
        print("🐟 You got attacked by an angry trout. Game Over.")
    else:
        print("❓ That's not a valid choice. Game Over.")
elif direction == "right":
    print("🕳️ You fell into a hole. Game Over.")
else:
    print("❓ That's not a valid direction. Game Over.")
```
````