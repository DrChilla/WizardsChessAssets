# Rigged piece pack (v1)

Six skinned GLBs built from the live sculpts in `../source-v1/` by
`../../tools/blender/rig_pieces.py`. Each file is one piece with an armature,
six baked animation clips and the sculpt's original vertex colours.

| file | bytes | bones | clips |
| --- | --- | --- | --- |
| `pawn_white_rigged.glb` | 0.99 MB | 12 | idle, slash, smash, stab, sweep, sword_drop |
| `knight_white_rigged.glb` | 2.13 MB | 12 | idle, slash, smash, stab, sweep, sword_drop |
| `bishop_white_rigged.glb` | 1.13 MB | 12 | idle, slash, smash, stab, sweep, sword_drop |
| `rook_white_rigged.glb` | 3.93 MB | 6 | idle, slash, smash, stab, sweep, sword_drop |
| `queen_white_rigged.glb` | 2.32 MB | 12 | idle, slash, smash, stab, sweep, sword_drop |
| `king_white_rigged.glb` | 7.08 MB | 12 | idle, slash, smash, stab, sweep, sword_drop |

`manifest.json` is the source of truth for exact sizes, sha256, bone names and
clip lengths. `.glb.gz` copies sit next to every file; the scene loader tries
the gzip first and falls back to the plain GLB.

## Rig

- Bones: `root`, `torso`, `chest`, `head`, `upperarm.L/R`, `forearm.L/R`,
  `hand.L/R`, `weapon` (pawn: `weapon.L` + `weapon.R`; rook: no arm bones).
- The body is one skinned mesh; weights are soft, so there are no cut seams.
- The weapon faces are cut out as a separate rigid mesh weighted 100% to its
  weapon bone. The king's sculpted blade is welded into the robe, so those body
  faces are cut out and replaced by a modelled greatsword; the pawn uses two
  modelled short swords. The drop clip aligns each weapon bone forward and
  lowers it clear of the hands, so the blade leaves the grip.
- Clip timing: `idle` 4.0 s; every attack 2.8 s with impact at 1.30 s, baked at
  30 fps. `sword_drop` releases the weapon bone and ends with the blade on the
  floor.

## Rebuild and ship

```bash
blender -b --python tools/blender/rig_pieces.py              # from the project root
blender -b --python tools/blender/rig_pieces.py -- --only king
for f in models/rigged-v1/*_white_rigged.glb; do gzip -9 -c "$f" > "$f.gz"; done
node tools/rig-manifest.mjs
WC_HOST=oracle node tools/upload-rig-models.mjs --dry-run
WC_HOST=oracle node tools/upload-rig-models.mjs
```

Blender writes preview stills to `/tmp/wc-rig-preview/` and merges per-piece
rig metadata into `build-report.json`. `rig-manifest.mjs` refuses a missing or
stale `.glb.gz`, and the uploader checks both files against the manifest before
copying and reads the hashes back over SSH. No site password is used.

## Use in the scene

The scene loads the pack only with `?rig=1` (or `rigged: true` on
`makeChessScene`), from `/assets/wizard-chess/models/rigged-v1/`. Clip names map
to the attack variants: `attack-0 → slash`, `attack-1 → smash`,
`attack-2 → stab`, `attack-3 → sweep`. Without the option, or if a rigged file
is missing, the normal static sculpt path runs unchanged.

Standalone viewer: `tools/rig-viewer.html`
(`?piece=king&clip=slash&t=1.3&still=1`).
