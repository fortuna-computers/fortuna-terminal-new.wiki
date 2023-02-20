# Mouse input

Mouse input is reported by the terminal with the following escape code sequences:"

| Sequence   | Action |
|------------|--------|
| ESC * Ps B | Mouse button P1 was pressed in position P2 (X) and P3 (Y). |
| ESC * Ps R | Mouse button P1 was released in position P2 (X) and P3 (Y). |
| ESC * Ps M | Mouse was moved to position P2 (X) and P3 (Y) while pressing button P1. Only when reporting of mouse moves is enabled. |

The computer can configure these options in the terminal:

| Sequence   | Action |
|------------|--------|
| ESC * Ps m | Enable (P1 = 1) or disable (0) mouse. Mouse is disabled by default. |
| ESC * Ps n | Enable (P1 = 1) or disable (0) reporting of mouse movements. Disabled by default. |


# Joystick input

The joystick state follows this 16-bit bitset:

| Bit | Button |
|-----|--------|
| 0   | Left |
| 0   | Left |
| 0   | Left |

# Graphics



# Audio


