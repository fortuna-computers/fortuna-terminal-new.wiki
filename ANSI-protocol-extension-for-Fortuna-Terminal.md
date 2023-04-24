# Information

When the terminal receives the sequence `FD 03`, it enters **graphics mode**. This is a binary protocol that allows the management of graphics, audio and input devices.

The data format is this:

* Command is always a 0-255 byte.
* If an integer is between 0 and 127, one byte is sent, and the MSB of that byte is `0`.
* If an integer is < 0 or > 127, then the MSB of the first (higher byte) is sent with the MSB as `1`, and the second byte is sent in full.

---


All sequences start with **ESC \***, are followed by a sequence of numbers (Ps) and then end with a letter. Responses are the same, but start with **ESC #**.

Longer commands that have a lot of repetition, such as sprite creation, can benefit from using compression. Repetitions can be replaced by the following format: `$[repetitions],[value]`. So a command such as `ESC*0;0;0;0;0;0;4s` becomes `ESC*$7,0;4s`.

The tables below also include the equivalent command that can be used in the scripting language. The script can be compiled into a sequence of escape sequences for an initial load.

# Configuration

These options configure or get information about Fortuna Terminal.

| Sequence   | Action         |
|------------|----------------|
| ESC * r    | Reset terminal (clear screen and put it back in original state) |
| ESC * x    | Reset computer (pull RESET line low) |
| ESC * Ps V | Enable (1) or disable (0) VSYNC signal |
| ESC * v    | Ask for the Fortuna Terminal version. |

The following responses can be sent from these requests:

| Sequence   | Action |
|------------|--------|
| ESC # Ps v | Report the Fortuna Terminal version. |

# Mouse input

Mouse input is reported by the terminal with the following escape code sequences:"

| Sequence   | Action |
|------------|--------|
| ESC # Ps B | Mouse button P1 was pressed in position P2 (X) and P3 (Y). |
| ESC # Ps R | Mouse button P1 was released in position P2 (X) and P3 (Y). |
| ESC # Ps M | Mouse was moved to position P2 (X) and P3 (Y) while pressing button P1. Only when reporting of mouse moves is enabled. |

The computer can configure these options in the terminal:

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps m | Enable (P1 = 1) or disable (0) mouse. Mouse is disabled by default. | `mouse_enable(enable)` |
| ESC * Ps n | Enable (P1 = 1) or disable (0) reporting of mouse movements. Disabled by default. | `mouse_enable_moves(enable)` |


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
| ESC # Ps K | A joystick button release happened. P1 is the joystick number (starting at 1), P2 is the button. |

The computer can configure these options in the terminal:

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps j | Enable (P1 = 1) or disable (0) joystick emulation via keyboard. | `joystick_emulation(enable)` |


# Graphics

The terminal is in text mode (80 columns) by default. For displaying graphics and using all the extended modes, it need to be swapped to the graphical mode, which supports 40-column text, and a 256x256 graphical canvas.

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps g | Enable (P1 = 1) or disable (0) graphics mode. | `graphics()` to enable graphics |

## Graphics setup

These are calls used to setup the state machine sprites and tiles. Sprites and tiles are 16x16. There can be 1024 different images. At most 128 sprites can be in the screen at the same time. The tiles can be used to make up maps - there can be 64 maps with a maximum of 512x512 tiles.

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps P | Change the palette for layer P1 with the following 48 (0-255) color values. Needs to be done before images are uploaded. | `palette(layer, { palette })` |
| ESC * Ps i | Create/update image P1 with transparent color P2 followed byte the 256 pixel colors. | `image("filename.png")` (generate multiple images from a single PNG) |
| ESC * Ps t | Create/update map P1 with width P2 and height P3, followed by the list of tile indexes. A negative tile index can be used when there should be no tile at that position. | `map(map_n, width, height, { indexes })` |

## Graphics draw

On the screen, there are these layers available:

| Layer | Description |
|-------|-------------|
| 0     | Deep background (only background color) |
| 4     | Tilemap 1 (background) |
| 8     | Tilemap 2 (obstacles) |
| 12     | Sprites |
| 16     | Tilemap 3 (foreground) |
| 20     | Tilemap 4 (UI) |

These are the commands to draw graphics. Fortuna terminal is a state machine, so it will keep whatever is configured until configuration is changed. The VSYNC wire can be used to get the best moment to make these changes.

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps B | Set background color on the background layer | `bg_color(color)` |
| ESC * Ps L | Enable (P1 = 1) or disable (0) layer P2 | `layer_enabled(layer, enable)` |
| ESC * Ps M | Configure tile map. On layer P1, set the map (P2) at position (P3, P4) | `map_pos(layer, map, pos_x, pos_y)` |
| ESC * Ps S | Configure sprite P1 to have P2,P3 position, P4 visibility (visible = 1), P5 and P6 mirrored H, V (mirrored = 1), P7 Z-order (lower is superior) and use image P8. | `sprite(sprite_n, pos_x, pos_y, visible, mirrored_h, mirrored_v, z_order, image_index)` (all parameters optional) |

## Sprite collisions

| Sequence   | Action | Script |
|------------|--------|--------|
| ESC * Ps C | Subscribe to receive collisions between sprite P1 and P2. | `subscribe_collisions(sprite_a, sprite_b)` |
| ESC * Ps U | Unsubscribe to not receive collisions between sprite P1 and P2. |
| ESC * Ps X | Remove all collision subscriptions. |

Whenever a collision happens between two subscribed sprites, the following notification is sent:

| Sequence   | Action |
|------------|--------|
| ESC # Ps c | A collision (P1=0) or separation(P1=1) happened between sprites P2 and P3. |


# Audio

## Audio setup

## Audio playing
