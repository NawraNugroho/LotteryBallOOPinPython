# 🎲 Probability Calculator: Lottery Ball

## Overview

The **Probability Calculator** simulates a lottery-style hat containing balls of different colors. It allows you to draw a random number of balls and calculate the probabilities of picking certain colors or counts through repeated experiments.

---

## Features

* Create a **Hat** with any number of balls of different colors.
* Draw a **random number of balls** from the hat.
* Compute probabilities for:

  * A specific **color**
  * A certain **number of balls drawn**
  * A combination of **color and number**
* Track ball counts dynamically:

  * `realmax(color)`: original number of balls of a color
  * `amount(color)`: current remaining number of balls of a color
  * `total`: original total number of all balls

---

## Probability Calculations

* **Color probability**:

  ```
  P(color) = number of balls of that color / total balls in hat
  ```
* **Number probability**:

  ```
  P(number) = number of balls containing that number / total balls in hat
  ```
* **Color and number probability**:

  ```
  P(color and number) = 1 / total balls in hat
  ```

---

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/probability-hat.git
cd probability-hat

# Install requirements if needed
pip install -r requirements.txt
```

---

## Usage

```python
from lottery_hat import Hat

# Create a hat with 5 red, 3 blue, 2 green balls
hat = Hat(red=5, blue=3, green=2)

# Draw 4 balls randomly
drawn_balls = hat.draw(4)

# Calculate probabilities
color_prob = hat.probability_of_color('red')
number_prob = hat.probability_of_number(2)
combo_prob = hat.probability_of_color_and_number('red', 1)

print("Drawn balls:", drawn_balls)
print("Probability of red:", color_prob)
print("Probability of drawing 2 balls:", number_prob)
print("Probability of 1 red ball:", combo_prob)
```

---

## Notes

* Probabilities are updated dynamically as balls are drawn.
* Running many experiments gives more accurate estimates.
* Flexible for any combination of colors and counts.

---
