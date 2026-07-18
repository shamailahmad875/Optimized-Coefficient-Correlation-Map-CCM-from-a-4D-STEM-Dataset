# Optimized Coefficient Correlation Map (CCM) from a 4D-STEM Dataset

A Jupyter notebook that builds a real-space "coefficient correlation map" (CCM) from a 4D-STEM
dataset: a single grayscale image that highlights *where* the local diffraction pattern changes
abruptly from one scan position to the next — grain boundaries, phase boundaries, orientation
changes, strain discontinuities — without needing any indexing, phase database, or clustering
step.

This builds on an earlier project that used py4DSTEM to detect Bragg peaks across the scan. Here,
that peak list is reused for a different purpose: rather than histogramming or clustering the
peaks, each diffraction pattern is masked down to small disks around its own detected Bragg peaks
before being compared with its neighbors.

## Method

The base method is the diffraction-pattern correlation-coefficient map described in:

> Á. K. Kiss, E. F. Rauch, J. L. Lábár, *Highlighting material structure with transmission electron
> diffraction correlation coefficient maps*, Ultramicroscopy 163 (2016) 31–37.
> https://www.sciencedirect.com/science/article/pii/S0304399116300055

The core idea: for every scan position, compare the diffraction pattern to its immediate neighbors
(e.g. one step in +x and one step in −y) pixel-by-pixel, and reduce that comparison to a single
"dissimilarity" number. Doing this at every scan position produces a map where homogeneous regions
(where neighboring patterns look alike) appear flat/bright, and boundaries between structurally
different regions (where the pattern changes sharply) show up as dark contours — all without ever
indexing a single pattern.

### The "optimized"/masked variant used here

Comparing *raw* diffraction patterns directly has an obvious problem: the signal is dominated by
the central (bright-field) beam and diffuse background, both of which usually vary smoothly and
carry little structural information, while the much weaker Bragg reflections — the part that
actually encodes orientation/structure — barely move the comparison.

This notebook addresses that by masking every diffraction pattern down to small disks centered on
its own py4DSTEM-detected Bragg peaks before the neighbor comparison, and always excluding a fixed
disk around the central beam regardless of whether a peak was detected there. The neighbor
comparison is then run on these masked, peak-only patterns instead of the raw data. Because the
comparison is now driven specifically by which diffraction discs are present, and where, rather
than by overall pattern brightness, the resulting map is a cleaner, higher-contrast picture of
genuine structural/orientation change — this masked variant is the "optimized" CCM referred to in
the notebook and this README.

## Workflow

**Part 1 — Bragg disk detection** (py4DSTEM): load and calibrate the 4D-STEM dataset, build a
probe kernel, and run `find_Bragg_disks` over the full scan to get a `BraggVectors` object. This
follows the same peak-detection steps as the companion HR-diffractogram notebook — see that
project for details of this stage.

**Part 2 — Optimized CCM**:

1. **Mask each diffraction pattern** to its own detected Bragg peaks: for every scan position,
   keep only small disks (`peak_radius` px) around each peak found in Part 1, and always zero out
   a fixed disk around the central beam (`central_beam_center`, `central_beam_radius`) — even if a
   peak happens to fall there. This also produces a peak-count map (`peaks_count`), a useful
   diagnostic for spotting scan positions where disk detection under- or over-performed.
2. *(Optional)* inspect the masked dataset interactively, save it to disk, and build a masked
   virtual bright-field image — a real-space overview that's already cleaned of central-beam and
   background intensity.
3. **Compute the CCM**: for every scan position (except the last row/column), compare its masked
   pattern to its `+Rx` neighbor and its `-Ry` neighbor, take the root-sum-square of both
   pixel-wise differences, and normalize by the number of detector pixels. The result is negated
   for display, so brighter = more similar to its neighbors, darker = more different (a likely
   boundary).
4. Export the CCM (and the intermediate diagnostic maps) as 8-bit TIFFs.

This section reuses `dataset`, `bragg_peaks`, and the scan dimensions from Part 1 — run Part 1
first, or reload a previously saved `BraggVectors` file.

### A note on the edge column

At the first scan row (`scan_y = 0`), the `-Ry` neighbor lookup uses NumPy's ordinary negative
indexing, which wraps around to the *last* row of the scan rather than raising an out-of-bounds
error. That means the first column of the CCM compares each pattern to the pattern at the opposite
edge of the scan, not a true spatial neighbor. This matches the notebook's current behavior; if
that edge column affects your analysis, drop it (`ccm_op[:, 1:]`) or start the `scan_y` loop at
`1` instead.

## Requirements

- Python ≥ 3.10
- [py4DSTEM](https://github.com/py4dstem/py4DSTEM) == 0.14.18
- [HyperSpy](https://hyperspy.org/) (for loading `.hspy` files and interactive visualization)
- numpy
- matplotlib (with the `ipympl` backend)
- ipywidgets
- tifffile
- imageio
- tqdm

```bash
conda create -n stem4d python=3.10
conda activate stem4d
pip install py4DSTEM==0.14.18 hyperspy ipympl ipywidgets tifffile imageio tqdm matplotlib numpy
```

## Input data

The notebook expects a 4D-STEM dataset loadable by HyperSpy (e.g. `.hspy`), shaped
`(Rx, Ry, Qx, Qy)`. Adjust the "Load the dataset" cell for your file path.

## Key parameters to set for your data

- `central_beam_center`, `central_beam_radius` — pixel position and size of the direct/bright-field
  beam to exclude from every masked pattern
- `peak_radius` — pixel radius kept around each detected Bragg peak when masking
- Bragg-disk detection parameters (`detect_params` in Part 1) — these determine which peaks exist
  to mask in the first place, so a poorly tuned detection step will directly degrade the CCM

## Outputs

- `<filename>.braggdisks_raw.h5` — detected Bragg disk positions (Part 1)
- `masked_with_wo_DB_meta.hspy` / `masked_with_wo_DB_nometa.hspy` — the masked (peak-only) dataset,
  optionally with source-file calibration metadata
- `num_peaks_array.tiff` — number of retained Bragg peaks per scan position (diagnostic)
- `virtual_image_masked.tiff` — mean intensity of the masked dataset per scan position
- `OP_CCM.tiff` — the final optimized (masked) coefficient correlation map

## Acknowledgment & citation

- Bragg disk detection (Part 1) uses [py4DSTEM](https://github.com/py4dstem/py4DSTEM); see
  [py4DSTEM's documentation](https://py4dstem.readthedocs.io/en/latest/) for citation details.
- The correlation-coefficient-map method (Part 2) is based on Kiss, Rauch & Lábár,
  *Highlighting material structure with transmission electron diffraction correlation coefficient
  maps*, Ultramicroscopy 163 (2016) 31–37,
  [doi:10.1016/j.ultramic.2016.01.006](https://www.sciencedirect.com/science/article/pii/S0304399116300055).
  The Bragg-peak masking step applied before pattern comparison in this notebook is an addition on
  top of that published method, not part of the original paper.
