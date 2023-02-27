# Configuration

| Sequence   | Action         |
|------------|----------------|
| ESC * r    | Reset terminal (clear screen and put it back in original state) |
| ESC * x    | Reset computer (pull RESET line low) |

# Mouse input

Mouse input is reported by the terminal with the following escape code sequences:"

| Sequence   | Action |
|------------|--------|
| ESC # Ps B | Mouse button P1 was pressed in position P2 (X) and P3 (Y). |
| ESC # Ps R | Mouse button P1 was released in position P2 (X) and P3 (Y). |
| ESC # Ps M | Mouse was moved to position P2 (X) and P3 (Y) while pressing button P1. Only when reporting of mouse moves is enabled. |

The computer can configure these options in the terminal:

| Sequence   | Action |
|------------|--------|
| ESC * Ps m | Enable (P1 = 1) or disable (0) mouse. Mouse is disabled by default. |
| ESC * Ps n | Enable (P1 = 1) or disable (0) reporting of mouse movements. Disabled by default. |


# Joystick input

The joystick buttons are numbered as follows:

| Number| Joystick Button | Keyboard button (if joystick emulation on) |
|-----|--------|-|
| 16  | Left | Left key |
| 17  | Right | Right key |
| 18  | Up | Up key |
| 19  | Down | Down key |
| 1   | A | X |
| 2   | B | Z |
| 0   | X | S |
| 3   | Y | A |
| 9   | Start | Enter |
| 8   | Select | Tab |
| 4   | L | Q |
| 5   | R | W |

Whenever the joystick state changes, the following update is sent:

| Sequence   | Action |
|------------|--------|
| ESC # Ps J | A joystick button press happened. P1 is the joystick number (starting at 1), P2 is the button. |
| ESC # Ps J | A joystick button release happened. P1 is the joystick number (starting at 1), P2 is the button. |

The computer can configure these options in the terminal:

| Sequence   | Action |
|------------|--------|
| ESC * Ps j | Enable (P1 = 1) or disable (0) joystick emulation via keyboard. |


# Graphics

The terminal is in text mode (80 columns) by default. For displaying graphics and using all the extended modes, it need to be swapped to the graphical mode, which supports 40-column text, and a 256x256 graphical canvas.

| Sequence   | Action |
|------------|--------|
| ESC * Ps g | Enable (P1 = 1) or disable (0) graphics mode. |

## Graphics setup

These are calls used to setup the state machine sprites and tiles. Sprites and tiles are 16x16. There can be 512 different sprites images, and 512 different tiles images. At most 128 sprites can be in the screen at the same time. The tiles can be used to make up maps - there can be 64 maps with a maximum of 512x512 tiles.

| Sequence   | Action |
|------------|--------|
| ESC * Ps t | Create/update tile image P1 with the following 256 colors. |
| ESC * Ps s | Create/update sprite image P1 with transparent color P2 followed byte the 256 pixel colors. |
| ESC * Ps m | Create/update map P1 with width P2 and height P3, followed by the list of tile indexes. |

## Graphics draw

On the screen, there are these layers available:

| Layer | Description |
|-------|-------------|
| 0     | Deep background (only background color) |
| 1     | Tilemap 1, moveable |
| 2     | Tilemap 2, moveable |
| 4     | Sprites |
| 6     | Tilemap 3, moveable |
| 8     | UI Tilemap, not moveable |

These are the commands to draw graphics. Fortuna terminal is a state machine, so it will keep whatever is configured until configuration is changed. The VSYNC wire can be used to get the best moment to make these changes.

| Sequence   | Action |
|------------|--------|
| ESC * Ps B | Set background color on the background layer (from the text palette) |
| ESC * Ps P | Change the palette for layer P1 with the following 48 (0-255) color values |
| ESC * Ps L | Enable (P1 = 1) or disable (0) layer P2 |
| ESC * Ps M | Configure tile map. On layer P1, set the map (P2) at position (P3, P4), as single/continuous (P5, single=0, continuous_v=1, continuous_h=2, continuous_both=3) |
| ESC * Ps S | Configure sprite P1 to have P2,P3 position, P4 visibility (visible = 1), P5 mirrored (mirrored = 1), P6 Z-order (lower is superior) and use image P7. |
| ESC * Ps C | Subscribe to receive collisions between sprite P1 and P2. |

Whenever a collision happens between two subscribed sprites, the following notification is sent:

| Sequence   | Action |
|------------|--------|
| ESC # Ps c | A collision (P1=0) or separation(P1=1) happened between sprites P2 and P3. |


# Audio

## Audio setup

## Audio playing
