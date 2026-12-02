# cuDIPY: Python 3.11 / latest-dependency update

Checked against Python 3.11.18 with NumPy 2.4.6, SciPy 1.17.1, DIPY 1.12.1,
NiBabel 5.5.0, CuPy 14.2.0, cuCIM 26.10.0 and Matplotlib 3.11.2.

## Install

```bash
conda env create -f environment.yml      # Python 3.11 + pinned versions
# or
pip install -e ".[cuda12]"               # CUDA 12 driver
pip install -e ".[cuda13]"               # CUDA 13 driver
pip install -e ".[cuda12,mask-cuda12,viz]"   # + Otsu masking and plotting
```

## Packaging

- Added `pyproject.toml`. The upload had only an installed copy with no build
  script. It requires Python >= 3.11.
- Dependency floors raised: numpy>=2.0, scipy>=1.13, dipy>=1.12,
  nibabel>=5.0, CuPy>=14.2.
- CuPy now comes from the `cuda12` / `cuda13` extras (`cupy-cuda12x` /
  `cupy-cuda13x` wheels). The old requirement on plain `cupy` makes pip
  compile CuPy from source.
- Removed the stale `cudipy-0.1.0.dev0.dist-info` folder and the
  `__pycache__` folders. Reinstall to regenerate them.

## Compatibility fixes

| Where | Problem with current versions | Fix |
|---|---|---|
| `_vendored/_cupy/*` | Imported `cupy.core` (no longer exists in CuPy 14) and CuPy-private modules. CuPy 14's spline templates also need a `{F}` float-type field, which the old code didn't supply, so it raised `KeyError` at run time. | Re-vendored from CuPy 14.2 as a self-contained copy: `_util`, `_spline_kernel_weights`, `_interp_kernels` and `_filters_core`. It keeps cuDIPY's `has_channel` addition and no longer touches CuPy private modules. |
| `_vendored/_cupy/_filters_core.py` | Built kernels with `--std=c++11 -DCUPY_USE_JITIFY` and old headers, which don't compile with CuPy 14's C++17 headers. The old vendored `_util` also lacked the `complex_output` argument and the `grid-wrap` mode that `_filters_core` called. | Rebased on CuPy 14.2 (`modes=` keyword, so `segment/_icm_kernels.py` was updated to match). |
| `align/scalespace.py`, `segment/mask.py` | `cupyx.scipy.ndimage.filters` was removed. | Use the public `cupyx.scipy.ndimage`. |
| `align/vector_fields.py` | The coordinate generators now receive a `float_type` argument. | Signatures accept `float_type=None`. |
| `align/imaffine.py` | DIPY's `deprecated_params` now takes `new_name` as keyword-only. | `new_name='interpolation'`. |
| `align/imwarp.py` | `np.row_stack` was removed in NumPy 2. | `np.vstack`. |
| `denoise/noise_estimate.py` | `np.bool` was removed. | `bool`. |
| `segment/mrf.py` | The `ndarray.ptp()` method was removed in NumPy 2. | `xp.ptp(image)`. |
| `segment/mask.py` | `cupyimg` is archived. | Uses `cucim.skimage.filters.threshold_otsu`, with cupyimg as a fallback. |
| `denoise/gibbs.py` | DIPY renamed `num_threads` to `num_processes`, and the fallback path then crashed on a missing `import warnings`. A module-level `cp.cuda.Device()` also made the import fail without a GPU. | Pass `num_processes`, add the import, and remove the unused device handle. |
| `denoise/pca_noise_estimate.py` | Unused `cupyx.scipy.linalg` import. | Removed. |

## Pre-existing bugs found while checking (not caused by the upgrade)

- `align/vector_fields.py`: the `composeA_2d` / `composeA_3d` CUDA kernels
  referenced undefined variables `tmp1..tmp3`. Any call to
  `compose_vector_fields` with `premult_index` set and `premult_disp=None`
  (2D/3D) failed to compile. They now add the displacement `d1`, giving
  `Y = A·x + d1`. This matches the N-D code path in the same function.
- `composeAB_2d` was registered under the kernel name `cudipy_composeB_2d`
  (copy-paste). It was renamed to `cudipy_composeAB_2d`.

## Verification

- Every module imports cleanly with `DeprecationWarning`s turned into errors.
- All CUDA kernels compiled with NVRTC 12.9 against CuPy 14.2's headers,
  146 in total:
  - 120 gradient/interpolation variants (orders 0/1/3, five boundary modes,
    2D/3D, float32/float64)
  - 4 ICM variants
  - 22 module-level kernels
- NumPy code paths were run on NumPy 2.4.6: noise simulation, the Gibbs
  fallback to DIPY, MRF parameter initialisation, likelihood and statistics.
- Not run on a GPU. The machine used for this update has no CUDA device, so
  please run your own GPU test or pipeline once before relying on results.
