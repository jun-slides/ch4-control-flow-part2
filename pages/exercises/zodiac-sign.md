
---
layout: quote
---

# Example 3: Zodiac Sign Finder

Tells you your zodiac sign based on your birth month and day.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/c5351abd2adf?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Ask the user for their birth month (1-12)
2. Ask for their birth day (1-31)
3. Use the date ranges to determine their zodiac sign
4. Print their zodiac sign

</v-clicks>


---
layout: quote
---

# Zodiac date ranges

<div class="grid grid-cols-2 gap-x-12 text-lg">
<div v-click>

- Aries: Mar 21 - Apr 19
- Taurus: Apr 20 - May 20
- Gemini: May 21 - Jun 20
- Cancer: Jun 21 - Jul 22
- Leo: Jul 23 - Aug 22
- Virgo: Aug 23 - Sep 22

</div>
<div v-click>

- Libra: Sep 23 - Oct 22
- Scorpio: Oct 23 - Nov 21
- Sagittarius: Nov 22 - Dec 21
- Capricorn: Dec 22 - Jan 19
- Aquarius: Jan 20 - Feb 18
- Pisces: Feb 19 - Mar 20

</div>
</div>


---
layout: quote
zoom: 0.7
---

# Starting code

```python
print("=== Zodiac Sign Finder ===")

# Step 1: Ask for birth month (1-12)

# Step 2: Ask for birth day (1-31)

# Step 3: Use if/elif to determine zodiac sign based on date ranges:
# Aries: Mar 21 - Apr 19
# Taurus: Apr 20 - May 20
# Gemini: May 21 - Jun 20
# Cancer: Jun 21 - Jul 22
# Leo: Jul 23 - Aug 22
# Virgo: Aug 23 - Sep 22
# Libra: Sep 23 - Oct 22
# Scorpio: Oct 23 - Nov 21
# Sagittarius: Nov 22 - Dec 21
# Capricorn: Dec 22 - Jan 19
# Aquarius: Jan 20 - Feb 18
# Pisces: Feb 19 - Mar 20

# Step 4: Print the zodiac sign
```


---
layout: quote
zoom: 0.7
---

# Solution

````md magic-move {lines:true}
```python {*}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))
```

```python {6-11}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
```

```python {12-17}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
elif (month == 6 and day >= 21) or (month == 7 and day <= 22):
    sign = "Cancer ♋"
elif (month == 7 and day >= 23) or (month == 8 and day <= 22):
    sign = "Leo ♌"
elif (month == 8 and day >= 23) or (month == 9 and day <= 22):
    sign = "Virgo ♍"
```

```python {18-23}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
elif (month == 6 and day >= 21) or (month == 7 and day <= 22):
    sign = "Cancer ♋"
elif (month == 7 and day >= 23) or (month == 8 and day <= 22):
    sign = "Leo ♌"
elif (month == 8 and day >= 23) or (month == 9 and day <= 22):
    sign = "Virgo ♍"
elif (month == 9 and day >= 23) or (month == 10 and day <= 22):
    sign = "Libra ♎"
elif (month == 10 and day >= 23) or (month == 11 and day <= 21):
    sign = "Scorpio ♏"
elif (month == 11 and day >= 22) or (month == 12 and day <= 21):
    sign = "Sagittarius ♐"
```

```python {24-29}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
elif (month == 6 and day >= 21) or (month == 7 and day <= 22):
    sign = "Cancer ♋"
elif (month == 7 and day >= 23) or (month == 8 and day <= 22):
    sign = "Leo ♌"
elif (month == 8 and day >= 23) or (month == 9 and day <= 22):
    sign = "Virgo ♍"
elif (month == 9 and day >= 23) or (month == 10 and day <= 22):
    sign = "Libra ♎"
elif (month == 10 and day >= 23) or (month == 11 and day <= 21):
    sign = "Scorpio ♏"
elif (month == 11 and day >= 22) or (month == 12 and day <= 21):
    sign = "Sagittarius ♐"
elif (month == 12 and day >= 22) or (month == 1 and day <= 19):
    sign = "Capricorn ♑"
elif (month == 1 and day >= 20) or (month == 2 and day <= 18):
    sign = "Aquarius ♒"
else:
    sign = "Pisces ♓"
```

```python {31}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
elif (month == 6 and day >= 21) or (month == 7 and day <= 22):
    sign = "Cancer ♋"
elif (month == 7 and day >= 23) or (month == 8 and day <= 22):
    sign = "Leo ♌"
elif (month == 8 and day >= 23) or (month == 9 and day <= 22):
    sign = "Virgo ♍"
elif (month == 9 and day >= 23) or (month == 10 and day <= 22):
    sign = "Libra ♎"
elif (month == 10 and day >= 23) or (month == 11 and day <= 21):
    sign = "Scorpio ♏"
elif (month == 11 and day >= 22) or (month == 12 and day <= 21):
    sign = "Sagittarius ♐"
elif (month == 12 and day >= 22) or (month == 1 and day <= 19):
    sign = "Capricorn ♑"
elif (month == 1 and day >= 20) or (month == 2 and day <= 18):
    sign = "Aquarius ♒"
else:
    sign = "Pisces ♓"

print(f"\nYour zodiac sign is: {sign}")
```

```python {*}
print("=== Zodiac Sign Finder ===")

month = int(input("Birth month (1-12): "))
day = int(input("Birth day (1-31): "))

if (month == 3 and day >= 21) or (month == 4 and day <= 19):
    sign = "Aries ♈"
elif (month == 4 and day >= 20) or (month == 5 and day <= 20):
    sign = "Taurus ♉"
elif (month == 5 and day >= 21) or (month == 6 and day <= 20):
    sign = "Gemini ♊"
elif (month == 6 and day >= 21) or (month == 7 and day <= 22):
    sign = "Cancer ♋"
elif (month == 7 and day >= 23) or (month == 8 and day <= 22):
    sign = "Leo ♌"
elif (month == 8 and day >= 23) or (month == 9 and day <= 22):
    sign = "Virgo ♍"
elif (month == 9 and day >= 23) or (month == 10 and day <= 22):
    sign = "Libra ♎"
elif (month == 10 and day >= 23) or (month == 11 and day <= 21):
    sign = "Scorpio ♏"
elif (month == 11 and day >= 22) or (month == 12 and day <= 21):
    sign = "Sagittarius ♐"
elif (month == 12 and day >= 22) or (month == 1 and day <= 19):
    sign = "Capricorn ♑"
elif (month == 1 and day >= 20) or (month == 2 and day <= 18):
    sign = "Aquarius ♒"
else:
    sign = "Pisces ♓"

print(f"\nYour zodiac sign is: {sign}")
```
````

