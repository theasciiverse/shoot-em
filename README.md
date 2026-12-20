<p align="center"><a href="https://asciiverse.sh"><img src="https://asciiverse.sh/img/logo.png" alt="Asciiverse: where text comes alive" width="396"></a></p>

> Part of [Asciiverse](https://asciiverse.sh), a free collection of over 400 terminal games and programs, old and new, installed and launched by one small client, [av](https://asciiverse.sh/get-av.html).

# Shoot 'em

Jan Ringoš' 3D shooting game from 2005, whose whole 3D world is drawn in
coloured text, rebuilt for today's terminals on Linux, macOS and Windows.

Things fall from the sky over a little grid: spheres, boxes, green armour
diamonds, cyan bonuses, red mines, ammunition crates. Two machine guns
and a mine emitter are yours. Destroy everything before it reaches the
grid, or it explodes and takes your health with it. Survive as long as
you can.

## Play

With [Asciiverse](https://asciiverse.sh): `av install shoot-em`, then
start it from `av`.

Mouse: aim; the left button fires the machine guns, the right button
drops a mine. Keys: arrows aim, Space fires, M drops a mine, Escape
returns to the menu, S shows or hides the sound scope.

```
shoot-em [letters] [--truecolor] [--mute] [--classic] [--groove] [--demo] [--seed N]
```

**Groove mode** (G in the menu, or `--groove`; remembered): the music
sets the pulse. Press fire on the beat and the shot is judged, PERFECT
within 70 ms, GOOD within 130 ms, and every press on a beat builds a
combo that multiplies what kills are worth, up to x5 (four beats without
one and it falls apart). Objects fall in on the beats, a wave more when
a loud bar begins, and the sound scope flashes with each beat. C in the
menu calibrates the timing: tap Space on the clicks. Groove scores have
their own Hall of Fame.

The original's letters still work: `a` best antialiasing, `n` none, `f`
frames per second, `m` male narrator, `c` no debris, `p` twice the
debris. `--truecolor` colours each character with its real colour, and
`--classic` shows the 2005 screen exactly, without the sound scope.

## About this edition

The original's source is lost; Jan Ringoš gave his permission to rebuild
it from the program itself (PERMISSION.md). How the original works is in
REVERSE.md, and what this edition does differently is in PATCHES.md. His
original release is kept in `original/`.

## Music

Crush (Asciiverse remix) after Drozerix's Crush (public domain); Digital
Rendezvous (Asciiverse remix) after Drozerix's Digital Rendezvous (public
domain); Mecanum Overdrive (Asciiverse remix) after Drozerix's Mecanum
Overdrive (public domain); Girl From Mars (Asciiverse extended mix) after
Drozerix's Girl From Mars (public domain); Tunnel Vision by fuzion_mixer, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/), remixed and extended by Asciiverse; Level 1 to 3 and Title Screen by Juhani Junkala, from "5
Chiptunes (Action)" (CC0, `assets/music/levels/junkala-INFO.txt`).
