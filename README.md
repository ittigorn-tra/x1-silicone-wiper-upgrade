# X1E silicone nozzle wiper G-code

A small G-code change that makes a Bambu Lab X1E wipe its nozzle properly on an aftermarket silicone brush.

The stock G-code mostly makes fast strokes along one line. This version adds slow strokes (F2500) over three rows of the brush (Y265, Y263 and Y261), so the whole brush is used. It runs at the start of a print and after every filament change, and adds roughly 5 seconds each time.

![The silicone brush installed on the waste chute of an X1E, with the black chute lever behind it and the toolhead to the right](images/silicone-wiper-installed.jpg)

## What has been tested

| | |
|---|---|
| Printer | Bambu Lab X1E |
| Nozzle | 0.4 mm |
| Plastic | Two-color ABS+ print |
| Brush | Generic screw-mounted silicone "nozzle wiper" sold for the X1/P1 series |
| Stock G-code | X1E machine start G-code dated 20251031 |

This was tested on one printer. The wipe looked clean and clearly better than stock, the purged plastic dropped into the chute, and the print had no stray black bits.

**Expected to work, but not tested:**

- Plastics other than ABS+.
- The X1 and X1 Carbon, because the chute works the same way and sits in the same position as on the X1E. Their stock G-code may differ, so match the lines in [Install](#install) before you edit.

**Not tested, with no expectation either way:** P1P, P1S, other nozzle sizes and other brushes.

## Is this your wiper?

It is a generic screw-mounted "nozzle wiper". Check for these:

<img src="images/wiper-dimensions.svg" width="440" alt="Simplified drawing of the wiper: a two-part pin brush on an angled bracket with a screw clamp and a slot above the screw, 16.7 mm across the bristle block, 20.3 mm tall, with 5 mm from the top of the screw block to the underside of the upper lip">
<img src="images/wiper-front.svg" width="360" alt="Front view of the wiper as seen from the front of the printer: two bristle inserts side by side on an angled bracket, with the screw clamp on the right below a screw access slot, 20.3 mm tall with 5 mm from the top of the screw block to the underside of the upper lip">

- **Bristles:** two gray silicone inserts side by side, each covered in small round pins. The seller calls the insert "double-ended".
- **Bracket:** an angled plastic (ABS, per the seller) holder, sold in black or white. The one tested here is white.
- **Mounting:** a clamp at the bottom, tightened with a black hex-socket screw. A slot in the right side of the top block lets a hex key reach the screw from above. It clamps onto the waste chute where the original wiper sits.
- **Seller's sizes:** 16.7 mm across the bristle block, 20.3 mm tall overall, and 5 mm from the top of the screw block to the underside of the upper lip of the clamp. The drawings are our own simplified sketches: a 3D view and a view from the front of the printer.

The seller lists it for the Bambu Lab X1/P1 series. That is the seller's claim: these blocks were tested only on an X1E, and nothing here says they work on the P1 series.

It sits further left than a brush that clips into the original screw slot, such as the BIQU Panda Brush. That is why the strokes start at X66 to X70. The bristles are roughly between X65 and X88. This is estimated from photos, not measured.

## Before you start

1. Back up your original G-code, and save the change as a **new** printer preset.
2. With the printer **off**, slide the toolhead over the brush by hand. Only the soft bristles may touch the nozzle. If it hits hard plastic, stop, because G-code can't correct the brush's height.
3. Also slide it slowly past the chute's black lever, over the back and the front of the brush. The lever should tip freely and not jam.

## Install

In Bambu Studio, edit your printer preset and open the **Machine G-code** tab. You change two boxes. Everything else, including the machine end G-code, stays stock.

Your stock G-code may be a different version, so find the place by matching the lines below, not by line number. If your lines don't match, don't guess.

### 1. Machine start G-code

Find the lines to remove. They are between this line:

```gcode
G1 E-0.5 F300 ; retrack more
```

and this one:

```gcode
G0 X128 Y261 Z-1.5 F20000  ; move to exposed steel surface and stop the nozzle
```

Remove these stock lines:

```gcode
G1 X100 F5000; second wipe mouth
G1 X70 F15000
G1 X100 F5000
G1 X70 F15000
G1 X100 F5000
G1 X70 F15000
G1 X100 F5000
G1 X70 F15000
G1 X90 F5000
```

Put the contents of [`gcode/machine-start-wipe.gcode`](gcode/machine-start-wipe.gcode) in their place:

```gcode
;===== silicone brush wipe v2 start =====
G1 X100 F5000; second wipe mouth
G1 X70 F15000
G1 X100 F5000
; slow wipe over the whole brush, three rows; rows change at X92, clear of the chute lever
G1 X66 F2500
G1 X92 F2500
G1 Y263 F2500
G1 X70 F2500
G1 X92 F2500
G1 Y261 F2500
G1 X70 F2500
G1 X92 F2500
G1 Y265 F2500
G1 X66 F2500
G1 X92 F2500
G1 X90 F5000
;===== silicone brush wipe v2 end =====
```

### 2. Change filament G-code

Find the lines to remove. They are near the end of the box, after these lines:

```gcode
M106 P1 S255
M400 S3
```

and before these:

```gcode
G1 X70 F10000
G1 X80 F15000
G1 X60
G1 X80
G1 X60
G1 X80 ; shake to put down garbage
```

Remove these stock lines:

```gcode
G1 X70 F5000
G1 X90 F3000
G1 Y255 F4000
G1 X105 F5000
G1 Y265 F5000
G1 X70 F10000
G1 X100 F5000
G1 X70 F10000
G1 X100 F5000
```

Put the contents of [`gcode/change-filament-wipe.gcode`](gcode/change-filament-wipe.gcode) in their place:

```gcode
;===== silicone brush wipe v2 start =====
G1 X70 F5000
G1 X100 F5000
G1 X70 F10000
G1 X100 F5000
; slow wipe over the whole brush, three rows; rows change at X92, clear of the chute lever
G1 X66 F2500
G1 X92 F2500
G1 Y263 F2500
G1 X70 F2500
G1 X92 F2500
G1 Y261 F2500
G1 X70 F2500
G1 X92 F2500
G1 Y265 F2500
G1 X66 F2500
G1 X92 F2500
G1 X100 F5000
;===== silicone brush wipe v2 end =====
```

Save the preset under a new name and select it before you slice.

## First print

Watch the first print start and the first filament change, ready to press **Stop**. Check that the purge falls into the chute and not onto the brush.

To go back to stock, select your original printer preset and slice again.

## A loose strand after a print

You may find a loose strand of filament hanging from the nozzle when a print finishes. That is leftover plastic oozing out, and it should be fine. On the tested X1E, at the start of the next print the nozzle first loops just in front of the chute without touching the bristles, then heats up, wipes through the brush once and goes back to the chute before carrying on.

## Why the strokes look like this

- The nozzle changes rows only at X92, on the right, to stay clear of the chute's black lever, which stands just behind the left part of the brush.
- The two front rows stop at X70. Only the back row, Y265, goes to X66, where the stock code also moves.

## Credit

[jaeitee/bqwipe](https://github.com/jaeitee/bqwipe) (GPL-3.0), made for the BIQU Panda Brush, gave the idea of slow wiping over several rows. These blocks were written separately and not copied from it.

## Disclaimer and license

These blocks have been tested only on a Bambu Lab X1E with ABS+. Use on other plastics or printers is at your own risk, as is all use of this project. It is not affiliated with Bambu Lab.

Released under the [MIT License](LICENSE). The few stock lines quoted above are Bambu Lab's and are shown only so you can find the right place.
