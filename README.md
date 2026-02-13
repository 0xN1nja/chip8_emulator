# CHIP-8 Emulator

An implementation of CHIP-8 emulator in Rust, using SDL2 for graphics and input handling.

This emulator implements the standard CHIP-8 instruction set as documented in [Cowgod's CHIP-8 Technical Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM), with guidance from the [CHIP-8 Book](https://github.com/aquova/chip8-book).

## Usage

```bash
git clone https://github.com/0xN1nja/chip8_emulator.git
cd chip8_emulator
cargo run --release <path-to-rom-file>
```

You can find a collection of CHIP-8 ROMs at [kripod/chip8-roms](https://github.com/kripod/chip8-roms).

## Controls

| CHIP-8 Key | Keyboard |
| ---------- | -------- |
| 1 2 3 C    | 1 2 3 4  |
| 4 5 6 D    | Q W E R  |
| 7 8 9 E    | A S D F  |
| A 0 B F    | Z X C V  |
