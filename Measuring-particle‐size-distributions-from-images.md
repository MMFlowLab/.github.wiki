[Methods and tutorials](https://github.com/MMFlowLab/.github/wiki/Methods-and-tutorials) · [Code, images, and data](https://github.com/MMFlowLab/.github/tree/main/tutorials/particle-size-distributions) · [Download PDF](https://github.com/MMFlowLab/.github/raw/refs/heads/main/tutorials/particle-size-distributions/MMFlowLab-Particle-Size-Tutorial.pdf)

**M&M Flow Lab | Methods tutorial | Review draft | 5 September 2026**

This tutorial explains how to turn a photograph of dispersed grains into an auditable particle-size distribution. It covers image acquisition, spatial calibration, segmentation, touching particles, distribution weighting, uncertainty, and reproducible reporting. It is intended for students and researchers working with granular materials, suspensions, powders, and related systems.

**Status of the worked example.** The photograph is real and comes from the lab's supplied particle-size SOP. The measurements below were calculated from that photograph. Its matching spatial calibration was not supplied, so the results remain in pixels. The calibration schematic and overlapping-disk demonstration are explicitly illustrative. Object-level validation is still required before using the measured distribution as a scientific result.

## 1. Decide what “particle size” means

An image provides a two-dimensional projection. It does not generally reveal a particle's volume, thickness, or three-dimensional shape. Define the population and the size metric before processing: individual primary grains, intact beads, fragments, or aggregates may require different decisions about the same image.

The main metric here is **projected-area equivalent diameter**, denoted d_A: the diameter of a circle with the same projected area as the particle. If a segmented object contains A_px foreground pixels and the image has isotropic scale s in micrometres per pixel:

$$
A = s^2 A_{\mathrm{px}}, \qquad d_A = 2\sqrt{\frac{A}{\pi}} = 2s\sqrt{\frac{A_{\mathrm{px}}}{\pi}}.
$$

For a resolved spherical bead with an accurately identified silhouette, this approximates its physical diameter. For an irregular grain, it is a defined two-dimensional descriptor. A polished cross-section through particles measures section sizes and requires a different interpretation from dispersed whole-particle projections.

| Descriptor | What it describes | Useful context |
| --- | --- | --- |
| Equivalent-area diameter d_A | Circular diameter with equal projected area | Main size metric in this tutorial |
| Maximum Feret diameter | Maximum caliper extent of the projection | Long grains and elongated fragments |
| Minimum Feret diameter | Minimum caliper width | A complementary width descriptor |
| Ellipse aspect ratio | Major axis divided by minor axis of a fitted ellipse | Shape and orientation comparisons |
| Solidity | Area divided by convex-hull area | A review flag for concavities or possible clusters |

ImageJ provides area, Feret diameters, ellipse fits, and shape descriptors. Their definitions and measurement options are documented in its [Analyze menu reference](https://imagej.net/ij/docs/guide/146-30.html). The supplied Python example exports equivalent-area diameter, solidity, and a Crofton-perimeter circularity; it does not export every descriptor in the table.

**Convert each area before averaging.** Compute one diameter per particle and then calculate its statistics. In general:

$$
\frac{1}{N}\sum_{i=1}^{N}2\sqrt{\frac{A_i}{\pi}} \ne 2\sqrt{\frac{\overline{A}}{\pi}}.
$$

For example, particles of diameter 1 and 3 have mean diameter 2, whereas conversion of their mean area gives a diameter of approximately 2.24. The discrepancy is a consequence of the square root. The standard deviation of areas cannot simply be converted into the standard deviation of diameters using the same transformation.

## 2. Acquire images that support the intended measurement

Sample preparation and field selection determine which particles can enter the distribution. Accurate segmentation of a biased sample will still produce a biased result.

1. **Define the sample.** Record material, batch, aliquot, preparation date, and whether fragments or aggregates belong to the intended population. Avoid selecting individual grains by appearance.
2. **Obtain independent subsamples.** Use a documented mixing and subsampling procedure suited to the material. Powder splitting may be appropriate; a scoop from the top of a segregated container may not be representative.
3. **Disperse without changing the population.** Aim for a sparse, approximately single layer. A mesh, adhesive tape, washing step, or dispersion treatment can preferentially retain or remove certain sizes or break aggregates. Record and assess these effects.
4. **Choose fields systematically.** Use a grid or predeclared random positions and retain failed fields in the acquisition log. Do not search only for attractive fields or the roundest grains. Avoid re-imaging the same particles.
5. **Control imaging geometry.** Keep the camera approximately normal to the sample plane. Maintain focus across the field, consistent illumination, and sufficient contrast. For moving particles, use an exposure short enough that motion during exposure is small relative to the boundary-location tolerance.
6. **Save the native images.** Prefer lossless TIFF or PNG exports at the original resolution. Record any camera processing. Preserve the original bit depth where possible. Screenshots, rescaled figures, and JPEG recompression are poor primary measurement records.

**How much magnification is enough?** A useful planning calculation is a coherent radial boundary shift of δr pixels on a nearly circular particle:

$$
\frac{|\Delta d|}{d} \approx \frac{2|\delta r|}{d_{\mathrm{px}}}.
$$

A one-pixel radial shift corresponds to approximately 10% in diameter for a 20-pixel particle, 3.3% for a 60-pixel particle, and 2% for a 100-pixel particle. These are geometric sensitivity estimates, not an instrument resolution specification. Blur, diffraction, contrast, and lens distortion also matter. Increasing exported pixel count by interpolation adds no new optical information.

**Practical starting acquisition plan.** For a first lab exercise, collect about ten non-overlapping fields across at least three independently prepared aliquots, with hundreds of measurable particles in total if feasible. This is a proposed starting plan, not a validated sample-size requirement. Increase independent sampling until the uncertainty in the quantities of interest is acceptable. Extreme percentiles and rare large grains typically require more information than a central median. Many particles in one image do not replace independent preparations.

## 3. Calibrate pixels to physical length

Photograph a stage micrometer or another suitable calibrated length reference with the same optical configuration and image dimensions as the sample. Its marked plane should coincide with the plane being measured. Changing camera distance, objective, zoom, binning, resizing, or geometry can invalidate a previous calibration. A ruler may be adequate only if its spacing, accuracy, and imaging geometry are suitable for the required uncertainty.

Measure a known interval L spanning P pixels:

$$
s = \frac{L}{P}.
$$

Use a long, well-resolved interval covering multiple graduations. Repeat measurements of different spans and positions. A fitted relationship between graduation position and physical distance can estimate scale and reveal nonlinearity. Check horizontal and vertical scales and, if needed, distortion across the field. Repeated measurements of one reference do not remove uncertainty in the reference itself.

If horizontal and vertical scales differ, the area is s_x s_y A_px. Feret distances and other lengths must also respect the anisotropic geometry; the supplied script assumes square, isotropic pixels and accepts only one scale.

![Illustrative calibration using 1,000 micrometres over 500 pixels](https://raw.githubusercontent.com/MMFlowLab/.github/main/tutorials/particle-size-distributions/assets/calibration-example.png)

*Figure 1. Illustrative arithmetic only: 1,000 µm / 500 px = 2.000 µm/px. A particle measuring 50 px would then measure 100 µm. These values are not the calibration of the lab photograph.*

In Fiji/ImageJ, draw a line along the known interval, then use **Analyze > Set Scale** and enter the known distance and unit. Apply a global scale only to images known to share that calibration. Confirm the scale on every saved image or record it explicitly in metadata. See the [spatial calibration instructions](https://imagej.net/ij/docs/guide/146-30.html#sub:Set-Scale...).

Save the calibration image, reference identity and uncertainty, measured line endpoints, pixel distance, physical distance, calculated scale, date, and applicable imaging settings. A supplier's nominal bead size is not an independent length calibration. Image resolution metadata such as “300 dpi” does not establish the object-plane scale.

## 4. The real sample used here

The supplied file is `300.jpg`, captioned in the source SOP as a photograph of nominal 300 µm glass beads. It is a 6,000 × 4,000 RGB JPEG. The downloadable example includes an unchanged copy named `data/beads-source.jpg` and records its SHA-256 checksum.

For a manageable teaching example, the analysis uses a declared crop starting at x = 1,800 and y = 1,100, with width 2,200 and height 1,800 pixels. Coordinates are zero-based, with origin at the image's upper left. The crop is not resampled. It avoids some of the most visibly blurred peripheral regions, so it is a convenience crop and must not be described as a random sample of the batch.

![Source photograph with the declared demonstration crop](https://raw.githubusercontent.com/MMFlowLab/.github/main/tutorials/particle-size-distributions/results/source-and-crop.png)

*Figure 2. Real photograph supplied with the lab SOP. The rectangle locates the analysis crop. No micrometre scale bar is added because the matching length calibration is unavailable.*

The image is useful precisely because it contains realistic difficulties: translucent rims, variable focus, grains in contact, irregular objects, and possible debris. A single binary threshold does not solve all of these cases. The existing MATLAB script contains area lists for several labeled samples, but their connection to this image and its calibration is not established. Those lists are therefore not used to assign units to this demonstration.

## 5. Segment the particles and preserve an audit trail

Segmentation assigns pixels to foreground objects or background. For these dark-rimmed grains on a bright background, the demonstration uses the following explicit recipe. These settings are image-specific starting values, not transferable instrument constants.

| Operation | Demonstration setting | Purpose and limitation |
| --- | --- | --- |
| Grayscale conversion | scikit-image RGB luminance conversion | Fixes a reproducible channel combination |
| Light smoothing | Gaussian σ = 0.8 px | Reduces fine noise; can alter boundaries |
| Background estimate | Gaussian σ = 120 px on grayscale image | Approximates slow intensity variation; not a measured flat field |
| Relative darkness | C = (background − smoothed image) / background | Larger values indicate darker pixels |
| Foreground threshold | C > 0.080 | Chosen after inspecting the example outlines |
| Closing | Disk radius 2 px | Connects small breaks; may also join nearby objects |
| Hole filling | Fill enclosed background regions | Converts closed bead rims into projected silhouettes |
| Minimum connected area | 300 px² | Removes small components; imposes a selection floor |
| Connectivity | Eight-connected foreground | Includes diagonal pixel contacts |
| Watershed markers | Distance-peak prominence h = 4 px | Flags and proposes splits of multi-peak objects |

The Gaussian background estimate is reasonable only when particle coverage is sufficiently sparse and its scale is suitably larger than the relevant structures. A measured blank-field image can support a better correction. Dense coverage, illumination changes at particle scale, and broad size ranges require revisiting this approach.

![Four stages of the segmentation pipeline](https://raw.githubusercontent.com/MMFlowLab/.github/main/tutorials/particle-size-distributions/results/segmentation-pipeline.png)

*Figure 3. Original crop, thresholded rims, filled foreground mask, and candidate outlines. Green means one marker in an interior connected component. Orange means a candidate produced from an interior component with multiple markers. Red means the original connected component touches the crop border. Colors describe algorithmic status, not validated particle identity. Display outlines are thickened for visibility; measurements use the original masks.*

**Inspect the intermediate images.** A hollow ring is not the same projected area as the whole bead. Filling enclosed holes corrects that interpretation for solid, translucent beads only if the outer rim closes correctly. It is inappropriate for genuinely porous or hollow objects when the desired measurand excludes their holes. Aggressive closing can manufacture connections and change area. Inspect boundaries on the source image, including the smallest grains, largest grains, blurred regions, and contacts.

The automatic Otsu threshold in an initial pass was approximately 0.1308. Its mask left substantial incomplete rims. The documented 0.080 threshold gives a more complete mask, but some crescent-shaped masks and contacts remain. In particular, a green outline can still enclose two grains when the marker detector finds only one peak. This is a provisional segmentation, not a validated count of isolated particles.

The area floor of 300 px² corresponds to an equivalent diameter of approximately 19.5 px for a connected object. It is not a demonstrated optical detection limit. Objects below it are excluded before watershed; small watershed children are retained as flagged candidates for review. No upper-area or circularity exclusion is applied. Removing non-round objects solely to obtain a narrow distribution would conceal possible fragments, real shape variation, or segmentation failure.

## 6. Treat contacts and overlaps explicitly

First decide whether aggregates themselves are the intended objects. If they are, automatically splitting them into primary particles changes the question being measured.

For a primary-particle distribution, distinguish three situations:

| Image situation | Recommended treatment |
| --- | --- |
| Adjacent particles with individually visible boundaries | Try a justified split and verify it on the original image |
| Touching silhouettes with a narrow bridge | Distance-transform watershed is a candidate method; review the marker count and boundary |
| Overlapping projections with hidden boundaries | Redisperse or re-image; a model-based reconstruction needs explicit shape assumptions and validation |

A marker-controlled watershed starts from proposed particle centers and partitions a foreground region using a topographic representation. For approximately round silhouettes, the distance to the nearest background pixel provides a useful surface. Marker prominence controls which peaks become separate objects. Extra markers can split one particle; missing markers can merge several. The [scikit-image watershed example](https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_watershed.html) explains this approach.

The supplied script retains a link from each watershed child to its original connected component. All children of a component touching the outer border are flagged, including children that no longer touch the border after splitting. It separately reports the provisional single-candidate subset and the result obtained when interior watershed children are included.

![Synthetic overlapping disks before and after watershed](https://raw.githubusercontent.com/MMFlowLab/.github/main/tutorials/particle-size-distributions/assets/touching-particles.png)

*Figure 4. Synthetic geometry with two 80 px disks. Their merged projection gives an equivalent diameter of 109.0 px. Even with the true centers supplied as markers, watershed produces diameters of 77.3 and 76.8 px rather than 80 px. The rasterized full disks contain 10,050 pixels in total, while their visible union contains 9,325. Splitting distributes the visible area but cannot assign the hidden overlap area to both disks.*

This also explains why “watershed ran successfully” is not a sufficient validation. For two equal, non-overlapping silhouettes that have been joined by a negligible bridge, the merged equivalent diameter is approximately √2 times the individual diameter. For overlapping projections, the exact error depends on the missing area and geometry.

**Circularity is a flag, not proof.** A circularity threshold can reject genuine irregular particles and retain some merged or poorly segmented objects. Perimeter estimates also depend on pixel resolution and implementation. The Python example uses a Crofton perimeter, so its circularity should not be treated as numerically identical to every ImageJ perimeter implementation. See the [scikit-image measurement definitions](https://scikit-image.org/docs/stable/api/skimage.measure.html).

## 7. Handle image borders without hiding selection bias

Do not measure a clipped silhouette as though it were a complete particle. The simple demonstration excludes every connected component touching the crop boundary. It reports 28 such parent components, producing 32 watershed labels.

Excluding all boundary-touching particles has a size-dependent selection effect. For a circular particle of diameter d placed uniformly in a rectangular field W by H, the region in which its center can lie while keeping the whole disk visible has area:

$$
A_{\mathrm{eligible}} = (W-d)(H-d), \qquad d < \min(W,H).
$$

Large particles consequently have less opportunity to be included. This geometrical issue is separate from whether the segmentation is correct.

A better acquisition design uses an inner counting frame inside a larger imaged region: include objects whose chosen reference point, such as a centroid, falls within the inner frame, and use the surrounding margin to measure their complete silhouettes. Choose a margin sufficient for the largest anticipated particle extent, and define the reference-point rule in advance. If an included object's silhouette remains clipped, acquire a larger field or re-image it. The supplied script implements simple border exclusion, not this counting-frame design.

## 8. Construct and interpret the resulting distribution

Each accepted measurement contributes one observation to the **number-weighted** distribution. The empirical cumulative distribution is:

$$
F_N(d) = \frac{1}{N}\sum_{i=1}^{N}\mathbf{1}(d_i \le d).
$$

This tutorial defines D10, D50, and D90 as the smallest observed diameters at which F_N reaches 0.10, 0.50, and 0.90. This is the inverse empirical CDF, also called the nearest-rank definition. Quantile interpolation conventions can give slightly different values in other software, so document the convention.

The baseline crop analysis produced 203 connected components after the area floor. Of these, 28 touch the crop border and 9 interior components have multiple markers. The remaining 166 are **single-object candidates**, not 166 manually verified particles. The 9 interior multi-marker components produce 18 watershed candidates.

![Number histogram and empirical cumulative distribution](https://raw.githubusercontent.com/MMFlowLab/.github/main/tutorials/particle-size-distributions/results/distribution.png)

*Figure 5. Computed distribution in original-image pixels. The green curve describes the 166 single candidates. The dashed curve adds 18 interior watershed candidates. Both remain provisional. The histogram uses Freedman–Diaconis bin widths and counts; the cumulative curve does not depend on histogram bins.*

| Statistic | Single candidates | Including interior watershed candidates |
| --- | --- | --- |
| Number of candidates | 166 | 184 |
| Mean d_A | 70.61 px | 69.09 px |
| Sample standard deviation | 7.98 px | 9.89 px |
| Coefficient of variation | 11.30% | 14.32% |
| D10, number-weighted | 62.03 px | 58.97 px |
| D50, number-weighted | 69.92 px | 69.17 px |
| D90, number-weighted | 80.95 px | 80.81 px |

**Interpretation.** Including watershed candidates changes the mean and lower tail more than the median. Some added candidates are small pieces created by problematic splits. Excluding all suspected contacts can also bias the distribution. Neither choice is automatically correct. Inspect and resolve the uncertain objects, improve the acquisition, and keep a record of decisions before interpreting the result as a material property.

Once a verified isotropic scale s in µm/px is available, multiply each diameter and every diameter statistic in this table by s. Candidate counts and coefficient of variation do not change. Do not use the nominal “300 µm” label to force the result to that value.

### Counts, fractions, and probability density

A histogram of particle measurements is different from an image's grayscale-intensity histogram. For bin j with n_j particles and width Δd_j, number fraction is n_j/N and number density is n_j/(N Δd_j). The latter has units of inverse length. A properly normalized density has total area one. The exported `histogram.csv` includes counts, fractions, and densities; `ecdf.csv` contains the empirical cumulative curve.

Show an ECDF alongside the histogram. Report bin edges and use a common set when comparing samples. A smooth fitted curve is optional; a normal or lognormal model should be justified by the data and the physical question. Do not choose a fit simply because its peak looks good. Hard-coded Gaussian parameters from a different sample are not a fit to a new dataset.

### Number, area, and volume weighting answer different questions

To change the weighting, use weights w_i in a cumulative distribution:

$$
F_w(d) = \frac{\sum_i w_i\mathbf{1}(d_i\le d)}{\sum_i w_i}.
$$

Number weighting uses w_i = 1. Projected-area weighting uses w_i = A_i, proportional to d_A². Volume weighting proportional to d_A³ requires a justified sphere or shape model. Mass weighting additionally requires density information if density varies among particles. A two-dimensional image does not directly measure volume.

As an illustrative calculation, consider 100 spheres of diameter 100 µm and 10 spheres of diameter 300 µm. Small particles represent 90.9% of the number but only 27.0% of the sphere-model volume. The number median is 100 µm; the volume median is 300 µm. Both are correct for their stated weighting. Label percentiles explicitly before comparing with sieving, laser diffraction, or other methods that may use different weightings and equivalent-diameter definitions.

## 9. Quantify uncertainty at the right level

Separate three quantities: the **spread of particle sizes**, the **uncertainty of individual size measurements**, and the **uncertainty of statistics estimated for the population**. The sample standard deviation describes observed spread; it is not an error bar on the mean and may include measurement variability.

Image analysis can be affected by calibration, optical distortion, focus, motion, thresholding, incomplete images, overlapping particles, orientation, and sampling. A relevant experimental treatment is [Whiting et al., Uncertainty of particle size measurements using dynamic image analysis](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=927714). Its dynamic-imaging context differs from this static photograph, but the need to separate measurement and sampling contributions applies here.

### Calibration and boundary uncertainty

If reference length and pixel-span uncertainties are independent, first-order propagation for s = L/P gives:

$$
\left(\frac{u_s}{s}\right)^2 = \left(\frac{u_L}{L}\right)^2 + \left(\frac{u_P}{P}\right)^2.
$$

For d_A = 2s√(A_px/π), independent scale and area contributions give:

$$
\left(\frac{u_d}{d_A}\right)^2 = \left(\frac{u_s}{s}\right)^2 + \frac{1}{4}\left(\frac{u_A}{A_{\mathrm{px}}}\right)^2.
$$

Here u_A is a standard uncertainty in pixel area, not the physical variation among particle areas. The expression is a local, first-order propagation for a fixed object identity. Correlated inputs require covariance terms. It does not model the appearance or disappearance of objects, merges, or splits. The general propagation framework is described in [NIST Technical Note 1297, combined standard uncertainty](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty).

**Illustrative numerical budget, unrelated to the photograph's unknown scale.** Suppose L = 1,000 µm with standard uncertainty 2 µm, and P = 500 px with standard uncertainty 1 px. The scale is 2.000 µm/px with relative standard uncertainty 0.283%. For a 50 px particle, assume repeat contour assessments establish a standard uncertainty equivalent to a coherent radial displacement of 0.5 px. Its diameter standard uncertainty from contour location is then approximately 1 px, or 2 µm. Combining this with the 0.283 µm scale contribution gives u_d ≈ 2.02 µm. An expanded uncertainty using k = 2 would be approximately 4.0 µm, subject to the validity of those uncertainty estimates and coverage assumptions. An assumed ±0.5 px bound would need a probability model before being used as a standard uncertainty.

**Scale error is shared.** For images sharing one calibration, a scale error shifts every diameter together. It does not decrease as 1/√N when more particles are counted. Repeated thresholding also does not reveal all optical biases. A suitable independent reference sample or higher-quality boundary measurement is needed to assess systematic accuracy.

### Threshold and model sensitivity

Re-run a plausible range of thresholds and inspect both the object identities and the distribution. In this example, the fixed threshold was varied by ±15%, with other settings unchanged:

| Darkness threshold | Single candidates | Mean (px) | D10 (px) | D50 (px) | D90 (px) |
| --- | --- | --- | --- | --- | --- |
| 0.068 | 164 | 70.99 | 62.75 | 70.60 | 81.73 |
| 0.080 | 166 | 70.61 | 62.03 | 69.92 | 80.95 |
| 0.092 | 163 | 70.36 | 61.54 | 69.73 | 80.71 |

These are **sensitivity results**, not a 95% confidence interval or a calibrated bound on error. The range was chosen for a teaching exercise, and membership changes between runs. At the low threshold, a small object enters the subset, showing why a stable central percentile can coexist with uncertain tail membership. Validation should also vary closing radius, background settings, and marker prominence over defensible ranges when those choices remain uncertain.

### Sampling uncertainty

The supplied script draws 2,000 bootstrap resamples of the 166 baseline candidate diameters with replacement, using random seed 20260905. It computes a percentile interval from the resampled statistics. The calculated 95% interval for the median is **68.42–71.32 px**; for the mean it is **69.29–71.83 px**. [SciPy's bootstrap reference](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html) explains resampling and alternative interval methods; the included script implements the simple percentile calculation directly with NumPy.

These intervals describe resampling variability under an independent-candidate assumption within this one fixed image analysis. They omit unknown calibration, selection bias, segmentation bias, and differences among fields or preparations. They must not be reported as total uncertainty for the powder batch.

For a full experiment, preserve aliquot and image identifiers. Use the experimental sampling design when estimating uncertainty: for example, resample independent aliquots, then fields within aliquots, and pool or weight their measurements consistently with the target population. Consider a model for within-field sampling only when justified. If equal-area random fields are sampled with comparable detection probabilities, pooling objects estimates a particle-number distribution; averaging field medians estimates a different quantity. Unequal sampled areas or selection probabilities require explicit treatment.

A combined simulation can draw one shared scale per calibration group, resample the experimental units, and recompute statistics under validated segmentation alternatives. Do not independently draw a new calibration for each particle when the same calibration was used for all of them. With only one source image, between-field and between-aliquot uncertainty cannot be estimated here.

## 10. Validate before reporting the result

Use a predeclared set of reference objects that covers sizes, positions, focus levels, and contact types. An initial review of 30–50 objects can expose common problems, but it is not a universal validation sample size. A separate reviewer or independent imaging measurement helps assess ambiguity that repeated use of the same threshold would miss.

For each reference object, compare the automatic contour and particle identity with a reviewed reference. Record missed objects, false detections, merges, splits, and size error as a function of size and location. A mask-overlap score alone can conceal a biologically or physically important particle-count error. Manual tracing is itself uncertain; document how the reference was established.

Set acceptance criteria from the intended use. If the objective is to distinguish a few-percent change in D50, demonstrate that plausible processing and acquisition changes are small enough relative to that signal. Inspect D10 and D90 separately. Record every exclusion with a reason, and report the fraction of fields and candidates affected. A high rejection rate is a reason to improve preparation or imaging rather than silently discard more objects.

For this teaching dataset, the whole-mask overlay has been inspected, but individual object identities and contours have not been independently validated. Every row of `objects.csv` therefore retains `manual_review = pending`. The draft intentionally exposes this limitation. Supplying a scale alone will not resolve the remaining image-analysis errors.

## 11. Reproduce the example in Python or Fiji

### Python: exact worked example

The accompanying package contains the source image, script, settings, masks, per-object table, figures, and computed distributions. Use Python 3.12 and the provided package versions for the closest reproduction. From the extracted package directory:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python code/analyze_particles.py data/beads-source.jpg \
  --out results-reproduced \
  --crop 1800 1100 2200 1800 \
  --threshold 0.08
```

On Windows, activate the environment using the appropriate `.venv` activation script. The analysis accepts one grayscale or RGB image. Its present assumptions suit dark particles on a brighter background; it is not a universal pipeline for fluorescence, electron microscopy, three-dimensional stacks, or dense suspensions.

When a **measured** isotropic calibration becomes available, append `--scale-um-per-px` followed by the measured value. This adds micrometre columns and scales the plotted distribution. The saved bootstrap and threshold-sensitivity tables remain explicitly in pixels; multiply their dimensional values by the same scale if needed. The script does not infer scale from a filename or nominal particle size, and it does not calculate a full calibrated uncertainty budget.

The output `summary.json` records settings, crop, source checksum, package versions, status counts, percentile convention, and uncertainty scope. `objects.csv` preserves source coordinates, parent and child IDs, area, diameter, shape flags, and inclusion status. `masks.npz` stores both connected-component and watershed label arrays. `audit-overlay.png` displays object IDs so individual rows can be reviewed against the image.

This first version analyzes one image. For a study, extend the input table with sample, aliquot, and field IDs and apply a documented batch workflow. The script does not implement manual contour correction, counting-frame inclusion, anisotropic calibration, or hierarchical bootstrap. These should be added and validated before claiming those capabilities.

### Fiji/ImageJ: a corresponding interactive workflow

1. Open the original image and work on a duplicate. Record the exact crop and image resolution.
2. Set and verify the spatial scale from a matching calibration image. Otherwise retain pixel units.
3. Choose a consistent grayscale conversion. Inspect illumination and correct it if required.
4. Threshold the particle silhouettes. Save the chosen method and parameters; inspect outlines rather than adjusting to an expected size.
5. Use binary hole filling only when the intended silhouette includes bright particle interiors. Review every morphological operation. Fiji's [binary processing documentation](https://imagej.net/ij/docs/guide/146-29.html) explains closing, filling, and distance-based watershed.
6. Compare a copy with and without watershed. Keep unresolved contacts identifiable for review.
7. In **Set Measurements**, enable area and useful descriptors. Run **Analyze Particles**, save the ROIs and per-object results, and document size, circularity, and edge settings.
8. Export every particle area. Calculate a diameter for each row, then make a histogram and ECDF of those diameters. Save the overlays and exclusion log with the results.

This is a corresponding workflow, not a claim that Fiji will reproduce the Python numbers exactly. Grayscale conversion, boundary conventions, perimeter estimates, marker selection, and morphology can differ. Compare measurements on the same reviewed objects before treating implementations as interchangeable.

## 12. Save a result others can assess and reuse

A useful methods page should let another researcher determine what was measured, rerun the analysis, and identify the decisions that need human judgment.

| Record | Minimum contents |
| --- | --- |
| Raw images | Native files, sample and field identifiers, checksums |
| Calibration | Reference image, known distances, scale, uncertainty, applicable settings |
| Acquisition log | Sampling method, aliquots, field selection, magnification, exposure, focus, preparation |
| Analysis configuration | Crop, grayscale conversion, background model, threshold, morphology, area floor, splitting settings |
| Object measurements | One row per candidate, source coordinates, size metric, status, and review decision |
| Validation record | Reference objects, corrected masks, errors, unresolved cases, and reviewer |
| Final results | Number of independent samples and images, weighting, percentiles, spread, uncertainty scope, figures |
| Reproducibility | Code, software versions, command, and links to the dataset |

Keep raw files immutable. Store corrected masks and reviewed tables as new versions so the original automatic result remains recoverable. For a public wiki, provide a compact approved example with a data dictionary and code; link larger research datasets from an appropriate archival repository. Include a clear reuse license only after the lab chooses the terms for its text, images, code, and data.

**Example statement that is supported today:** “A declared 2,200 × 1,800 px crop from a supplied bead photograph yielded 166 provisional single-object candidates under the documented segmentation settings. The number-weighted equivalent-area D50 was 69.92 px. The matching physical calibration and independent object-level validation were unavailable. The result demonstrates the analysis workflow and is not a validated batch particle-size distribution.”

For a future final methods statement, add the material and batch, independent aliquot and field counts, measured calibration and uncertainty, validated acceptance rules, and the uncertainty of the reported population statistics. Avoid reporting excessive numerical precision merely because the software exports it.

## 13. Images and information that would complete the lab example

No new pictures were needed to produce this tutorial. To replace the provisional result with a defensible measurement in micrometres, the most useful additions are:

- **A matching calibration image:** a micrometer or suitable length reference acquired with the same lens, zoom, camera distance, pixel dimensions, and object plane as the particle images. Include the reference's stated spacing and accuracy. If the old geometry cannot be recreated reliably, acquire new sample images with a new calibration.
- **Several native particle images:** preferably TIFF or PNG, in focus across the field, with low enough coverage that most particles have visible individual boundaries. Preserve the original camera export and avoid display screenshots.
- **Independent sampling information:** which images belong to each aliquot, how the aliquots were obtained, and how fields were selected. A first practical set is about ten fields across three preparations, with the required total count refined after assessing precision.
- **One representative difficult field:** retain touching or overlapping grains to test how the method fails, alongside sparse fields suitable for primary-particle sizing.
- **A brief material description:** nominal grade, expected size range, whether particles are spherical or irregular, and whether fragments and aggregates should count as part of the population. A blank background image is useful if illumination is uneven.

## References and provenance

The equations, synthetic examples, proposed acquisition plan, and demonstration analysis were developed for this tutorial. Software behavior and the metrology discussion were checked against these primary sources on 5 September 2026:

1. [ImageJ User Guide: Analyze menu](https://imagej.net/ij/docs/guide/146-30.html). Spatial calibration, particle measurements, descriptors, and results export.
2. [ImageJ User Guide: Process menu](https://imagej.net/ij/docs/guide/146-29.html). Binary morphology, hole filling, and watershed.
3. [scikit-image: Watershed segmentation example](https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_watershed.html). Marker-based segmentation.
4. [scikit-image: Measurement API](https://scikit-image.org/docs/stable/api/skimage.measure.html). Equivalent-area diameter, solidity, and perimeter definitions.
5. [Whiting et al. (2019), Uncertainty of particle size measurements using dynamic image analysis](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=927714). CIRP Annals 68, 531–534. Experimental sources of measurement uncertainty.
6. [NIST Technical Note 1297: Combined standard uncertainty](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty). First-order propagation and correlation considerations.
7. [SciPy: bootstrap](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html). Resampling concepts and interval methods.

Lab source: supplied Overleaf project “[SOP] Particle Size Distribution,” including `main.tex` and `figures/300.jpg`. This tutorial is a separate teaching draft; it does not amend the approved status or contents of the source SOP.

