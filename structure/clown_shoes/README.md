# Clown shoes

A drop-in replacement for `left_foot.stl` + `2x_foot_bottom_tpu.stl`: same ankle ears, servo-horn holes (Ø6 centre, 4 × Ø2.2 on a 6 mm radius, Ø4.1 × 1 mm counterbores outside) and Ø15.2 bearing bore, same sole height below the ankle axis (23.7 mm), with a long sole and a domed toe.

`clown_shoe_left.sc` (SolidCraft) parameters:

| Parameter | Default | |
|---|---|---|
| `shoe_len` | 80 mm | heel to toe (stock foot: 54 mm) |
| `toe_w` | 52 mm | toe dome diameter |
| `toe_h` | 30 mm | toe dome height above the floor (keep ≥ `toe_w/2`) |
| `heel_w` | 40 mm | heel width |
| `instep_r` | 12 mm | radius of the instep tube between heel and toe |
| `shin_r` | 24 mm | clearance kept around the ankle axis above the heel, so the shin can swing |
| `sole_t` | 4 mm | sole plate thickness |

Frame: origin on the ankle axis, X toe, Z up, Y along the axis (the horn ear is at Y 0…3). The right shoe is the left mirrored about Y = −15, the foot's centre line. `clown_shoe_{left,right}_L070…L200.stl` are pre-exported in 10 mm steps. Print one piece in PLA. It has no TPU sole, so add grip tape if it slips.

To try a shoe in simulation and retrain for it, use duckshop in xgoduck_rl (`tools/duckshop`, branch `part-swap`).
