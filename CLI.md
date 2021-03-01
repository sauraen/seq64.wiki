# Command-Line Interface API

Please check `seq64_console --help` for the latest version of this info.

## Argument format info

- Arguments look like key=value or -key=value or --key=value.
- int values can be specified as decimal or as hex with the "0x" prefix.
- bool values can be specified as true/false, 1/0, on/off, yes/no.

## Operation info

The operation performed (e.g. mid to com) is determined by the file
extensions of the input and output files.

File extensions:
- MIDI files: .mid, .midi, .rmi
- Music Macro Language assembly: .mus, .mml, .asm, .s
- Music Macro Language binary: .com, .aseq, .m64 (grudgingly), .bin, .dat

## Return codes

- 0: OK or warnings
- 1: error in processing import or export
- -1: setup issues: invalid arguments, files don't exist, etc.

## Arguments

### General

```
Key            Value (default) Operation
h, help, ?                     Displays this help message.
in, input      Rel path        Specifies input file.
out, output    Rel path        Specifies output file.
abi, game      String          Specifies ABI definition. An ABI XML file is
                               searched for that starts with or contains
                               this string. E.g. "1", "zelda".
dialect        String          Dialect for mus export. Must contain
                               "community", "canon", or "old". Also
                               must contain "music" or "sfx".
```

### MIDI import options

```
Key            Value (default) Operation
pref           bool (true)     Read .pref file next to .mid
smartloop      bool (true)     Loop body of music seq after intro
reladdr        bool (false)    Use only rel addr commands
mutebhv        int (0x20)      Mute Behavior bits (D3 20)
mutescale      int (0x32)      Mute Scale vol multiplier (D5 32)
mastervol      int (0x58)      If > 0, add master vol cmd
```

### MIDI import optimizer options

```
Key            Value (default) Operation
usecalls       bool (true)     Optimize with calls
callonlylayer  bool (false)    Calls only on note layers
useloops       bool (true)     Optimize with loops
delta_vel      int (5)         Merge if vel delta < this
delta_gate     int (3)         Merge if gate delta < this
delta_cc       int (1)         Merge if CC delta < this
q_volpan_amp   int (2)         Quantize vol curves by
q_pitch_amp    int (1)         Quantize pitch curves by
q_other_amp    int (1)         Quantize CC curves by
```

### MIDI export options

```
Key            Value (default) Operation
ppqnmultiplier int (4)         Output MIDI PPQN = this times 48
exportformat   str (original)  original, gm_ch10, gm_multi insts
```