# Digital Dice Simulator (VHDL)

An electronic dice for an FPGA board, written in VHDL. Holding the roll button clocks a linear-feedback shift register (LFSR), and releasing it leaves a value from 1 to 6 that is shown as a dice face on the board's LEDs.

## How it works

```
roll_btn --> [ debounce ] --> [ 4-bit LFSR ] --> [ map to 1..6 ] --> [ LED controller ] --> led[9:0]
```

1. **Debounce** (`debounce.vhd`): the button has to stay pressed for 100,000 clock cycles (2 ms at 50 MHz) before it counts, which filters out contact bounce.
2. **LFSR** (`lfsr.vhd`): a 4-bit Fibonacci LFSR (feedback from bits 3 and 2, seeded with `1001`) shifts on every clock edge while the button is held. Because the clock is much faster than a human press, the value it stops on can't be predicted by the player.
3. **Mapping** (`digital_dice.vhd`): the lower 3 bits of the LFSR are turned into a dice value from 1 to 6.
4. **LED controller** (`led_controller.vhd`): each value lights a pip pattern on LEDs 0 to 6, and LEDs 7 to 9 stay off.

| Value | Pattern `led[6:0]` |
|---|---|
| 1 | `1000001` |
| 2 | `0100010` |
| 3 | `1100011` |
| 4 | `0011100` |
| 5 | `1010101` |
| 6 | `0111110` |

## Files

| File | Description |
|---|---|
| `digital_dice.vhd` | Top-level entity (`clk`, `roll_btn`, `led[9:0]`) |
| `debounce.vhd` | Push-button debouncer |
| `lfsr.vhd` | 4-bit LFSR pseudo-random generator |
| `led_controller.vhd` | Converts the dice value to an LED pattern |

## Running it

**On an FPGA (e.g. Intel Quartus with a DE10-Lite board):**

1. Create a project and add all four `.vhd` files.
2. Set `digital_dice` as the top-level entity.
3. Assign `clk` to the 50 MHz clock, `roll_btn` to a push button and `led[9:0]` to the red LEDs.
4. Compile, program the board, then hold and release the button to roll.

If the board's push buttons are active-low, invert `roll_btn` before it reaches the debouncer.

**In simulation with [GHDL](https://github.com/ghdl/ghdl):**

```bash
ghdl -a --std=08 debounce.vhd lfsr.vhd led_controller.vhd digital_dice.vhd
ghdl -e --std=08 digital_dice
```

Add a small testbench that drives `clk` and `roll_btn` to watch the LED output change in a waveform viewer.
