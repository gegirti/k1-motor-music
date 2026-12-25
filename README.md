# K1 motor music

Play your own notes on the stepper motors of a Creality K1 Max. The printer has no buzzer; its start and end jingles come from a Klipper module called `motor_music`, which also accepts single notes through an undocumented `MUSIC` command.

Tested on one K1 Max (2025 version, rooted) with Creality's firmware. Other Creality printers that have a `[motor_music]` section in `printer.cfg` may work the same way, but I have not tried them.

## Quick start

Paste this into the Fluidd or Mainsail console while the printer is idle:

```
SET_STEPPER_ENABLE STEPPER=stepper_x ENABLE=1
SET_STEPPER_ENABLE STEPPER=stepper_y ENABLE=1
G4 P300
M400
MUSIC M=1 H=1 T=150
MUSIC M=3 H=1 T=150
MUSIC M=5 H=1 T=300
```

**If `MUSIC` is silent, the motors are off.** It gives no error in that case. The built-in tunes enable X and Y first; plain `MUSIC` does not.

## The command

`MUSIC M=<note> H=<octave> T=<ms>`

| Parameter | Values |
|---|---|
| `M` | 1=C, 2=D, 3=E, 4=F, 5=G, 6=A, 7=B (no sharps) |
| `H` | 0 = low, 1 = middle, 2 = high |
| `T` | length in milliseconds; tested from 120 to 800 |

- Keep a tune within one octave. In the notes I measured, `H=0` is about 0.7 semitone flat and `H=2` about 0.7 semitone sharp compared with `H=1`.
- For a rest, use `G4 P<ms>` followed by `M400`.
- `SOUND_ON` turns motor sound on. The setting is stored in `motor_sound_cfg.json`.

## Built-in tunes

Note numbers are `M` values, all with `H=1`.

| Command | Notes | Length |
|---|---|---|
| `MUSIC_TO_START`, `DEF_STRAT_PRINT_MUSIC` | 1 1 5 5 6 6 5 (Twinkle Twinkle) | 300 ms, last 400 |
| `MUSIC_TO_END`, `DEF_END_PRINT_MUSIC` | 4 4 3 3 2 2 1 (its second line) | 300 ms, last 400 |
| `MUSIC_TO_POWER` | 1 2 3 2 1 | 150 ms |

`STRAT` is Creality's spelling.

## Ready-made macros

[`motor_music_macros.cfg`](motor_music_macros.cfg) adds four tunes:

| Macro | Tune |
|---|---|
| `TUNE_START` | rising C E G |
| `TUNE_END` | "Shave and a haircut, two bits" |
| `TUNE_ERROR` | falling G C |
| `TUNE_NEW_WORLD` | Antonín Dvořák, New World Symphony, opening of the 4th movement (no, not Jaws) |

Copy it next to `printer.cfg`, add `[include motor_music_macros.cfg]`, and restart Klipper. Add your own tunes to the list in `_PLAY_TUNE`.

## Reading notes from the log

Every note played leaves a `debug_prtouch` line in `klippy.log`:

```
'arg[2]': 2272, 'arg[3]': 19029, 'arg[4]': 5
```

`arg[2]` is the number of motor steps and `arg[3]` the time between steps in clock ticks, so a smaller `arg[3]` is a higher note. Length in ms is about `arg[2] * arg[3] / 144000`. Lines with zeros mark the end of a note.

| `H=1` note | C | D | E | F | G | A |
|---|---|---|---|---|---|---|
| `arg[3]` | 19029 | 16953 | 15103 | 14196 | 12700 | 11315 |

## Notes

- Use it while the printer is idle. I have not tested it during a print.
- The motors stay enabled afterwards, until `M84` or the idle timeout.
- Creality's public K1 source does not include this module, so all of this comes from testing and the log.

## Credits

The `MUSIC M= H= T=` format comes from [Gurayushi/3d-printer-music](https://github.com/Gurayushi/3d-printer-music), which also converts MIDI files to G-code.

Not affiliated with Creality. MIT licence.
