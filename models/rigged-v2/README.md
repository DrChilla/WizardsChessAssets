# Rigged piece pack (v2)

Six skinned GLBs built from the live sculpts in `../source-v1/` by
`../../tools/blender/rig_pieces.py`. Each file has an armature, six baked
animation clips and the sculpt's vertex colours.

| file | bones | clips |
| --- | --- | --- |
| `pawn_white_rigged.glb` | 12 | idle, slash, smash, stab, sweep, sword_drop |
| `knight_white_rigged.glb` | 12 (`horse_rear` added) | idle, slash, smash, stab, sweep, sword_drop |
| `bishop_white_rigged.glb` | 11 | idle, slash, smash, stab, sweep, sword_drop |
| `rook_white_rigged.glb` | 6 | idle, slash, smash, stab, sweep, sword_drop |
| `queen_white_rigged.glb` | 11 | idle, slash, smash, stab, sweep, sword_drop |
| `king_white_rigged.glb` | 11 | idle, slash, smash, stab, sweep, sword_drop |

`manifest.json` is the source of truth for sizes, sha256, meshes, bones and clip
lengths. `.glb.gz` copies sit next to every file.

## Changes from v1

- Pawn: two 27.7-unit curved swords replace the short blades. They pivot at the
  hilts and follow `hand.L` / `hand.R`. The `slash` clip now drives both arms
  outward and across the front. Arm weights stop at a hard torso boundary, so
  the chest and cloak keep zero arm weight.
- Queen: the full sculpted scepter head and shaft are the animated weapon.
  The weapon mesh is limited to the front scepter and contains no broad robe
  flap. A narrow lower robe seam stays with the body. The right arm has a hard
  boundary at the robe below the shoulder. `stab` and `sweep` use much wider
  arm arcs.
- Knight: `horse_rear` is a child of `root` and the parent of `torso`. `smash`
  rears the horse from the hind hooves and lunges the whole piece 9 units
  forward, then returns to the square. The flail wind-up is wider.
- King: both hands stay on the hilt in every two-handed clip. The film's
  close-up is the two-handed hold; `smash` is a controlled guard/dip, not an
  overhead chop. `sword_drop` ends with the greatsword flat on the floor
  (`z = 0.0`). The thin welded blade ends are cut so no second blade stands in
  the robe.
- Rook: unchanged. The optional separate `rook_upper` / `rook_base` split is
  not in this pack.

## Checks run

- Blender 5.3.1 headless export for all six pieces.
- `PAWN_TORSO_ARM_BLEED 0` and `QUEEN_ROBE_ARM_BLEED 0` in the build log.
- `TWO_HAND_GRIP_MAX` below 3.0 for both king and queen in idle, slash, smash
  and stab. The wide `sweep` is a one-handed release; the free hand guards.
- `KING_BLADE_MIN_Z 0.0` at the last `sword_drop` frame.
- `KNIGHT_LUNGE` -9.0 with the rear angle above 4 degrees and a return to 0.
- GLB hierarchy: pawn weapon bones are children of the hand bones; knight
  `horse_rear` has `torso` as its child; all six files have six clips.
- Body-only renders with the weapon hidden were checked for each piece. The
  king body has no static staff left behind.
- Gzip copies and `manifest.json` regenerated; hashes match the files on disk.

## Rebuild and ship

```bash
blender -b --python tools/blender/rig_pieces.py
for f in models/rigged-v2/*_white_rigged.glb; do gzip -9 -c "$f" > "$f.gz"; done
node tools/rig-manifest.mjs models/rigged-v2
```

The live scene still loads `rigged-v1`; v2 is opt-in until the loader is wired
to this directory.

The film reference also contains fire and a shattering piece. Those are scene
VFX, not skeletal motion, so no rig clip replaces them.

Standalone viewer: `tools/rig-viewer.html` (now reads `rigged-v2`).
