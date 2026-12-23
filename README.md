# Recto side and quality table per segment mesh

Version 0.4.2, 2026-12-22. Licence: tables and README **CC BY 4.0** (`LICENSE`); the six PNG figures **CC BY-NC 4.0** (`LICENSE-FIGURES`), because they are cut from reader maps rendered from Vesuvius Challenge open data, which is CC BY-NC 4.0. See "Licence".

Files: `recto_table.csv` (132 rows: 97 meshes plus 35 pieces of 10 organizer band meshes of 0175A), `quality_table.csv` (98 rows), `figures/` (6 PNG and `figures_table.csv`), `LICENSE`, `LICENSE-FIGURES`, `SHA256SUMS`.

## What this dataset is for

For each segment mesh the table says which of the two surface renderings, `r` or `f`, is the recto side, with the geometric evidence (sign share) behind it, plus a quality table per box. Use it to orient a mesh before rendering, labelling or training (see "Using the table for rendering and training"). It is a dataset with a direct use, not a reading result: on the meshes we sighted, choosing the side did not change what the reader maps show (see "Effect on reading").

## Problem

Every segment mesh yields two surface renderings, `r` and `f`: the same surface sampled in opposite layer order along the normal. Which of the two is the recto depends on how the mesh grid is oriented, so it has to be decided per mesh. We had treated `f` as the front of the community meshes of pscamillo on roles 0800 and 0813. For the 0800 and 0813 meshes we checked, that was reversed. On all 6 organizer segments of role 0800 the normals point away from the scroll axis (sign "-", share 1.000), which fixes **recto = r**. 12 of 13 evaluated pscamillo boxes (11 of 12 distinct meshes) carry the same sign with share 0.966-0.9999. One 0813 mesh (`z5888_w040`, share 0.773) stays unknown.

This holds for the checked 0800/0813 meshes only. It is not a rule for organizer or community meshes in general: the organizer band meshes of 0175A are not oriented alike (see "Organizer band meshes of 0175A are not oriented alike"), and the 0306B winner mesh has the opposite sign. Rule RR is evaluated **per mesh, not per source**; that is what the table provides.

Be aware that the 0800 calibration is trivial: every organizer segment there has the same sign, so it fixes the direction of the sign but does not separate meshes. Recto does not mean ink lies there: the reader maps stay blotchy on the recto side as well.

## Method RR

Per mesh node the normal is taken as in the rendering step and compared with the direction towards the scroll axis. For 0800 and 0813 the axis is the mean (x, y) of all nodes of the role per 400-voxel z window (no umbilicus); for 0175A and 0306B it is the organizer umbilicus (finder-polished). `sign_share` is the share of the more frequent sign. A mesh is *known* at share >= 0.90, otherwise `unknown`. Recto is `r` where the majority sign equals the sign "-" that the six organizer segments of 0800 define, and `f` where it is "+". On 0800/0813 nine meshes are `unknown` (share 0.59-0.87; eight are `w020` meshes, the ninth is `z5888_w040`); their majority sign is "-". The eight `w020` meshes were sighted on r.

## Labels f and r depend on the mesh convention

The labels `f` and `r` hang on the orientation of the mesh grid: whether the normal points towards the scroll axis or away from it. They are not a physical property. Rule RR reads the recto side from the geometry (normal against the direction to the axis, per z window), independent of the label. On the six organizer segments of role 0800 the normals point away from the axis (sign "-"), which fixes recto = r for that convention.

The 0306B mesh `PHerc0306B_20250521133212_w074own_touchup_V5Rc` (winner mesh of a public submission) is built the other way round: its normals point towards the axis (median cosine +0.85, sign "+", share 0.9473 over 74343 nodes), so rule RR gives recto = **f**. Axis: the organizer umbilicus (finder-polished), not a node mean. The known text of this segment (published reading) lies on f. So on 0306B rule RR gives f (0.947), and the known text lies on f. Controls: the same code with the unchanged 0800 axis gives r at share 1.000 on organizer segment 20251028222030; the organizer umbilicus without polish gives f at 0.947, and the part of the mesh under the map crop gives f at 0.990.

This is one mesh with one known text. It shows that rule RR can return f where the label convention is the other one, and that the answer agrees with the known text there; it does not calibrate the rule across meshes of the same convention.

## Organizer band meshes of 0175A are not oriented alike

35 pieces (crops of the node grid) of 10 organizer band meshes of 0175A were evaluated with rule RR, axis = organizer umbilicus (finder-polished), over the nodes inside each crop:

- recto **f**: band 02005 (3 pieces, share 0.9917-0.9984) and band 00366 (1 piece, 0.9274);
- recto **r**: bands 07357 (9 pieces, 0.9965-0.9987), 07333 (9 pieces, 0.9743-0.9977), 00282 (1 piece, 0.9461) and 00334 (1 piece, 0.9833);
- **unknown**: band 05322 (7 pieces, share 0.50-0.72, majority sign "+" in all 7), band 01230 (2 pieces, 0.50-0.51, majority signs differ), band 00379 (1 piece, 0.8461, "+") and band 00333 (1 piece, 0.7975, "-").

In total 20 pieces r, 4 f and 11 unknown. Within one scroll and one source the orientation changes from band to band, so a label convention cannot be carried over from one band to the next. `recto_table.csv` holds these 35 rows (role `0175A`, batch `recto_0175a`); `mesh_id` is the piece, the band mesh is named in `check`. Control: the same code with the 0800 axis gives r at share 1.000 on organizer segment 20251028222030.

## Check (27/27)

27 meshes were evaluated by two batches run at different times: 27 of 27 give the same recto. For the 6 meshes of the direction study, the tile planner reproduces n and share exactly (6/6). Calibration: 6 of 6 organizer segments at share 1.000. The 0800 calibration is transferred to 0813 by assumption, not verified. The 0175A rows come from a single batch and were not repeated.

## Effect on reading

A blind sighting with controls (procedure B1, see "Blind sighting with controls") compared the recto side by rule RR with the opposite side on meshes where the recto side differed from the side that had been read before: the 0175A band pieces (reader-v3), meshes of 1218 (reader-v4, and a subset with reader-v3) and pscamillo meshes of 0125 (reader-v3). Only stacks that passed their controls count. They cover 340 meshes, 1315 tiles and about 2266 cm2 of mesh area (2249 cm2 inside the tiles; the two 1218 sets share meshes and differ in the reader). Of the 1315 tiles, 1233 got the same stage on both sides, 39 a higher stage on the recto side and 43 on the opposite side. Stage 2 or higher occurred on 12 tiles on the recto side and on 19 tiles on the opposite side, stage 3 never. The ratings were made by a language-model judge that did not know which image was which side.

So on these roles, choosing the side did **not change the reading with reader-v3 and reader-v4 measurably**. The value of the table is the correct orientation of each mesh for training, rendering and own surfaces, not more ink. The 1218 and 0125 meshes are not part of this table.

## Using the table for rendering and training

1. Look up the mesh by `mesh_id` (for 0175A the band mesh is named in `check`).
2. `recto = r`: treat the `r` rendering (its layer order) as the front and `f` as the control. `recto = f`: the other way round. `unknown`: the geometry does not decide; render both sides, or leave the mesh out of anything that depends on the side. `majority_sign` gives the lean.
3. Training an ink model on surface volumes: stack the layers of every mesh in its recto order, so that the layer index runs in the same physical direction for all meshes, and put ink labels on the rendering of the recto side. We have not measured how much a mixed orientation costs a trained model.
4. Own meshes: compute RR as in "Method RR" (normal against the direction to the umbilicus, per z window, share >= 0.90) and fix the sign once against meshes with a known recto, as done here with the 0800 organizer segments and the 0306B mesh with known text. Re-check per mesh; the 0175A bands show that one source can mix both conventions.

A minimal lookup in Python (standard library only):

```python
import csv

table = {row["mesh_id"]: row for row in csv.DictReader(open("recto_table.csv", newline=""))}

def front_side(mesh_id):
    """'r' or 'f' = the rendering to treat as recto; None = unknown or not in the table."""
    row = table.get(mesh_id)
    if row is None or row["recto"] == "unknown":
        return None
    return row["recto"]
```

If your renderer writes both layer orders of a mesh, keep the one that `front_side` returns as the front and the other as the control; for `None`, keep both and do not mix them into side-dependent labels.

## Before / after

Six figures show the same place twice. In figures 1 to 5, left is the side a reader would take without rule RR, i.e. the side with the higher mean of the reader-v3 map ("front" by mean), and right is the recto side by rule RR. In figure 6, left is side r and right is side f, the recto side by rule RR; there the higher-mean side and the RR recto coincide. Reader: reader-v3; left and right use the same grey stretch; invalid pixels are black. Meshes were not picked by how their maps look. Among the meshes released for figures (some meshes are held back, so not every mesh of the tables can appear): for figures 1 to 5 the three largest 0800 meshes (by area) where the two rules disagree and every 0813 box with a known recto where they disagree; for figure 6 the 0306B mesh, chosen because its text is known and published, with one organizer segment as a small inset (both rules select r there). `figures/figures_table.csv` gives mesh, window, means, share, pixel size (where known), stretch and the sha256 of the two source maps per figure.

- `fig1_0800_z10464_w100.png`: mesh z10464_w100 (FL3-0800), columns 3760-8262, rows 0-1500: left side f (mean 85.3), right side r (mean 81.2), the recto by rule RR (sign share 0.9979).
- `fig2_0800_z9872_w100.png`: mesh z9872_w100 (FL3-0800), columns 3216-7718, rows 0-1500: left side f (mean 79.7), right side r (mean 76.8), the recto by rule RR (sign share 0.9962).
- `fig3_0800_z16464_w100.png`: mesh z16464_w100 (FL3-0800), columns 160-4182, rows 0-1340: left side f (mean 71.0), right side r (mean 70.5), the recto by rule RR (sign share 0.9965).
- `fig4_0813-S1_z13088_w060.png`: mesh z13088_w060 (0813-S1), whole box: left side f (mean 70.0), right side r (mean 68.1), the recto by rule RR (sign share 0.9986).
- `fig5_0813-S2_z9504_w060_60_160.png`: mesh z9504_w060 (0813-S2), box rows 60, columns 160 (mesh node grid): left side f (mean 90.5), right side r (mean 83.3), the recto by rule RR (sign share 0.9657).
- `fig6_0306B_known_text_positive_pair.png`: mesh PHerc0306B_20250521133212_w074own_touchup_V5Rc (winner mesh (public submission)), map rows 400-1107, columns 0-2123: left side r (mean 74.1), right side f (mean 97.7), the recto by rule RR (sign share 0.9473). The crop covers a known text (published reading); it lies on side f. Inset: organizer segment 20251028222030 (0800), window rows 94, columns 54 (26 x 26 nodes), side f (mean 69.7) and side r (mean 126.5), same stretch; both rules select r.

Figures 3 and 4 differ little: the means of the two sides are 0.5 and 1.9 grey levels apart (figure 3: 71.0 vs 70.5; figure 4: 70.0 vs 68.1). They show that the two rules pick different sides there, not that one side looks clearly better. Figures 1, 2 and 5 differ more (4.1, 2.9 and 7.2 grey levels). Only figure 6 pairs a side with a known text, and it does so for one mesh. The figures show orientation, not a gain in reading; see "Effect on reading".

No figure carries a judgement of ours; the maps are reader predictions, not readings. The words "known text (published reading)" in figure 6 refer to an existing published reading and are not our result. For 0813 rule RR rests on the 0800 calibration (assumed, not verified), and in the 0800 calibration every segment has the same sign, so the rule does not separate meshes.

## Blind sighting with controls (B1)

A sighting is preregistered before the first look. Per tile two images are cut from the reader map: P (recto) and K (the opposite side, reversed layer order). They are mixed with 6 positive controls (crops of a scroll region with known ink, 0306B) and 6 negative controls (smoothed strips of a blank region) per stack, all framed with the same margins and masks, and given blind names. Stage 0-3: 0 nothing, 1 blotches, 2 stroke sequences, 3 two parallel line tracks. Ratings are written and hashed before the key is opened. A stack counts only if the median of the positives is >= 2 and the median of the negatives is <= 1. Earlier applications on 0800 were valid for every stack: the 76-tile set (2 stacks; positives 3 each, negatives 1 each) and the 177-tile set of 72 meshes (4 stacks; positive medians 2, negative medians 0). In the sighting behind "Effect on reading", 19 of 23 stacks passed; the 4 that failed (2 on 0175A, 2 on 1218) are left out, and a second judge on the two failed 0175A stacks failed its controls as well. Tile-level stages are not part of this release.

## recto_table.csv

`role`, `mesh_id` (pscamillo mesh name, `organizer_segment_<id>`, the 0306B mesh name, or for 0175A the piece name `<band mesh>_sNN`), `source` (`organizer` / `pscamillo` / `winner mesh (public submission)`), `recto` (`r` / `f` / `unknown`), `sign_share`, `method`, `check`, `majority_sign`, `batches` (where the mesh was read: `calibration`, `direction_study`, `fl3_0800`, `r100`, `rr_0306b`, `recto_0175a`). Blank `sign_share` = 10 meshes known only from the tile plan, where the share was not stored. Nothing was filled in.

## quality_table.csv

Long table with blanks where a measure does not exist. `scope`: `box` (void measure per box), `tile` (distance and surface measures per tile), `mesh_summary` (tile plan per mesh), `role_threshold`. It covers 0800 and 0813 only.
- **Void** = share of values < 60 on pyramid level 3; a box is excluded above 10 % (`void_verdict`). 30 boxes measured, 5 above the limit (0800: 16.0, 16.2, 10.1 %; 0813: 14.1, 10.9 %). 0813 adds the largest connected dark patch (cavities: 15.6 and 23.2 mm2, other boxes <= 2.3 mm2).
- **Threshold** T = 60 comes from a two-Gaussian fit on the 6 organizer segments (6.8 % below). The same rule gives T = 78 on 0813, so it is **not confirmed** there. The 0813 cavity used for reading the threshold is flagged in `note`.
- **Tile measures** (`scope=tile`): `q1_share` is the share of valid nodes whose |run centre| lies within 4 voxels. It describes the distance of the mesh to the m7 surface, **not** legibility or usefulness of a tile. The other columns are `q2_p95`, `q3_reversed` and the jump-edge count and share (`jump_edges`, `edges`, `jump_share`). All values are measurements; this release sets no threshold that separates good from bad tiles. The column `clean_tile` (**uncalibrated**, `true` / `false`) is a flag from a first pass with fixed cut-offs on these measures; those cut-offs were not calibrated against tiles with known text, so the flag must not be read as a quality verdict. Cut-offs for such a distance measure should be calibrated on tiles with known text before use; if you need a verdict, derive your own from the measures.

## Gaps

No void measure exists for the tile plan, and only 30 boxes plus 26 tiles carry quality values. 10 meshes have no stored share. On 0800/0813 the axis is a node mean, not the umbilicus. The 0306B result is one mesh. For 0306B and 0175A the f/r label of the reader maps rests on the same renderer format as for 0800 (sign 1.0), which was assumed, not tested separately. The 0175A rows are pieces of band meshes, not whole meshes, and come from one batch. The effect on reading was judged by a model, not by a papyrologist, and only with reader-v3 and reader-v4. Positive controls remain recognisable by texture.

## Sources

Every `mesh_id` points to a public mesh:

- `organizer_segment_<id>` (0800) and the 0175A band meshes `z_dbg_gen_*` (named in `check`; `mesh_id` adds the piece suffix `_sNN`): Vesuvius Challenge open data, segments of PHerc0800 and PHerc0175A.
- 0306B: the winner mesh of a public submission, `PHerc0306B/segments/20261028110559-w074own_touchup_V5Rc` in Vesuvius Challenge open data.
- `z<z>_w<winding>` (0800, 0813): the community meshes of pscamillo, [pscamillo/vesuvius-eligible-meshes](https://github.com/pscamillo/vesuvius-eligible-meshes), `meshes/PHerc0800/…` and `meshes/PHerc0813/…`, MIT licence.
- Reader maps behind the figures: reader-v3 predictions on surface volumes rendered from the Vesuvius Challenge scan volumes along the meshes above (sha256 of each source map in `figures/figures_table.csv`).

## Licence

- `recto_table.csv`, `quality_table.csv`, `figures/figures_table.csv` and this README: **CC BY 4.0** (`LICENSE`). They hold our own measurements and text; no upstream scan, map or mesh is copied into them, only the names of the meshes.
- `figures/*.png`: **CC BY-NC 4.0** (`LICENSE-FIGURES`). Each figure is a crop of reader maps rendered from Vesuvius Challenge open data (CC BY-NC 4.0), so the non-commercial term of the source applies to them as well.
- Upstream data keep their own terms: Vesuvius Challenge open data (scans, organizer segments, the 0306B winner mesh) CC BY-NC 4.0; pscamillo meshes MIT.
