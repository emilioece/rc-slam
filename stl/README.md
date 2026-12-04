# Printable parts

Exports of the Fusion design in [cad/rc-slam.f3d](../cad/rc-slam.f3d). All files are binary STL in millimetres, in robot coordinates (origin between the wheels, +X forward, +Z up). `rc-slam.stl` is the whole robot including the beam cones and is for checking only. Print the files in `parts/`.

## Sensors

Four VL53L0X boards, one per side, all at Z −23.9 mm:

| Side | Part | Beam axis |
| --- | --- | --- |
| Front | `Sensor_mount_-_front` | +X |
| Right | `Sensor_mount_-_right` | −Y |
| Left | `Sensor_rail_-_left_pair` (front position) | +Y |
| Rear | `Sensor_mount_-_rear` | −X |

The rear mount hangs under the lower deck at Y −30 mm, beside the caster. Bolt it with two M3 screws and nuts through the deck at X −91 / Y −36 and X −84 / Y −36. Those holes are in `Lower_deck.stl`. On a deck printed before this change, drill them at 3.4 mm.

The left rail still has its rear sensor holes, so a board can go back there without a reprint. The rear position is driven by the `rs_y` user parameter in Fusion.

## Print settings

Lightening cut-outs (12 mm, 4 mm ribs) are in the lower deck, upper deck and motor mount. They were placed only where nothing touches the part. Slicer settings matter more than the cut-outs:

- 0.28 mm layers, 2 walls, 15% infill
- Print the sensor mounts on their side, L profile flat on the bed. No supports.

Estimated time with those settings, computed from part volume, not from a slicer:

| Printer A | Printer B |
| --- | --- |
| Lower deck, about 4 h | Upper deck, about 2 h 25 m |
| Sensor rail, about 55 m | Motor mount, about 1 h 50 m |
| Caster cradle, about 25 m | Rear, front and right mounts plus battery cradle on one plate, about 1 h 15 m |

About 5.5 h on two standard printers, or about 11 h on one. A fast printer roughly halves that. The lower deck is 195 × 90 mm, so it needs a bed at least 200 mm long.
